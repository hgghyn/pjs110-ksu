# PJS110 (OPPO A2x / ossi / MT6833) — SukiSU-Nova 内核 + AnyKernel3

给 **OPPO PJS110（机型名 OP5A0D，codename ossi，MT6833，ColorOS 13.1.1.801，kernel 4.19.191+，arm64，非 GKI）**
编一颗**内嵌 SukiSU-Nova** 的内核，并打成 AnyKernel3 刷机包。

## 为什么必须重编内核

| 路线 | 现状 | 结论 |
|---|---|---|
| LKM（`kernelsu.ko` 直接 insmod） | 这颗内核 `CONFIG_MODULE_SIG_FORCE=y` + `MODULE_SIG_ALL=y`，只加载内置私钥签过名的模块 | 走不通 |
| GKI 通用包 | 4.19 非 GKI，没有 vendor_boot 里的通用内核 | 没有通用包可刷 |
| **内编（builtin）** | 需要源码 + clang 工具链 | **唯一可行** |

## 为什么用 `builtin` 分支而不是 `main`

这是本方案最关键的一条，实测过的：

- `main` 分支（运行时 hook / kprobe）的 `selinux/rules.c`、`feature/selinux_hide.c`
  **无条件**访问 `selinux_state.policy_mutex`、`selinux_state.policy`、`selinux_state.status_page`。
- 而 OPPO 这颗 4.19 的 `struct selinux_state` 只有
  `disabled / enforcing / checkreqprot / initialized / policycap[] / android_netlink_route / android_netlink_getneigh / avc / ss`
  —— **没有上面那几个字段**（5.2+ 才有）。→ `main` 在这颗内核上编译必挂。
- `builtin` 分支的 `selinux/rules.c` 有专门的 `LINUX_VERSION_CODE < 5.10` 分支，
  走 `selinux_state.ss->policydb` + `selinux_state.ss->policy_rwlock`，并且
  `KSU_COMPAT_USE_SELINUX_STATE` 由 `security/selinux/include/security.h` 里
  `struct selinux_state` 的实际存在性自动探测。

所以 workflow 默认 `ksu_ref=builtin`。

## 用法

1. 把本目录推到一个 GitHub 仓库（**私有仓库即可**）。
   ```bash
   git init && git add -A && git commit -m "init"
   git remote add origin git@github.com:<你的账号>/pjs110-ksu.git
   git push -u origin main
   ```
2. 进仓库 **Actions → Build PJS110 Kernel with SukiSU-Nova (AnyKernel3) → Run workflow**。
   两个输入：
   - `ksu_ref`：默认 `builtin`，**不要改成 main**（原因见上）。
   - `adbroot`：默认 `0`；填 `1` 会额外开 `CONFIG_KSU_FEATURE_ADBROOT`（能让 `adb root` 生效）。
3. 等约 25–45 分钟。产物在 run 页面底部 **Artifacts → kernel-output**。

## 产物与刷机

Artifacts 里会有：

- `ossi-AK3-<时间>.zip` —— **要刷的就是它**（AnyKernel3）
- `kernel_Image.gz` —— 编出来的内核本体
- `build.log` —— 完整编译日志（失败时先看它）

刷机（已在 bootloader 解锁、且有 root 的前提下）：

- Magisk / Kitsune：管理器里「安装 → 选择并修补文件」→ 选那个 zip（其实 AK3 直接刷也行，
  在 Magisk 里「模块 → 从本地安装」会走 Magisk 的 flash 流程，更稳的是用 TWRP sideload）
- TWRP：`adb sideload ossi-AK3-*.zip`
- 刷之前**务必**先用 `dd` 备份 `boot_a`（见下）

```bash
# 备份（拿 Magisk 的 root shell 里跑）
dd if=/dev/block/by-name/boot_a of=/sdcard/boot_a_backup.img
```

出问题回砖：进 fastboot 刷回备份

```bash
fastboot flash boot boot_a_backup.img
```

## 流水线在干什么（11 步）

1. `Checkout kernel source` —— OPPO 官方内核仓 `oppo-source/android_kernel_oppo_mt6833`，
   分支 `oppo/mt6833_t_13.1.1_a2x_5g`
2. `Vendor + kernel-4.19 symlink` —— 拉 OPPO 的设备 vendor 包、建 `kernel-4.19` 符号链接
3. `Stock config` —— 原厂 `pjs110_stock.config`
4. `Toolchain` —— AOSP clang r383902（这颗内核原始编译用的就是 clang 11）
5. `Patch OPPO source defects` —— 只补 OPPO 源码里缺失文件/语法错误，**不碰业务逻辑**
6. `Fetch SukiSU-Nova + patch kernel` —— 拉 `builtin` 分支，跑内联补丁器
   （`drivers/kernelsu` + Makefile/Kconfig + `include/linux/ksu_hooks.h` +
   往 `fs/exec.c`、`fs/open.c`、`fs/stat.c`、`fs/read_write.c`、`kernel/reboot.c` 插 7 个 hook 点）
7. `Prepare config` —— `setkv CONFIG_KSU y`、关掉全部 SUSFS 项（本内核没有 `susfs.c`，
   不关会缺符号）、关掉 `CONFIG_MODULE_SIG*`（顺带为以后 LKM 留路）、
   **绝不写 `CONFIG_LOCALVERSION="+"`**（会变 `4.19.191++` 直接变砖）
8. `Build` —— clang + LTO + CFI 编 `Image.gz`
9. `Gate` —— 硬门禁：vermagic 必须精确等于 `4.19.191+ SMP preempt mod_unload modversions aarch64`、
   `__cfi_` 符号 ≥100、Image 尺寸合理、`CONFIG_KSU=y` 且 `CONFIG_KSU_SUSFS` 已关
10. `Package AnyKernel3` —— 换上本机型的 `anykernel.sh`（`device.name1=OP5A0D`、`BLOCK=boot`），
    塞入 `Image.gz`，重打包
11. `Upload` —— 产物 artifact

## 已知风险（先看这段）

1. **SukiSU 的 `selinux_hide`**：`feature/selinux_hide.c` 只在 `>= 5.10` 才被
   `ksu_main.c` include，4.19 上不编译 → 这块不是风险。
2. **`hook/lsm_hook.c` 的 `file_permission`**：`builtin` 分支的 `ksu_hooks[]` 里挂了
   `ksu_mount_hide_file_permission`，它依赖 `feature/mount_hide.c` 的实现。
   如果编译在该符号上失败，日志会明确指向 `hook/lsm_hook.c`，删掉那一行
   `LSM_HOOK_INIT(file_permission, ...)` 即可（mount hide 是可选功能，不影响 root）。
3. **`CONFIG_MODULE_SIG` 被关掉**：原厂内核带 `MODULE_SIG_FORCE`，关掉后内核会接受
   未签名模块。这是好事（SUSFS/其他 LKM 能用），但也意味着**签名链不再保护**。
4. **首次编译很可能不是一次过**：4.19 + 非 GKI + 厂商魔改，SukiSU 的兼容层不可能覆盖
   所有厂商差异。失败时请把 `build.log` 里第一处 `error:` 上下文发回来，
   改一行再跑一次即可（流水线是幂等的，重跑不叠加）。

## 文件

```
.github/workflows/build-ksu.yml   完整流水线（单文件自包含）
README.md                          本文件
```

流水线是**自包含**的：补丁器、`anykernel.sh` 全部 base64 / heredoc 内联在 yml 里，
仓库里不需要额外文件。

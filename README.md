# dipper KSU 4.9 内核（MIUI 12.5 / Android 10）

小米 8（dipper）的 **内核 4.9.186 + KernelSU 0.9.5 内置驱动** 内核，为 MIUI 12.5（Android 10）编译。

> 这是社区首次公开的「dipper MIUI 12.5 稳定版 + 4.9.186 内核 + KernelSU」可开机内核。

---

## 测试环境

| 项 | 值 |
|---|---|
| 机型 | Xiaomi Mi 8（dipper） |
| 系统 | MIUI V12.5.2.0.QEACNXM（Android 10） |
| 系统指纹 | `Xiaomi/dipper/dipper:10/QKQ1.190828.002/V12.5.2.0.QEACNXM:user/release-keys` |
| 内核 | 4.9.186（基于 Xiaomi `dipper-q-oss` 源码） |
| KernelSU | v0.9.5（builtin 模式，非 GKI/LKM） |
| 编译工具链 | aarch64-linux-gnu-gcc 11.4 |

编译产物内核版本串：`4.9.186-perf-gdcfb1676-dirty`

---

## 当前状态（重要，请先读完）

| 项目 | 状态 |
|---|---|
| 内核启动 | ✅ 正常，可进系统 |
| KernelSU 驱动 | ✅ 工作，管理器可识别（"工作中"）|
| KSU 的 `su` | ❌ **未打通**（见下方"已知问题"）|
| Magisk | ✅ 若你原来有 Magisk，刷入后仍保留（AnyKernel 会保留 ramdisk）|

**所以这个包目前的价值是：提供了一个能在 MIUI 12.5 上开机的 KSU 内核底座**，适合想继续折腾 KSU userspace 集成的开发者，或者想验证内核稳定性的人。

普通用户如果只是要 root，请继续用 Magisk / 等待后续版本。

---

## 已知问题

> ## ⚠️ 严重警告（2026-12-05 更新）
>
> **刷入本内核后，MIUI 的 vendor 内核模块会加载失败**，表现为：
> - **WiFi 打不开**（`wlan.ko` 无法加载）
> - **听筒/扬声器无声**（音频 vendor 模块加载失败）
>
> 原因：自编译内核的 `CONFIG_MODVERSIONS` 符号 CRC 与原厂内核不一致，vendor 模块拒绝加载。
>
> **修复**：刷回原厂 boot 即可完全恢复（WiFi、声音都会回来）。
>
> **结论：此内核目前仅供研究，不建议日常使用。**


1. **KSU userspace（ksud）未集成**
   - 内核会在 `post-fs-data` / `boot-completed` 阶段尝试执行 `/data/adb/ksud`
   - 但 `/data/adb` 下的文件受 SELinux（`adb_data_file`）限制，`init` 执行被拒
   - `ksud boot-patch` 只支持 GKI/LKM，非 GKI 内置模式没有对应 CLI
   - KSU 检测到 Magisk 存在时会主动跳过初始化（设计如此）

2. **KSU 管理器里"超级用户数"为 0**，属于上面问题的表现

3. 如果你没有 Magisk，刷入后**没有任何 root**（KSU 的 su 还没通）

---

## 刷入方法

要求：已解锁 Bootloader、已刷 TWRP（recovery 分区）。

```
1. 把 dipper-ksu-anykernel.zip 放到手机存储
2. 重启进 TWRP
3. 安装（Install）→ 选择该 zip → 滑动确认
4. 重启
```

验证内核：

```bash
adb shell uname -r
# 应输出 4.9.186-perf-gdcfb1676-dirty
```

## 回滚

刷入前请自行备份 boot 分区：

```bash
adb shell su -c "dd if=/dev/block/by-name/boot of=/sdcard/boot-backup.img"
```

回滚：

```bash
fastboot flash boot boot-backup.img
```

---

## 自行编译

仓库内 `.github/workflows/build.yml` 即完整构建流程（GitHub Actions，公开 runner 约 25 分钟）。

关键点：

- 源码：`MiCode/Xiaomi_Kernel_OpenSource` 的 `dipper-q-oss` 分支（4.9.186）
- 驱动：`tiann/KernelSU` 的 `v0.9.5` tag
- defconfig：`dipper_user_defconfig`，需补 `CONFIG_KPROBES=y`、`CONFIG_KSU=y`
- 4.9 兼容补丁（脚本里都有）：
  - `syscall_fn_t` typedef（返回 `long`）
  - `MODULE_IMPORT_NS` 空宏
  - `*_nofault` → 普通版本
  - 补齐 `compiler_types.h` / `minmax.h` / `build_bug.h` / `pgtable.h` / `set_memory.h` / `umh.h` / `sched/task_stack.h` / `sched/signal.h` / `sched/task.h`
  - LSM hook 的 `hlist` → 4.9 `list_head`

---

## 致谢

- [Xiaomi Kernel Open Source](https://github.com/MiCode/Xiaomi_Kernel_OpenSource)（GPL-2.0）
- [KernelSU](https://github.com/tiann/KernelSU)（GPL-2.0 / GPL-3.0）
- [AnyKernel3](https://github.com/osm0sis/AnyKernel3)

## 免责声明

刷机有风险，变砖、丢数据、失去保修请自行承担。本仓库仅提供编译产物与构建脚本，不对使用后果负责。

## License

内核部分遵循 GPL-2.0（随 Xiaomi 源码），KernelSU 部分遵循其原始协议。

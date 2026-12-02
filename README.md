# OnePlus 12 (waffle / SM8650) crDroid 17.0 GKI 6.1 魔改内核云编译

为官方 `crdroidandroid/android_kernel_oneplus_sm8650` (`17.0`, `6.1.182-g4091cd2fbe73`) 添加 `efficient_freq` 与 `up_delay` 逐级延迟升频过滤功能。

## 核心特点（专为 GKI 6.1 + WALT 设计）
- **同时兼容 `walt`（默认调速器）和 `schedutil`**：直接挂载在 GKI 通用层 `drivers/cpufreq/cpufreq.c` 的 `cpufreq_driver_resolve_freq()` 中，无需改动高通外部 `sched_walt.ko` 模块。
- **100% 保持 GKI KMI ABI 与 `vermagic` 不变**：不改动任何导出结构体，并锁定 `6.1.182-g4091cd2fbe73`，原厂 Wi-Fi、触屏、快充、相机、`sched_walt.ko` 以及 `init_boot` 中的 **KernelSU LKM Root** 全部无缝保留！
- **sysfs 节点路径**（四丛集独立控制）：
  - `/sys/devices/system/cpu/cpufreq/policy0/efficient_freq` & `up_delay`（小核 CPU 0-1）
  - `/sys/devices/system/cpu/cpufreq/policy2/efficient_freq` & `up_delay`（中核A CPU 2-4）
  - `/sys/devices/system/cpu/cpufreq/policy5/efficient_freq` & `up_delay`（中核B CPU 5-6）
  - `/sys/devices/system/cpu/cpufreq/policy7/efficient_freq` & `up_delay`（超大核 CPU 7）

## 使用步骤
1. 在 GitHub 新建一个仓库（例如 `waffle-crdroid17-kernel`），推送本目录：
   ```powershell
   cd "e:\Google Antigravity工作目录\调度调试\waffle-crdroid17-builder"
   git init
   git config user.name "yy688go"
   git config user.email "yy688go@users.noreply.github.com"
   git add .
   git commit -m "Add OnePlus 12 crDroid 17.0 GKI 6.1 builder"
   git branch -M main
   git remote add origin https://github.com/yy688go/waffle-crdroid17-kernel.git
   git push -u origin main
   ```
2. 在 GitHub **Actions** 中点击 **Build OnePlus 12 (waffle) crDroid 17.0 GKI 6.1 Kernel** -> **Run workflow**（约 6~8 分钟编译完成）。
3. 下载 Artifact 中的 `Image-waffle-crdroid17-*`，放回工作目录后用 `magiskboot` 打包进已备份的 `backup_waffle/boot_backup_a.img` 并刷入 `boot` 分区即可（因为 KernelSU 在 `init_boot`，无需重新修补 Root！）。

# chopin MIUI r9 KernelSU

基于已通过 USB、MTP、充电及音频适配验证的 r8，集成 KernelSU v0.9.5（版本号 11872）。目标内核版本：`4.19.325-cip133-st17-chopin-miui-r9-ksu`。

## 集成方式

KernelSU 固定提交 `b766b98513b5a7eb33bc1c4a76b5702bf1288f07`，源码包含在 `source/drivers/kernelsu/`，附其 LICENSE。通过内建 `CONFIG_KSU=y` 和 Kprobes 接入，仅 chopin MIUI 配置启用，关闭 KSU_DEBUG。通用 chopin 配置不启用 KSU，ares 原配置和设备树未修改。

对 KernelSU 上游源码只作两项集成调整：Kconfig 默认关闭以避免其他板型自动启用；无 Git 元数据时的版本号固定为对应官方发布的 11872。完整来源见 `kernelsu-provenance.json`。

`manager/KernelSU_v0.9.5_11872-release.apk` 为对应官方发布的 Manager，SHA256：`8384b08fb8c4cf1314fa87aff80839faf284d22eeff41a8319e8eaa1336f1e7b`。不要假定较新或其他分支的 Manager 与此内核兼容。

## 使用与验证边界

MIUI V14.0.8.0.TKPCNXM 镜像配对：`boot-chopin-miui419-r9.img` + `dtbo-stock.img`。自定义 `chopin.dtbo` 不属于此原厂签名 DTBO 配对。保留原厂 ramdisk、boot header 和 AVB 元数据，修改后负载未重新签名。

已按用户要求刷入 r9 并通过有线 ADB 确认内核版本和 sys.boot_completed=1。配套 Manager APK 已传到 /sdcard/Download/KernelSU_v0.9.5_11872-release.apk，手机文件 SHA256 与原件一致。未安装 APK、未授予应用 root。Manager 识别、root 授权、模块功能和完整硬件回归仍待验证。

未回移 `path_umount`，依赖该接口的按应用模块卸载能力不在本次集成范围。模块功能未测试。KernelSU 为固定的旧版非 GKI 兼容方案，不代表当前版本。

SHA256SUMS 为全部交付文件校验清单；`chopin-miui419-r9.patch` 是相对 `base-commit.txt` 的完整移植补丁。构建及镜像静态检查结果见 verification.json。

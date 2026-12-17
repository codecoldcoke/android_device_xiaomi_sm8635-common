**简体中文** | [English](README.md)

> **AI 处理说明：** 本仓库及文档由 **DeepSeek V4.1 Flash 1214** 整理与处理。

# 小米 SM8635 公共设备配置

**底包：** 官方 **HyperOS 4.0.4.0.XOYCNXM 国内（国行/CN）fastboot 包**。

本仓库是基于 [PixelOS-muyu/android_device_xiaomi_sm8635-common](https://github.com/PixelOS-muyu/android_device_xiaomi_sm8635-common)（上游 commit `cf6999b`，作者 Fechinator）修改的公共设备树，用于 **LineageOS 24.0 / Android 17** 的 `muyu` 项目。

当前支持设备：
- 小米平板 7 Pro（muyu）
- 小米平板 7 / Poco Pad X1（uke）

## 主要修改

- 动态分区改为标准 Lineage **7 分区**：`system vendor odm product system_ext system_dlkm vendor_dlkm`，不包含 `mi_ext`/`mi_product`。
- super 分区大小 11,274,289,152 B；qti 动态分组大小 11,263,803,392 B（对齐官方 4.0.4）。
- 使用官方 vendor/ODM/system_dlkm/vendor_dlkm 预编译镜像及官方分区大小。
- EROFS/F2FS/ext4 与 postinstall 文件系统类型对齐。
- 其他配置、灯效/电源/手写笔等 HAL 源码来自上游。

完整修改列表见 [CHANGES.md](CHANGES.md)，来源见 [CREDITS.md](CREDITS.md)。
构建文档、补丁与 Release 在 [muyu-lineageos-24](https://github.com/codecoldcoke/muyu-lineageos-24)；设备树在 [android_device_xiaomi_muyu](https://github.com/codecoldcoke/android_device_xiaomi_muyu)。

本项目非 LineageOS/小米官方项目；刷机风险自负。

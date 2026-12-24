# HyperEars

[源码仓库][source] · [English][english] · [兼容性][compatibility] ·
[型号速查][models] · [安装指南][installation] · [问题排查][troubleshooting]

[source]: https://github.com/silverpoetry/HyperEars
[english]: https://github.com/silverpoetry/HyperEars/blob/main/README_EN.md
[compatibility]: https://github.com/silverpoetry/HyperEars/blob/main/docs/compatibility.md
[models]: https://github.com/silverpoetry/HyperEars/blob/main/docs/models.md
[installation]: https://github.com/silverpoetry/HyperEars/blob/main/docs/installation.md
[troubleshooting]: https://github.com/silverpoetry/HyperEars/blob/main/docs/troubleshooting.md

[tests]: https://github.com/silverpoetry/HyperEars/blob/main/docs/models.md#分项复核记录
[controllers]: https://github.com/silverpoetry/HyperEars/blob/main/docs/control-apps.md

HyperEars 让第三方蓝牙耳机接入小米澎湃 OS 的融合设备中心。连接耳机后，可以在卡片里查看电量、调节音量，并在支持的型号上切换降噪和通透。点击“更多设置”可打开厂商 App，继续调整均衡器、手势等功能。

## 5.0.0 更新

- HyperEars 和融合设备中心的耳机卡片支持简体中文、繁体中文、英语、日语和韩语。
- 「关于 → 兼容性」支持按型号代码、别名和多语言关键词搜索耳机。
- 更新页面转场和弹窗动画，减少上下滚动列表时误切换标签页的情况。
- 修复部分情况下连接提示不显示、设置更改丢失的问题。
- 新增[耳机型号速查][models]和[分项实测记录][tests]，按功能整理了[安装指南][installation]和[问题排查][troubleshooting]。

覆盖安装后，请在 HyperEars 设置中重启蓝牙和 MiLink，或重启手机。[完整更新说明](https://github.com/silverpoetry/HyperEars/releases/tag/v5.0.0)

## 安装和作用域

适用于已 Root 的小米澎湃 OS 设备，需要 Android 15 或更高版本、LSPosed API 101 或更高版本。先在系统蓝牙中配对耳机。

1. 安装[正式版 APK](https://github.com/Xposed-Modules-Repo/dev.hyperears/releases/latest)，在 LSPosed 中启用 HyperEars。
2. 勾选系统蓝牙 `com.android.bluetooth` 和设备互联 `com.milink.service`。
3. 使用连接弹窗、超级岛或通知栏电量时，另选系统蓝牙扩展 `com.xiaomi.bluetooth`。需要自动让出控制权时，另选[对应厂商 App][controllers]并开启“运行时退避”。
4. 重启手机，连接耳机。打开融合设备中心，查看电量和可用模式。

## 常用功能

- **连接提示**默认使用智能模式，在桌面显示弹窗，在应用内显示超级岛。可在“连接时显示”中切换或关闭。
- 开启**保留充电盒电量**后，耳机暂时读不到盒电量时会显示本次连接的上一次读数，标注“（缓存）”。断开连接后清除。
- **低电量提醒**可分别设置耳机和充电盒的提醒阈值。需要允许 HyperEars 发送通知，缓存读数不会触发提醒。
- **更多设置**可打开系统蓝牙设备详情、厂商 App 或 HyperEars。只需要打开厂商 App 时，安装该应用即可。

## 查询型号和反馈

在 HyperEars“关于 → 兼容性”中搜索耳机名称、别名或型号代码。可查阅[型号速查][models]和[实测记录][tests]，了解已验证的功能和测试环境。

点主页设备名旁的 ⓘ 查看 Adapter ID，点接管状态查看本次连接记录。如果[排障指南][troubleshooting]没有解决问题，请到[主仓库反馈](https://github.com/silverpoetry/HyperEars/issues/new/choose)，附上系统版本、耳机型号、Adapter ID、复现时间和脱敏日志。分享前请移除完整蓝牙地址、账号等个人信息。

## 许可与声明

HyperEars 以 [GNU GPL-3.0-only](https://github.com/silverpoetry/HyperEars/blob/main/LICENSE) 发布。项目独立于设备厂商，商标和产品名称归各自权利人所有。[第三方声明](https://github.com/silverpoetry/HyperEars/blob/main/THIRD_PARTY_NOTICES.md)列出了协议研究的参考项目及许可。

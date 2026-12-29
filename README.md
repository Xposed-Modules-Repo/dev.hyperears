# HyperEars

[源码仓库][source] · [English][english] · [兼容性][compatibility] ·
[型号速查][models] · [安装指南][installation] · [问题排查][troubleshooting] · [品牌声明](#品牌与商标声明)

[source]: https://github.com/silverpoetry/HyperEars
[english]: https://github.com/silverpoetry/HyperEars/blob/main/README_EN.md
[compatibility]: https://github.com/silverpoetry/HyperEars/blob/main/docs/compatibility.md
[models]: https://github.com/silverpoetry/HyperEars/blob/main/docs/models.md
[installation]: https://github.com/silverpoetry/HyperEars/blob/main/docs/installation.md
[troubleshooting]: https://github.com/silverpoetry/HyperEars/blob/main/docs/troubleshooting.md

[tests]: https://github.com/silverpoetry/HyperEars/blob/main/docs/models.md#分项复核记录
[controllers]: https://github.com/silverpoetry/HyperEars/blob/main/docs/control-apps.md

HyperEars 是一款独立开发的 LSPosed 模块，让第三方蓝牙耳机接入小米澎湃 OS 的融合设备中心。连接耳机后，可以在卡片里查看电量、调节音量，并在支持的型号上切换降噪和通透。点击“更多设置”可打开厂商 App，继续调整均衡器、手势等功能。

## 支持的耳机

HyperEars 支持以下品牌的部分型号。点击品牌，查看对应耳机的电量显示、可用模式和适配依据。

- [华为](https://github.com/silverpoetry/HyperEars/blob/main/docs/models.md#华为) · [荣耀](https://github.com/silverpoetry/HyperEars/blob/main/docs/models.md#荣耀) · [vivo / iQOO](https://github.com/silverpoetry/HyperEars/blob/main/docs/models.md#vivo--iqoo) · [OPPO Enco](https://github.com/silverpoetry/HyperEars/blob/main/docs/models.md#oppo-enco) · [一加 OnePlus](https://github.com/silverpoetry/HyperEars/blob/main/docs/models.md#oneplus--一加) · [三星 Galaxy Buds](https://github.com/silverpoetry/HyperEars/blob/main/docs/models.md#samsung)
- [索尼 Sony](https://github.com/silverpoetry/HyperEars/blob/main/docs/models.md#sony) · [Bose](https://github.com/silverpoetry/HyperEars/blob/main/docs/models.md#bose) · [森海塞尔 Sennheiser](https://github.com/silverpoetry/HyperEars/blob/main/docs/models.md#sennheiser--森海塞尔) · [Technics](https://github.com/silverpoetry/HyperEars/blob/main/docs/models.md#technics) · [漫步者 Edifier](https://github.com/silverpoetry/HyperEars/blob/main/docs/models.md#edifier--漫步者)
- [水月雨 MOONDROP](https://github.com/silverpoetry/HyperEars/blob/main/docs/models.md#moondrop--水月雨) · [弱水时砂 ROSESELSA](https://github.com/silverpoetry/HyperEars/blob/main/docs/models.md#roseselsa--弱水时砂) · [NiceHCK / YuanDao](https://github.com/silverpoetry/HyperEars/blob/main/docs/models.md#nicehck--yuandao) · [籁特易耳 StarRing](https://github.com/silverpoetry/HyperEars/blob/main/docs/models.md#starring--籁特易耳)
- [QCY](https://github.com/silverpoetry/HyperEars/blob/main/docs/models.md#qcy) · [戴灵 DAILING](https://github.com/silverpoetry/HyperEars/blob/main/docs/models.md#戴灵--dailing) · [贝壳王子 SWARMOO](https://github.com/silverpoetry/HyperEars/blob/main/docs/models.md#swarmoo--贝壳王子) · [Dreame / TheAstro](https://github.com/silverpoetry/HyperEars/blob/main/docs/models.md#dreame--theastro)

连接华为 FreeClip 后，可分别查看左右耳和充电盒电量。使用索尼 WH-1000XM4 时，可查看整机电量，切换降噪和环境声。更多机型见[分项实测记录][tests]。

## 5.200.0 更新

- 重新设计「关于 → 兼容性」。可以按图选择耳机款式，同时筛选品牌和功能。点开型号，查看各项电量、可用模式、识别方式和实测记录。
- 型号详情列出适配作者、后续改进、抓包分析、反馈和参考资料。同一人的多项贡献集中展示，点开可以查看对应的 PR、Issue 或原始评论。
- 「关于」新增贡献者名录。打开「开源与许可」可离线阅读许可全文和第三方声明。[头像加载与隐私说明](https://github.com/silverpoetry/HyperEars/blob/main/PRIVACY.md)

[5.200.0 完整说明](https://github.com/silverpoetry/HyperEars/releases/tag/v5.200.0) · [历史版本](https://github.com/silverpoetry/HyperEars/blob/main/CHANGELOG.md)

## 安装和作用域

适用于已 Root 的小米澎湃 OS 设备，需要 Android 15 或更高版本、LSPosed API 101 或更高版本。先在系统蓝牙中配对耳机。

1. 安装[正式版 APK](https://github.com/Xposed-Modules-Repo/dev.hyperears/releases/latest)，在 LSPosed 中启用 HyperEars。
2. 勾选系统蓝牙 `com.android.bluetooth` 和设备互联 `com.milink.service`。
3. 使用连接弹窗、超级岛或通知栏电量时，另选系统蓝牙扩展 `com.xiaomi.bluetooth`。需要自动让出控制权时，另选[对应厂商 App][controllers]并开启“运行时退避”。
4. 重启手机，连接耳机。打开融合设备中心，查看电量和可用模式。

## 常用功能

- **耳机颜色**可以在首页点设备名左侧的耳机图标修改。在「设置 → 调试」中可预览[耳机款式与连接动画](https://github.com/silverpoetry/HyperEars/blob/main/docs/headset-artwork.md)。
- **连接提示**默认使用智能模式，在桌面显示弹窗，在应用内显示超级岛。可在“连接时显示”中切换或关闭。
- 开启**保留充电盒电量**后，耳机暂时读不到盒电量时会显示本次连接的上一次读数，标注“（缓存）”。断开连接后清除。
- **低电量提醒**可分别设置耳机和充电盒的提醒阈值。需要允许 HyperEars 发送通知，缓存读数不会触发提醒。
- **更多设置**可打开系统蓝牙设备详情、厂商 App 或 HyperEars。只需要打开厂商 App 时，安装该应用即可。

## 查询型号和反馈

在 HyperEars「关于 → 兼容性」中搜索名称、别名或型号编号。品牌可以多选，勾选多项功能时只显示同时支持这些功能的型号。详见[兼容性说明][compatibility]和[分项实测记录][tests]。

点主页设备名旁的 ⓘ 查看 Adapter ID，点接管状态查看本次连接记录。如果[排障指南][troubleshooting]没有解决问题，请到[主仓库反馈](https://github.com/silverpoetry/HyperEars/issues/new/choose)，附上系统版本、耳机型号、Adapter ID、复现时间和脱敏日志。分享前请移除完整蓝牙地址、账号等个人信息。

## 品牌与商标声明

HyperEars 是独立开源项目，与小米（Xiaomi）、松下（Panasonic）、华为、荣耀、vivo、iQOO、OPPO、一加（OnePlus）、三星（Samsung）、索尼（Sony）、Bose、森海塞尔（Sennheiser）、Technics、漫步者（Edifier）、水月雨（MOONDROP）、弱水时砂（ROSESELSA）、NiceHCK、YuanDao、籁特易耳（StarRing）、QCY、戴灵（DAILING）、贝壳王子（SWARMOO）、Dreame、TheAstro 及其他相关品牌的权利人无隶属关系。

文中商标、品牌名和产品名均归各自权利人所有。列出这些名称仅为说明兼容性，不代表相关厂商授权、赞助或认可本项目。

## 许可与致谢

HyperEars 以 [GNU GPL-3.0-only](https://github.com/silverpoetry/HyperEars/blob/main/LICENSE) 发布。[第三方声明](https://github.com/silverpoetry/HyperEars/blob/main/THIRD_PARTY_NOTICES.md)列出了协议研究的参考项目及许可。

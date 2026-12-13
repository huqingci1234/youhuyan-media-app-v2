# 尤湖沿影视

本项目是基于 [Tosencen/XMBOX](https://github.com/Tosencen/XMBOX) 二次开发的 Android 播放器。手机端与 Android TV 端共用一个代码仓库。

> 本仓库是修改版本，不代表 XMBOX 原作者或上游团队发布。上游来源、固定提交、许可证及上游附加条款请见下文和 `UPSTREAM_README.md`。使用或再分发前请阅读完整许可文件。

## 平台与构建目标

- Android 手机：`mobile` flavor
- Android TV / 电视盒子：`leanback` flavor
- 最低 Android 版本：上游当前配置为 Android 7.0（API 24）
- 首轮 CI 先构建未签名 Debug APK；正式 Release 需要配置独立签名密钥
- 不在应用内预装影视源、直播频道或第三方媒体资源

## 上游与修改说明

- 上游：`https://github.com/Tosencen/XMBOX`
- 固定上游提交：`d28293ca43626a7144c597b79498b4f8d4009767`
- 迁移日期：2026-12-13
- 本仓库为修改版本；修改内容和日期应在对应文件或提交记录中标明
- 上游原始 README 保存在 `UPSTREAM_README.md`
- 上游 `LICENSE.md` 与版权声明保留，不以本项目 README 取代

## 许可与使用限制提示

XMBOX README 声明其软件许可是在 GPL-3.0 基础上的补充条款，并写明仅供技术探索与研究、不接受商业合作及捐赠等要求。请务必同时阅读：

1. [上游原始许可说明](UPSTREAM_README.md)
2. [GPL-3.0 许可证](LICENSE.md)

本仓库按用户选择的 A 方案保留上游声明，不加入广告、赞赏码或捐赠入口。该说明不是法律意见；如需公开分发或改变使用方式，应先取得权利人明确许可并完成法律审查。

## 当前状态

源码迁移与 CI 构建正在进行。只有在 GitHub Actions 构建通过、APK 产物可下载并完成设备安装验证后，才会标记为可用版本。

# 技术架构与实施顺序

## 1. 上游候选

首选评估 [FongMi/TV](https://github.com/FongMi/TV)。其公开 README 说明支持 Android TV、手机和平板、本地文件与 URL 播放，并提供 Python、Java、QuickJS 爬虫开发说明。

上游仓库标注 GPL-3.0 许可证；二次开发必须遵守 GPL-3.0 的对应义务，包括保留许可证与版权声明，并在分发衍生作品时按许可证要求提供对应源码。发布前需把上游 `LICENSE.md` 原文和第三方依赖许可证一并纳入仓库。

上游当前构建配置观察结果（检查时）：
- `app` 使用 `leanback` 与 `mobile` product flavors。
- `minSdk` 在版本目录中设置为 API 24（Android 7.0）。
- Java source/target compatibility 为 Java 21。
- 工程包含 `catvod`、`chaquo`、`nodejs`、`quickjs` 等模块。

## 2. 唯一构建线：Modern

- 不再开发 Android 4.4 / 5.0 等旧系统兼容分支。
- 以经验证的上游现代构建配置为基础，先沿用 API 24（Android 7.0）最低版本基线；如依赖或设备测试要求调整，再明确记录。
- 保留手机与 TV 两个独立 product flavor，分别适配触屏和遥控器操作。
- Mobile 与 TV 分别产出 APK，品牌统一为「尤湖沿影视」。
- 支持现代系统上的受支持 PY runtime、JSON 导入与 ZIP 导入。
- 不为了追求更低 Android 版本而牺牲依赖安全、稳定性或核心功能。

## 3. 导入架构

统一入口：`ImportCoordinator`

- `JsonConfigImporter`：解析、schema 校验、字段规范化。
- `PythonSpiderImporter`：识别文件布局、模块名、依赖与兼容 API；默认先静态检查和隔离测试。
- `ZipBundleImporter`：限制压缩包大小、条目数、解压后总大小；拒绝绝对路径、`..` 路径、符号链接和路径逃逸。
- `ImportPreview`：展示来源、文件清单、将新增/更新的配置。
- `ImportStore`：导入成功后写入应用私有目录；失败时回滚。

PY 文件是别人写好的第三方文件。只支持明确声明的爬虫 API/目录格式，不等于兼容任意 Python 项目。不得在应用高权限环境中无提示执行未知脚本。

## 4. 空白安装原则

- 不内置影视接口、站点、直播频道或第三方资源。
- 首次启动展示空状态和导入入口。
- 测试配置只放在自动化测试资源中，不打包进正式 APK。

## 5. CI 产物命名

目标命名示例：
- `Youhuyan-Phone-modern-arm64-v8a.apk`
- `Youhuyan-TV-modern-arm64-v8a.apk`

每个产物附带版本号、最低 API、ABI、构建提交 SHA 和测试结果。未通过构建与基础设备测试的产物不得标记为稳定版。

## 6. 实施门槛

1. 固定上游 commit，并核查 LICENSE 与依赖许可证。
2. 建立现代线可重复构建。
3. 完成品牌替换与手机/TV 双 flavor。
4. 完成 JSON 导入。
5. 完成 PY 兼容性检测和运行时集成。
6. 完成 ZIP 安全导入。
7. 配置 CI、签名策略、测试矩阵和分别发布的 Phone / TV Release APK。

# 技术架构与实施顺序

## 1. 上游候选

首选评估 [FongMi/TV](https://github.com/FongMi/TV)。其公开 README 明确说明支持 Android TV、手机和平板、本地文件与 URL 播放，并提供 Python、Java、QuickJS 爬虫开发说明。

上游仓库标注 GPL-3.0 许可证；二次开发必须遵守 GPL-3.0 的对应义务，包括保留许可证与版权声明，并在分发衍生作品时按许可证要求提供对应源码。发布前需把上游 `LICENSE.md` 原文和第三方依赖许可证一并纳入仓库。\n\n上游当前构建配置观察结果（检查时）：
- `app` 使用 `leanback` 与 `mobile` product flavors。
- `minSdk` 在版本目录中设置为 API 24。
- Java source/target compatibility 为 Java 21。
- 工程包含 `catvod`、`chaquo`、`nodejs`、`quickjs` 等模块。

因此上游不能直接作为 Android 4.4/5.0 的单一构建底座。旧系统必须独立评估，不能仅降低 manifest 的 minSdk。

## 2. 建议构建矩阵

### Modern 线
- 上游播放器核心及其手机/TV flavor。
- 独立 applicationId、签名配置与品牌资源。
- Mobile 与 TV 分别产出 APK。
- 支持现代系统上的受支持 PY runtime、JSON 导入与 ZIP 导入。

### Legacy 线
- 单独的 Gradle 工程/分支与依赖锁定。
- API 19（Android 4.4）和 API 21（Android 5.0）分别验证。
- 先实现基础本地/网络播放和 JSON 导入。
- Python 运行时需单独验证 ABI、运行时版本和系统 API；不承诺与现代 PY 插件完全一致。
- 老系统播放器内核、TLS/HTTPS、编码与硬件解码能力按真机测试结果决定。

Legacy 线不能直接复用所有 Modern 模块；必要时使用精简播放器核心与独立导入解析器。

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
- `Youhuyan-Phone-legacy-api19.apk`
- `Youhuyan-TV-legacy-api19.apk`（仅在 UI/输入设备适配通过后发布）

每个产物附带版本号、最低 API、ABI、构建提交 SHA 和测试结果。未通过设备/模拟器测试的兼容线不得标记为稳定版。

## 6. 实施门槛

1. 固定上游 commit，并核查 LICENSE 与依赖许可证。
2. 建立现代线可重复构建。
3. 完成品牌替换与手机/TV 双 flavor。
4. 完成 JSON 导入。
5. 完成 PY 兼容性检测和运行时集成。
6. 完成 ZIP 安全导入。
7. 独立评估 API 19 / API 21 工程与播放器内核。
8. 配置 CI、签名策略、测试矩阵和 Release。

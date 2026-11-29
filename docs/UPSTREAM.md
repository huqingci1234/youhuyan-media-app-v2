# 上游源码锁定记录

## 当前选定上游

- 项目： [FongMi/TV](https://github.com/FongMi/TV)
- 锁定提交： [e296b5905ddb2ba34914f55c205b8cfb92279bc6](https://github.com/FongMi/TV/commit/e296b5905ddb2ba34914f55c205b8cfb92279bc6)
- 提交说明： Add local image recognition
- 检查日期：2026-11-29
- 许可证文件：上游根目录 `LICENSE.md`
- 许可证：GNU GPL v3

## 已核实的构建信息

在上述提交读取并核对了以下文件：

- `LICENSE.md`
- `gradle/libs.versions.toml`
- `app/build.gradle`
- `settings.gradle`
- `app/src/main/AndroidManifest.xml`

关键配置：
- 最低 SDK：API 24（Android 7.0）
- Java source/target：21
- Android Gradle Plugin：9.5.1
- 版本目录中的 compileSdk / targetSdk：37
- App flavors：`leanback`（TV）与 `mobile`（手机）
- 工程模块：`:app`、`:catvod`、`:chaquo`、`:nodejs`、`:quickjs`、`:thunder`
- App 构建脚本读取 `local.properties` 中的签名参数，并引用 `app/libs/*.aar`。

## 构建前必须处理

1. 将该锁定提交的完整上游源码纳入本仓库，不能只复制 README 或规划文件。
2. 原样保留 GPL-3.0 许可证与上游版权声明，并在修改文件中标记修改内容与日期。
3. 核查 `app/libs/*.aar` 是否为完整源码构建所需的本地二进制依赖；不得假设 CI 中自然存在这些文件。
4. 将签名密钥配置为 GitHub Actions Secrets；不得把 keystore 或密码提交到仓库。
5. 替换应用显示名称、图标与 applicationId 前，先检查运行时模块、Provider authority、通知 action、深链和更新逻辑对 applicationId 的引用。
6. 对 `mobile` 与 `leanback` 分别执行构建和安装测试，再发布两个独立 APK。

## 当前状态

本记录只表示上游版本和构建前提已核实，不代表上游源码已经迁入，也不代表 APK 已构建。只有在完整源码迁入、依赖补齐、两个 flavor 均构建成功并完成基本安装验证后，才能创建正式 GitHub Release。

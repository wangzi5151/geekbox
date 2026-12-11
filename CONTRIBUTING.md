# 贡献指南

欢迎提 PR、报 issue、补工具。

## 本地开发

需要 Android SDK（API 34）与 JDK 17：

```bash
./gradlew testDebugUnitTest   # 单元测试
./gradlew assembleDebug       # 打包 APK
```

## 提 PR

- 小改动直接提，大改动先开 issue 讨论。
- 改了工具逻辑请补单元测试，`./gradlew testDebugUnitTest` 全部通过再提。
- 新工具遵循现有结构：单 Activity + MVVM，数据只在本地处理。

## 代码风格

- 原生 Kotlin + Jetpack Compose + Material 3。
- 不加广告 SDK、不加联网上传；需要联网的功能先在 issue 里说明用途。

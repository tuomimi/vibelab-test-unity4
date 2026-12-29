# vibelab-test-unity4

VibeLab 提交测试工程：**Unity 导出工程用例（第 4 个）**。

- Unity 6000.5.6f1 导出，Scripting Backend IL2CPP，仅 arm64-v8a
- 导出的 Android Gradle 工程，`launcher` 为 Application module，`unityLibrary` 为 Library module
- `libil2cpp.so` 已在本机预编译并随工程提交（`unityLibrary/src/main/jniLibs/arm64-v8a/`，约 9.2 MB），`Il2CppOutputProject/` 已移除
- `unityLibrary/build.gradle` 末尾禁用了 `buildIl2Cpp` 任务，平台构建时不会再次编译 IL2CPP
- AGP 9.0.0 / Gradle 9.1.0（Unity 6000.5 模板自带），compileSdk 36 / targetSdk 36 / minSdk 26
- 包名 `com.tuomimi.vibelabunity4`，release 沿用模板默认 debug signing，无 keystore、无 `local.properties`

## 本机终验

`gradle :launcher:assembleRelease` → `BUILD SUCCESSFUL`，日志含 `> Task :unityLibrary:buildIl2Cpp SKIPPED`；APK 内 `libil2cpp.so` 的 SHA-256 与 `jniLibs` 预编译产物一致，LOAD 段对齐 0x4000。

## 版本变更

- v1.1 / versionCode 2：用于 VibeLab「版本更新」用例的第二条 commit（同一仓库、新 Commit ID），构建行为与首版一致
- v1.2 / versionCode 3：第三条 commit（同一仓库、新 Commit ID），继续用于版本更新用例
- v1.3 / versionCode 4：第四条 commit（同一仓库、新 Commit ID），继续用于版本更新用例

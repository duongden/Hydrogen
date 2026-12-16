# 发布流程

## 引擎版本

Hydrogen 通过 JitPack 从源码构建 LuaJVM 和定制 Material。`gradle/libs.versions.toml` 中的
`luajvm` 同时指定预编译器和 Android 运行时版本。使用完整提交号时，确认它对应上游发布标签。

- `luacTool` 解析 `com.github.zhihulite.luajvm:luajvm-core`，用于 JVM 预编译。
- `releaseRuntimeClasspath` 解析 `luajvm-android` 和同版本的 `luajvm-core-android`，后者提供 Android 兼容核心。

## 构建和验证

使用 JDK 21。在仓库根目录运行以下命令。

```powershell
.\gradlew.bat :app:dependencyInsight --configuration luacTool --dependency luajvm-core
.\gradlew.bat :app:dependencyInsight --configuration releaseRuntimeClasspath --dependency luajvm
.\gradlew.bat :app:precompileLuaAssets
.\gradlew.bat :app:cleanLuaAssets
.\gradlew.bat :app:assembleRelease
```

Debug 默认打包 Lua 源码，Release 默认打包保留调试行号的字节码。`-PluaMode=lua` 或
`-PluaMode=luac` 可覆盖所有选中的变体。预编译失败会中止构建并清理中间文件。

## F-Droid 复现

以发布标签对应的完整提交检出源码，保留 Git 信息和仓库中的文件字节。Windows 可在独立检出时
设置 `core.autocrlf=false` 和 `core.eol=lf`，避免 HTML、JS 等资源发生换行转换。
发布包与重建包使用相同的 LuaJVM 版本、打包模式和 R8 配置。Release 使用 APK v2 及以上签名，
覆盖最低版本 Android 7.0。F-Droid 验证器将原包签名复制到未签名重建包后校验整包。

对外发布前核对 `app/src/main/assets/core/app_info.lua` 的版本号、生成的版本码和 APK 文件名。
F-Droid 构建配方的 `commit` 对应发布 APK 的实际源码。

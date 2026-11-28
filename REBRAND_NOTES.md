# 应用改名与换图标说明（最终名：Markdown）

改造历经两步：原项目显示名为「汐 / Ushio」，先改为「笔记 / Biji」，再按最新要求把**显示名改为 Markdown**。底层应用标识（包名、工作区目录）在第二步保持不变，避免破坏数据兼容。改造基于 v1.6.11 源码，未改动任何功能逻辑。

## 一、命名变更对照（最终态）

| 项目 | 初始值 | 中间值 | 最终值 |
|---|---|---|---|
| 中文显示名 | 汐 | 笔记 | **Markdown** |
| 英文显示名 | Ushio / Mdreader | Biji | **Markdown** |
| Android applicationId / namespace | com.ushiomd | com.biji | com.biji（保持） |
| iOS Bundle ID | com.mdreader | com.biji | com.biji（保持） |
| 工作区目录 | Ushio-md / Ushio-MD | biji-md / biji-MD | biji-md / biji-MD（保持） |
| Windows 二进制名 | Ushio.exe | Biji.exe | **Markdown.exe** |
| APK 输出名 | ushio-md-v… | biji-md-v… | **Markdown-v…** |
| Dart 包名 | mdreader | 保持不变 | 保持不变 |
| GitHub 仓库地址 | github.com/jiuxina/ushio-md | 保持不变 | 保持不变 |
| 图片链接 scheme | ushio-local-file:// | 保持不变 | 保持不变 |

> 说明：本次只把**用户可见的名称**改成 Markdown；包名 `com.biji` 与工作区目录 `biji-md` 属于应用身份与数据路径，改包名会让 Android 当作新应用安装、并可能让老用户找不到工作区，因此有意保留。

## 二、代码改动清单

### 显示名与本地化（改为 Markdown）
- `lib/utils/constants.dart`：`appName`
- `lib/l10n/app_zh.arb` / `app_en.arb` / `app_localizations_zh.dart` / `app_localizations_en.dart` / `app_localizations.dart`：appName 与注释
- `lib/main.dart`：窗口标题与文件头注释
- `lib/providers/settings_provider.dart`：主页标题（工作区名保持 biji）

### 平台配置
- `android/app/src/main/AndroidManifest.xml`：application 与两个 activity-alias 的 label
- `android/app/build.gradle.kts`：APK 输出名改为 `Markdown-v…`（namespace / applicationId 保持 `com.biji`）
- `ios/Runner/Info.plist`：CFBundleDisplayName 与 CFBundleName 改为 Markdown（Bundle ID 保持 `com.biji`）
- `windows/CMakeLists.txt`：project 名与二进制名 Markdown
- `windows/runner/Runner.rc`：公司名、文件描述、内部名、版权、原始文件名、产品名
- `installer.iss`：安装包名、exe 名、输出文件名、 publisher
- `pubspec.yaml` / `pubspec.yaml.msix`：描述、display name、publisher、输出名
- `MethodChannel`（`com.biji/install`、`com.biji/app_icon`）：保持不变

### 文档与网页
- `README.md`、`docs/QUICK_START.md`、`website/index.html`、`web/milkdown/index.html`、`assets/milkdown_web/index.html`
- 注：普通名词「笔记」（如"已有笔记无法打开"、"项目开发笔记.md"示例）保持原样，不当作品牌名替换。

## 三、图标改动

设计：圆角方形底 + 白色几何 **M**，右侧两个小方块呼应「笔记条目」。主图标为靛蓝底白字，备选图标为反色（浅底深字），便于在外观设置中区分。字母由 B 改为 M，并相应缩小字号、左移，避免与装饰点重叠。

- `app.png`：应用内默认图标（256×256）
- `assets/icons/icon2.png` / `sample/icon2.png`：备选图标（1024×1024）
- `android/app/src/main/res/mipmap-*/ic_launcher.png` / `ic_launcher2.png`：5 个密度，48/72/96/144/192
- `android/app/src/main/res/mipmap-*/ic_launcher_foreground.png`：自适应前景，透明底白 M，256×256
- `android/app/src/main/res/values/colors.xml`：自适应背景色 #253868
- `ios/Runner/Assets.xcassets/AppIcon.appiconset/*.png`：15 个尺寸
- `windows/runner/resources/app_icon.ico`：含 16–256 多尺寸

## 四、有意保留的旧标识（勿改）

1. `package:mdreader` 的 Dart import（约 50 个测试文件）：用户不可见，改动会引入大量无谓风险。
2. `ushio-local-file://`：Markdown 文档中已写入的图片链接 scheme，改动会导致旧文档图片失效。
3. `.ushio_write_probe_` 临时文件名：内部实现细节。
4. GitHub 仓库 URL：仓库地址本身保留；但更新检查已通过开关关闭（见下节），不会访问原作者仓库。
5. `docs/` 下的历史测试报告与审计记录：作为历史资料保留原样。
6. 工作区旧目录识别 `Ushio-MD / Ushio-md / biji-MD / biji-md`：兼容老用户已有文件夹，仍显示为「我的文件」。
7. 普通中文名词「笔记」：与品牌无关的文字（权限提示、示例文件名等）。

## 五、更新检查与云端构建

- `lib/services/update_service.dart`：新增开关 `_updateCheckEnabled = false`，`checkForUpdate` 在任何渠道下直接返回 `null`，不发起网络请求。界面点「检查更新」只提示已是最新。需要恢复时把该常量改为 `true` 即可，原 API 地址仍保留在常量定义中。
- `.github/workflows/build-apk-simple.yml`：新增稳健版手动构建工作流。原项目自带的两个工作流近期均失败在「Build Milkdown web bundle」的 npm 步骤；本工作流跳过该步骤，直接使用源码内已完整的 `assets/milkdown_web` 资源，固定 Flutter 3.47.6，产出通用版 APK。
- 云端仓库：`https://github.com/Holiday2019/markdown-app`，源码已推送至 `main` 分支。

## 六、验证情况与后续步骤

已完成的静态核验：
- 运行时代码 / 平台配置中旧品牌名（汐 / Ushio / Biji / 笔记-as-brand）残留扫描通过，仅剩上述有意保留项
- ARB 为合法 JSON，AndroidManifest 与 Info.plist 为合法 XML
- Android applicationId / namespace 一致（`com.biji`），iOS Bundle ID 全部一致
- Windows 工程名、二进制名、安装脚本 exe 名一致（Markdown）
- Kotlin package 声明与新目录路径一致，旧空目录已清理
- 图标文件数量与尺寸与原工程规格一一对应，字母 M 清晰无遮挡

未完成（环境限制）：
- 本机未安装 Flutter SDK / Dart，无法执行 `flutter analyze` 与真机编译。**首次构建前请在有 Flutter 的环境中编译验证。**

建议后续操作：
1. `flutter pub get && flutter analyze`
2. 分别构建 Android / Windows 验证图标与名称
3. 若后续决定连底层标识一起改成 `com.markdown` / `markdown-md`，需同步改 Android applicationId、iOS Bundle ID、工作区识别与 MethodChannel，并告知用户这会导致 Android 作为新应用安装。

## 七、图标改为 Typora.svg 与移除云备份（最新）

### 图标
- 用户提供 `Typora.svg`（深色圆角方块 + 白色 T 字标），用 Edge 无头模式渲染为 1024×1024 位图后按遮罩生成全平台图标。
- 主标：忠实保留 SVG 原样；备选：反色为深底白色圆角形 + 深靛蓝 T，设置里切换时可明显区分。
- Android 自适应前景改为深色图形、透明底，`ic_launcher_background` 改为 `#FFFFFF`；其余平台按原规格重新生成。
- 注意：该图形是 Typora 的商标标识，用于公开分发前请自行确认授权情况。

### 云备份/云同步功能彻底移除
- 删除文件：`cloud_sync_screen.dart`、`cloud_sync_service.dart`、`webdav_service.dart`、`ftp_service.dart`、`sync_service_interface.dart` 及对应测试。
- 设置页移除「云同步」入口；编辑器保存时不再触发自动同步。
- `SettingsProvider` 删除同步类型、WebDAV/FTP 凭据、云端目录/路径、自动同步开关、上次同步时间等字段与方法；与云同步无关的「浮动按钮显示模式」设置完整保留。
- 删除 `webdav_client`、`ftpconnect` 依赖，开源许可列表同步移除；`flutter_secure_storage` 因证书管理模块仍在用而保留。
- 中英文本地化键、用户文档（README / 快速上手 / 官网）中的云同步描述同步清理；历史测试报告等史料不改。

静态核验：运行时代码与活跃文档中云同步关键词零残留；ARB JSON 合法且无云同步键；三套本地化 getter 集合完全一致（各 311 项）；改动文件括号平衡。仍需云端构建做最终编译验证。

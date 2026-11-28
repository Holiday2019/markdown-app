# Markdown Editor

<p align="center">
  <img src="app.png" width="180" alt="Markdown Logo">
</p>
<p align="center">
  <b>专注写作体验的 Markdown 编辑器</b><br>
  阅读模式 · 渲染即改 · 目录与搜索 · 版本历史 · 本地文件管理 · 导出
</p>

> **关于本项目**：本项目基于原作者 [@jiuxina](https://github.com/jiuxina) 的开源作品 [汐 · Markdown Editor（ushio-md）](https://github.com/jiuxina/ushio-md) 创作，在此衷心感谢原作者的贡献。本项目并非独立原创，而是在原作基础上的手机阅读向衍生版本；与原作的主要差异见下方「与原作的关系与差异」。

<p align="center">
  <a href="https://github.com/Holiday2019/markdown-app">
    <img src="https://img.shields.io/github/downloads/Holiday2019/markdown-app/total?style=social" alt="GitHub Downloads">
  </a>
  <a href="https://github.com/Holiday2019/markdown-app/stargazers">
    <img src="https://img.shields.io/github/stars/Holiday2019/markdown-app?style=social" alt="GitHub stars">
  </a>
  <a href="https://github.com/Holiday2019/markdown-app/network/members">
    <img src="https://img.shields.io/github/forks/Holiday2019/markdown-app?style=social" alt="GitHub forks">
  </a>
  <a href="https://github.com/Holiday2019/markdown-app/blob/main/LICENSE">
    <img src="https://img.shields.io/github/license/Holiday2019/markdown-app" alt="GitHub license">
  </a>
  <a href="https://www.android.com">
    <img src="https://img.shields.io/badge/platform-Android-brightgreen" alt="Platform Android">
  </a>
</p>

## 目录

- [与原作的关系与差异](#与原作的关系与差异)
- [为什么选择 Markdown](#为什么选择-markdown)
- [核心功能](#核心功能)
- [截图展示](#截图展示)
- [安装](#安装)
- [快速上手](#快速上手)
- [权限说明](#权限说明)
- [Markdown 支持](#markdown-支持)
- [常见问题](#常见问题)
- [反馈与支持](#反馈与支持)
- [版本计划](#版本计划)
- [开源协议](#开源协议)
- [赞助支持](#赞助支持)

## 与原作的关系与差异

本项目是原作者 [@jiuxina](https://github.com/jiuxina) 的作品 [汐 · Markdown Editor（ushio-md）](https://github.com/jiuxina/ushio-md) 的衍生版本。原作提供了完整的编辑器内核、界面与功能基础，本项目的所有改动都建立在原作者的工作之上，特此致谢。

相对原作，本项目主要做了以下调整：

- **定位更偏手机端阅读**：新增默认进入的「阅读」模式（只读），编辑作为偶尔需要的能力保留在单独的按钮中，随时可以切回。
- **体积更精简**：只提供 arm64 单架构 APK（约 26 MB，原作通用包约 68 MB）；关闭了更新检查，移除了云同步相关的依赖与代码。
- **增加阅读相关功能**：三态模式切换（阅读 / 渲染编辑 / 源码编辑）、表格单元格自动换行与列宽自适应，避免手机上出现横向滑动；阅读模式关闭编辑态的实时同步，减少含图文档的卡顿。
- **去掉云同步功能**：移除了 WebDAV / FTP 等云备份入口、设置与依赖；文件继续保存在你指定的本地目录，导出 PDF / 长图 / ZIP 等能力保留。

如果你需要云同步或原作的完整编辑体验，欢迎使用 [原作项目](https://github.com/jiuxina/ushio-md)；也欢迎去原作仓库点个 Star 支持原作者。

## 为什么选择 Markdown

- 面向写作本身：打开即写，渲染态直接点选内容就能修改，不必在源码与预览之间来回切换。
- 长文更稳：目录跳转、全文搜索、代码块交互与长文滚动都做过专项优化，编辑器内核在启动时预热并在文档间复用。
- 改错了能回来：每次保存自动生成快照，版本历史可按行对比差异并回退，也可以另存为新文档。
- 外观可调范围广：三套 UI 风格、浅色 5 套 / 深色 6 套主题方案、10 个预设强调色，字体、文字颜色、卡片与导航栏透明度均可单独设置。
- 数据留在自己手里：工作区就是你指定的本地目录，导出（PDF / 长图 / ZIP）是可选功能。
- 如果可以的话，希望能点个star支持一下呢～

## 核心功能

### 编辑与预览

- 两种模式：渲染编辑（推荐，所见即所得）/ 纯文本编辑，可随时切换。
- 渲染态可直接点选段落、列表、标题与表格单元格就地修改。
- 底部格式工具栏只在编辑态出现，提供标题、粗斜体、删除线、列表、引用、代码、表格等常用格式的一键插入。
- 目录面板支持「跳转后保持打开」连续跳章节；全文搜索支持区分大小写、全词匹配与正则，并保留搜索历史。
- 代码块支持常见语言的语法高亮、语言选择，以及 One Dark / One Light / GitHub / Nord / Material 等代码块主题（可自动跟随明暗）。
- 支持数学公式（KaTeX 行内与块级）、表格增删行列、任务列表与 Emoji 短代码。
- 自动保存可开关并设置 15–600 秒间隔，退出时是否保存可单独设置；标题栏实时显示字符、文字与单词统计。
- 宽屏（平板 / 桌面）自动改用独立导航布局，桌面端另有自定义标题栏与快捷键帮助。
- 版本历史：每次保存生成快照，可查看任意版本的行级差异，并回退、加备注、删除或另存为新文档。

### 文件管理

- 首页快捷操作：新建文件、新建文件夹、打开文件、打开文件夹。
- 本地文件与文件夹浏览：新建、重命名、删除、分享，支持 7 种排序方式与文件名搜索。
- “我的文件”和文件夹列表支持选择、全选、反选，以及批量移动和删除；冲突项目会保留并提示原因。
- 文件与文件夹可置顶到首页并拖拽排序，最近访问记录集中在「历史」页查看，支持清除。
- 工作区名称与基础路径均可自定义，便于并入已有的目录结构。
- 打开外部 Markdown 时可选两种方式：
  - 仅查看（不改动原文件）
  - 导入工作区（会一并复制文中引用的图片）
- 也可以直接从系统分享面板把文件分享给 Markdown。

### 个性化外观

- 主题模式：跟随系统、浅色、深色。
- 主题方案：浅色 5 套、深色 6 套纸面色板；强调色提供 10 个沉稳预设，也可自定义取色。
- UI 风格三选一：经典描边 / 简洁立体 / 液态玻璃（默认，含胶囊悬浮底部导航，四个页面可左右滑动或点图标切换）。
- 卡片外观、全局图标颜色、底部导航栏透明度分别可调，均提供自定义取色器。
- 卡片与弹层保留玻璃效果，并自动增强内容衬底和文字对比度；低透明度或自定义配色不会改写已保存的设置。
- 页面背景与编辑器背景可各自设置图片，并支持背景模糊与亮度调节。
- 界面字体、编辑器字体、代码块字体三套独立；内置字体支持下载，也可安装本地自定义字体。
- 界面文字颜色与编辑器正文颜色分开设置；字号 6–80、行高、字间距、段落间距可调。
- 主页图标、主页标题与应用桌面图标均可替换（桌面图标仅 Android）。

### 同步与导出

- 支持导出 PDF / 长图，或将整个工作区打包为 ZIP。
- 服务器密码保存在系统加密存储中，不以明文写入普通偏好设置。
- 导出与分享：PDF、按文档内容合成长图、原始文件分享，文件夹可打包为 ZIP。
- PDF 使用与编辑器相同的 KaTeX 渲染数学公式；正文仍保留为可选择的文字。

## 截图展示

> 截图版本为 V1.6.5（Android · 浅色 · 液态玻璃）

| 首页 | 编辑器 | 设置 |
|:---:|:---:|:---:|
| 快捷操作与胶囊导航 | 渲染态标题、列表、代码块与表格 | 外观 / 编辑器 / 存储 / 关于 |
| <img src="sample/1.png" alt="home" style="zoom: 40%;" /> | <img src="sample/2.png" alt="editor" style="zoom: 40%;" /> | <img src="sample/3.png" alt="settings" style="zoom: 40%;" /> |

## 安装

### Android

1. 前往本项目的 [GitHub Actions 构建产物](https://github.com/Holiday2019/markdown-app/actions) 下载 APK（在最新成功的 `Build Markdown APK (simple)` 工作流中，产物名为 `Markdown-APK-arm64`）。当前提供：
   - `arm64-v8a`：近几年的绝大多数手机与平板（约 26 MB）
   - 原作仓库提供其他架构的 APK，需要 `armeabi-v7a` / `x86_64` / `universal` 版本请前往 [原作 Releases](https://github.com/jiuxina/ushio-md/releases)。
2. 安装后按引导页授予文件访问权限。
3. 首次启动会预热编辑器内核，稍等片刻即可流畅打开文档；建议先在 设置 → 存储 中确认工作区位置。

**应用内更新**：设置 → 关于 中可手动检查更新、选择更新渠道（稳定版 / 预览版）、开启启动时自动检查。下载偏慢时可在「下载代理」里添加你自己的加速前缀，Markdown 会按列表顺序依次尝试（页面里的示例地址仅为格式参考，不可直接使用）。

### Windows

Windows 版仍在完善中，暂未发布安装包；如需体验可按下方「开发者构建」自行编译。

**系统要求:**
- Windows 10/11 (64-bit)
- WebView2 运行时 (Windows 11 默认包含)

**开发者构建:**
```batch
# 构建 Android（按 ABI 分包 + 通用包）
build_abi_release.bat

# 构建 Windows
build_windows_release.bat

# 构建调试版 APK
build_debug.bat
```

详细构建说明请参考 [构建脚本文档](docs/BUILD_SCRIPTS.md)。

## 快速上手

1. 首次启动按引导授予文件权限，并在 设置 → 存储 中确认工作区位置。
2. 在首页新建或导入一个 `.md` 文件。
3. 点右下角目录按钮快速跳转章节；要改内容时直接点击渲染态文字，或点铅笔按钮进入编辑态。
4. 用搜索面板按关键词定位；改错了就打开右上角菜单 → 查看历史，对比差异并回退。
5. 需要分享时，在文档菜单中导出 PDF / 长图，或把整个文件夹打包成 ZIP。
6. 多设备协作：导出文件后，在其他设备上手动导入。

## 权限说明

| 权限 | 用途 |
| --- | --- |
| 存储读写权限 | 读取、保存和管理 Markdown 文件 |
| 管理所有文件（Android 11+） | 访问你指定的工作区与外部目录 |

> 未授予时应用会停在引导页，授予后自动进入首页。Markdown 不会上传你的文件内容。

## Markdown 支持

| 语法 | 示例 | 效果 |
| --- | --- | --- |
| **粗体** | `**文字**` | **文字** |
| *斜体* | `*文字*` | *文字* |
| ~~删除线~~ | `~~文字~~` | ~~文字~~ |
| ==高亮== | `==文字==` | 高亮标记 |
| 标题 | `# 标题` | 层级标题 |
| 引用 | `> 内容` | 引用块 |
| 行内代码 | `` `代码` `` | `代码` |
| 代码块 | <code>```js<br>console.log('hi')<br>```</code> | 代码块、语法高亮与语言选择 |
| 链接 | `[文字](URL)` | [文字](URL) |
| 图片 | `![alt](URL)` | 图片 |
| 无序列表 | `- 项目` | • 项目 |
| 有序列表 | `1. 项目` | 1. 项目 |
| 任务列表 | `- [ ] 待办` | ☐ 待办 |
| 分隔线 | `---` | --- |
| 表格 | `\| 列 \| 列 \|` | 完整表格支持，可在编辑态增删行列 |
| 行内公式 | `$E=mc^2$` | KaTeX 行内渲染 |
| 块级公式 | `$$E=mc^2$$` | KaTeX 块级渲染 |
| Emoji | `:smile:` / 😀 | Emoji 输入与渲染 |
| HTML 行内标签 | `<kbd>Ctrl</kbd>` | 安全 HTML 渲染 |
| HTML 块 | `<table>...</table>` | 常见块级 HTML 渲染 |

> 说明：HTML 渲染会过滤危险标签与事件属性；支持 `table`、`div`、`section`、`article`、`details`、`figure` 等常见块级标签。暂不渲染 Mermaid 图与脚注（Mermaid 代码块会按普通代码块高亮显示）。

## 常见问题

### 打开外部 Markdown 文件后为什么不能直接编辑原文件？

这是为保护源文件安全。你可以选择“仅查看”，或使用“导入”将文件复制到工作区后编辑。

### 误删或改错了内容怎么恢复？

打开文档菜单的「查看历史」，Markdown 会为每次保存留下快照。选中任意版本即可看到逐行差异，可以直接回退，也可以先另存为新文档再对比取舍。

### 长文档打开或编辑卡顿怎么办？

编辑器内核已在启动时预热并在文档间复用，正常情况下打开长文只需一次渲染。如果仍然偏慢，可降低背景图片的模糊强度、减少同时打开的文档数量，并保持应用在最新版本。

### 下载更新很慢或失败怎么办？

在 设置 → 关于 → 下载代理 中添加你自己的加速前缀（形如 `https://` 开头的地址），Markdown 会按列表顺序依次尝试，全部失败时回退到原始地址。检查更新本身不经过代理，只有 APK 下载会。

## 反馈与支持

本项目的问题和建议欢迎通过 [Issues](https://github.com/Holiday2019/markdown-app/issues) 提交。

如果你喜欢这个项目，也欢迎点个 Star；原作仓库同样值得支持，感谢 [@jiuxina](https://github.com/jiuxina) 的开源贡献。

## 版本计划

- **主版本号 (1.0.0)**：仅在大变更或重大功能更新时更新
- **次版本号 (0.1.0)**：不定期更新，包含较多新功能和改进
- **修订号 (0.0.1)**：不定期更新，包含 bug 修复和小改进

## 开源协议

本项目沿用原作的 [MIT License](LICENSE)，版权归原作者所有。

------

<div align="center">

下图为**原作项目** [汐 · Markdown Editor（ushio-md）](https://github.com/jiuxina/ushio-md) 的 Star 历史，在此向原作者及其社区致敬：

[![Star History Chart](https://api.star-history.com/svg?repos=jiuxina/ushio-md&type=Date)](https://star-history.com/#jiuxina/ushio-md&Date)

</div>

## 赞助支持

本项目为基于原作的衍生版本，如需赞助，欢迎支持原作者 [@jiuxina](https://github.com/jiuxina) 的 [爱发电页面](https://ifdian.net/a/jiuxina)——原作是本项目的基础，感谢他的持续贡献。

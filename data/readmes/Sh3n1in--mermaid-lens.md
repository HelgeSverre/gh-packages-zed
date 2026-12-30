<p align="center"><img src="docs/lens.png" width="100" alt="Mermaid Lens"></p>
<h1 align="center">Mermaid Lens</h1>
<p align="center">在 Zed 中按 <kbd>⌘</kbd> <kbd>⌥</kbd> <kbd>⇧</kbd> <kbd>M</kbd>，放大查看光标所在的 Mermaid 图。</p>
<p align="center">
  <a href="https://github.com/Sh3n1in/mermaid-lens/releases/latest/download/Mermaid-Lens-macOS.zip"><strong>下载 macOS 安装包</strong></a> ·
  <a href="https://github.com/Sh3n1in/mermaid-lens/releases/latest">版本与校验码</a> ·
  <a href="docs/Demo.md">示例文档</a> ·
  <a href="README.en.md">English</a>
</p>

![Mermaid Lens 显示一张从起草、评审到发布的流程图](docs/preview.png)

Mermaid Lens 是一个可独立运行的 macOS 看图工具。它在本地渲染 Markdown 里的 Mermaid 图，支持平移、缩放和全屏。连续从 Zed 打开多张图时，应用会复用同一个窗口。再次打开内容和位置都没变的图，之前的缩放和视角会保留。

## 安装

适用于 **macOS 14 及以上**，支持 Apple 芯片和 Intel。无需管理员权限、Node.js 或开发工具。

1. [下载安装包](https://github.com/Sh3n1in/mermaid-lens/releases/latest/download/Mermaid-Lens-macOS.zip)并解压，双击 **`Install.command`**。如果已安装旧版，请先退出。
2. 用 Zed 打开解压目录下的 **`Demo.md`**，把光标放在第二张图的代码里，按 **⌘⌥⇧M**。
3. 按 **←** 回到第一张图，滚动放大，拖动查看细节。

**只想独立看图？** 把 `Mermaid Lens.app` 拖进“应用程序”，打开后按 ⌘O 选文件。以后可以在应用的 **Zed** 菜单里配置快捷键。

> 安装包采用本地 ad hoc 签名，未经 Apple 公证。macOS 可能会拦截首次打开。请先核实下载来源，参阅 [Apple 的说明](https://support.apple.com/zh-cn/102445)，也可以从源码构建。

<details>
<summary>终端一行安装，自动校验 ZIP 的 SHA-256</summary>

确认信任来源后运行。可先查看[安装脚本模板](scripts/install.sh.in)和[本地安装步骤](scripts/Install.command)。

```bash
curl -fsSL https://github.com/Sh3n1in/mermaid-lens/releases/latest/download/install.sh | /bin/bash
```

手动校验时，将安装包与同一版本的 `SHA256SUMS` 放到同一目录，在该目录执行以下命令。

```bash
grep '  Mermaid-Lens-macOS.zip$' SHA256SUMS | shasum -a 256 -c -
```
</details>

## 使用

- **Zed 编辑器**　先保存文件，把光标放进 Mermaid 代码块，再按 **⌘⌥⇧M**。光标在图外时会打开最近的一张。
- **Zed Markdown 预览**　单击目标图的图形区域，再按 **⌘⌥⇧M**。Zed 会短暂切到源码定位，随后重开预览。滚动位置和缩放可能改变。此操作依赖默认的 ⌘⇧V、⌃G 和 Esc 映射，已在 Zed Preview 1.34.0 的常规预览中试用。如果定位有误，请从编辑器打开。
- **本地文件**　支持 UTF-8 编码的 `.md`、`.markdown`、`.mdx`、`.mmd` 和 `.mermaid` 文件，大小上限为 24 MiB。仅显示已保存的内容。

| 操作 | 鼠标或快捷键 |
| --- | --- |
| 放大、缩小 | 滚动、双指捏合、双击或 ⇧ 双击 |
| 平移 | 按住并拖动 |
| 适应窗口、实际大小 | 0、1 |
| 切换图表 | ←、→ 或左上角下拉菜单 |
| 切换全屏、切换配色 | F、T |
| 重新读取、打开其他文件 | ⌘R、⌘O |
| 退出全屏或关闭窗口 | Esc |

### 安装器改了哪些文件？

应用会放在 `~/Applications/Mermaid Lens.app`。安装器合并 `~/.config/zed/tasks.json` 和 `keymap.json`，保留已有注释和设置，改动前会把已有文件备份到 `~/.config/zed/Mermaid-Lens-backups/`。

配置包含任务 `Mermaid Lens: Open Diagram`、主快捷键 ⌘⌥⇧M，以及预览定位用的 ⌃⌥⇧⌘9 和 ⌃⌥⇧⌘8。遇到同名任务、按键冲突、链接文件或无法解析的配置时，安装器会停止并提示原因。手动配置与所需条目完全相同时，安装器会保留它们。

**升级和卸载**　退出应用后，运行新版本的 `Install.command` 即可升级。双击 `Uninstall.command` 会把安装器放置的应用移到废纸篓，并移除它添加的配置，保留备份及手动配置。若你修改或格式化过标记内的条目，请按提示手动核对。手动安装的应用请先从 **Zed → 移除快捷键** 解除配置，再移动或删除。

### 本地渲染

应用内置 Mermaid 13.0.0，不上传文档，不监听网络端口，不安装常驻服务。Zed 启动脚本把文件路径和行号写入当前用户缓存目录下的一次性请求文件，应用读取后删除。关闭窗口即退出。外部图片与链接受限。

## 开发

需要含 Swift 编译器与 macOS 14 或更新 SDK 的 Xcode Command Line Tools。无需联网安装前端依赖。

```bash
./build.command
./scripts/test.sh
./scripts/package.sh
./scripts/test.sh --package
```

应用输出到 `build/`，离线压缩包和校验码输出到 `dist/`。发布时运行 `./scripts/package.sh OWNER/REPO` 还会生成指向当前版本标签的 `install.sh`。测试覆盖真实 WebKit 渲染、图表定位和视角复用，以及临时用户目录下的安装、升级、冲突回滚和卸载。

## 许可

项目原创部分采用 [MIT + NO CLAUDE（MITNC-1.0）](LICENSE)，属于源码可用许可。第 2 条排除 Anthropic 及条款定义的关联主体和系统，独立开发者为自身目的选择工具的例外见第 2(c) 条。详见[许可原文来源](https://github.com/the-shop/mitnc/blob/v1.1/versions/MITNC-1.0/LICENSE)。

随附的 [Mermaid 13.0.0](https://www.npmjs.com/package/mermaid/v/13.0.0) 保留其 [MIT 许可](vendor/LICENSE)和[第三方声明](vendor/NOTICES.txt)。

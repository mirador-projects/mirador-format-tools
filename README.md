# 预编译格式化工具

这里存放 mirador 系统工具探测白名单里的外部格式化器独立可执行文件，按系统和架构
分类，解压后放进 mirador 全局配置目录的 `tools/` 并在 `plugins.toml` 的
`[formatter_paths]` 填绝对路径即可使用。mirador 自身的发行包不在这里，见
[GitHub Releases](https://github.com/mirador-projects/mirador/releases)。本仓库作为
[mirador](https://github.com/mirador-projects/mirador) 的 submodule 挂在 `format-tools/` 路径，
需要时在主仓库执行 `git submodule update --init format-tools` 拉取。

## 归档矩阵

| 系统 | 架构 | 归档 | 工具 |
|------|------|------|------|
| macOS | arm64 | [`macos/arm64/format-tools-macos-arm64.tar.xz`](macos/arm64/format-tools-macos-arm64.tar.xz) | biome、clang-format、gofmt、ruff、shfmt、stylua、tombi |
| macOS | x64 | [`macos/x64/format-tools-macos-x64.tar.xz`](macos/x64/format-tools-macos-x64.tar.xz) | biome、clang-format、gofmt、ruff、shfmt、stylua、tombi |
| Linux | x64 | [`linux/x64/format-tools-linux-x64.tar.xz`](linux/x64/format-tools-linux-x64.tar.xz) | biome、clang-format、gofmt、ruff、shfmt、stylua、tombi |
| Linux | arm64 | [`linux/arm64/format-tools-linux-arm64.tar.xz`](linux/arm64/format-tools-linux-arm64.tar.xz) | biome、clang-format、gofmt、ruff、shfmt、stylua、tombi |
| Windows | x64 | [`windows/x64/format-tools-windows-x64.zip`](windows/x64/format-tools-windows-x64.zip) | biome.exe、clang-format.exe、gofmt.exe、ruff.exe、shfmt.exe、stylua.exe、tombi.exe |
| Windows | arm64 | [`windows/arm64/format-tools-windows-arm64.zip`](windows/arm64/format-tools-windows-arm64.zip) | biome.exe、clang-format.exe、gofmt.exe、ruff.exe、stylua.exe、tombi.exe |

每个归档根目录直接是这批可执行文件，另有 `LICENSES/` 存放对应上游许可证原文。
Windows arm64 归档不含 `shfmt.exe`，上游只发布 Windows 386 / amd64 版本。

不随归档提供的外部工具：

- `rustfmt`：依赖 rustup 工具链里的 `librustc_driver` 动态库，不是独立可执行文件。
  用 `rustup component add rustfmt` 安装后把 `[formatter_paths]` 的 `rustfmt` 指向
  `~/.cargo/bin/rustfmt` 或 toolchain 下的 `bin/rustfmt`。
- `fish_indent`：随 fish 发布并动态链接 `pcre2`，上游没有独立二进制。用
  `brew install fish` 或发行版包管理器安装 fish，再把 `fish_indent` 指向对应路径。

## 版本与许可证

| 工具 | 版本 | 上游 | 许可证 |
|------|------|------|--------|
| biome | 2.6.11 | [biomejs/biome](https://github.com/biomejs/biome) | MIT / Apache-2.0 |
| clang-format | 23.1.8 | [llvm/llvm-project](https://github.com/llvm/llvm-project)（PyPI `clang-format` 包） | Apache-2.0 WITH LLVM-exception |
| gofmt | Go 1.27.5 | [golang/go](https://go.dev/dl/) | BSD-3-Clause |
| ruff | 0.17.8 | [astral-sh/ruff](https://github.com/astral-sh/ruff) | MIT |
| shfmt | 3.15.0 | [mvdan/sh](https://github.com/mvdan/sh) | BSD-3-Clause |
| stylua | 2.7.0 | [JohnnyMorganz/StyLua](https://github.com/JohnnyMorganz/StyLua) | MPL-2.0 |
| tombi | 1.12.1 | [tombi-toml/tombi](https://github.com/tombi-toml/tombi) | MIT |

Linux 归档面向 glibc 2.28+ 发行版：gofmt、shfmt 为静态 Go 二进制，Tombi 使用 musl
静态版本，Biome、Ruff、StyLua 与 clang-format 为 glibc 动态二进制。Alpine 等 musl
发行版请改用系统包管理器安装对应工具。Windows 归档为 64 位系统；macOS 归档要求
macOS 11+（arm64）或 macOS 10.9+（x64）。

## 校验与安装

macOS / Linux（以 macOS arm64 为例）：

```bash
cd format-tools
shasum -a 256 -c SHA256SUMS   # Linux 用 sha256sum -c SHA256SUMS
TARGET="$HOME/Library/Application Support/mirador/tools"   # Linux 为 ~/.config/mirador/tools
mkdir -p "$TARGET"
tar -xJf macos/arm64/format-tools-macos-arm64.tar.xz -C "$TARGET"
```

Windows PowerShell（以 x64 为例）：

```powershell
cd format-tools
# 先按 SHA256SUMS 核对下载的 zip
$target = "$env:APPDATA\mirador\config\tools"
New-Item -ItemType Directory -Force -Path $target | Out-Null
Expand-Archive windows/x64/format-tools-windows-x64.zip -DestinationPath $target -Force
```

然后在配置目录的 `plugins.toml` 写绝对路径（Windows 建议在 TOML 里把反斜杠写成
`\\` 或用正斜杠）：

```toml
[formatter_paths]
biome = "/Users/you/Library/Application Support/mirador/tools/biome"
rustfmt = "/Users/you/.cargo/bin/rustfmt"
gofmt = "/Users/you/Library/Application Support/mirador/tools/gofmt"
ruff = "/Users/you/Library/Application Support/mirador/tools/ruff"
clang-format = "/Users/you/Library/Application Support/mirador/tools/clang-format"
shfmt = "/Users/you/Library/Application Support/mirador/tools/shfmt"
fish_indent = "/opt/homebrew/bin/fish_indent"
stylua = "/Users/you/Library/Application Support/mirador/tools/stylua"
tombi = "/Users/you/Library/Application Support/mirador/tools/tombi"
```

保存后重启 mirador，设置页“插件与能力”会显示这些工具的生效路径；格式化提供者
优先级仍为系统工具 300 > 内置 Prettier 200 > 插件清单 100。

## 更新约定

版本固定在上表，重新打包时替换上游对应平台的独立二进制、从各上游仓库同步
`LICENSES/`、更新版本号与本 README，再在 `format-tools/` 下重新生成 `SHA256SUMS`。
只有上游明确提供的平台和架构才放进归档，缺失项写进上面的说明，不用其他项目的
二进制替代。

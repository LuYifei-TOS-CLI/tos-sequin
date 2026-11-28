# sequin for TerraMaster TOS

在终端运行 sequin，解析文本或命令输出中的 ANSI 转义序列。上游开发者为 Charmbracelet, Inc，TOS 包由 Lu Yifei 维护。

## 安装与使用

适用于 TOS 7。下载与 TNAS 架构对应的 Deb（`amd64` 对应 x86_64，`arm64` 对应 aarch64）和 `SHA256SUMS`，核对摘要后在应用中心手动安装，也可从应用中心卸载。 [TOS 包 Releases](https://github.com/LuYifei-TOS-CLI/tos-sequin/releases)

```sh
printf '\033[31mfixture\033[0m\n' | sequin
```

Sequin 会在终端标注输入中控制颜色和样式的 ANSI 转义序列。

## 上游与许可证

安装包使用 soarpkgs 固定清单的上游 Linux 可执行文件，并附有许可证。 [上游项目](https://github.com/charmbracelet/sequin) · [对应版本源码](https://github.com/charmbracelet/sequin/tree/v0.3.1) · [源码归档](https://github.com/charmbracelet/sequin/archive/refs/tags/v0.3.1.tar.gz)

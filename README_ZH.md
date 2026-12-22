# ChatGPT Chrome 安装助手

**语言：** [English](README.md) | [Русский](README_RU.md) | [Deutsch](README_DE.md) | [Español](README_ES.md) | [Français](README_FR.md) | [简体中文](README_ZH.md)

这是一个简单的 Windows 助手；当常规安装过程无法正常工作时，它可以帮助安装 Google Chrome 的官方 ChatGPT 扩展程序。

## 工作原理

该助手通过 Windows 注册表项，使用 Chrome 扩展程序的外部安装机制注册官方 ChatGPT Chrome 扩展程序。

随附的 `.reg` 文件会在以下位置添加字符串值 `update_url`，其值为 `https://clients2.google.com/service/update2/crx`：

`HKEY_CURRENT_USER\Software\Google\Chrome\Extensions\hehggadaopoacecdllhhajmbjkdcmajg`

其中不包含经过修改或重新打包的扩展程序。

## 要求

- Windows
- Google Chrome
- 互联网连接

## 已测试环境

- 操作系统：Windows 11
- 浏览器：Google Chrome
- 结果：项目作者已成功安装并完成测试。

## 安装

1. [下载最新的 ZIP 压缩包](https://github.com/umt1917/chatgpt-chrome-install-helper/releases/latest/download/ChatGPT_Chrome_install_helper.zip)。
2. 解压压缩包。
3. 运行前检查 `.reg` 文件。
4. 运行注册表文件，并批准 Windows 确认提示。
5. 如有必要，重新启动 Google Chrome。
6. 检查 Chrome 中是否已出现官方 ChatGPT 扩展程序。

安装行为可能因 Chrome 和 Windows 策略而异。

## 安全

- 注册表文件会在以下位置添加字符串值 `update_url`（`https://clients2.google.com/service/update2/crx`）：
  `HKEY_CURRENT_USER\Software\Google\Chrome\Extensions\hehggadaopoacecdllhhajmbjkdcmajg`
- 运行 `.reg` 文件前务必先检查。
- 扩展程序通过 Google 的扩展程序更新机制获取。
- 切勿运行来自不可信来源的修改版文件。
- 有关安全处理的其他指导，请参阅 [SECURITY.md](SECURITY.md)。

## 免责声明

这是一个非官方社区项目，与 OpenAI 或 Google 均无关联，也未获得它们的认可或支持。

使用风险由您自行承担。作者不对修改 Windows 注册表所导致的问题负责。

## 许可证

MIT 许可证。请参阅 [LICENSE](LICENSE)。

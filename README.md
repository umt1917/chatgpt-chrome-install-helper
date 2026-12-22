# ChatGPT Chrome Install Helper

**Languages:** [English](README.md) | [Русский](README_RU.md) | [Deutsch](README_DE.md) | [Español](README_ES.md) | [Français](README_FR.md) | [简体中文](README_ZH.md)

A simple Windows helper that can help install the official ChatGPT extension in Google Chrome when the usual installation process doesn't work.

## How it works

The helper uses a Windows Registry entry to register the official ChatGPT Chrome extension through Chrome's external extension installation mechanism.

The included `.reg` file adds the string value `update_url` with the value `https://clients2.google.com/service/update2/crx` under:

`HKEY_CURRENT_USER\Software\Google\Chrome\Extensions\hehggadaopoacecdllhhajmbjkdcmajg`

It does not contain a modified or repackaged extension.

## Requirements

- Windows
- Google Chrome
- Internet connection

## Tested on

- Operating system: Windows 11
- Browser: Google Chrome
- Result: Successfully installed and tested by the project author.

## Installation

1. [Download the latest ZIP archive](https://github.com/umt1917/chatgpt-chrome-install-helper/releases/latest/download/ChatGPT_Chrome_install_helper.zip).
2. Extract the archive.
3. Review the `.reg` file before running it.
4. Run the registry file and approve the Windows confirmation prompt.
5. Restart Google Chrome if necessary.
6. Check whether the official ChatGPT extension has appeared in Chrome.

Installation behavior may vary depending on Chrome and Windows policies.

## Security

- The registry file adds the string value `update_url` (`https://clients2.google.com/service/update2/crx`) under:
  `HKEY_CURRENT_USER\Software\Google\Chrome\Extensions\hehggadaopoacecdllhhajmbjkdcmajg`
- Always inspect the `.reg` file before running it.
- The extension is obtained through Google's extension update mechanism.
- Never run modified files from untrusted sources.
- See [SECURITY.md](SECURITY.md) for additional safe-handling guidance.

## Disclaimer

This is an unofficial community project. It is not affiliated with, endorsed by, or supported by OpenAI or Google.

Use at your own risk. The author is not responsible for problems caused by modifying the Windows Registry.

## License

MIT License. See [LICENSE](LICENSE).

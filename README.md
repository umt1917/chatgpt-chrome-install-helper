# ChatGPT Chrome Install Helper

A simple Windows helper that can help install the official ChatGPT extension in Google Chrome when the usual installation process doesn't work.

## How it works

The helper uses a Windows Registry entry to register the official ChatGPT Chrome extension through Chrome's external extension installation mechanism.

It does not contain a modified or repackaged extension.

## Requirements

- Windows
- Google Chrome
- Internet connection

## Installation

1. Download the latest ZIP archive from the [Releases](../../releases) page.
2. Extract the archive.
3. Review the `.reg` file before running it.
4. Run the registry file and approve the Windows confirmation prompt.
5. Restart Google Chrome if necessary.
6. Check whether the official ChatGPT extension has appeared in Chrome.

Installation behavior may vary depending on Chrome and Windows policies.

## Security

- The registry file modifies Windows Registry settings.
- Always inspect the `.reg` file before running it.
- The extension is obtained through Google's extension update mechanism.
- Never run modified files from untrusted sources.

## Disclaimer

This is an unofficial community project. It is not affiliated with, endorsed by, or supported by OpenAI or Google.

Use at your own risk. The author is not responsible for problems caused by modifying the Windows Registry.

## License

MIT License. See [LICENSE](LICENSE).

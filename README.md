# ChatGPT Chrome Install Helper

A community-made Windows installation helper project for the official ChatGPT extension for Google Chrome.

> **Status:** The installer ZIP and Windows Registry (`.reg`) files have not been added yet. This repository currently contains documentation only; there are no installer downloads or runnable tools here.

This project documents a community workaround intended to help Windows users install or use the official extension. It is not an official OpenAI product, and the workaround may not work on every Windows configuration or remain compatible with future software updates.

## Installation

Installation steps depend on the exact contents of the release. **Do not install anything until a release includes the ZIP/REG files and maintainer-provided instructions describing what each file does, supported Windows versions, and how to undo the changes.** No installation can be completed from the current repository contents.

When a documented release is available:

1. Open the repository's **Releases** page and read the complete release notes before downloading. Only use files published by this repository's maintainer; do not use re-uploads or links from unrelated websites.
2. Confirm that the release explains the purpose of each download, its supported Windows versions, and the expected registry changes. If this information or rollback instructions are missing, stop and ask the maintainer before proceeding.
3. Download the listed files and scan the ZIP with your security software. Review its contents before opening or running anything. Do not run executables or scripts unless the release documentation identifies them and explains their purpose.
4. Before importing a `.reg` file, open it in a text editor and compare every registry path and value with the release notes. Back up the affected key(s) using Registry Editor's **Export** option, and consider creating a Windows restore point. Do not import the file if the contents differ from the documentation or you do not understand the changes.
5. Follow the release-specific instructions to apply the registry changes. Windows may request confirmation or elevated permission depending on the keys being changed. Read the prompt and cancel if it does not match the documented operation.
6. Install the extension only from its official listing in the Chrome Web Store. Verify the listing and publisher there; this repository does not distribute the extension.
7. Use the release-specific rollback instructions if you need to undo the changes. Removing or changing registry values incorrectly can affect Windows or other applications.

The exact procedure, file names, registry keys, and rollback steps are intentionally not specified here because the installer files and their contents have not yet been provided.

## Security

A `.reg` file is a text script that asks Windows Registry Editor to add, change, or remove registry data when imported. Importing one applies its contents to the Windows registry; the effect depends on the paths and values in that file. Changes to an unexpected key can alter Windows or application behavior, and changes may be difficult to reverse without a suitable backup.

Before importing any registry file from a release:

- Read the entire file as text and verify its contents against the release notes.
- Back up the exact affected registry key(s) first; do not rely on a filename or a claim that the file is safe.
- Do not import files from unofficial mirrors, and do not proceed if the documented changes, permissions requested, or rollback steps are unclear.
- Keep Windows and security software up to date. A malware scan is useful but does not prove a file is safe.

Registry changes are made at your own risk. This project has not established that a particular registry change is safe or appropriate for every system. See [SECURITY.md](SECURITY.md) for additional guidance.

## Troubleshooting and support

For general questions or installation issues, open a GitHub issue and include your Windows version and the release you used. Do not post passwords, access tokens, personal information, or other sensitive data. If a security issue is suspected, avoid posting exploit details publicly; contact the maintainer through GitHub.

## Disclaimer

This is an unofficial, community-made project. It is not affiliated with, endorsed by, sponsored by, or otherwise associated with OpenAI. ChatGPT and related names and marks belong to their respective owners. The official ChatGPT extension is distributed by its publisher through the Chrome Web Store, not by this project.

This project is provided "as is," without warranties or guarantees. The workaround may fail, become outdated, or cause unexpected changes. You are responsible for reviewing files and deciding whether to use them on your computer.

## License

Project documentation and original project materials are licensed under the [MIT License](LICENSE). Separately distributed software, trademarks, and other third-party materials remain subject to their own terms and licenses.

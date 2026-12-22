# Security

This project may distribute a Windows Registry (`.reg`) file as part of a future release. Importing a `.reg` file applies the registry operations written in that file; this can change Windows or application behavior. The impact depends on the specific registry paths and values, which must be reviewed before use.

## Safe handling

- Do not import a registry file unless a release explains each change, what Windows versions it supports, and how to roll it back.
- Open the `.reg` file in a text editor and compare its full contents with the release documentation before importing it.
- Export the affected registry key(s) as a backup before making changes. Consider creating a Windows restore point as an additional precaution.
- Stop if the file requests changes not described in the release notes or if you do not understand the effect.
- Download release assets only from this repository. A malware scan can help identify known threats but cannot guarantee that a file is safe.

Registry changes can have unintended effects and are made at your own risk. No workaround is guaranteed to work on every system.

## Reporting a concern

For a suspected security issue, do not publish sensitive details or exploit instructions in a public issue. Contact the repository maintainer privately through GitHub. Please include the affected release or file and a concise description, without sharing personal data or secrets.

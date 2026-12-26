# 4. Versioning and releases

> **Nothing is released yet.** There is no APK or source code to download from this repository today. The names below are the plan for the first release.

## How versions are numbered
The number is the one the app itself shows, such as 1.7.

| Part | Goes up when | Example |
|---|---|---|
| First number | The look or the way the app works changes in a big way | 0.4 to 1.0 |
| Second number | New features are added | 1.1 to 1.2 |
| Third number | Only small fixes are made | 1.7 to 1.7.1 (example only) |

Older versions keep the numbers they had, even where they don't fit these rules. Version 1.7 is one of these: it has the same code as 1.5. It got a higher number so that it installs over 1.6.

## All versions
| Version | Summary | State |
|---|---|---|
| **1.7** | Same code as 1.5, installs over 1.6 | Current |
| 1.6 to 1.6.2 | Tried sharing the DAC with other apps | Withdrawn |
| 1.5 | Faster DAC pill, quicker switch to exclusive mode, liquid edge glow | Older |
| 1.4 | New animations and "Motion & effects" setting | Older |
| 1.3 | Smaller app, first-run setup, simple and advanced settings | Older |
| 1.2 | OWN Music name and logo, Library Cleanup | Older |
| 1.1 | Own playback engine with exclusive USB mode | Older |
| 1.0 | Rebuilt on the source code of [Shift](https://github.com/isaiahscape/shift) | Older |
| 0.1 to 0.4 | USB driver, auto-reconnect and drops report | Test build |

**Withdrawn** means the idea was tried and removed. Details of each version are in the [changelog](../CHANGELOG.md).

## Planned names
| Item | Name |
|---|---|
| Tag | `v1.7` |
| App | `OWN-Music-v1.7.apk` |

Later releases follow the same pattern. The full source code of the same version will be shared together with the APK, under GPL-3.0.

## Checking a file (coming with the first release)
The release notes will list a SHA-256 checksum for the APK. It shows whether your copy is exactly the file that was uploaded.

On Windows, open PowerShell in the folder with the file and run:

```powershell
Get-FileHash .\OWN-Music-v1.7.apk -Algorithm SHA256
```

Compare the `Hash` value with the one in the release notes. Capital and small letters don't matter. If anything else differs, delete the file and download it again.

A matching checksum means the file is unchanged. It doesn't prove that an app is safe, so only use files from this repository's own Releases page.

---
Previous: [Testing](03-testing.md) · [All docs](README.md) · Next: [Licence and credits](05-licence-and-credits.md)

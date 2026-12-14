# filegator for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for filegator 8.0.2,
packaged unmodified from the official upstream Docker image.
Official site: https://filegator.io/
Help / documentation: https://github.com/filegator/filegator
Source repository: https://github.com/fe2131-art/tos-filegator
Publisher: fe2131-art

## Package contents

The submitted package (`filegator-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `filegator-fe2131art.lang`, `filegator-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network as described above. Privacy policy URL: https://github.com/fe2131-art/tos-filegator#privacy-policy Licence: packaged unmodified from the official upstream Docker image under the MIT licence; the full licence text and attribution are in the public source repository https://github.com/fe2131-art/tos-filegator (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: this package makes no external calls, sends no telemetry and performs no update checks; all file management happens on this NAS. The optional S3/SFTP storage backends are not configured in this package and are only contacted if you configure them yourself. Sign in as admin with the password generated on first start into private/admin-password.txt in the app data folder (mode 600, never printed to the log); there is no default password. Guest access is off by default. The connection is plain HTTP, so keep port 19134 on a trusted LAN only and never expose it directly to the internet. This package is not affiliated with or endorsed by the FileGator project.

## Licence

Upstream licence: MIT
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: this package makes no external calls, sends no telemetry and performs no update checks; all file management happens on this NAS. The optional S3/SFTP storage backends are not configured in this package and are only contacted if you configure them yourself. Sign in as admin with the password generated on first start into private/admin-password.txt in the app data folder (mode 600, never printed to the log); there is no default password. Guest access is off by default. The connection is plain HTTP, so keep port 19134 on a trusted LAN only and never expose it directly to the internet. This package is not affiliated with or endorsed by the FileGator project.

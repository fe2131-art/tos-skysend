# skysend for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for skysend v3.4.0,
packaged unmodified from the official upstream Docker image.
Official site: https://github.com/Skyfay/SkySend
Help / documentation: https://docs.skysend.app/user-guide/configuration/environment-variables
Source repository: https://github.com/fe2131-art/tos-skysend
Publisher: fe2131-art

## Package contents

The submitted package (`skysend-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `skysend-fe2131art.lang`, `skysend-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network as described above. Privacy policy URL: https://github.com/fe2131-art/tos-skysend#privacy-policy Licence: packaged unmodified from the official upstream Docker image under the AGPL-3.0 licence; the full licence text and attribution are in the public source repository https://github.com/fe2131-art/tos-skysend (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: by default this server sends nothing to the developers and there is no telemetry, update check or external API call; encrypted files, encrypted notes and share metadata stay in the app data folder on this NAS only. The optional OIDC login and S3 storage are not configured in this package. Root-start exemption: The upstream image has no USER: its entrypoint chowns /data and /uploads to the skysend user (1001:1001) on every start and then drops privileges to that user with su-exec before starting the server, so the server itself never runs as root. Starting the container directly as 1001 would break the entrypoint, whose chown and su-exec both need root. No privileged mode, extra capability, device or docker socket is used.

## Licence

Upstream licence: AGPL-3.0
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: by default this server sends nothing to the developers and there is no telemetry, update check or external API call; encrypted files, encrypted notes and share metadata stay in the app data folder on this NAS only. The optional OIDC login and S3 storage are not configured in this package.

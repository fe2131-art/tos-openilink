# openilink for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for openilink 0.1.36,
packaged unmodified from the official upstream Docker image.
Official site: https://github.com/OpeniLink/OpeniLink-Hub
Help / documentation: https://github.com/OpeniLink/OpeniLink-Hub
Source repository: https://github.com/fe2131-art/tos-openilink
Publisher: fe2131-art

## Package contents

The submitted package (`openilink-hub-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `openilink-hub-fe2131art.lang`, `openilink-hub-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network as described above. Privacy policy URL: https://github.com/fe2131-art/tos-openilink#privacy-policy Licence: packaged unmodified from the official upstream Docker image under the MIT licence; the full licence text and attribution are in the public source repository https://github.com/fe2131-art/tos-openilink (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: (1) App Marketplace: by default the app contacts the remote App Registry to list and install marketplace apps (REGISTRY_ENABLED defaults to true upstream); only app-list requests are sent. (2) WeChat / iLink (core function): binding WeChat sends messages through WeChat and the iLink service (https://ilinkai.weixin.qq.com, media CDN https://novac2c.cdn.weixin.qq.com/c2c); a WeChat account with the ClawBot plugin is required. This project is independently developed from the publicly available iLink protocol and is not affiliated with or endorsed by the official iLink team. (3) Marketplace apps (only when an admin installs and configures them): an installed app sends message content to the third-party platform it connects (for example Lark, Slack, Discord, GitHub or Notion) and to that platform's API; AI auto-reply sends message content to the OpenAI-compatible API endpoint an admin configures. None of this happens by default. (4) Telemetry: no usage data is sent. The frontend contains PostHog analytics code, but no PostHog token is configured in the published 0.1.36 image (verified: no token string in the shipped binary or the served frontend files). (5) No SMTP and no external login provider (GitHub / LinuxDo OAuth) is configured in this package. No update check. This package is not affiliated with or endorsed by the OpeniLink Hub project.

## Licence

Upstream licence: MIT
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: (1) App Marketplace: by default the app contacts the remote App Registry to list and install marketplace apps (REGISTRY_ENABLED defaults to true upstream); only app-list requests are sent. (2) WeChat / iLink (core function): binding WeChat sends messages through WeChat and the iLink service (https://ilinkai.weixin.qq.com, media CDN https://novac2c.cdn.weixin.qq.com/c2c); a WeChat account with the ClawBot plugin is required. This project is independently developed from the publicly available iLink protocol and is not affiliated with or endorsed by the official iLink team. (3) Marketplace apps (only when an admin installs and configures them): an installed app sends message content to the third-party platform it connects (for example Lark, Slack, Discord, GitHub or Notion) and to that platform's API; AI auto-reply sends message content to the OpenAI-compatible API endpoint an admin configures. None of this happens by default. (4) Telemetry: no usage data is sent. The frontend contains PostHog analytics code, but no PostHog token is configured in the published 0.1.36 image (verified: no token string in the shipped binary or the served frontend files). (5) No SMTP and no external login provider (GitHub / LinuxDo OAuth) is configured in this package. No update check. This package is not affiliated with or endorsed by the OpeniLink Hub project.

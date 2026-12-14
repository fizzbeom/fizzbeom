### Hi, I'm fizzbeom

QA engineer & security researcher.

#### Open Source Contributions

[Apache Log4j 2](https://github.com/apache/logging-log4j2/pulls?q=is%3Apr+author%3Afizzbeom+is%3Amerged) · [DBeaver](https://github.com/dbeaver/dbeaver/pulls?q=is%3Apr+author%3Afizzbeom+is%3Amerged) · [Appium](https://github.com/appium/appium/pulls?q=is%3Apr+author%3Afizzbeom+is%3Amerged)

#### Security Advisories

<details open>
<summary><b>Critical</b> (4)</summary>

| Project | Issue | Severity |
|---|---|---|
| LXD | Restricted project users can read and write host block devices through a device node in an image's `templates/` directory ([GHSA-8gf7-9vvc-x36m](https://github.com/canonical/lxd/security/advisories/GHSA-8gf7-9vvc-x36m), [CVE-2026-136972](https://www.cve.org/CVERecord?id=CVE-2026-136972)) | Critical |
| LXD | Restricted project users can read and write host devices through the file transfer API ([GHSA-xhf6-9xgm-cjrc](https://github.com/canonical/lxd/security/advisories/GHSA-xhf6-9xgm-cjrc), [CVE-2026-136978](https://www.cve.org/CVERecord?id=CVE-2026-136978)) | Critical |
| LXD | Restricted project bypass: LXC config injection through `environment.*` key names leads to host root command execution ([GHSA-h48h-p7xx-x84p](https://github.com/canonical/lxd/security/advisories/GHSA-h48h-p7xx-x84p), [CVE-2026-136974](https://github.com/canonical/lxd/security/advisories/GHSA-h48h-p7xx-x84p)) | Critical |
| Incus | Restricted project users can read and write host devices through the file transfer API ([GHSA-xw8w-vwh3-9w5v](https://github.com/lxc/incus/security/advisories/GHSA-xw8w-vwh3-9w5v)) | Critical |

</details>

<details>
<summary><b>High</b> (13)</summary>

| Project | Issue | Severity |
|---|---|---|
| Jupytext | Jupytext contents manager takes trusted=true from a paired text file, so an untrusted notebook runs code when it is opened ([GHSA-fmxp-c3h7-rvr5](https://github.com/jupytext/jupytext/security/advisories/GHSA-fmxp-c3h7-rvr5)) | High |
| Incus | Restricted project users can write into other projects' instances and delete host files through a symlink in a btrfs optimized backup ([GHSA-6g98-m9m8-cggj](https://github.com/lxc/incus/security/advisories/GHSA-6g98-m9m8-cggj)) | High |
| Red-DiscordBot | Path Traversal in Audio cog's commands operating on local tracks that can also lead to Denial of Service (DoS) ([GHSA-4c56-8939-6w48](https://github.com/Cog-Creators/Red-DiscordBot/security/advisories/GHSA-4c56-8939-6w48)) | High |
| Kroki | D2 diagrams bypass SECURE mode: `icon` reads arbitrary local files and internal URLs into the SVG response ([GHSA-w5wj-qr95-xm33](https://github.com/yuzutech/kroki/security/advisories/GHSA-w5wj-qr95-xm33)) · co-reporter | High |
| Lightdash | OPENSSL_CONF / OPENSSL_MODULES pass the dbt environment-variable denylist and make dbt load a native library from the project repository ([GHSA-hcmm-wf8f-fx92](https://github.com/lightdash/lightdash/security/advisories/GHSA-hcmm-wf8f-fx92)) | High |
| Panel | Unauthenticated `/components/` request imports any installed Python module in the server process; one request stops `panel serve`, even with auth enabled ([GHSA-wfhv-r23p-8x9w](https://github.com/holoviz/panel/security/advisories/GHSA-wfhv-r23p-8x9w)) | High |
| OpenPencil | HTML import allows same-origin script execution through an unsandboxed iframe ([GHSA-x4rx-8c38-9hw8](https://github.com/open-pencil/open-pencil/security/advisories/GHSA-x4rx-8c38-9hw8)) · co-finder | High |
| actix-web | Hidden file disclosure in actix-files via Windows 8.3 short names ([GHSA-8hcm-m7r7-frwc](https://github.com/actix/actix-web/security/advisories/GHSA-8hcm-m7r7-frwc), [CVE-2026-134347](https://www.cve.org/CVERecord?id=CVE-2026-134347)) · co-reporter | High |
| ws | Memory exhaustion DoS via unbounded automatic pong responses ([GHSA-37g9-w4hg-h9qr](https://github.com/websockets/ws/security/advisories/GHSA-37g9-w4hg-h9qr), [CVE-2026-140009](https://www.cve.org/CVERecord?id=CVE-2026-140009)) · co-reporter | High |
| Poetry | `poetry install` builds a locked sdist before checking it against the lock file hash ([GHSA-vqc6-rh9w-gvfc](https://github.com/python-poetry/poetry/security/advisories/GHSA-vqc6-rh9w-gvfc)) · co-reporter | High |
| Portainer | Unversioned `/browse` alias falls through the Docker proxy with no authorization: any Standard User gets arbitrary root read and write on the Docker host via the agent's host-filesystem browser ([GHSA-26fw-3r96-m725](https://github.com/portainer/portainer/security/advisories/GHSA-26fw-3r96-m725)) · co-reporter | High |
| TrinityCore | `LoginRESTService::HandlePostLogin` authentication bypass (SRP state not bound to the account) ([GHSA-3grr-v7qq-pccp](https://github.com/TrinityCore/TrinityCore/security/advisories/GHSA-3grr-v7qq-pccp)) | High |
| TrinityCore | `WorldSocket::HandleEnterEncryptedModeAck` pre-auth denial of service ([GHSA-f8g5-5c36-69ww](https://github.com/TrinityCore/TrinityCore/security/advisories/GHSA-f8g5-5c36-69ww)) | High |

</details>

<details>
<summary><b>Medium / Low</b> (10)</summary>

| Project | Issue | Severity |
|---|---|---|
| Warpgate | Stored Postgres/MySQL target passwords can be sent without TLS in the default "Preferred" mode ([GHSA-r7rf-j762-2xxv](https://github.com/warp-tech/warpgate/security/advisories/GHSA-r7rf-j762-2xxv)) | Medium |
| Appium | WebSocket upgrades are accepted without an Origin check ([GHSA-x5w7-48pf-h23p](https://github.com/appium/appium/security/advisories/GHSA-x5w7-48pf-h23p)) | Medium |
| Appium | Unvalidated input passed to `adb shell` in appium-android-driver `mobile: changePermissions` ([GHSA-jhwq-mqcx-chhg](https://github.com/appium/appium/security/advisories/GHSA-jhwq-mqcx-chhg)) | Medium |
| Red-DiscordBot | Incorrect Authorization in Mutes cog's `timeout` command ([GHSA-m7x2-q932-3ww8](https://github.com/Cog-Creators/Red-DiscordBot/security/advisories/GHSA-m7x2-q932-3ww8)) | Medium |
| Hono | `validator()` skips validation for requests whose `Content-Type` parameters are formatted differently ([GHSA-92p4-j3wq-jmqx](https://github.com/honojs/hono/security/advisories/GHSA-92p4-j3wq-jmqx), [CVE-2026-137485](https://www.cve.org/CVERecord?id=CVE-2026-137485)) · co-reporter | Medium |
| mysql2 | Rogue/MITM MySQL server recovers client plaintext password via unvalidated RSA public-key retrieval ([GHSA-cc6q-ch5m-cffx](https://github.com/sidorares/node-mysql2/security/advisories/GHSA-cc6q-ch5m-cffx)) · co-reporter | Medium |
| Panel | `authorize_callback` is not enforced on `autoload.js` or the app websocket; a denied user can open a session of the app and read its document ([GHSA-9cgh-cwhr-4rhg](https://github.com/holoviz/panel/security/advisories/GHSA-9cgh-cwhr-4rhg)) · co-reporter | Medium |
| rclone | rc: `--rc-no-auth` on loopback can be driven by any web page (CSRF, DNS rebinding) ([GHSA-2cg3-8p9w-22jx](https://github.com/rclone/rclone/security/advisories/GHSA-2cg3-8p9w-22jx)) · co-reporter | Medium |
| excelize | MUNIT allocates an n×n matrix sized by an untrusted number argument: memory exhaustion and panic from a ~6 KB workbook ([GHSA-3gf9-fm9h-4f37](https://github.com/qax-os/excelize/security/advisories/GHSA-3gf9-fm9h-4f37)) | Medium |
| MikroORM | Non-string `orderBy` direction can sort by columns the application did not allow ([GHSA-v583-45x2-v9wc](https://github.com/mikro-orm/mikro-orm/security/advisories/GHSA-v583-45x2-v9wc)) | Low |

</details>

<sub>Only published advisories are listed.</sub>

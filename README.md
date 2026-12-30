### Hi, I'm fizzbeom

QA engineer & security researcher.

#### Open Source Contributions

[Apache Log4j 2](https://github.com/apache/logging-log4j2/pulls?q=is%3Apr+author%3Afizzbeom+is%3Amerged) · [DBeaver](https://github.com/dbeaver/dbeaver/pulls?q=is%3Apr+author%3Afizzbeom+is%3Amerged) · [Appium](https://github.com/appium/appium/pulls?q=is%3Apr+author%3Afizzbeom+is%3Amerged)

#### Security Advisories

<a href="https://cve.webcracy.ch/researcher/fizzbeom"><img src="https://cve.webcracy.ch/flair/researcher/fizzbeom.png" width="320" height="92" alt="fizzbeom on CVE Census: 9 CVE credits"></a>

<sub>The card counts only CVE records whose credits name me. The tables below list every published advisory, including co-reported ones.</sub>

<details open>
<summary><b>Critical</b> (11)</summary>

| Project | Issue | Severity |
|---|---|---|
| LXD | Restricted project users can read and write host block devices through a device node in an image's `templates/` directory ([GHSA-8gf7-9vvc-x36m](https://github.com/canonical/lxd/security/advisories/GHSA-8gf7-9vvc-x36m), [CVE-2026-136972](https://www.cve.org/CVERecord?id=CVE-2026-136972)) | Critical |
| LXD | Restricted project users can read and write host devices through the file transfer API ([GHSA-xhf6-9xgm-cjrc](https://github.com/canonical/lxd/security/advisories/GHSA-xhf6-9xgm-cjrc), [CVE-2026-136978](https://www.cve.org/CVERecord?id=CVE-2026-136978)) | Critical |
| LXD | Restricted project bypass: LXC config injection through `environment.*` key names leads to host root command execution ([GHSA-h48h-p7xx-x84p](https://github.com/canonical/lxd/security/advisories/GHSA-h48h-p7xx-x84p), [CVE-2026-136974](https://github.com/canonical/lxd/security/advisories/GHSA-h48h-p7xx-x84p)) | Critical |
| Incus | Restricted project users can read and write host devices through the file transfer API ([GHSA-xw8w-vwh3-9w5v](https://github.com/lxc/incus/security/advisories/GHSA-xw8w-vwh3-9w5v), [CVE-2026-150320](https://www.cve.org/CVERecord?id=CVE-2026-150320)) | Critical |
| Livebook | Mermaid error message is inserted as HTML after sanitization, so opening a notebook runs its code without evaluation ([GHSA-gwvv-j7xr-w6f7](https://github.com/livebook-dev/livebook/security/advisories/GHSA-gwvv-j7xr-w6f7), [CVE-2026-144496](https://www.cve.org/CVERecord?id=CVE-2026-144496)) · co-reporter | Critical |
| OpenChamber | A web page can run shell commands on a passwordless OpenChamber server, through cross-site form posts or DNS rebinding ([GHSA-546q-3fq7-2429](https://github.com/openchamber/openchamber/security/advisories/GHSA-546q-3fq7-2429)) · co-reporter | Critical |
| Kargo | Argument injection in the Git promotion steps: values such as a branch name that starts with a dash are read by git as options ([GHSA-hwg4-4w44-qvx5](https://github.com/akuity/kargo/security/advisories/GHSA-hwg4-4w44-qvx5)) | Critical |
| Quartz.NET | Dashboard inside your own Blazor app: the authorization policy did not cover pages opened by the app's router ([GHSA-7pc6-qwwg-9qw8](https://github.com/quartznet/quartznet/security/advisories/GHSA-7pc6-qwwg-9qw8)) | Critical |
| Ever Gauzy | Cross-tenant account takeover: accepting your own invitation confirms another person's email address ([GHSA-q6p6-qfq5-3r6c](https://github.com/ever-co/gauzy/security/advisories/GHSA-q6p6-qfq5-3r6c)) · co-reporter | Critical |
| e107 | A member's news submission could run script in the browser of the administrator who opened it ([GHSA-47gg-jxm6-fj4j](https://github.com/e107inc/e107/security/advisories/GHSA-47gg-jxm6-fj4j)) | Critical |
| e107 | Two member accounts could run script in the browser of anyone who opened the Who's Online page ([GHSA-wgxf-g65c-9884](https://github.com/e107inc/e107/security/advisories/GHSA-wgxf-g65c-9884)) | Critical |

</details>

<details>
<summary><b>High</b> (45)</summary>

| Project | Issue | Severity |
|---|---|---|
| Jupytext | Jupytext contents manager takes trusted=true from a paired text file, so an untrusted notebook runs code when it is opened ([GHSA-fmxp-c3h7-rvr5](https://github.com/jupytext/jupytext/security/advisories/GHSA-fmxp-c3h7-rvr5)) | High |
| Incus | Restricted project users can write into other projects' instances and delete host files through a symlink in a btrfs optimized backup ([GHSA-6g98-m9m8-cggj](https://github.com/lxc/incus/security/advisories/GHSA-6g98-m9m8-cggj), [CVE-2026-150322](https://www.cve.org/CVERecord?id=CVE-2026-150322)) | High |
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
| OctoPrint | RCE in OctoPrint via unsanitized input in quoted event handlers ([GHSA-mjp6-rj4p-85g7](https://github.com/OctoPrint/OctoPrint/security/advisories/GHSA-mjp6-rj4p-85g7)) · co-reporter | High |
| Etherpad | Unauthenticated remote crash: one malformed socket.io "message" event stops the server ([GHSA-w857-c8pw-rxp9](https://github.com/ether/etherpad/security/advisories/GHSA-w857-c8pw-rxp9)) | High |
| Xash3D FWGS | Server can make the client load a downloaded file as the renderer library (`set r_refdll` bypasses cl_filterstuffcmd; `*.so.bin` passes the download check) ([GHSA-w2xp-q2pj-vwq2](https://github.com/FWGS/xash3d-fwgs/security/advisories/GHSA-w2xp-q2pj-vwq2)) | High |
| Flowsint | Cypher injection through node types and relationship labels ([GHSA-g3v4-v8v4-7qx2](https://github.com/flowsint/flowsint/security/advisories/GHSA-g3v4-v8v4-7qx2)) · co-reporter | High |
| MCP servers | mcp-server-git: a repository's config-based hooks (Git 2.54+) run a program on git_status despite the hook hardening ([GHSA-j4hr-p3xr-v32q](https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-j4hr-p3xr-v32q)) | High |
| KoboldCpp | A .kcpps config file can run commands through `mcpfile`, although `onready` is blocked in config files ([GHSA-mrqx-68r5-45ww](https://github.com/LostRuins/koboldcpp/security/advisories/GHSA-mrqx-68r5-45ww)) | High |
| Feathers | Incomplete fix for GHSA-6qm5-r3g8-qgqh: a `constructor` key in a sub-query skips the operator allow-list ([GHSA-9f3h-wwvq-jvg4](https://github.com/feathersjs/feathers/security/advisories/GHSA-9f3h-wwvq-jvg4)) | High |
| ATLauncher | Zip Slip in ArchiveUtils.extract: when zt-zip rejects a "../" entry, the fallback extractor writes it outside the target folder ([GHSA-9fwm-vffj-p6j2](https://github.com/ATLauncher/ATLauncher/security/advisories/GHSA-9fwm-vffj-p6j2)) | High |
| ARTEX | Always-allow denylist omits `sqlmap`, `sqlite3` and `nmap`: an allow rule for them lets arbitrary code run without the judge ([GHSA-859w-fc8p-96h2](https://github.com/BaaRai/ARTEX/security/advisories/GHSA-859w-fc8p-96h2), [CVE-2026-151893](https://www.cve.org/CVERecord?id=CVE-2026-151893)) | High |
| webdav | Authorization bypass: regex rules can be evaded by appending a trailing slash to a file path ([GHSA-j7rh-p853-v949](https://github.com/hacdias/webdav/security/advisories/GHSA-j7rh-p853-v949)) | High |
| SumatraPDF | Untrusted search path in DVI engine: opening a document runs `dvipdfmx.exe` from the document's folder ([GHSA-3w4j-f76f-p29f](https://github.com/sumatrapdfreader/sumatrapdf/security/advisories/GHSA-3w4j-f76f-p29f)) | High |
| Floci | CodeBuild artifact `base-directory` path traversal in `StartBuild` `buildspecOverride` publishes arbitrary host files as S3 artifacts ([GHSA-4hjc-ww34-35c4](https://github.com/floci-io/floci/security/advisories/GHSA-4hjc-ww34-35c4)) · co-finder | High |
| Appium | JVM option injection in appium-adb: keystore settings reach `keytool` as `-J` options and run code ([GHSA-m9hf-9p6g-p5f3](https://github.com/appium/appium/security/advisories/GHSA-m9hf-9p6g-p5f3)) | High |
| Pi-hole | `pihole -up` runs git as root in a path from pihole.toml: the `pihole` user can run a command as root ([GHSA-w7rx-qw93-3qff](https://github.com/pi-hole/pi-hole/security/advisories/GHSA-w7rx-qw93-3qff)) | High |
| Floci | ECS `linuxParameters.capabilities.add` is passed to Docker without the operator opt-in: a task can read and write the Docker host's files ([GHSA-cmfq-vr7g-28v7](https://github.com/floci-io/floci/security/advisories/GHSA-cmfq-vr7g-28v7)) | High |
| OpenBao | Canonicalization of path, parameters leads to controls bypasses ([GHSA-6746-jjxj-w8mv](https://github.com/openbao/openbao/security/advisories/GHSA-6746-jjxj-w8mv)) · co-reporter | High |
| Pluto.jl | Any website can run code on the computer of a Pluto user: `/sample/` skips the secret and accepts `..` ([GHSA-p226-m7xj-f8p7](https://github.com/JuliaPluto/Pluto.jl/security/advisories/GHSA-p226-m7xj-f8p7)) | High |
| aedes | One MQTT 5 CONNECT with a repeated Session Expiry Interval property crashes the broker process ([GHSA-mq65-c8w6-xmq8](https://github.com/moscajs/aedes/security/advisories/GHSA-mq65-c8w6-xmq8)) | High |
| openNAMU | Stored XSS in the namumark renderer through internal marker bytes in page text ([GHSA-p7mf-5v5p-q7x6](https://github.com/openNAMU/openNAMU/security/advisories/GHSA-p7mf-5v5p-q7x6)) | High |
| Koodo Reader | Footnote text from an EPUB is parsed with innerHTML in the reader window, reaching the electronAPI file bridge ([GHSA-p322-c297-96m6](https://github.com/koodo-reader/koodo-reader/security/advisories/GHSA-p322-c297-96m6)) | High |
| Project N.O.M.A.D. | Missing cross-site request protection and incomplete path/URL validation in the Command Center API ([GHSA-5q9p-96xw-pcv8](https://github.com/Crosstalk-Solutions/project-nomad/security/advisories/GHSA-5q9p-96xw-pcv8)) · credited as "Other" | High |
| Puma | Chunked request bodies with very small chunks allow one client to stall other connections ([GHSA-g9rf-rjhq-wqqj](https://github.com/puma/puma/security/advisories/GHSA-g9rf-rjhq-wqqj)) · co-reporter | High |
| Cronicle | Unauthenticated `authenticate` socket event without params crashes the Cronicle daemon ([GHSA-vp7v-9cwp-78ff](https://github.com/jhuckaby/Cronicle/security/advisories/GHSA-vp7v-9cwp-78ff)) | High |
| Loomio | Stored XSS in Markdown comments lets a new member become site administrator ([GHSA-23qx-fm5r-fc36](https://github.com/loomio/loomio/security/advisories/GHSA-23qx-fm5r-fc36)) | High |
| TeamPass | Stored XSS in the users list through the address saved at sign-in ([GHSA-jgjc-6wf6-9g9x](https://github.com/nilsteampassnet/TeamPass/security/advisories/GHSA-jgjc-6wf6-9g9x)) | High |
| Vale | `vale sync` can install files from a repository into its `.git` directory, so the next git command runs code ([GHSA-2rjx-pr55-38x5](https://github.com/vale-cli/vale/security/advisories/GHSA-2rjx-pr55-38x5)) | High |
| Kener | A user who could edit monitors could read and change Kener's own SQLite database through an SQL monitor ([GHSA-qwm2-wc6c-66hp](https://github.com/rajnandan1/kener/security/advisories/GHSA-qwm2-wc6c-66hp)) | High |
| Flet | Server-callback login is not tied to the browser that started it: one link signs a victim's account in to the attacker's session ([GHSA-5j96-pqw6-w79p](https://github.com/flet-dev/flet/security/advisories/GHSA-5j96-pqw6-w79p)) | High |
| STF | Stored XSS: uploaded files run as pages of STF and can take over a signed-in user's account ([GHSA-96w8-mrpq-2682](https://github.com/DeviceFarmer/stf/security/advisories/GHSA-96w8-mrpq-2682)) | High |
| code-graph-rag | A repository's .env file can run commands or send data elsewhere when cgr runs inside that repository ([GHSA-xr9q-cg2h-jj26](https://github.com/vitali87/code-graph-rag/security/advisories/GHSA-xr9q-cg2h-jj26)) · co-reporter | High |
| ServerBox | An MCP token with only the fs_read scope reads the Monitor's own memory through `/proc/self/mem`, forges an owner token and runs commands ([GHSA-3fj3-q29p-p26w](https://github.com/lollipopkit/ServerBox/security/advisories/GHSA-3fj3-q29p-p26w)) | High |
| TastyIgniter | Customer email address runs as script on the API tokens page in the admin panel: a customer can create a super user ([GHSA-6xqx-39fp-2jj3](https://github.com/tastyigniter/TastyIgniter/security/advisories/GHSA-6xqx-39fp-2jj3)) | High |

</details>

<details>
<summary><b>Medium / Low</b> (16)</summary>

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
| Hanko | Login passcode is not bound to the e-mail it was sent to: rate-limit branch lets a passcode issued for the attacker's address log in as another user ([GHSA-2f5g-rqj3-vqm2](https://github.com/teamhanko/hanko/security/advisories/GHSA-2f5g-rqj3-vqm2)) | Medium |
| FastMCP | Interactive `OAuth` client sends a pre-registered `client_secret` to the authorization server chosen by the MCP server (sibling of GHSA-vqqp-x5qm-5qp4) ([GHSA-cj55-7cfm-qvf5](https://github.com/PrefectHQ/fastmcp/security/advisories/GHSA-cj55-7cfm-qvf5)) · co-reporter | Medium |
| chzzk-discord-bot | API가 디스코드 토큰의 발급 앱을 확인하지 않아, 다른 앱에서 받은 토큰으로도 서버 알림을 조작할 수 있습니다 ([GHSA-7m62-pxr7-jpq8](https://github.com/junah201/chzzk-discord-bot/security/advisories/GHSA-7m62-pxr7-jpq8)) | Medium |
| chzzk-discord-bot | 알림 등록 API의 channel_id 형식 미검증 (다른 서버 회원 여부 판별, 구독 검사를 건너뛴 웹훅 전송 요청) ([GHSA-rmhf-9c4w-f9gf](https://github.com/junah201/chzzk-discord-bot/security/advisories/GHSA-rmhf-9c4w-f9gf)) | Medium |
| SillyTavern | Some address forms pass the private request filter ([GHSA-wvhm-pmpp-g8j8](https://github.com/SillyTavern/SillyTavern/security/advisories/GHSA-wvhm-pmpp-g8j8)) · co-reporter | Medium |
| Janus | Heap buffer overflow in `janus_ice_rtp_extension_update()`: a 16-bit length wraps for large packets, reachable through the Streaming plugin when `admin_key` is unset ([GHSA-3m8r-85fx-7q9p](https://github.com/meetecho/janus-gateway/security/advisories/GHSA-3m8r-85fx-7q9p)) | Medium |

</details>

<sub>Only published advisories are listed.</sub>

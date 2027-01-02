# Security researcher & QA engineer

I find where authorization, tenant isolation and input handling break in open source software, prove it with a reproduction, and report it privately so that it can be fixed first.

**79** published advisories · **12** Critical · **51** High · **10** CVE IDs · **80+** merged pull requests

## Selected findings

<table>
<tr><th align="left">Project</th><th align="left">Impact</th><th align="left">CVSS</th><th align="left">Advisory</th></tr>
<tr><td nowrap><b>LXD</b></td><td>LXC config injection through <code>environment.*</code> keys runs commands as host root</td><td nowrap>9.9</td><td nowrap><a href="https://github.com/canonical/lxd/security/advisories/GHSA-h48h-p7xx-x84p">GHSA-h48h-p7xx-x84p</a><br><a href="https://github.com/canonical/lxd/security/advisories/GHSA-h48h-p7xx-x84p">CVE-2026-136974</a></td></tr>
<tr><td nowrap><b>Incus</b></td><td>File transfer API lets restricted users read and write host devices</td><td nowrap>9.9</td><td nowrap><a href="https://github.com/lxc/incus/security/advisories/GHSA-xw8w-vwh3-9w5v">GHSA-xw8w-vwh3-9w5v</a><br><a href="https://www.cve.org/CVERecord?id=CVE-2026-150320">CVE-2026-150320</a></td></tr>
<tr><td nowrap><b>Quartz.NET</b></td><td>Embedded Blazor dashboard opens without its authorization policy</td><td nowrap>9.8</td><td nowrap><a href="https://github.com/quartznet/quartznet/security/advisories/GHSA-7pc6-qwwg-9qw8">GHSA-7pc6-qwwg-9qw8</a></td></tr>
<tr><td nowrap><b>Ever Gauzy</b></td><td>Cross-tenant account takeover through a self-accepted invitation · <i>co-reporter</i></td><td nowrap>9.6</td><td nowrap><a href="https://github.com/ever-co/gauzy/security/advisories/GHSA-q6p6-qfq5-3r6c">GHSA-q6p6-qfq5-3r6c</a></td></tr>
<tr><td nowrap><b>Kargo</b></td><td>Git argument injection in the promotion steps</td><td nowrap>9.4</td><td nowrap><a href="https://github.com/akuity/kargo/security/advisories/GHSA-hwg4-4w44-qvx5">GHSA-hwg4-4w44-qvx5</a></td></tr>
<tr><td nowrap><b>Appium</b></td><td>Keystore settings reach <code>keytool</code> as JVM options and run code</td><td nowrap>8.5</td><td nowrap><a href="https://github.com/appium/appium/security/advisories/GHSA-m9hf-9p6g-p5f3">GHSA-m9hf-9p6g-p5f3</a></td></tr>
</table>

## Open source

| Project | Merged work |
|:--|:--|
| [Appium](https://github.com/search?q=org%3Aappium+author%3Afizzbeom+is%3Amerged&type=pullrequests) | 60+ pull requests: unit test coverage and fixes in the server and the Android and iOS drivers |
| [DBeaver](https://github.com/dbeaver/dbeaver/pulls?q=is%3Apr+is%3Amerged+author%3Afizzbeom) | PostgreSQL and Oracle support, SQL parsing, data import and export |
| [Apache Log4j 2](https://github.com/apache/logging-log4j2/pulls?q=is%3Apr+is%3Amerged+author%3Afizzbeom) | Escaping tests for `HtmlLayout`, `GelfLayout` and `JsonUtils` |
| [Black](https://github.com/psf/black/pulls?q=is%3Apr+is%3Amerged+author%3Afizzbeom) · [Nodemailer](https://github.com/nodemailer/nodemailer/pulls?q=is%3Apr+is%3Amerged+author%3Afizzbeom) · [excelize](https://github.com/qax-os/excelize/pulls?q=is%3Apr+is%3Amerged+author%3Afizzbeom) | Formatter directives, DKIM domain encoding, a memory limit for `MUNIT` |

## All advisories

<details>
<summary><b>Critical</b> (12)</summary>

<table>
<tr><th align="left">Project</th><th align="left">Issue</th><th align="left">Advisory</th></tr>
<tr><td nowrap>SD.Next</td><td>Unauthenticated API upload into <code>venv</code> and a restart run code on the server</td><td nowrap><a href="https://github.com/vladmandic/sdnext/security/advisories/GHSA-ff7f-97wp-w6c5">GHSA-ff7f-97wp-w6c5</a></td></tr>
<tr><td nowrap>e107</td><td>Stored XSS on the Who's Online page, using two member accounts</td><td nowrap><a href="https://github.com/e107inc/e107/security/advisories/GHSA-wgxf-g65c-9884">GHSA-wgxf-g65c-9884</a></td></tr>
<tr><td nowrap>e107</td><td>Submitted news runs script in the approving administrator's browser</td><td nowrap><a href="https://github.com/e107inc/e107/security/advisories/GHSA-47gg-jxm6-fj4j">GHSA-47gg-jxm6-fj4j</a></td></tr>
<tr><td nowrap>Ever Gauzy</td><td>Cross-tenant account takeover through a self-accepted invitation · <i>co-reporter</i></td><td nowrap><a href="https://github.com/ever-co/gauzy/security/advisories/GHSA-q6p6-qfq5-3r6c">GHSA-q6p6-qfq5-3r6c</a></td></tr>
<tr><td nowrap>Quartz.NET</td><td>Embedded Blazor dashboard opens without its authorization policy</td><td nowrap><a href="https://github.com/quartznet/quartznet/security/advisories/GHSA-7pc6-qwwg-9qw8">GHSA-7pc6-qwwg-9qw8</a></td></tr>
<tr><td nowrap>Kargo</td><td>Git argument injection in the promotion steps</td><td nowrap><a href="https://github.com/akuity/kargo/security/advisories/GHSA-hwg4-4w44-qvx5">GHSA-hwg4-4w44-qvx5</a></td></tr>
<tr><td nowrap>OpenChamber</td><td>A web page can run shell commands on a server without a password · <i>co-reporter</i></td><td nowrap><a href="https://github.com/openchamber/openchamber/security/advisories/GHSA-546q-3fq7-2429">GHSA-546q-3fq7-2429</a></td></tr>
<tr><td nowrap>Livebook</td><td>Mermaid error HTML runs code when a notebook is opened · <i>co-reporter</i></td><td nowrap><a href="https://github.com/livebook-dev/livebook/security/advisories/GHSA-gwvv-j7xr-w6f7">GHSA-gwvv-j7xr-w6f7</a><br><a href="https://www.cve.org/CVERecord?id=CVE-2026-144496">CVE-2026-144496</a></td></tr>
<tr><td nowrap>Incus</td><td>File transfer API lets restricted users read and write host devices</td><td nowrap><a href="https://github.com/lxc/incus/security/advisories/GHSA-xw8w-vwh3-9w5v">GHSA-xw8w-vwh3-9w5v</a><br><a href="https://www.cve.org/CVERecord?id=CVE-2026-150320">CVE-2026-150320</a></td></tr>
<tr><td nowrap>LXD</td><td>LXC config injection through <code>environment.*</code> keys runs commands as host root</td><td nowrap><a href="https://github.com/canonical/lxd/security/advisories/GHSA-h48h-p7xx-x84p">GHSA-h48h-p7xx-x84p</a><br><a href="https://github.com/canonical/lxd/security/advisories/GHSA-h48h-p7xx-x84p">CVE-2026-136974</a></td></tr>
<tr><td nowrap>LXD</td><td>File transfer API lets restricted users read and write host devices</td><td nowrap><a href="https://github.com/canonical/lxd/security/advisories/GHSA-xhf6-9xgm-cjrc">GHSA-xhf6-9xgm-cjrc</a><br><a href="https://www.cve.org/CVERecord?id=CVE-2026-136978">CVE-2026-136978</a></td></tr>
<tr><td nowrap>LXD</td><td>Image template device nodes give restricted users the host's block devices</td><td nowrap><a href="https://github.com/canonical/lxd/security/advisories/GHSA-8gf7-9vvc-x36m">GHSA-8gf7-9vvc-x36m</a><br><a href="https://www.cve.org/CVERecord?id=CVE-2026-136972">CVE-2026-136972</a></td></tr>
</table>

</details>

<details>
<summary><b>High</b> (51)</summary>

<table>
<tr><th align="left">Project</th><th align="left">Issue</th><th align="left">Advisory</th></tr>
<tr><td nowrap>xyOps</td><td>Reflected XSS through query parameter names, no login needed</td><td nowrap><a href="https://github.com/pixlcore/xyops/security/advisories/GHSA-6cqw-qrwm-8pvh">GHSA-6cqw-qrwm-8pvh</a></td></tr>
<tr><td nowrap>SDKMAN!</td><td>Path traversal in <code>.sdkmanrc</code> versions runs code from an untrusted project · <i>co-reporter</i></td><td nowrap><a href="https://github.com/sdkman/sdkman-cli/security/advisories/GHSA-q78g-4225-w34f">GHSA-q78g-4225-w34f</a></td></tr>
<tr><td nowrap>xyOps</td><td>One WebSocket message crashes the conductor, no login needed</td><td nowrap><a href="https://github.com/pixlcore/xyops/security/advisories/GHSA-gq2c-wc8q-jqrc">GHSA-gq2c-wc8q-jqrc</a></td></tr>
<tr><td nowrap>OpenDJ</td><td>Large integer values exhaust the CPU, no login needed</td><td nowrap><a href="https://github.com/OpenIdentityPlatform/OpenDJ/security/advisories/GHSA-8gjm-vcwh-9h29">GHSA-8gjm-vcwh-9h29</a></td></tr>
<tr><td nowrap>tuios</td><td>Git 2.54+ config hooks still run in daemon checkpoints (incomplete fix)</td><td nowrap><a href="https://github.com/Gaurav-Gosain/tuios/security/advisories/GHSA-72cc-g37w-ch7x">GHSA-72cc-g37w-ch7x</a></td></tr>
<tr><td nowrap>Grav</td><td>Form plugin shows access-restricted pages to anonymous visitors</td><td nowrap><a href="https://github.com/getgrav/grav/security/advisories/GHSA-pqxr-v24f-5jcx">GHSA-pqxr-v24f-5jcx</a></td></tr>
<tr><td nowrap>TastyIgniter</td><td>Customer email address runs script on the admin's API tokens page</td><td nowrap><a href="https://github.com/tastyigniter/TastyIgniter/security/advisories/GHSA-6xqx-39fp-2jj3">GHSA-6xqx-39fp-2jj3</a></td></tr>
<tr><td nowrap>ServerBox</td><td>Read-only MCP token leads to an owner token and command execution</td><td nowrap><a href="https://github.com/lollipopkit/ServerBox/security/advisories/GHSA-3fj3-q29p-p26w">GHSA-3fj3-q29p-p26w</a></td></tr>
<tr><td nowrap>code-graph-rag</td><td>A repository's <code>.env</code> file can run commands or send data out · <i>co-reporter</i></td><td nowrap><a href="https://github.com/vitali87/code-graph-rag/security/advisories/GHSA-xr9q-cg2h-jj26">GHSA-xr9q-cg2h-jj26</a></td></tr>
<tr><td nowrap>STF</td><td>Uploaded files run as pages and can take over an account</td><td nowrap><a href="https://github.com/DeviceFarmer/stf/security/advisories/GHSA-96w8-mrpq-2682">GHSA-96w8-mrpq-2682</a></td></tr>
<tr><td nowrap>Flet</td><td>Login is not bound to the browser that started it</td><td nowrap><a href="https://github.com/flet-dev/flet/security/advisories/GHSA-5j96-pqw6-w79p">GHSA-5j96-pqw6-w79p</a></td></tr>
<tr><td nowrap>Kener</td><td>Monitor editors can read and change Kener's own database</td><td nowrap><a href="https://github.com/rajnandan1/kener/security/advisories/GHSA-qwm2-wc6c-66hp">GHSA-qwm2-wc6c-66hp</a></td></tr>
<tr><td nowrap>Vale</td><td><code>vale sync</code> can write into <code>.git</code>, so the next git command runs code</td><td nowrap><a href="https://github.com/vale-cli/vale/security/advisories/GHSA-2rjx-pr55-38x5">GHSA-2rjx-pr55-38x5</a></td></tr>
<tr><td nowrap>TeamPass</td><td>Stored XSS in the users list through the sign-in address</td><td nowrap><a href="https://github.com/nilsteampassnet/TeamPass/security/advisories/GHSA-jgjc-6wf6-9g9x">GHSA-jgjc-6wf6-9g9x</a></td></tr>
<tr><td nowrap>Loomio</td><td>Stored XSS in comments lets a new member become administrator</td><td nowrap><a href="https://github.com/loomio/loomio/security/advisories/GHSA-23qx-fm5r-fc36">GHSA-23qx-fm5r-fc36</a></td></tr>
<tr><td nowrap>Cronicle</td><td>Unauthenticated socket event crashes the daemon</td><td nowrap><a href="https://github.com/jhuckaby/Cronicle/security/advisories/GHSA-vp7v-9cwp-78ff">GHSA-vp7v-9cwp-78ff</a></td></tr>
<tr><td nowrap>Puma</td><td>Tiny request chunks let one client stall other connections · <i>co-reporter</i></td><td nowrap><a href="https://github.com/puma/puma/security/advisories/GHSA-g9rf-rjhq-wqqj">GHSA-g9rf-rjhq-wqqj</a></td></tr>
<tr><td nowrap>Project N.O.M.A.D.</td><td>Missing cross-site protection and path/URL checks in the API · <i>credited as "Other"</i></td><td nowrap><a href="https://github.com/Crosstalk-Solutions/project-nomad/security/advisories/GHSA-5q9p-96xw-pcv8">GHSA-5q9p-96xw-pcv8</a></td></tr>
<tr><td nowrap>Koodo Reader</td><td>EPUB footnotes are parsed as HTML and reach the file bridge</td><td nowrap><a href="https://github.com/koodo-reader/koodo-reader/security/advisories/GHSA-p322-c297-96m6">GHSA-p322-c297-96m6</a></td></tr>
<tr><td nowrap>openNAMU</td><td>Stored XSS through internal marker bytes in page text</td><td nowrap><a href="https://github.com/openNAMU/openNAMU/security/advisories/GHSA-p7mf-5v5p-q7x6">GHSA-p7mf-5v5p-q7x6</a></td></tr>
<tr><td nowrap>aedes</td><td>One malformed MQTT 5 CONNECT crashes the broker</td><td nowrap><a href="https://github.com/moscajs/aedes/security/advisories/GHSA-mq65-c8w6-xmq8">GHSA-mq65-c8w6-xmq8</a></td></tr>
<tr><td nowrap>Pluto.jl</td><td>Any website can run code on a Pluto user's computer</td><td nowrap><a href="https://github.com/JuliaPluto/Pluto.jl/security/advisories/GHSA-p226-m7xj-f8p7">GHSA-p226-m7xj-f8p7</a></td></tr>
<tr><td nowrap>OpenBao</td><td>Path and parameter canonicalization bypasses access controls · <i>co-reporter</i></td><td nowrap><a href="https://github.com/openbao/openbao/security/advisories/GHSA-6746-jjxj-w8mv">GHSA-6746-jjxj-w8mv</a></td></tr>
<tr><td nowrap>Floci</td><td>ECS task capabilities give access to the Docker host's files</td><td nowrap><a href="https://github.com/floci-io/floci/security/advisories/GHSA-cmfq-vr7g-28v7">GHSA-cmfq-vr7g-28v7</a></td></tr>
<tr><td nowrap>Pi-hole</td><td><code>pihole -up</code> lets the <code>pihole</code> user run a command as root</td><td nowrap><a href="https://github.com/pi-hole/pi-hole/security/advisories/GHSA-w7rx-qw93-3qff">GHSA-w7rx-qw93-3qff</a></td></tr>
<tr><td nowrap>Appium</td><td>Keystore settings reach <code>keytool</code> as JVM options and run code</td><td nowrap><a href="https://github.com/appium/appium/security/advisories/GHSA-m9hf-9p6g-p5f3">GHSA-m9hf-9p6g-p5f3</a></td></tr>
<tr><td nowrap>Floci</td><td>CodeBuild path traversal publishes host files as artifacts · <i>co-finder</i></td><td nowrap><a href="https://github.com/floci-io/floci/security/advisories/GHSA-4hjc-ww34-35c4">GHSA-4hjc-ww34-35c4</a></td></tr>
<tr><td nowrap>SumatraPDF</td><td>Opening a DVI file runs <code>dvipdfmx.exe</code> from its folder</td><td nowrap><a href="https://github.com/sumatrapdfreader/sumatrapdf/security/advisories/GHSA-3w4j-f76f-p29f">GHSA-3w4j-f76f-p29f</a></td></tr>
<tr><td nowrap>webdav</td><td>Trailing slash bypasses regex access rules</td><td nowrap><a href="https://github.com/hacdias/webdav/security/advisories/GHSA-j7rh-p853-v949">GHSA-j7rh-p853-v949</a></td></tr>
<tr><td nowrap>ARTEX</td><td>Always-allow denylist misses tools that can run arbitrary code</td><td nowrap><a href="https://github.com/BaaRai/ARTEX/security/advisories/GHSA-859w-fc8p-96h2">GHSA-859w-fc8p-96h2</a><br><a href="https://www.cve.org/CVERecord?id=CVE-2026-151893">CVE-2026-151893</a></td></tr>
<tr><td nowrap>ATLauncher</td><td>Zip Slip in the fallback archive extractor</td><td nowrap><a href="https://github.com/ATLauncher/ATLauncher/security/advisories/GHSA-9fwm-vffj-p6j2">GHSA-9fwm-vffj-p6j2</a></td></tr>
<tr><td nowrap>Feathers</td><td><code>constructor</code> key skips the operator allow-list (incomplete fix)</td><td nowrap><a href="https://github.com/feathersjs/feathers/security/advisories/GHSA-9f3h-wwvq-jvg4">GHSA-9f3h-wwvq-jvg4</a></td></tr>
<tr><td nowrap>KoboldCpp</td><td><code>.kcpps</code> config files can run commands through <code>mcpfile</code></td><td nowrap><a href="https://github.com/LostRuins/koboldcpp/security/advisories/GHSA-mrqx-68r5-45ww">GHSA-mrqx-68r5-45ww</a></td></tr>
<tr><td nowrap>MCP servers</td><td>Config-based Git hooks run a program on <code>git_status</code></td><td nowrap><a href="https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-j4hr-p3xr-v32q">GHSA-j4hr-p3xr-v32q</a></td></tr>
<tr><td nowrap>Flowsint</td><td>Cypher injection through node types and relationship labels · <i>co-reporter</i></td><td nowrap><a href="https://github.com/flowsint/flowsint/security/advisories/GHSA-g3v4-v8v4-7qx2">GHSA-g3v4-v8v4-7qx2</a></td></tr>
<tr><td nowrap>Xash3D FWGS</td><td>A server can make the client load a downloaded library</td><td nowrap><a href="https://github.com/FWGS/xash3d-fwgs/security/advisories/GHSA-w2xp-q2pj-vwq2">GHSA-w2xp-q2pj-vwq2</a></td></tr>
<tr><td nowrap>Etherpad</td><td>One malformed socket.io event stops the server, no login needed</td><td nowrap><a href="https://github.com/ether/etherpad/security/advisories/GHSA-w857-c8pw-rxp9">GHSA-w857-c8pw-rxp9</a></td></tr>
<tr><td nowrap>OctoPrint</td><td>Unsanitized input in event handlers leads to code execution · <i>co-reporter</i></td><td nowrap><a href="https://github.com/OctoPrint/OctoPrint/security/advisories/GHSA-mjp6-rj4p-85g7">GHSA-mjp6-rj4p-85g7</a></td></tr>
<tr><td nowrap>TrinityCore</td><td>Denial of service before authentication in <code>WorldSocket</code></td><td nowrap><a href="https://github.com/TrinityCore/TrinityCore/security/advisories/GHSA-f8g5-5c36-69ww">GHSA-f8g5-5c36-69ww</a></td></tr>
<tr><td nowrap>TrinityCore</td><td>Login bypass: SRP state is not bound to the account</td><td nowrap><a href="https://github.com/TrinityCore/TrinityCore/security/advisories/GHSA-3grr-v7qq-pccp">GHSA-3grr-v7qq-pccp</a></td></tr>
<tr><td nowrap>Portainer</td><td>Unversioned <code>/browse</code> path gives standard users root file access on the host · <i>co-reporter</i></td><td nowrap><a href="https://github.com/portainer/portainer/security/advisories/GHSA-26fw-3r96-m725">GHSA-26fw-3r96-m725</a></td></tr>
<tr><td nowrap>Poetry</td><td>Locked sdist is built before its hash is checked · <i>co-reporter</i></td><td nowrap><a href="https://github.com/python-poetry/poetry/security/advisories/GHSA-vqc6-rh9w-gvfc">GHSA-vqc6-rh9w-gvfc</a></td></tr>
<tr><td nowrap>ws</td><td>Memory exhaustion through unbounded automatic pongs · <i>co-reporter</i></td><td nowrap><a href="https://github.com/websockets/ws/security/advisories/GHSA-37g9-w4hg-h9qr">GHSA-37g9-w4hg-h9qr</a><br><a href="https://www.cve.org/CVERecord?id=CVE-2026-140009">CVE-2026-140009</a></td></tr>
<tr><td nowrap>actix-web</td><td>Hidden files exposed through Windows 8.3 short names · <i>co-reporter</i></td><td nowrap><a href="https://github.com/actix/actix-web/security/advisories/GHSA-8hcm-m7r7-frwc">GHSA-8hcm-m7r7-frwc</a><br><a href="https://www.cve.org/CVERecord?id=CVE-2026-134347">CVE-2026-134347</a></td></tr>
<tr><td nowrap>OpenPencil</td><td>HTML import runs same-origin script in an unsandboxed iframe · <i>co-finder</i></td><td nowrap><a href="https://github.com/open-pencil/open-pencil/security/advisories/GHSA-x4rx-8c38-9hw8">GHSA-x4rx-8c38-9hw8</a></td></tr>
<tr><td nowrap>Panel</td><td>Unauthenticated <code>/components/</code> request imports any installed module</td><td nowrap><a href="https://github.com/holoviz/panel/security/advisories/GHSA-wfhv-r23p-8x9w">GHSA-wfhv-r23p-8x9w</a></td></tr>
<tr><td nowrap>Lightdash</td><td>OpenSSL variables bypass the dbt denylist and load a native library</td><td nowrap><a href="https://github.com/lightdash/lightdash/security/advisories/GHSA-hcmm-wf8f-fx92">GHSA-hcmm-wf8f-fx92</a></td></tr>
<tr><td nowrap>Kroki</td><td>D2 <code>icon</code> reads local files and internal URLs despite SECURE mode · <i>co-reporter</i></td><td nowrap><a href="https://github.com/yuzutech/kroki/security/advisories/GHSA-w5wj-qr95-xm33">GHSA-w5wj-qr95-xm33</a></td></tr>
<tr><td nowrap>Red-DiscordBot</td><td>Path traversal in the Audio cog's local tracks</td><td nowrap><a href="https://github.com/Cog-Creators/Red-DiscordBot/security/advisories/GHSA-4c56-8939-6w48">GHSA-4c56-8939-6w48</a></td></tr>
<tr><td nowrap>Incus</td><td>Symlink in a btrfs backup reaches other projects and host files</td><td nowrap><a href="https://github.com/lxc/incus/security/advisories/GHSA-6g98-m9m8-cggj">GHSA-6g98-m9m8-cggj</a><br><a href="https://www.cve.org/CVERecord?id=CVE-2026-150322">CVE-2026-150322</a></td></tr>
<tr><td nowrap>Jupytext</td><td><code>trusted=true</code> in a paired text file runs code when a notebook is opened</td><td nowrap><a href="https://github.com/jupytext/jupytext/security/advisories/GHSA-fmxp-c3h7-rvr5">GHSA-fmxp-c3h7-rvr5</a></td></tr>
</table>

</details>

<details>
<summary><b>Medium / Low</b> (16)</summary>

<table>
<tr><th align="left">Project</th><th align="left">Issue</th><th align="left">Advisory</th></tr>
<tr><td nowrap>Janus</td><td>Heap overflow: 16-bit length wraps in RTP extension handling</td><td nowrap><a href="https://github.com/meetecho/janus-gateway/security/advisories/GHSA-3m8r-85fx-7q9p">GHSA-3m8r-85fx-7q9p</a></td></tr>
<tr><td nowrap>SillyTavern</td><td>Some address forms pass the private request filter · <i>co-reporter</i></td><td nowrap><a href="https://github.com/SillyTavern/SillyTavern/security/advisories/GHSA-wvhm-pmpp-g8j8">GHSA-wvhm-pmpp-g8j8</a></td></tr>
<tr><td nowrap>chzzk-discord-bot</td><td><code>channel_id</code> format is not validated in the alert API</td><td nowrap><a href="https://github.com/junah201/chzzk-discord-bot/security/advisories/GHSA-rmhf-9c4w-f9gf">GHSA-rmhf-9c4w-f9gf</a></td></tr>
<tr><td nowrap>chzzk-discord-bot</td><td>API accepts Discord tokens issued to other apps</td><td nowrap><a href="https://github.com/junah201/chzzk-discord-bot/security/advisories/GHSA-7m62-pxr7-jpq8">GHSA-7m62-pxr7-jpq8</a></td></tr>
<tr><td nowrap>FastMCP</td><td>OAuth client secret is sent to a server chosen by the MCP server · <i>co-reporter</i></td><td nowrap><a href="https://github.com/PrefectHQ/fastmcp/security/advisories/GHSA-cj55-7cfm-qvf5">GHSA-cj55-7cfm-qvf5</a></td></tr>
<tr><td nowrap>Hanko</td><td>Login passcode is not bound to the email it was sent to</td><td nowrap><a href="https://github.com/teamhanko/hanko/security/advisories/GHSA-2f5g-rqj3-vqm2">GHSA-2f5g-rqj3-vqm2</a></td></tr>
<tr><td nowrap>MikroORM</td><td>Non-string <code>orderBy</code> direction sorts by columns that are not allowed · Low</td><td nowrap><a href="https://github.com/mikro-orm/mikro-orm/security/advisories/GHSA-v583-45x2-v9wc">GHSA-v583-45x2-v9wc</a></td></tr>
<tr><td nowrap>excelize</td><td>MUNIT memory exhaustion and panic from a small workbook</td><td nowrap><a href="https://github.com/qax-os/excelize/security/advisories/GHSA-3gf9-fm9h-4f37">GHSA-3gf9-fm9h-4f37</a></td></tr>
<tr><td nowrap>rclone</td><td>Any web page can drive a loopback <code>--rc-no-auth</code> server · <i>co-reporter</i></td><td nowrap><a href="https://github.com/rclone/rclone/security/advisories/GHSA-2cg3-8p9w-22jx">GHSA-2cg3-8p9w-22jx</a></td></tr>
<tr><td nowrap>Panel</td><td><code>authorize_callback</code> is not enforced on the app websocket · <i>co-reporter</i></td><td nowrap><a href="https://github.com/holoviz/panel/security/advisories/GHSA-9cgh-cwhr-4rhg">GHSA-9cgh-cwhr-4rhg</a></td></tr>
<tr><td nowrap>mysql2</td><td>A rogue server can recover the client's plaintext password · <i>co-reporter</i></td><td nowrap><a href="https://github.com/sidorares/node-mysql2/security/advisories/GHSA-cc6q-ch5m-cffx">GHSA-cc6q-ch5m-cffx</a></td></tr>
<tr><td nowrap>Hono</td><td><code>validator()</code> skips some <code>Content-Type</code> formats · <i>co-reporter</i></td><td nowrap><a href="https://github.com/honojs/hono/security/advisories/GHSA-92p4-j3wq-jmqx">GHSA-92p4-j3wq-jmqx</a><br><a href="https://www.cve.org/CVERecord?id=CVE-2026-137485">CVE-2026-137485</a></td></tr>
<tr><td nowrap>Red-DiscordBot</td><td><code>timeout</code> command does not check the role hierarchy</td><td nowrap><a href="https://github.com/Cog-Creators/Red-DiscordBot/security/advisories/GHSA-m7x2-q932-3ww8">GHSA-m7x2-q932-3ww8</a></td></tr>
<tr><td nowrap>Appium</td><td>Unvalidated input reaches <code>adb shell</code> in <code>changePermissions</code></td><td nowrap><a href="https://github.com/appium/appium/security/advisories/GHSA-jhwq-mqcx-chhg">GHSA-jhwq-mqcx-chhg</a></td></tr>
<tr><td nowrap>Appium</td><td>WebSocket upgrades are accepted without an Origin check</td><td nowrap><a href="https://github.com/appium/appium/security/advisories/GHSA-x5w7-48pf-h23p">GHSA-x5w7-48pf-h23p</a></td></tr>
<tr><td nowrap>Warpgate</td><td>Stored database passwords can be sent without TLS</td><td nowrap><a href="https://github.com/warp-tech/warpgate/security/advisories/GHSA-r7rf-j762-2xxv">GHSA-r7rf-j762-2xxv</a></td></tr>
</table>

</details>

<sub>Published advisories only, including co-reported ones. Descriptions are shortened; the linked advisory has the full text.</sub>

<a href="https://cve.webcracy.ch/researcher/fizzbeom"><img src="https://cve.webcracy.ch/flair/researcher/fizzbeom.png" width="320" height="92" alt="fizzbeom on CVE Census"></a>

<sub>The card counts only CVE records whose credits name me.</sub>

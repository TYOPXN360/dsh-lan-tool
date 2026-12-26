<h1 align="center">dsh-lan-tool</h1>

<p align="center">
  <b>Password-gated LAN access for the <a href="https://github.com/deepseek-ai/deepseek-harness">DeepSeek Harness</a> Web GUI</b><br>
  Full access over the LAN · plugin-owned reverse proxy · no password on the host · phones/tablets use the official UI
</p>

<p align="center">
  <a href="README.md"><kbd>简体中文</kbd></a>
  &nbsp;
  <a href="README.en.md"><kbd><b>English</b></kbd></a>
</p>

<p align="center">
  <a href="https://www.npmjs.com/package/dsh-lan-tool"><img alt="npm version" src="https://img.shields.io/npm/v/dsh-lan-tool?style=flat-square&amp;label=npm&amp;color=cb3837"></a>
  <a href="https://www.npmjs.com/package/dsh-lan-tool"><img alt="npm downloads" src="https://img.shields.io/npm/dm/dsh-lan-tool?style=flat-square&amp;label=downloads&amp;color=2f6fed"></a>
  <a href="LICENSE"><img alt="MIT license" src="https://img.shields.io/badge/license-MIT-2ea44f?style=flat-square"></a>
  <a href="https://github.com/deepseek-ai/deepseek-harness"><img alt="DSH 0.4.0-alpha.1" src="https://img.shields.io/badge/DSH-0.4.0--alpha.1-4c8dff?style=flat-square"></a>
  <a href="https://github.com/MrMu666/dsh-lan-tool/releases"><img alt="GitHub release" src="https://img.shields.io/github/v/release/MrMu666/dsh-lan-tool?style=flat-square&amp;label=release&amp;color=8957e5"></a>
  <a href="https://github.com/MrMu666/dsh-lan-tool/stargazers"><img alt="GitHub stars" src="https://img.shields.io/github/stars/MrMu666/dsh-lan-tool?style=flat-square&amp;label=stars&amp;color=e3b341"></a>
</p>

---

> ⚠️ **Version requirement**: `1.10.0` supports DSH **0.4.0-alpha.1** (`engines.dsh` keeps the 0.2.3/0.3 ranges and adds `^0.4.0-alpha.1`). After every plugin install, plugin upgrade, or DSH upgrade the LAN switch starts **off**, and turning it on runs a compatibility self-check: it opens only when that check passes, otherwise it stays closed and says why.

Open the same DeepSeek Harness from a phone, tablet, or another computer on your LAN: sign in on the official login page with the **LAN access password**, or with the official Token/device pairing; the host machine itself needs none.

<div align="center">

![LAN password settings](docs/局域网口令设置.png)

</div>

## Install

1. Open the DSH sidebar **Plugins** page and install the package **`dsh-lan-tool`**;
2. **Fully quit the desktop app and reopen it** (the node half is loaded once per app run);
3. Open Settings → General → "LAN access", **set a password** (at least 4 characters), then turn the switch on.

> A brand-new release may be held back by pnpm's 24-hour window; install the version explicitly, e.g. `dsh-lan-tool@1.10.0`.
>
> Pairs well with [DSH-Launcher](https://github.com/MrMu666/DSH-Launcher) and [dsh-app](https://github.com/MrMu666/dsh-app).

## Usage

- Once enabled, the settings card lists the available LAN URLs; open `http://<host-ip>:<port>` on a LAN device and choose "Access password" on the login page; the official Token and device pairing remain available.
- DSH picks a port on every start, so the **port may change**. To pin it, enter a "LAN port" (1024–65535) in the card and press "Apply port".
- Phones/tablets use the official narrow layout — no extra setup needed.
- The card's **"Mobile UI adaptation"** switch only affects this plugin's own login/password surface (16px inputs and larger touch targets); turning it off restores desktop sizing. It never touches DSH's official layout and is independent of the LAN switch. LAN devices may change it too.
- Windows may ask once about firewall access on first enable; click Allow. The card picks the OS rule up automatically.

## What LAN devices can do

| Capability | LAN device |
|---|---|
| Chat, model & work-mode switching, workspaces/sessions, history, tasks, approvals, terminal | ✅ available |
| Settings / permission presets / credentials / preset management | ⚠️ password sign-in is treated as owner (trusted LAN only; the official UI may still hide some loopback-only entries) |
| Workspace directory picker | ✅ provided by DSH or another plugin (this plugin no longer shadows it) |

## Security

- **The LAN password is a registered official AuthenticationProvider**: LAN devices authenticate with the password or the official Token/pairing flows; requests from the host machine are always admitted.
- A LAN user with the password is treated as **owner** and can read and write all of this DSH's data — use a strong password and **only enable this on trusted networks**; turn it off on public networks.
- The plugin listens only on this machine's current LAN interface addresses (never a wildcard); turning the switch off stops the listener immediately.

## FAQ

- **No card in Settings after a DSH upgrade / `/dsh-lan/status` answers 404**: an upgrade only updates the dependency, it does not re-add `dsh.profile.bundles`. After installing the new version, re-enable it on the Plugins page, then fully quit and reopen.
- **No card after a reinstall**: the profile patch may still carry the stale rows below — delete them, save, and refresh the page:
  ```yaml
  - id: dsh-lan-tool
    disabled: true
  ```
- **Windows install fails with `EPERM ... rename '...package.json.<random>' -> '...package.json'`**: the plugin package is fine; pnpm's atomic replacement of the profile manifest was briefly blocked by a third-party security product's real-time protection (Huorong on the machine tested on 2026-11-16). Add `%USERPROFILE%\.dsh\profiles` to that product's trusted/excluded directories, or temporarily disable real-time protection and retry; if it still fails, fully quit the desktop app and install with `dsh plugin --profile desktop add dsh-lan-tool@1.10.0`, then restore protection. Do not hand-edit the profile `package.json`, and do not patch pnpm for this.
- **Phone shows `dsh web authentication required…`**: the URL carries a stale `?token=`. Use the clean address from the card, or return to the login page and use the access password/device pairing.
- **A LAN page keeps saying "reconnecting"**: DSH changed its port. Refresh the page, or pin the LAN port in the card.

## Uninstall

Remove it on the Plugins page. The LAN listener closes immediately; firewall rules and patch leftovers are cleaned up about 8 seconds later. To remove the password as well, delete `%USERPROFILE%\.dsh\dsh-lan.json`.

## License

Released under the [MIT License](LICENSE) (Copyright © 2026 MrMu666).

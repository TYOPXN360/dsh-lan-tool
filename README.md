<h1 align="center">dsh-lan-tool</h1>

<p align="center">
  <b><a href="https://github.com/deepseek-ai/deepseek-harness">DeepSeek Harness</a> Web GUI 的局域网访问插件</b><br>
  带口令的全功能版 · 插件内置反向代理 · 主机免口令 · 手机/平板直接用官方界面
</p>

<p align="center">
  <a href="README.md"><kbd><b>简体中文</b></kbd></a>
  &nbsp;
  <a href="README.en.md"><kbd>English</kbd></a>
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

> ⚠️ **版本要求**：`1.10.0` 支持 DSH **0.4.0-alpha.1**（`engines.dsh` 保留 0.2.3/0.3 范围并加入 `^0.4.0-alpha.1`）。每次安装/升级插件或升级 DSH 后，局域网开关都会**自动关闭**，重新开启时做一次兼容性自检——自检通过才会打开，失败则保持关闭并说明原因。

让手机、平板或另一台电脑通过局域网打开同一份 DeepSeek Harness：在官方登录页使用**访问口令**，或使用官方 Token/设备配对登录；主机自己打开**不需要口令**。

<div align="center">

![局域网口令设置](docs/局域网口令设置.png)

</div>

## 安装

1. 在 DSH 侧栏 **Plugins** 页输入包名 **`dsh-lan-tool`** 安装；
2. **完全退出桌面版，再重新打开**（node 半边只在启动时载入）；
3. 打开 设置 → General →「局域网访问」，**先设置访问口令**（至少 4 位），再打开开关。

> 刚发布的版本可能被 pnpm 的 24 小时窗口挡回旧版；此时在 Plugins 页显式写版本，例如 `dsh-lan-tool@1.10.0`。
>
> 也可以配合 [DSH-Launcher](https://github.com/MrMu666/DSH-Launcher) 与 [dsh-app](https://github.com/MrMu666/dsh-app) 使用。

## 使用

- 开关打开后，设置卡片会列出可用的局域网地址；局域网设备打开 `http://<本机IP>:<端口>`，在登录页选择「访问口令」输入口令即可；官方 Token 与设备配对仍可使用。
- 端口由 DSH 每次启动时分配，**可能变化**。想固定：在卡片里填「局域网端口」（1024–65535）并点「应用端口」。
- 手机/平板直接使用官方窄屏界面，无需额外设置。
- 卡片里的 **「移动端 UI 适配」** 只控制本插件自己的登录/口令界面（输入框 16px、触控目标放大）：关闭后恢复桌面尺寸，不影响 DSH 官方布局，也与「局域网访问」开关互不影响；局域网设备也可以改这一项。
- Windows 首次开启可能弹一次防火墙询问，点「允许」即可；卡片会自动识别系统规则。

## 局域网设备能做什么

| 能力 | 局域网设备 |
|---|---|
| 聊天、模型与工作模式切换、工作区/会话、历史、任务、审批、终端 | ✅ 可用 |
| 设置 / 权限预设 / 凭据 / 预设管理页面 | ⚠️ 口令登录按 owner 处理（仅限可信网络；官方页面可能仍隐藏部分仅回环入口） |
| 工作区目录选择 | ✅ 由 DSH 官方或其他插件提供（本插件不再接管目录选择器） |

## 安全

- **访问口令已接入官方 AuthenticationProvider**：局域网设备通过口令或官方 Token/配对认证；主机自己的请求始终放行。
- 持有口令的局域网用户按 **owner** 处理，可以读写该 DSH 的全部数据；请设置强口令，并**只在可信网络开启**，公共网络请关闭开关。
- 插件只监听本机当前的局域网接口地址（不使用通配地址）；关闭开关会立即停止对外监听。

## 常见问题

- **升级 DSH 后设置页没有卡片 / `/dsh-lan/status` 404**：升级只会更新依赖，不会重新加入 `dsh.profile.bundles`。装好新版后在 Plugins 页重新启用，再完全退出重启。
- **重装后没有卡片**：profile 补丁可能残留下面两行，删掉并保存后刷新页面：
  ```yaml
  - id: dsh-lan-tool
    disabled: true
  ```
- **Windows 安装时出现 `EPERM ... rename '...package.json.<随机数>' -> '...package.json'`**：这不是插件包损坏，而是 pnpm 原子替换 profile 清单时，文件被第三方安全软件的实时防护短暂锁住（本机 2026-11-16 实测为火绒安全软件）。把 `%USERPROFILE%\.dsh\profiles` 加入该安全软件的信任/排除目录，或临时关闭实时防护后重试；仍失败就完全退出桌面版，再用 `dsh plugin --profile desktop add dsh-lan-tool@1.10.0` 安装，装完恢复防护。不要手动改 profile 的 `package.json`，也不要为此给 pnpm 打补丁。
- **手机打开显示 `dsh web authentication required…`**：地址里带了过期的 `?token=`。用卡片里的干净地址，或回到登录页使用访问口令/设备配对。
- **局域网页面一直“重新连接中”**：DSH 换了端口。刷新页面，或在卡片里固定局域网端口。

## 卸载

在 Plugins 页移除即可。局域网监听会立即关闭；防火墙规则与补丁残留约 8 秒后清理。若要一并清除口令，删除 `%USERPROFILE%\.dsh\dsh-lan.json`。

## 许可证

[MIT 许可证](LICENSE)（Copyright © 2026 MrMu666）

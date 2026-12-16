# Site Status · 站点状态

[Metrix.Bar](https://metrix.bar/) 菜单栏站点状态看板：你的网站还活着吗，响应快不快？最多监控 100 个网站，菜单栏一眼看在线数，面板列每个站的 HTTP 状态码和本机直测延迟。检测从你的电脑直接发起，不经过第三方 API，内网 IP 也能测。

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="previews/preview-dark.png">
  <img alt="站点状态面板预览" src="previews/preview-light.png" width="424">
</picture>

## 功能

- 菜单栏显示「站点 4/4」这样的在线数；有站点异常时托盘标红提醒，悬停提示显示异常个数。
- 面板逐个列出站点：状态点（绿=正常、红=异常、灰=等待检测）、HTTP 状态码（读得到时；读不到显示「可达」）、本机直测延迟，右侧大字显示延迟。检测失败写明原因（超时/连接失败/状态码异常），保留上次结果标注。
- 检测间隔可选：面板里选手动、1、5、15 或 30 分钟（默认 5 分钟）；点面板右上角「刷新」或托盘菜单「立即检测」可马上测。

## 安装

收录后从 [Awesome.Metrix.Bar](https://awesome.metrix.bar/) 安装，或下载本仓库的 `site-status.bar`（[Releases](https://github.com/qazxue1051289/site-status-bar/releases)）双击用 Metrix.Bar 打开。无需账号和 Key。

## 设置

- **添加站点**：面板点「+ 添加站点」，填名字（可空，默认用域名）和网址。网址可只填域名，如 `example.com`，自动补 `https://`；内网 IP 如 `192.168.1.1:8080` 自动补 `http://`；也可以填完整 URL。添加时 Metrix.Bar 会弹窗请你授权访问该站点，请点允许；误点取消的话编辑该站点再保存即可重新授权。多数网站不开放跨域读状态码，这类站点显示「可达」属正常。最多 **100 个**站点（防误填上限，本机直测无额度成本），重复网址会被拒绝。
- **删除站点**：每行右侧点「删除」。
- **示例数据**：自带 4 个示例站点（Example 示例 example.com、GitHub github.com、百度 baidu.com、Wikipedia en.wikipedia.org），行尾标有「示例」，可点「清空示例」一键清掉换成自己的。旧版本已存的示例不会被强制替换，升级后仍在列表里，可清空示例或逐个删除；其域名不再预声明，检测前编辑保存一次重新授权，或直接清掉。
- **CSV 导入导出**：面板底部「导出 CSV」把站点列表存成 CSV（名字,网址）备份；「导入 CSV」批量添加，容错解析（BOM/引号/CRLF/中英表头/无表头）、自动去重、坏行跳过。导入的站点未授权时编辑保存即可逐个授权。
- **数据存储**：站点列表和最近一次检测结果只存在本机看板存储（localStorage）里，不上传到任何服务器。

## 数据源与权限

- **数据源**：本机直测。检测从你的电脑直接发 HTTP 请求到目标站点，不经过任何第三方服务器或 API；延迟是本地网络真实值，可测内网 IP。不用 Key、不用账号。
- **权限**：`.bar` 只预声明 4 个示例站域名（example.com、github.com、baidu.com、en.wikipedia.org，百度另含 www.baidu.com 跳转域名）；添加自己的站点时经 `$metrix.permissions.request` 弹窗授权该站点（每个一次，可在隐私设置撤销）。检测请求只发往你添加的站点；CSV 导入导出只读写你在对话框里选的文件，不读系统信息。

## 刷新与菜单栏规则

- 自动刷新：间隔可选手动 / 1 / 5 / 15 / 30 分钟（默认 **5 分钟**，存本机），站点并行检测；选手动则只在点「刷新」/「立即检测」时测。面板标题旁显示最近一次更新时间。
- 菜单栏：`站点 在线数/总数`，如「站点 4/4」；还没添加站点时显示「站点状态」。任一站点异常（状态码不在 200–399，或请求失败）时托盘标红，悬停提示写明异常个数。
- 托盘菜单：「立即检测」+ 当前站点总数。

## 注意事项

- 这是 HTTP 测活，不是 ICMP ping；只测 HTTP(S) 服务通不通。
- 延迟含 DNS+连接+首字节，是本地视角；本机拿不到 TLS 版本，已去掉该字段。
- 站点若按 IP/地区拦截你的网络，显示异常属真实情况。

## 许可

MIT

---

**v1.0.11**：站点上限 8 改为 100（防误填，本机直测无额度成本）；新增 CSV 导入导出（容错解析、去重、坏行跳过）；列表可滚动。

**v1.0.10**：图标改命名图标 ri:pulse-line、窗口改 frameless（悬停置顶/关闭，同 Speedtest）。

**v1.0.9**：添加/编辑按钮加大并显示「添加并授权 / 保存并授权」文字（此前 ButtonBase 只传 label 无子节点，按钮是无字蓝胶囊）；取消改按钮样式；行内编辑/删除触区加大；图标改 48 全幅纯色，任务栏/窗口图标正常显示。

**v1.0.8**：窗口模式声明补齐（置顶/关闭按钮）；授权改原生按钮同步调用。

**v1.0.7**：示例站点换通用站点（Example 示例、GitHub、百度、Wikipedia），权限预声明同步更换；旧版本已存示例不强制迁移。

**v1.0.6**：检测间隔可选（手动/1/5/15/30 分钟，默认 5 分钟）；新图标（蓝底白脉冲）；面板标题旁显示图标，「刷新」按钮加大。

**v1.0.5**：修复新加站点全显示连接失败：授权请求改同步调用（此前先 await 探测丢了用户激活，弹窗没触发）、同时授权 www/裸域（跳转需逐跳授权）、跨域读不到状态码时降级「可达」不再误报失败；网址少后缀时明确提示。

**v1.0.4**：改本机直测，不再依赖第三方 API；支持内网 IP/带端口地址，添加站点时弹窗授权；失败原因明确（超时/连接失败/状态码异常）；示例可一键清空；去掉 TLS 字段。

**v1.0.3**：每行可「编辑」改名字/网址，删除需确认；8 个站点并行检测；检测失败保留上次结果并标注；面板改 solid 材质。

## English

A [Metrix.Bar](https://metrix.bar/) menu-bar dashboard that watches your websites: are they up, and how fast do they answer from your computer? Checks run directly from your machine — no third-party API — so LAN addresses work too. Monitor up to 100 sites, with the up-count always visible in the menu bar.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="previews/preview-dark.png">
  <img alt="Site Status panel preview" src="previews/preview-light.png" width="424">
</picture>

### Features

- Menu bar shows the up-count at a glance, e.g. `站点 4/4`, and warns when a site is down; the tooltip says how many are failing.
- Panel lists each site with a status dot (green = up, red = down, gray = waiting), HTTP status code (when readable; otherwise 可达/reachable) and locally measured latency. Failures state the reason (timeout / connection failed / bad status) and keep the last good result, marked as such.
- Selectable check interval (manual / 1 / 5 / 15 / 30 minutes, default 5); tap 刷新 in the panel or 立即检测 in the tray menu to check now.

### Install

Install from [Awesome.Metrix.Bar](https://awesome.metrix.bar/) once listed, or download `site-status.bar` from this repository's [Releases](https://github.com/qazxue1051289/site-status-bar/releases) and open it with Metrix.Bar. No key, no account.

### Setup

- **Add a site**: tap "+ 添加站点" in the panel and enter a name (optional, defaults to the hostname) and a URL. A bare domain like `example.com` gets `https://`; a LAN address like `192.168.1.1:8080` gets `http://`; full URLs work too. Metrix.Bar prompts you to grant access to that site — allow it; if you cancelled, edit the site and save again to re-authorize. Most sites do not expose their status code cross-origin, so showing reachable is normal. Up to **100 sites** (a sanity cap only — local checks cost no quota); duplicates are rejected.
- **Remove a site**: tap 删除 on its row.
- **Sample data**: ships with four example sites (Example 示例 example.com, GitHub github.com, 百度 baidu.com, Wikipedia en.wikipedia.org) marked 示例 — clear them in one tap (清空示例) and add your own. Samples stored by older versions are not force-replaced on upgrade; clear or delete them yourself. Their origins are no longer pre-declared, so edit-and-save once to re-authorize before checking, or just clear them.
- **CSV import/export**: 导出 CSV in the panel footer saves your list as CSV (name,url) for backup; 导入 CSV adds sites in bulk with tolerant parsing (BOM/quotes/CRLF/Chinese or English headers/headerless), de-duplication and bad-row skipping. Imported sites that are not yet authorized can be granted one by one via edit + save.
- **Storage**: your site list and the latest results live only in the dashboard's local storage, never uploaded.

### Data source & permissions

- **Data source**: direct local checks. Your computer sends an HTTP request straight to each site, with no third-party server or API in between; latency is your local network's real value and LAN IPs work. No key or account.
- **Permissions**: the `.bar` pre-declares only the four sample origins (example.com, github.com, baidu.com, en.wikipedia.org, plus www.baidu.com as Baidu's redirect target); your own sites are granted per site via `$metrix.permissions.request` (revocable in Privacy settings). Check requests go only to sites you added. CSV import/export only reads/writes the file you pick in the dialog; no system access.

### Refresh & menu-bar rules

- Auto-refresh on a selectable interval — manual / 1 / 5 / 15 / 30 minutes (default **5 minutes**, stored locally) — checking sites in parallel; manual means checks run only when you tap 刷新 / 立即检测. The panel header shows the last update time.
- Menu bar: `站点 up/total`, e.g. `站点 4/4` (or `站点状态` before you add any site). Any site failing (status outside 200–399, or request error) turns the tray warning on, with the failing count in the tooltip.
- Tray menu: 立即检测 (check now) plus the current site count.

### Notes

- This is an HTTP check, not ICMP ping; it tests HTTP(S) services only.
- Latency covers DNS + connect + first byte from your machine; TLS version is not available locally and has been removed.
- If a site blocks your network by IP/region, showing down is accurate.

### License

MIT

- **1.0.8**：添加/保存改原生按钮，授权弹窗可正常弹出；面板图标改图片渲染，窗口图标补尺寸

**v1.0.10**：图标改命名图标 ri:pulse-line、窗口改 frameless（悬停置顶/关闭，同 Speedtest）。

- **1.0.11** — Site cap raised from 8 to 100 (sanity cap only); CSV import/export added (tolerant parsing, de-duplication, bad rows skipped); list scrolls.
- **1.0.10** — Named ri:pulse-line icon and frameless window (hover pin/close, like Speedtest).

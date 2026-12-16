# Site Status · 站点状态

[Metrix.Bar](https://metrix.bar/) 菜单栏站点状态看板：你的网站还活着吗，响应快不快？最多监控 8 个网站，菜单栏一眼看在线数，面板列每个站的 HTTP 状态码和响应时间（TTFB）。

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="previews/preview-dark.png">
  <img alt="站点状态面板预览" src="previews/preview-light.png" width="424">
</picture>

## 功能

- 菜单栏显示「站点 4/4」这样的在线数；有站点异常时托盘标红提醒，悬停提示显示异常个数。
- 面板逐个列出站点：状态点（绿=正常、红=异常、灰=等待检测）、HTTP 状态码、TTFB（首字节时间，毫秒）、TLS 版本，右侧大字显示 TTFB。
- 每 5 分钟自动检测一次；点面板右上角「刷新」或托盘菜单「立即检测」可马上测。

## 安装

收录后从 [Awesome.Metrix.Bar](https://awesome.metrix.bar/) 安装，或下载本仓库的 `site-status.bar`（[Releases](https://github.com/qazxue1051289/site-status-bar/releases)）双击用 Metrix.Bar 打开。无需账号和 Key。

## 设置

- **添加站点**：面板点「+ 添加站点」，填名字（可空，默认用域名）和网址。网址可只填域名，如 `example.com`，会自动补 `https://`；也可以填完整 URL，如 `https://example.com/blog`。最多 **8 个**站点，重复网址会被拒绝。
- **删除站点**：每行右侧点「删除」。
- **示例数据**：自带 4 个示例站点（asicordx 主站、开发者工具、在线工具箱、English tools），行尾标有「示例」，删掉换成自己的即可。
- **数据存储**：站点列表和最近一次检测结果只存在本机看板存储（localStorage）里，不上传到任何服务器。

## 数据源与权限

- **数据源**：检测经免费公开的 [asicordx.com 开发者 API](https://asicordx.com/dev/api.html) `GET /api/dev/ttfb?url=…` 发起，由法兰克福节点实际请求你的站点，返回状态码、TTFB 和 TLS 版本。不用 Key、不用账号。
- **权限**：`.bar` 只声明一个网络权限 `https://asicordx.com`，检测请求只发往这个域名；除此之外不访问文件、不读系统信息。

## 刷新与菜单栏规则

- 自动刷新：每 **5 分钟**一轮，逐个站点依次检测；面板标题旁显示最近一次更新时间。
- 菜单栏：`站点 在线数/总数`，如「站点 4/4」；还没添加站点时显示「站点状态」。任一站点异常（状态码不在 200–399，或请求失败）时托盘标红，悬停提示写明异常个数。
- 托盘菜单：「立即检测」+ 当前站点总数。

## 注意事项

- TTFB 是从法兰克福测的，反映服务器/CDN 的响应速度，不是你的本地网络；离法兰克福远的站点数值会偏高，属正常。
- 屏蔽检测节点（法兰克福出口 IP）的站点可能显示异常，即使你本地能正常打开。
- 公开 API 有免费额度限制；8 个站点每 5 分钟一次，远在额度内。手动狂点刷新可能被限流，稍等即可。

## 许可

MIT

---

**v1.0.3**：每行可「编辑」改名字/网址，删除需确认；8 个站点并行检测；检测失败保留上次结果并标注；面板改 solid 材质。

## English

A [Metrix.Bar](https://metrix.bar/) menu-bar dashboard that watches your websites: are they up, what HTTP status do they return, and how fast do they answer (TTFB)? Monitor up to 8 sites, with the up-count always visible in the menu bar.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="previews/preview-dark.png">
  <img alt="Site Status panel preview" src="previews/preview-light.png" width="424">
</picture>

### Features

- Menu bar shows the up-count at a glance, e.g. `站点 4/4`, and warns when a site is down; the tooltip says how many are failing.
- Panel lists each site with a status dot (green = up, red = down, gray = waiting), HTTP status code, TTFB in milliseconds and TLS version.
- Checks every 5 minutes; tap 刷新 in the panel or 立即检测 in the tray menu to check now.

### Install

Install from [Awesome.Metrix.Bar](https://awesome.metrix.bar/) once listed, or download `site-status.bar` from this repository's [Releases](https://github.com/qazxue1051289/site-status-bar/releases) and open it with Metrix.Bar. No key, no account.

### Setup

- **Add a site**: tap "+ 添加站点" in the panel and enter a name (optional, defaults to the hostname) and a URL. A bare domain like `example.com` works (`https://` is added for you), as does a full URL like `https://example.com/blog`. Up to **8 sites**; duplicates are rejected.
- **Remove a site**: tap 删除 on its row.
- **Sample data**: ships with four example sites (asicordx 主站, 开发者工具, 在线工具箱, English tools) marked 示例 — delete them and add your own.
- **Storage**: your site list and the latest results live only in the dashboard's local storage, never uploaded.

### Data source & permissions

- **Data source**: checks run through the free public [asicordx.com developer API](https://asicordx.com/dev/api.html) (`GET /api/dev/ttfb?url=…`), measured from a Frankfurt node that actually requests your site and returns the status code, TTFB and TLS version. No key or account.
- **Permissions**: the `.bar` declares a single network permission, `https://asicordx.com`; check requests go only to that origin. No file or system access.

### Refresh & menu-bar rules

- Auto-refresh every **5 minutes**, checking sites one by one; the panel header shows the last update time.
- Menu bar: `站点 up/total`, e.g. `站点 4/4` (or `站点状态` before you add any site). Any site failing (status outside 200–399, or request error) turns the tray warning on, with the failing count in the tooltip.
- Tray menu: 立即检测 (check now) plus the current site count.

### Notes

- TTFB is measured from Frankfurt, so it reflects server/CDN response, not your local network; sites far from Frankfurt will read higher.
- A site that blocks the checker may show as down even when it loads for you.
- The public API is rate-limited; 8 sites every 5 minutes stays well inside the free quota. Hammering manual refresh may hit the limit briefly.

### License

MIT

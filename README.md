# Site Status · 站点状态

## 中文

菜单栏站点状态：最多监控 8 个网站，菜单栏显示「站点 4/4」，面板列每个站的在线状态、HTTP 状态码和响应时间（TTFB），每 5 分钟经 asicordx.com 免费 API 从法兰克福节点检测。站点列表只存本机。

**用法**：下载 `site-status.bar` 双击安装，或在 Awesome.Metrix.Bar 里安装。无需账号和 Key。自带四个示例站点，删掉换成自己的即可。

## English

A [Metrix.Bar](https://metrix.bar/) menu-bar dashboard that watches your
websites: are they up, what HTTP status do they return, and how fast do
they answer (TTFB)?

- Menu bar shows `站点 4/4` at a glance and warns when a site is down.
- Panel lists up to 8 sites with status dot, HTTP code and TTFB.
- Checks run every 5 minutes through the free public
  [asicordx.com developer API](https://asicordx.com/dev/api.html)
  (`GET /api/dev/ttfb`), measured from a Frankfurt node. No key, no account.
- Your site list is stored only in the dashboard's local storage.
- Ships with four example sites — delete them and add your own.

## Notes

- TTFB reflects server/CDN response from Frankfurt, not your local network.
- A site that blocks the checker may show as down even when it loads for you.
- The public API is rate-limited; 8 sites every 5 minutes stays well
  inside the free quota.

## License

MIT

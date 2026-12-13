# Site Status · 站点状态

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

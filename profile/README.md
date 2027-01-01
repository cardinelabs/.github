<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/cardinelabs/.github/main/assets/firma-arancio-su-scuro.png">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/cardinelabs/.github/main/assets/firma-arancio-su-chiaro.png">
  <img src="https://raw.githubusercontent.com/cardinelabs/.github/main/assets/firma-arancio-su-chiaro.png" alt="Cardine Labs" width="360">
</picture>

# Websites break between one visit and the next

A plugin changes a shop's URLs. Somebody adds a newsletter tool, and the SPF record goes over its limit of ten DNS lookups. Nobody tells the person who looks after the site.

We make checks for people who look after many websites. [Results, prices and ready examples](https://cardinelabs.github.io/).

| Check | What you give | What you get |
|---|---|---|
| [Redirects after a move](https://apify.com/cardine-labs/url-status-redirect-checker) | Old and new addresses, or a Shopify CSV, a WordPress plugin export, a Netlify `_redirects` file, Apache `Redirect` lines | Every old address followed to the page where it ends, compared with the one you wanted |
| [What is broken on a site](https://apify.com/cardine-labs/seo-site-auditor) | The home page | Broken links, missing titles, noindex and more. A to-do list with one line per cause, and new faults marked from the second run |
| [Domains and email](https://apify.com/cardine-labs/domain-email-dns-audit) | A list of domains | SPF, DMARC, DKIM, expiry dates, certificates, and what changed since the last run |

The same three checks work inside Claude, Cursor, VS Code and other assistants: [web-tools-mcp](https://github.com/cardinelabs/web-tools-mcp).

A fault is marked as fixed only when the pages that had it were read again, or are gone.

## Free
- [Check 50 domains for broken SPF and DMARC records](https://cardinelabs.github.io/domain-check/), in the browser.
- [We read the SPF records of 36,580 domains. 1,492 stop before the end.](https://cardinelabs.github.io/domain-check/broken-spf-records/)
- [A small website that we broke on purpose](https://github.com/cardinelabs/faulty-site), to test crawlers and link checkers.
- [fs-sandbox-mcp](https://github.com/cardinelabs/fs-sandbox-mcp), a filesystem server for MCP with a policy file, an audit log, dry runs and undo.

Other tools, for prices, feeds, documents and more: [apify.com/cardine-labs](https://apify.com/cardine-labs).

If a result looks wrong, or your file is not read, open an issue on the page of the tool, or write to daledomail@gmail.com.

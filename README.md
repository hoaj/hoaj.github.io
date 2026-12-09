# hoaj.io

The landing page at https://hoaj.io: hoaj's sites and the [agent marketplace](https://github.com/hoaj/agent-marketplace).

GitHub Pages serves this repo at `hoaj.io` (see `CNAME`). Because this is the user site, project pages follow it: `hoaj.github.io/agent-marketplace/` is served at `hoaj.io/agent-marketplace/`.

## Domains

DNS for `hoaj.io` is at One.com (registrar and nameservers).

| Name | Record | Points to |
| --- | --- | --- |
| `hoaj.io` | A / AAAA | GitHub Pages |
| `www.hoaj.io` | CNAME | `hoaj.github.io` |
| `boligher.hoaj.io` | CNAME + TXT `_railway-verify.boligher` | Railway, project `boligher`, service `web` |
| `cph-events.hoaj.io` | CNAME + TXT `_railway-verify.cph-events` | Railway, project `cph-activities`, service `cph-activities` |

To add a site: `railway domain <name>.hoaj.io --service <service>` prints the CNAME and TXT records; add both in One.com's DNS panel for `hoaj.io`, then add a card to `index.html`.

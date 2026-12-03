# Eigene Domain für die TonFluss-Seite

Stand 03.12.2026. Die Seite läuft unter https://changenowai-dot.github.io/tonfluss/ (GitHub Pages, Repo `changenowai-dot/tonfluss`).

## Freie Domains (geprüft 03.12.2026 per RDAP)
- **tonfluss.com – frei (Empfehlung)**
- tonfluss.app, tonfluss.io, tonfluss.net, tonfluss.eu – frei
- tonfluss.de – **vergeben** (seit 2021, fremder Inhaber)

## 1. Domain kaufen (nur du, wegen Zahlung)
Bei einem Anbieter deiner Wahl, z. B. Cloudflare Registrar, Namecheap, IONOS oder INWX. tonfluss.com kostet dort etwa 10–15 € pro Jahr.

## 2. DNS-Einträge beim Anbieter setzen
| Typ | Name | Wert |
|---|---|---|
| A | @ | 185.199.108.153 |
| A | @ | 185.199.109.153 |
| A | @ | 185.199.110.153 |
| A | @ | 185.199.111.153 |
| CNAME | www | changenowai-dot.github.io |

## 3. In GitHub eintragen (macht Claude)
```
gh api -X PUT repos/changenowai-dot/tonfluss/pages -f cname=tonfluss.com
gh api -X PUT repos/changenowai-dot/tonfluss/pages -F https_enforced=true
```
Danach dauert es bis zu 24 Stunden, bis das HTTPS-Zertifikat aktiv ist.

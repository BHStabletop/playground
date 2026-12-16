# Eigene Domain anbinden und live schalten: Playground

**Status: offen** – die Domain steht noch nicht fest. Bis dahin läuft die Seite unter
https://playground-2eu.pages.dev.

## Teil A – Cloudflare Pages

1. Cloudflare-Dashboard → Workers & Pages → Projekt **`playground`**
2. Tab **Custom domains** → **Set up a custom domain**
3. `www.<domain>` eingeben → Continue
4. Cloudflare zeigt als CNAME-Ziel: **`playground-2eu.pages.dev`**
   (SSL stellt Cloudflare automatisch aus, sobald der DNS-Eintrag steht.)

## Teil B – DNS beim Domain-Anbieter

Vorgehen wie bei Heart&Soul (siehe `HeartandSoul/CUSTOM_DOMAIN_SETUP.md`): DNS bleibt beim Anbieter,
damit E-Mail (MX-Einträge) unberührt bleibt.

| Typ | Name/Host | Ziel/Wert |
|-----|-----------|-----------|
| CNAME | `www` | `playground-2eu.pages.dev` |

Dazu eine **301-Weiterleitung** der nackten Domain `<domain>` auf `https://www.<domain>`.

> ⚠️ MX-Einträge und andere bestehende Einträge NICHT anfassen.

## Teil C – Code auf die neue Domain umstellen

1. `astro.config.mjs` → `site: 'https://www.<domain>'`
   (steuert canonical, hreflang, Open-Graph-Bilder und die automatisch erzeugte `sitemap.xml`)
2. `public/robots.txt` → Zeile `Sitemap:` auf `https://www.<domain>/sitemap.xml` ändern
3. Committen und auf `main` pushen → Cloudflare deployt automatisch.

## Teil D – Prüfen

```bash
dig +short www.<domain>                   # zeigt auf playground-2eu.pages.dev / Cloudflare
curl -sI https://www.<domain>             # 200, Cloudflare
curl -sI https://<domain>                 # 301 -> https://www...
curl -s https://www.<domain>/sitemap.xml | head -5
```

Danach die Sitemap in der Google Search Console einreichen.

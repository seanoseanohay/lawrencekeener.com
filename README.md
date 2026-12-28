# lawrencekeener.com

Static one-pager. Preview locally; point Namecheap at the host when the preview looks right.

## Preview (no DNS)

```bash
python3 -m http.server 8765 --directory /Users/lawrencekeener/apps/lawrencekeener-com
```

Open http://127.0.0.1:8765

## Host

Public repo: https://github.com/seanoseanohay/lawrencekeener.com  
GitHub Pages is on, custom domain `lawrencekeener.com`. Until Namecheap DNS is pointed, github.io redirects to the parked domain.

## Namecheap DNS (you have to click this)

Domain List → lawrencekeener.com → Advanced DNS. Delete parking URL Redirect records, then:

| Type | Host | Value |
|---|---|---|
| A | @ | 185.199.108.153 |
| A | @ | 185.199.109.153 |
| A | @ | 185.199.110.153 |
| A | @ | 185.199.111.153 |
| CNAME | www | seanoseanohay.github.io |

Wait for DNS (often minutes, sometimes up to an hour). Then in the repo: Settings → Pages → Enforce HTTPS.

Do not publish Cephi source from the private org with this site. This page is copy only.

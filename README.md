# lawrencekeener.com

Static one-pager. Preview locally; point Namecheap at the host when the preview looks right.

## Preview (no DNS)

```bash
python3 -m http.server 8765 --directory /Users/lawrencekeener/apps/lawrencekeener-com
```

Open http://127.0.0.1:8765

## Put it on lawrencekeener.com

Apex and www are still Namecheap parking. After a host exists:

1. Namecheap → Domain List → lawrencekeener.com → Advanced DNS
2. Remove parking URL redirects
3. GitHub Pages: CNAME `www` → `seanoseanohay.github.io`, and the A records GitHub publishes for the apex
4. Railway: CNAME to the Railway hostname they give you

Do not publish Cephi source from the private org with this site. This page is copy only.

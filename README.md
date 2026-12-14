# Kappa Real Estate Investments · investor briefs

The public investor page behind **https://flip.kappainv.com** (GitHub Pages, custom domain).

- `index.html` is Deal Breaker's Investor brief page (`source/brief.html` in ariebitton-sys/deal-breaker). A link
  `https://flip.kappainv.com/?b=<id>` reads the brief from Kappa's n8n ("Kappa · Deal Breaker investor briefs").
- `flip.json` tells Deal Breaker this address answers, so it shares links on it.
- `CNAME` is the custom domain. DNS: CNAME `flip` → `ariebitton-sys.github.io`.

The files are written by Deal Breaker's build into `source/flip_site/`; copy them here after changing the page.

# Pawpartout · Life Design & Legacy (ticketsntails.com)

Static site for GitHub Pages, served at https://ticketsntails.com/ (custom domain in `CNAME`).
Since 28 November 2026 this domain hosts Pawpartout's **Life Design** (four design dossiers, The Designer's Craft and the
3D Pet-Interior Studio) and **Legacy** (only special stories of animals and their people, with real photographs).
The former Tickets & Tails travel pages are gone; their old URLs are redirect stubs. Since 1 December 2026 `/the-great-book/` is a stub to `/legacy/`.

- No ads. Google Analytics `G-K45B2WNXMC` is the only tag.
- The public `/studio/` page is a Coming soon placeholder. The 3D Studio code lives on the `studio-3d-dev-20261128` branch (vendored three.js r187, no CDN).
- Never `git push --force`, never `--no-verify`. Publish only after Marc's OK.

## Redirects

GitHub Pages cannot send HTTP 301. Each old Tickets & Tails URL is a stub page (meta refresh 0, canonical,
`location.replace`, `noindex`) standing in for the planned Cloudflare 301 rules.

## TODO: retarget later

| Old URL | Points to now (live, HTTP 200 on 28 Nov 2026) | Retarget to |
| --- | --- | --- |
| /printable-checklists/ | https://petpolicycheck.com/pet-travel-checklist/ | https://petpolicycheck.com/countries/south-korea.html#leaving-korea-export (final, when live) |
| /printable-checklists/korea-to-us-pet-move-checklist/ | https://petpolicycheck.com/pet-travel-checklist/ | https://petpolicycheck.com/countries/south-korea.html#leaving-korea-export (final, when live) |
| /two-species-one-itinerary/ | https://petpolicycheck.com/field-guides/ | https://petpolicycheck.com/countries/usa.html#federal (final, when live) |
| /two-species-one-itinerary/flying-dogs-and-cats-on-the-same-itinerary/ | https://petpolicycheck.com/field-guides/ | https://petpolicycheck.com/countries/usa.html#federal (final, when live) |
| /drafts/what-to-check-before-you-fly/ | https://petpolicycheck.com/field-guides/ | https://petpolicycheck.com/countries/usa.html#federal (final, when live) |

Camping retarget done (28 Nov 2026): `/camping-with-your-dog/`, its article and `/outdoors/` now point to
https://pawpartout.com/camping/six-foot-leash-closed-trails/ (HTTP 200 live).

The original texts of the checklist and the two-species article are in git history
(`main` at 2096f81) and must be ported to their new homes before those stubs are retargeted.

## Local preview

```bash
python3 -m http.server 8871
```

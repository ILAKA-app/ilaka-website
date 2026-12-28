# ilaka.co.in — public marketing site

> **Migration in progress.** This site's source is also mirrored at
> [`ILAKA-app/ilaka`](https://github.com/ILAKA-app/ilaka) under `apps/site`.
> As of 2026-11-22, **this repo is still the live deploy source** — Vercel
> hasn't been repointed yet (blocked on the monorepo being private and this
> Vercel team being on the Hobby plan, which can't connect to private
> org-owned repos). Until that's resolved, keep committing here; changes
> won't reach the monorepo's `apps/site` automatically.

The live site at **https://www.ilaka.co.in**, deployed from this repo on Vercel.
Plain static HTML/CSS/JS: no build step, no framework, no dependencies.

Two layers live here:

- **`index.html`** — the landing page. A single self-contained file
  (neo-brutalist warm-cream design, inline CSS/JS) that links into the app.
  It opens with the "problem" story from the Instagram launch kit (forty WhatsApp
  groups, posters on lamp posts, missed forwards, "who's coming?"), then how it
  works, organisers, Sainikpuri-first, founders, FAQ and a final link to the app. Brand
  fonts are self-hosted from `assets/fonts/` (SIL OFL 1.1, licences alongside), so
  the page makes no third-party requests.
  See [`DESIGN.md`](DESIGN.md) and [`PRODUCT.md`](PRODUCT.md) for brand and voice.
- **The legal pages** — required for Razorpay activation. Simpler layout sharing
  `css/style.css`, themed to the same palette and fonts.

## Pages

| File | Purpose |
|---|---|
| `index.html` | Landing page |
| `terms.html` | Terms & Conditions (interim — not lawyer-reviewed) |
| `privacy.html` | Privacy Policy (DPDP Act framing) |
| `refunds.html` | Refund & Cancellation Policy |
| `contact.html` | Contact Us |
| `shipping.html` | Shipping Policy (digital goods only) |
| `event.html` | Public listing page, served at `/e/:id` via the `vercel.json` rewrite. Fetches `GET /api/v1/listings/:id` client-side and shows the photo, title, next dates, locality, organiser and a Free/price badge, with "Open in ILAKA" (`ilaka://listings/:id`) and "Get the app" (`/app`) buttons. |

## Opening the app

Every "Touch grass" button links to `https://app.ilaka.co.in`; organiser buttons link to
`https://app.ilaka.co.in/apply`. The page no longer collects waitlist emails.
Earlier signups stay in the backend's `waitlist_signups` table; read them with
`npm run waitlist:export` in `apps/api` of the monorepo.

## Open items

- **Registered office address** — pages show `Hyderabad, Telangana, India`.
  Replace with the full street address once the CA confirms it.
- **CIN** — incorporation pending; add to `terms.html` once issued.
- **`support@ilaka.co.in` mailbox** — the decided support address
  (`docs/10-plans/PRODUCTION_READINESS.md`), but the mailbox still needs creating.
- **Terms & Privacy** — interim wording, not lawyer-reviewed. See the comment at
  the top of `terms.html`.
- **Legal-page "Last updated" dates** — privacy is 9 July 2026;
  terms and refunds are 24 December 2026 (pricing change).
  Bump when the text actually changes.
- **CA confirmation** is still needed before the first subscription is charged.

## No prices on this site

Decided 24 December 2026: organiser pricing is not published here. Hosts see it in the app when
they apply (`apps/webapp/src/app/apply` in `ILAKA-app/ilaka`). `/pricing.html` redirects to the
homepage so old links keep working.

## Preview locally

```bash
python -m http.server 8899
```

Then open http://localhost:8899. Any static server works.

## Deploy

> **Deploying? Read [`DEPLOY.md`](DEPLOY.md)** — step-by-step, written for whoever
> holds the Vercel account.

**This repo is not currently wired to Vercel.** It has no GitHub webhook, no
recorded deployments, and no `.vercel` project link — pushing to `master` does
**not** update the live site. The version serving ilaka.co.in was deployed
manually and has been frozen since 14 August 2026.

To make pushes deploy (do this once):

1. Vercel dashboard → Add New → Project → import `ILAKA-app/ilaka-website`.
2. Framework preset **Other**, root directory `./`, no build command,
   output directory `./`.
3. Assign the existing `ilaka.co.in` + `www.ilaka.co.in` domains to the new
   project (they are currently attached to the old manual deployment).

After that, `master` redeploys on every push. Until then, deploy by hand:

```bash
npx vercel --prod
```

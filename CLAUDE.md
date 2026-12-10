# electricautonomy.com

Read this first. It explains what this site is, how it is built and published,
and how the owner wants to work, so any new chat can continue the work.

## About the site

- **What it is:** the website for **electricautonomy.com**. It is a new site,
  separate from **electricautonomy.ca**. Don't copy that site's content or
  link the two unless the owner asks.
- **What it does:** a simple one-page site that showcases Electric Autonomy
  and links to all of its other work.
- **Owner:** not a developer. Explain everything in plain language.

## How the owner wants to work

1. **Never push to `main`** unless the owner says **"publish"**. Make every
   change on a new branch and open a pull request (PR) for review.
2. **Screenshots before publishing:** for every visible change, send the owner
   screenshots on **desktop** and **mobile** (see "Screenshots" below).
3. **When the owner says "publish":** merge the PR into `main`, wait for the
   live site to update, then load the live page and confirm the change is
   there. Send a screenshot of the live page as proof.
4. **Plain language.** Avoid jargon. If you have to use a technical term,
   explain it in a few words.
5. **Ask before guessing.** If anything is unclear (content, links, wording,
   design), ask. Don't invent copy, links, logos or facts about the company.
6. **Steps outside GitHub:** when the owner has to do something outside
   GitHub (Cloudflare DNS, GoDaddy registration, GitHub settings, accounts), give exact,
   numbered, click-by-click steps.

## How the site is built

- **Plain HTML and CSS. No build step, no framework, no npm.** The page you
  edit is the page that goes live.
- Files (kept at the top level of the repo):
  - `index.html` – the one page: a carbon-texture two-column header (logo |
    intro), a two-column grid of program cards (photo, logo plate,
    headline, blurb, "Learn more"; owner's order: Expo, Clean Fleet Awards,
    kWh Summit, News, Webinars, Content, EV Fleets Pro, EVIT, then a ninth
    box in the bottom-left for the EV charging station Design Awards
    (https://evcharging.electricautonomy.ca/; the competition has no logo,
    so the panel shows "EV Charging / Design Awards" (`.awards-mark`) in
    Bricolage Grotesque 800, the awards site's bright teal #1FE2A3 on a
    black panel (`.awards-plate`, the only black logo panel; owner's choice). It is a
    free look-alike of the awards site's font ABC Whyte Inktrap, which is a
    paid Dinamo font licensed to that site, so don't copy it here unless the
    owner confirms the licence covers this site; photo = third-prize design "Plug and
    Play" by Pavel Babiienko from that site, cropped toward the bottom
    (`.p80`) to show the cars and ground; the owner found the earlier night
    rendering striking but unclear). The bottom-right
    spot is intentionally empty until the owner supplies a tenth box), a "Talk to our team" band, and a footer
    (copyright line plus Privacy Policy and Terms & Conditions links to
    electricautonomy.ca, as the owner asked). The footer year updates
    automatically via a one-line script; "2026" is written in as a fallback.
    A compact logo bar (`.logo-bar`, logo at 60% of the header size, as the
    owner asked) slides in fixed at the top once the big header logo scrolls
    out of view, and hides again at the top of the page. Clicking the bar's
    logo scrolls smoothly back to the top (`href="#top"`, same tab: the
    new-tab rule is for links to other sites). It uses
    `assets/logos/electric-autonomy-trimmed.svg` (same logo with the empty
    space above/below the lettering cut off) so the bar's padding is exact;
    the owner asked for half the original spacing (16px/22px desktop,
    13px/16px phones). The header logo uses the same trimmed file.
  - Header (2026-12-09): two-column "split" hero from the owner's Claude
    Design canvas "Electric Autonomy hero options"
    (https://claude.ai/artifact/TXTGDNA9yEnZxgnQLQmSxY, "Option A - Split"),
    but with the owner's carbon photo instead of the design's drawn carbon
    pattern (the design's faint diagonal "slash" overlays were left out
    because the photo has its own). Left: the EA logo (`#main-logo`, which the
    scrolling logo bar watches); middle: a 2px gold vertical line
    (`.hero-divider`); right (`.hero-copy`): the deck (`p.deck`, Space
    Grotesk 600, 30px desktop / 22px phones, white), the grey paragraph
    (`p.deck-rest`, 17px) and the gold "Talk to our team" button
    (`.header-button`). On desktop the space above the text and below the
    button is 25% less than in the design (~65px at 1440px, owner's request;
    header ~497px tall), with a left-to-right darkening
    over the photo. Below 900px wide the columns stack and the gold line
    becomes a short horizontal line. "decision&#8209;makers" uses a
    non-breaking hyphen so it never splits across lines. (Earlier centred
    layouts, "option B" deck and "option C" with a gold rule, were replaced.)
  - `assets/logos/ev-charging-expo.svg` was trimmed (viewBox cut to the
    artwork, owner's request), and its panel now uses the same settings as
    the Clean Fleet Awards panel (plain `.logo-plate`: 24px sides, 64px-tall
    logo), as the owner asked.
  - `assets/logos/evit-conference.svg` is the owner's outlined version
    (all shapes, no fonts). The earlier file used live text that needed
    fonts visitors don't have, so its lettering rendered wrongly. Its
    viewBox is trimmed to the artwork and its panel (`.logo-plate.evit`) has
    half the original visible space at the owner's request: 14px top/bottom
    and 18px sides on desktop, 11px top/bottom on phones; panel height
    unchanged.
  - Card hover: the whole card turns gold (#FFC20D); the "Learn more"
    underline, arrow and blurb text switch to black so they stay readable.
  - `favicon.ico`, `assets/favicon-32.png`, `assets/apple-touch-icon.png` –
    the round "EA" browser-tab icon supplied by the owner, recoloured at the
    owner's request to black artwork on gold (#FFC20D). The tab icons
    (`favicon.ico`, `favicon-32.png`) are cropped to the circle: gold only
    inside the black ring, transparent outside. `apple-touch-icon.png`
    (phone home screen) is the gold circle on a white square (owner chose
    this; iPhones fill transparent areas with black).
  - `styles.css` – all styling (fonts: Inter, Space Grotesk, Montserrat from
    Google Fonts; gold accent #FFC20D)
  - `assets/logos/` – program logos; `assets/photos/` – card photos and the
    carbon background (resize new photos to ~1200 px wide before adding)
  - `CNAME` – contains just `electricautonomy.com` (tells GitHub Pages
    the domain)
- Keep it simple, fast and accessible: one page, works well on phones,
  real text (not text in images), alt text on images, good colour contrast.
- To preview locally: `python3 -m http.server 8000` from the repo root, then
  open http://localhost:8000.

## How the site is published

- **Hosting:** GitHub Pages, set to "Deploy from a branch" → `main` →
  `/ (root)`. Every merge to `main` updates the live site automatically,
  usually within 1–2 minutes. (GitHub runs a "pages build and deployment"
  workflow, which you can check in the repo's Actions tab.)
- **Domain/DNS:** electricautonomy.com is **registered at GoDaddy** (ownership
  and yearly renewal stay there) but its **DNS is managed in Cloudflare**
  (nameservers `opal.ns.cloudflare.com` / `remy.ns.cloudflare.com`, switched
  from GoDaddy on 2026-11-15, same Cloudflare account as the owner's other
  domains). Records:
  - Four `A` records for `@`: `185.199.108.153`, `185.199.109.153`,
    `185.199.110.153`, `185.199.111.153`
  - `CNAME` record `www` → `arcascent.github.io`
  - **Every record is "DNS only" (grey cloud), on purpose.** The website
    records must stay grey so GitHub can renew the HTTPS certificate; the
    email records must stay grey to work. Ignore Cloudflare's "not fully
    protected / Proxy DNS records" prompts. Cloudflare's AI/bot settings
    therefore have no effect on this site.
  - **Never touch the other records.** They run company email and services:
    Google Workspace email (5 MX), HubSpot email (`hs1-7546763._domainkey`
    → `…hs03a.dkim.hubspotemail.net`, `hs2-7546763._domainkey` →
    `…hs03b…`), SPF (`v=spf1 a mx include:_spf.google.com
    include:dc-aa8e722993._spfm.electricautonomy.com include:hubspotemail.net
    ~all`), `dc-aa8e722993._spfm` (`v=spf1 include:_spf.google.com ~all`),
    Google DKIM (`google._domainkey`), `_dmarc`, two Google site
    verifications, and the Bluesky `_atproto` TXT record.
  - Cloudflare's automatic import missed the two HubSpot CNAMEs and the
    `_spfm` TXT; they were added by hand. If DNS is ever moved again, check
    every record above by hand.
  - To undo the move: in GoDaddy, set the nameservers back to GoDaddy's
    defaults (the old GoDaddy records were left in place).
- **HTTPS:** GitHub issues a free certificate once DNS points to it. Then tick
  "Enforce HTTPS" in the repo's Settings → Pages.
- **Cost:** free. GitHub Pages is free for **public** repos, and this repo is
  public. Never commit passwords, keys or private documents: anyone can read
  the repo.

## Day-to-day workflow (for Claude)

1. Create a branch from the latest `main` (e.g. `update-links`).
2. Make the change and preview it locally.
3. Take screenshots (below) and send them to the owner.
4. Push the branch and open a PR with a plain-language description of the
   change.
5. Wait. Only when the owner says **"publish"**: merge the PR, watch the
   Pages deployment finish, load https://electricautonomy.com (bypass the
   cache, e.g. add `?v=<timestamp>`), confirm the change, and send a
   screenshot of the live page.

### Screenshots

This repo's cloud environment ("electricautonomy.com") allows the live site
and the linked sites, so you can load the live page and test links.

Use the pre-installed Playwright/Chromium against the local preview server:

- Desktop: viewport 1440×900, `deviceScaleFactor: 2`, full page
- Mobile: Playwright device `iPhone 13` (don't set a scale factor), full page

Save them outside the repo (don't commit screenshots) and send them to the
owner with a short caption saying what changed.

## Current status / to-do

Update this section whenever something changes.

- [x] Repo created (`arcascent/electricautonomy.com`)
- [x] CLAUDE.md added
- [x] Hosting decided: **make the repo public** and use free GitHub Pages
      (owner changes the visibility in GitHub settings)
- [x] One-page site built (`index.html`, `styles.css`, `assets/`) from the
      owner's Claude Design mockup "electricautonomy.com homepage"
      (https://claude.ai/artifact/2bVm1YnPUBQqoErCJT6zMp, artboard
      "Homepage — desktop"). Photos were resized for the web.
- [x] `CNAME` file added
- [x] Real links added for all 8 cards (Webinars → the Electric Autonomy
      YouTube channel) and the "Talk to our team" button
      (→ https://electricautonomy.ca/advertise/), as given by the owner
- Owner rule: **every link opens in a new tab** (`target="_blank"
  rel="noopener"`). Keep this for any link you add.
- [x] Repo made public (owner did this on 2026-11-14)
- [x] First version published to `main` (PR #1)
- [x] GitHub Pages turned on (Deploy from a branch → `main` / root),
      custom domain `electricautonomy.com`
- [x] Owner updated GoDaddy DNS (records above)
- [x] HTTPS certificate issued; https://electricautonomy.com is live and
      www.electricautonomy.com forwards to it (confirmed 2026-11-14)
- [x] Owner ticked "Enforce HTTPS" in Settings → Pages (2026-11-14)
- [x] DNS moved from GoDaddy to Cloudflare (2026-11-15); site and HTTPS
      confirmed working afterwards
- [x] Email confirmed working after the DNS move (owner's send-and-reply
      test, 2026-11-15)
- Link checks: evandchargingexpo.com and evfleets.pro block automated
  requests (Cloudflare bot protection), so a curl/headless check can show
  403 or fail even when the link is fine. Ask the owner to click those two.
  (Owner confirmed both work on 2026-11-14.) evcharging.electricautonomy.ca
  is hosted on WP Engine, whose own Cloudflare can briefly block automated
  checks too; the owner's Cloudflare account has no control over that.

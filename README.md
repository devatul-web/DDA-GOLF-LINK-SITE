# Dwarka Flats — Rental Lead Generation Website

## What is this?

This is the website for a local real estate rental business operating across **Dwarka, Delhi (Sub-City, Sectors 1–29)**. The business helps people find **DDA flats and Society flats for rent** in Dwarka — it started as a single-property listing (DDA Golf Link, Sector 23) and has since been expanded to cover the whole Dwarka sub-city.

The site is **not a property marketplace** — it doesn't list every flat with live prices like a portal would. Instead, it's a **lead-generation page**: every section is designed to get a visitor to do one of three things —

1. **Send a WhatsApp message**
2. **Call directly**
3. **Fill out a short enquiry form**

...so the actual conversation and deal-closing happens off-site, the way a local property dealer would normally work — over phone and WhatsApp, not through an automated booking system.

## Who is this for?

- **Renters** looking for a flat in Dwarka, browsing by sector or flat type (1 BHK, 2 BHK, DDA flat, society flat, etc.)
- **The business owner**, who needs an easy way to capture enquiries instead of relying only on the Google Maps listing
- **Anyone maintaining or extending the site** — this README is meant to get a new collaborator (developer, designer, or the owner themselves) up to speed quickly

## How the site is structured (what a visitor sees, top to bottom)

| Section | Purpose |
|---|---|
| **Hero** | Headline, trust badge (Google rating), and the three main call-to-action buttons (WhatsApp / Call / Book a Visit) |
| **Stats bar** | Quick credibility signals — sectors covered, Google rating, review count, response time |
| **Browse by property type** | Tappable buttons (DDA Flat, Society Flat, 1/2/3 BHK, Studio) — each one opens WhatsApp with a relevant pre-filled message |
| **Explore by sector** | All 29 Dwarka sectors as tappable chips — tapping one opens WhatsApp asking about that specific sector |
| **Nearby essentials** | What's typically close to the flats — metro, schools, hospitals, markets, airport, parks |
| **Rental details** | Honest, general numbers about what renters can expect (starting rent, visit availability, response time) |
| **Why choose us** | The business's actual differentiators — same-day visits, no hidden charges, no pressure |
| **Book a site visit** | Explains the visit process and gives a WhatsApp shortcut to book one |
| **Photo gallery** | Real photos from the business's listings (currently DDA Golf Link) |
| **Society amenities** | Common amenities found across the flats being shown |
| **Resident reviews** | Real tenant reviews, written in their own words |
| **FAQ** | The questions renters actually ask — rent range, brokerage, visit timing, ownership, loan options |
| **Enquiry form** | A short form (name, phone, requirement, sector, budget) that submits via Formspree — no backend required |
| **Map** | Embedded Google Map showing the business's location |
| **WhatsApp popup + floating button** | Appears automatically after a few seconds, offering quick pre-written messages |
| **Sticky bottom nav** (mobile) | Always-visible Enquire / Call / WhatsApp / Visit buttons while scrolling |

## How it's built

The entire site is **one HTML file** — `index.html` — with all CSS and JavaScript inlined. There's no framework, no build step, and no `npm install`. This was a deliberate choice: it makes the site dead simple to host anywhere and easy to edit directly, even without a dev environment.

```
.
├── index.html          # The whole site — HTML, CSS, and JS in one file
├── images/
│   ├── society1.jpeg   # Real photos — DDA Golf Link
│   ├── society2.jpeg
│   ├── society3.jpeg
│   ├── society4.jpeg
│   ├── society5.jpeg
│   └── society6.jpeg
└── README.md            # This file
```

### External services it depends on (all free, no backend code needed)

- **[Formspree](https://formspree.io/)** — receives and emails enquiry form submissions
- **[Tabler Icons Webfont](https://tabler.io/icons)** (pinned to `v3.33.0`) — all the small icons throughout the site
- **[Google Fonts](https://fonts.google.com/)** — Sora & Lora typefaces
- **WhatsApp Click-to-Chat (`wa.me`)** — powers every WhatsApp button; no API or business account integration needed

## Important: keep the content honest

This site is meant to reflect what's **actually true** about the business — real photos, real reviews, real sectors served. A few rules baked into how it's built:

- The photo gallery only shows real photos the owner has provided (currently all from DDA Golf Link).
- There's intentionally **no list of specific flats with invented prices or BHK counts** — that kind of fabricated detail erodes trust the moment a renter calls and the actual flat doesn't match what was advertised. Real listings should only be added once their details are confirmed.
- The sector list (all 29 of Dwarka) reflects sectors that genuinely exist — but the business doesn't necessarily have flats in every one of them yet. The "explore by sector" feature works as a lead-routing tool (it tells the owner what a visitor wants), not as a promise of inventory in every sector.

## Editing the content

Search `index.html` for these comment markers to find each section:

| Section | Marker |
|---|---|
| Hero headline & CTAs | `<!-- HERO -->` |
| Property type buttons | `<!-- BROWSE BY TYPE -->` |
| List of sectors covered | `const SECTORS = ...` (inside the `<script>` tag near the bottom) |
| Nearby amenities | `<!-- NEARBY AMENITIES -->` |
| Why choose us | `<!-- WHY CHOOSE US -->` |
| Site visit steps | `<!-- SITE VISIT -->` |
| Photo gallery | `<!-- GALLERY -->` |
| Reviews | `<!-- REVIEWS -->` |
| FAQ | `<!-- FAQ -->` |
| Enquiry form | `<!-- LEAD FORM -->` |
| WhatsApp popup behavior | `<!-- WA POPUP -->` and the `<script>` near the bottom |

## Before deploying — a quick checklist

1. **Images** — the `images/` folder must be uploaded alongside `index.html` on whichever host is used.
2. **Phone & WhatsApp number** — currently `+91 95258 72672`. To change it, search and replace `919525872672` (used in WhatsApp links) and `+919525872672` (used in `tel:` links) throughout the file.
3. **Formspree endpoint** — submissions go to `https://formspree.io/f/mwvyzrwb`. Log into Formspree to view submissions or change where they're sent.
4. **Sectors covered** — trim the `SECTORS` array if the business doesn't actually want enquiries from every sector.
5. **Map embed** — currently centered on DDA Golf Link; update if the business's primary location changes.

## Deploying / redeploying

This is a static site — it works on any static host (Vercel, Netlify, GitHub Pages, Firebase Hosting, or a plain web server).

```bash
# 1. Go into the local project folder
cd path/to/your/project

# 2. Replace index.html with the latest version (and update images/ if changed)
cp ~/Downloads/index.html ./index.html

# 3. Review what changed
git status
git diff index.html

# 4. Stage and commit
git add .
git commit -m "Update site content"

# 5. Push — triggers auto-deploy on Vercel/Netlify/GitHub Pages
git push origin main
```

If hosted on **Firebase Hosting**, also run after pushing:
```bash
firebase deploy --only hosting
```

If hosted on **GitHub Pages**, just confirm in the repo's Settings → Pages which branch/folder is being served — pushing alone triggers the rebuild.

## Notes for future work

- The site is mobile-first; desktop styling is functional but not specially optimized.
- All current copy is written for **rentals**, not sales — if the business starts handling property sales too, the hero subhead, FAQ, and enquiry form options will need rewording.
- No analytics are wired up yet. To track which CTAs (WhatsApp vs. call vs. form) perform best, consider adding Google Analytics or simple click-event logging.

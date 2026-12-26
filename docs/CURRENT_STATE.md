# Naku Tattoo - Current State

Last updated: 2026-12-26

## Astro Clean Build

Development continues on **feature/astro-clean-build** using Astro to generate static PL/EN pages from a shared layout.

- **F1–F3** completed.
- **C1 Core Website:** Implementation DONE (C1.1-C1.4), Functional Acceptance PENDING. Owner approved. See the [checkpoint log](checkpoints.md).
- **PUBLIC LIVE remains BLOCKED.** This work left LIVE unchanged. Existing release gates and security risks remain open.
- **C2 Designs:** in progress. C2.1 shared PL/EN skeleton completed and pushed.
- **Next proposed implementation:** C2.2 - Flash Catalogue.

### Pending work

- Finalize Nadia’s logo, favicon and typography. The confirmed 404 for favicon.ico did not block C1.2.
- Configure Zoho Mail before activating [hello@nakutattoo.com](mailto:hello@nakutattoo.com).
- Complete C1 functional acceptance after C2 (Designs), C3 (Booking), C4 (FAQ and Aftercare), S2 (Privacy and Cookie Settings), and email activation. Verify contact links and navigation.

---

## Legacy architecture and project notes (2026-06-18)

All sections below describe the previous static HTML, CSS and JavaScript site and the plans recorded at that time. Historical LIVE status, domains, paths and deployment details were not reverified on 2026-12-26.

### Legacy status

The public Naku Tattoo landing project was recorded as active and live.

Main live landing domain:
https://nadiakubczak.com

Main repository:
https://github.com/AgaKub/naku-tattoo-landing

Local path:
C:\Coding\naku-tattoo-landing

The project is a static HTML / CSS / JavaScript landing and try-on flow.

---

## Legacy work completed by 2026-06-18

### 1. Designs catalogue page

Created:
- designs.html

Purpose:
- static catalogue / family hub for Nadia's tattoo designs
- intended destination for Meta Ads Test 4 - Fine line - Traffic

Current design families:
- Simple & fine line designs
- Botanical designs
- Dragon designs

Public intended URL:
https://nadiakubczak.com/designs.html

Ad flow:
Fine line ad -> designs.html -> choose design family -> optional try-on / inquiry.

### 2. Homepage hamburger navigation

Added simple hamburger navigation to:
- index.html

Navigation links:
- Home
- Browse designs
- Try-on
- Booking inquiry
- Instagram

Live deployment:
- GitHub Pages deployment refreshed.
- Hamburger navigation is visible on the live homepage.

Backlog note:
- Consider moving Home lower or last in the hamburger menu.
- Reason: user usually opens hamburger from Home, so Home is not the most important first action.

### 3. Deployment and project documentation

Created:
- docs/DEPLOYMENT_MAP.md
- docs/PROJECT_MAP.md

Purpose:
- reduce dependency on memory between chats
- prevent mixing up landing deployment with booking system deployment
- make domain / hosting / project split clear before debugging

---

## Legacy architecture

### Static landing project

Project:
naku-tattoo-landing

Live domain:
https://nadiakubczak.com

Custom domain file:
CNAME -> nadiakubczak.com

Deployment:
GitHub Pages from:
- branch: main
- folder: /root

### Booking project

Project:
naku-booking-system

Public booking URL:
https://booking.nakutattoo.com/inquiry/

Hosting:
Render

Render backend:
https://naku-booking-system.onrender.com/inquiry/

Important:
Render belongs to the booking system, not the static landing homepage.

---

## Historical LIVE paths (not reverified)

Homepage:
https://nadiakubczak.com

Design catalogue:
https://nadiakubczak.com/designs.html

Try-on hub:
https://nadiakubczak.com/try-on/

Booking inquiry:
https://booking.nakutattoo.com/inquiry/

Instagram:
https://www.instagram.com/naku.tattoo

---

## Legacy next step (June 2026)

Finish documentation source-of-truth stage before returning to Meta Ads Test 4.

Remaining documentation files to create / review:
- docs/OPEN_PATHS.md
- docs/checkpoints.md update / checkpoint entry if needed
- docs/backlog.md review if needed

After documentation is complete:
Return to Meta Ads Test 4 - Fine line - Traffic.

Likely ad destination:
https://www.nakutattoo.com/designs.html

But before publishing:
- confirm exact URL resolves correctly
- confirm designs page displays correctly
- confirm next action is clear
- confirm Meta destination URL matches the intended public flow

---

## Work rule

Before continuing in a new chat:

1. Inspect git status.
2. Read:
   - docs/PROJECT_MAP.md
   - docs/DEPLOYMENT_MAP.md
   - docs/CURRENT_STATE.md
3. Confirm the active step.
4. Do not switch to backlog ideas unless explicitly chosen.
5. One step at a time.
6. Use two terminals: PREVIEW for the persistent local server and WORKSPACE for Git, builds and PowerShell commands.


## Website navigation direction

Desktop navigation should move toward visible page links instead of relying only on a hamburger menu.

Recommended desktop nav:
Designs | Try-on | Shop | Guest spots | Aftercare | Book

Mobile should keep the hamburger menu.

Recommended mobile hamburger:
Home
Designs
Try-on
Shop
Guest spots
Aftercare
Book
About Nadia
Contact

## Nadia Online Shop direction

Shop is no longer treated as only a future placeholder, external-link gateway, catalogue, inquiry path, or DM-order path.

The strategic decision is to build a professional real online shop for Nadia's posters and art products.

The shop should support reliable online sales:

```text
product
-> checkout
-> online payment
-> webhook-confirmed paid order
-> confirmation email
-> admin order view
-> fulfillment / shipping workflow
```

The shop also has a second strategic role: it will act as a lower-risk payment infrastructure pilot before applying similar reliable payment logic to the Ticketing App.

Preferred technical direction:

```text
Django backend
Render hosting
PostgreSQL database
payment provider
webhook-confirmed orders
admin order management
confirmation emails
```

The static landing project remains the public brand and entry layer. The real shop backend should be planned as a separate ecommerce/backend path, not as a static HTML-only feature.

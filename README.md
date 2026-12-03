# Village Lions RFC — redesign proposal

[![Village Lions social preview: the hoop bands "We are Black, We are White" sweep in over the club's own match photo, the lion crest lands, tour stamps thump down and the mobile tab bar rises](og/og-preview.gif)](og/og-video.mp4)

<sub>Social preview video, 1200×630 at 60 fps. Click for the full-quality mp4.</sub>

A single-file concept homepage for **villagelions.org**, the site of Village Lions Rugby Football Club, a 501(c)(3) New York City rugby club founded in 1989 out of the Red Lion pub in Greenwich Village (P.O. Box 553, New York, NY 10159).

## Concept

**The hoops are the layout.** The club's own line is "We are Black, We are White," and its black-and-white hooped jersey (Alan Whelan's homage to the Barbarians) is the whole identity. So the hero sets that chant as two jersey hoops, a white band with black type and a black band with white type, that pull across the club's own match photo from the left edge of the screen like a shirt going on. Hoops come back as the eyebrow mark, the stripe on every training card, the score card and the footer's top edge.

The set piece near the end is a **Lions passport**: the club has toured from Mardi Gras in 1994 to Argentina in 2018 and fielded players from 40+ nations, so the story section ends in a passport spread. The left page carries the "40+ nations" figure and the Lions capped at international level; the right page gets twelve tour stamps that thump down one by one when it scrolls into view, filterable by men's and women's tours, with a live readout.

**Page order:** photo hero → numbers band → "What brings you to the pride?" (Play / Watch / Kids / Help) → six sides → photo strip → Born in a pub (story + timeline) → passport → staff → FAQ + contact.

**Carried over from the live brand:** the lion-head crest (traced from the live 132 px PNG), ink `#231F20` family and the brand red `#C4141B` family (darker `#B5121A` for text on light, `#FF6B70` on dark), the condensed uppercase display voice (Sportize → Anton) with a serif italic accent, the club's photos hotlinked from its own `/img/` CDN, and its phrases ("We are Black, We are White", "No experience required. Bring your boots.", "It takes a village", "the pride").

## Audit summary (live site, December 2026)

The current site (Manhattan Ave Studio) is clean and well structured, so the findings are about freshness, conversion and depth rather than broken basics.

1. **Fixtures are stale and contradict each other.** In December, `/matches/` and every team page still list September–October 2026 games under **"Upcoming"** ("Lions v Queens Rugby, Sat Sep 12" first), while the homepage says "The season schedule is being finalized." Results stop at Sep 19 though fixtures ran to Oct 31, and the tables are "as of Sep 21." → Date-gate fixtures (past dates move to Results or disappear), show "last updated," and keep one source for the homepage and `/matches/`.
2. **The Women's+ side has no results at all.** The Women's+ table shows a played match (P1, −59), but Results lists only Men's 15s games with full reports and line-ups. → Publish Women's+ results with the same treatment; it's a visible equity gap for a club whose sponsorship pitch is inclusion.
3. **Lion Cubs is a dead end.** The page says the program "kicks off its inaugural season this fall" (it's December) and gives no ages, session times, location, cost or sign-up, only a `mailto:` link. → Ages, schedule, location, and an interest form; update the tense.
4. **Joining has no next step beyond email.** `/join/` repeats training times and offers "Email the club." No dues, what to bring beyond boots, what the first session is like, or a "tell us you're coming" form. → A short first-session explainer and an RSVP form routed to the right VP.
5. **One share image for every page.** All pages use the same `og-image.jpg`; team pages, the history page and match reports would share far better with their own photos. No video preview. → Per-page OG images (team photos), and the OG video in this build.
6. **Structured data is thin.** One JSON-LD graph, no `SportsOrganization` details (founding, locations, memberships), no `FAQPage`, no events for fixtures. → This build ships a full graph: `SportsOrganization` + `NGO`, training and match grounds, USA Rugby/EGU/IGR memberships, sub-teams, `FAQPage`, `VideoObject`.
7. **Images lack alt text where it matters.** All 7 homepage images have empty `alt`, including the four hero photos and the Lion Cubs mark; sponsor logos on `/sponsors/` have empty alt and don't link to the sponsors. → Describe the photos; name and link sponsor logos (sponsors value the link).
8. **Coach bios missing.** Shay Fitzpatrick, Manu Le Blanc and Stephanie Ruys de Perez have photos and titles but no bio on `/coaches/` and team pages.
9. **Small things:** the homepage "From the pride" section is a heading and an Instagram link with nothing in it; Twitter link still labeled Twitter; the promo bar still announces the 2026 promotion in December.

## What's in the redesign

- **Hero:** the club's own photo full-bleed, the two-hoop headline sweeping in from the screen edge, "Rugby in New York City · Est. 1989," the lede in the club's voice, CTAs (training / watch) and four situation chips that open the matching tab. Desktop crest badge: "Named for the Red Lion, Greenwich Village."
- **Numbers band:** 1989 · 40+ nations · 6 sides · 2002 national champions · Tue & Thu free training.
- **What brings you to the pride?** Four tabs (`role=tablist`, arrows/Home/End, `hidden` panels, height reserved for the tallest panel so nothing below moves):
  - *I want to play:* Women's+ and Men's training cards, both grounds with directions, "Tell us you're coming."
  - *I want to watch:* free home matches, Randall's Island / East River Park, the EGU D3 table, and the 41-40 win at Queens as a score card.
  - *My kid wants to play:* Lion Cubs.
  - *I want to help:* sponsorship tiers, current sponsors, and the Zeffy donate card (501(c)(3), never spent on socials).
- **Six sides** as photo cards (veterans sides as hooped cards), **photo strip** from the men's and women's galleries.
- **Born in a pub:** the Red Lion story, Alan Whelan and the early Van Cortlandt squad, a six-step timeline (1991 → 2026).
- **Lions passport** set piece (above), **staff** (Koma Gandy, Matt Marano, Jacquie Sinclair, James Johnston), **FAQ** (7, matching the JSON-LD), contact card, footer.
- **Mobile tab bar** (≤980px): crest · Train · Sides · Story · **Join** pill; scroll-spy marks Train, Sides and Story; rises after load and stays visible through the footer.

## Spacing, type & performance

- Spacing tokens 8/12/16/24/32/48/64px, section padding `clamp(64px,9vw,112px)`; `--lh-body:1.65`, `--track-label:.12em`.
- Fonts: **Anton** (display, standing in for the live site's Sportize), **Onest** 400–700 (body), **Source Serif 4** italic 600 (accents). No Playfair Display or hairline serifs; nothing below 12px.
- One `backdrop-filter` (sticky header), one rAF scroll handler using `getBoundingClientRect()` (reveals, passport trigger, scroll-spy), no blend modes.
- Load sequence: header slides down → hoop bands sweep in (masked, padded so nothing clips) → lede, CTAs and chips rise → crest springs in → tab bar rises last. Gated on `load` + `fonts.ready` + 250ms with a 4s fallback; reduced motion shows the final state; no JS shows everything.
- Phones: chips, tabs, sides, photos and staff become snap-scrolling swipe rows; the hero photo sits on top with the hoops overlapping its bottom edge.
- **Verified** at 1440 / 390 / 360: no horizontal overflow, no console errors, **axe 0 violations** (wcag2a/aa, 2.1aa, 2.2aa, best-practice) at 1440 and 390, no targets under 24px, tab bar visible at every scroll position with and without reduced motion, exactly one scroll-spy item per mapped section, tabs keyboard OK with no layout shift, menu focus/Escape OK. OG ticker moves exactly 1px/frame at 60 fps.

## Notes before launch

- **Crest:** traced from a 132×186 PNG; replace `<symbol id="lion">`, `logo.svg`, `favicon.svg` and the icons with the club's master vector.
- **Photos** are hotlinked from `www.villagelions.org/img/`. Move them to the new host at launch. Men's 15s photos are credited to Noonan Sloan Photography; confirm rights for the rest.
- **No invented claims.** Every fact comes from the live site. Confirm: Lion Cubs status (site says "kicks off its inaugural season this fall"; this build says "in its inaugural season"); the Women's+ result to add; the "2000s" date for the men's Italy tour (site: "a few years later" than 2000); tables are the last published (Sep 21).
- Sponsor CTA goes to `development@villagelions.org` (as on the live sponsors page); everything else to `president@`.
- The "Tell us you're coming" button is a `mailto:`; swap for a form when one exists.

## Files

`index.html` · `logo.svg` · `favicon.svg` · `apple-touch-icon.png` · `icon-192.png` · `icon-512.png` · `site.webmanifest` · `og/og-video.mp4` · `og/og-image.jpg` · `og/og-preview.gif` · `og/og-video.html` (+ `og/hero.jpg`)

## Social preview & metadata

Live: https://village-lions.vercel.app

`og:url` and the canonical point at the deploy URL until launch, so Facebook and LinkedIn show this preview instead of re-scraping the old site. **At launch, find-and-replace the deploy URL with `https://www.villagelions.org`** in `index.html`, then run it through the Facebook Sharing Debugger.

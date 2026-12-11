# Dwell Rebrand Notes (CasaBo template)

Source: CasaBo Webflow real estate group template
(https://casabo.webflow.io/), built from the free live demo.
New brand: Dwell. Template number 11.
Date: 11 Dec 2026.
Status: rebranded, verified locally. Not yet on GitHub or Vercel.
No repo yet. Repo creation needs the browser, the GitHub connector
returns 403 for create_repository, same as Keystone and Footnote.

## Structure

- `archive/`: the CasaBo download as captured, untouched. Do not edit.
- `working-copy/`: the rebranded Dwell static site. This is what ships.
- `deploy/`: `download.py`, `repair-download.py`, `build-working-copy.py`,
  `fix-gsap.py`, `rebrand.py`, `build-logo.py`, `prune.py`,
  `verify-local.py`.
- `verification/`: screenshots from the local render checks.
- `dwell-home-1440x960.png`: home page screenshot at 1440x960, for
  the portfolio card.
- `dwell-paths.txt`: text manifest for the GitHub snapshot push,
  NUL delimited.
- `dwell-binary-batches.txt`: binary files in batches of at most 18
  for browser upload.

## Pages and routes (58, sitemap lists 57 plus /404)

- `/` (home), `/home-v2`, `/style-guide`, `/changelog`, `/licenses`,
  `/404`, `/401`.
- Inner pages: `/inner-pages/about-us`, `/inner-pages/projects`,
  `/inner-pages/contact-us`, `/inner-pages/services`, `/inner-pages/teams`,
  `/inner-pages/blogs`, `/inner-pages/awards`, `/inner-pages/faqs`,
  `/inner-pages/coming-soon`.
- 11 project pages, 6 service pages, 14 team pages, 9 blog posts.
- The Instructions page was deleted entirely, with every link to it
  removed and its sitemap entry gone. The root seed routes
  (/about-us, /contact-us, /properties, /services, /blogs, /teams,
  /faqs, /awards, /coming-soon) 404 on the live site, the real pages
  live under /inner-pages/.

## Brand changes

- CasaBo, Casabo and casabo to Dwell / dwell everywhere (319 plus
  232 plus 266 replaces across 59 HTML files), title suffix
  " - Webflow HTML Website Template" stripped, meta descriptions
  lose the word Webflow, info@casabo.com to info@dwell.com.
- Generator meta tag removed, 228 data-wf attributes stripped,
  3 webflow.js script tags removed per page and all 7 webflow.js
  files deleted, dead .w-webflow-badge CSS rules stripped.
- The Mezario promo widget (the whole remove-this-button div with
  Get This Template, Unlock 100+ Templates and Hire Us links) removed
  from every page. Footer copyright is now a plain Dwell line, the
  @Mezario credit is gone.
- Logo rebuilt as a Dwell wordmark: gold house mark plus "Dwell" in
  white Satoshi Bold, transparent PNG at 4x, plus a dark variant
  (black mark and text) for home-v2. Favicons rebuilt with the gold
  house mark on a dark background.
- Shared CSS renamed casabo.webflow.shared.c8fd7570a.css to
  dwell.shared.c8fd7570a.css.
- The webflow-icons font stays in the CSS. It renders the template's
  own UI icons and carries no branding. The w- class names stay too,
  they are layout hooks, not branding.

## Download and build notes

- First pass: 68 routes listed, 9 root seeds 404, 299 assets, 16
  failures. Repair pass recovered all 9 real assets: the two
  background videos (About, Review) whose mp4 and webm arrive as one
  comma joined data attribute, Partner Logo (2).svg whose parens
  broke the URL regex, and Lenis from unpkg whose captured URL
  carried a trailing quote. Final: 59 routes, 306 assets, 0 failures.
- The build step stripped the local GSAP script tags, but CasaBo
  calls gsap and ScrollTrigger from inline scripts on every page,
  so fix-gsap.py puts the five local GSAP 3.15.0 tags back in their
  original position, before the registerPlugin inline script, and
  localises the jsdelivr GSAP 3.12.5 core. First verify run caught
  the wrong order with 60 "gsap is not defined" errors, fixed by
  moving the tags before the inline script.
- Prune removed 5 unreferenced files (promo widget icons and the
  Webflow badge SVGs). Working copy is 23 MB, 349 files.

## Verification (local, Playwright route interception, sandboxed Chromium)

- All 58 routes load, titles read Dwell (or the page name), hero
  "Properties that offer more than homes, they create community."
  renders, no horizontal overflow at 1440 wide.
- Home page: 0 console errors, 0 failed requests after the GSAP
  fix. Both background videos play (readyState 4). Lenis smooth
  scroll works.
- The 10 "broken" images in the verify output are false positives,
  confirmed by a focused probe: the Dwell logo decodes in both
  copies (naturalWidth 484, visible), the Pause Icon decodes in its
  visible copy (naturalWidth 90, the other two are hidden
  duplicates), Process Images 1, 3 and 4 decode (naturalWidth 1440,
  hidden slider slides) and Blog Images 11 to 13 decode
  (naturalWidth 1440, visible).
- Rendered text checked: zero "CasaBo", zero "Casabo", zero
  "Webflow" and zero "Mezario" in any HTML file.
- Home screenshot at 1440x960: nav shows the Dwell logo, hero over
  the property photo, footer shows info@dwell.com.

## Caveats (not changed)

- Sample data is template content, not his results: 1200+ user
  reviews, 4.9 out of 5.0 rating, 98.8% home owner cost savings,
  all property names, prices and locations, all project stories,
  all testimonials, all blog posts, all team bios, all FAQ answers.
  Never quote them as real results.
- Contact details are placeholders: info@dwell.com is a rebranded
  placeholder, phone is +123 456 789 00-9, address is 12/A, New
  Booston, NYC. Alexander needs to supply real contact details
  before this goes live as his own site.
- The contact form is front end only, the submission goes nowhere
  in the static copy. There is no working newsletter form.
- Footer legal pages (Licence, Changelog, Style Guide) are real
  pages. Social links point to generic facebook.com, x.com,
  youtube.com and linkedin.com homepages, not his profiles.
- Projects, services, team and blog were CMS-powered on Webflow. In
  the static copy every CMS item is baked in as a plain HTML page.
  No new post or project can be added without editing HTML. All CMS
  content is fixed at download time.
- webflow.js is gone, so Webflow IX2 interactions (data-w-id
  animations, dropdowns, sliders) no longer animate. All content
  renders statically and stays visible. GSAP and Lenis still run.
- The 404 and 401 pages are real routes.

## Files for the GitHub push

- Text manifest (snapshot push, text files only):
  `~/workspace/dwell-template/dwell-paths.txt`, NUL delimited.
- Binary batches (browser upload, at most 18 files per batch):
  `~/workspace/dwell-template/dwell-binary-batches.txt`.
- Text files: 103 files, 3.29 MB, all UTF-8 (58 HTML, 8 JS, 2 CSS,
  plus SVG, XML, TXT, MD).
- Binary files: 247 files in 14 batches (225 webp, 8 png, 5 avif,
  3 otf, 2 mp4, 2 jpg, 2 webm).

# Rindhali Thoddoo — guesthouse website

Website for **Rindhali Thoddoo**, a brand-new guesthouse on Thoddoo island, Alif Alif Atoll, Maldives.

- 9 pages: Home, Rooms, Dining, Thoddoo, Gallery, Reviews, Plan Your Trip, Contact, Privacy
- Languages: English, Arabic, Russian, German, French, Italian
- Plain HTML, CSS and JavaScript, so it runs on GitHub Pages with no build step

## Editing
- Contact details (WhatsApp, phone, email, Instagram, Facebook): top of `site.js`
- Translations: `i18n.js` (one line per phrase)
- Photos: `assets/` (`p01`–`p30` are the guesthouse's own photos; `thoddoo-*.jpg` are island photos)

## Logo files
The logo is the client's shell-and-palm mark, redrawn as clean vector artwork ("Rindhali" in Great Vibes, "THODDOO" in Oswald, both converted to outlines so they look the same everywhere).
- `logo-stacked.svg` / `logo-stacked.png` – main logo (shell above the name), for print, signage and social media
- `logo.svg` – horizontal version (shell left of the name), for letterheads and wide spaces
- `logo-stacked-white.svg`, `logo-white.svg` – white lettering for dark backgrounds
- `logo-mark.svg` – shell only (favicon, profile pictures); `apple-touch-icon.png` – phone home-screen icon
- Colours: shell `#C5CDD7`, lines `#7C7F83`, lettering `#141414`

## Homepage video
`assets/hero-thoddoo.mp4` (1080p, desktop) and `assets/hero-thoddoo-720.mp4` (phones) are a 10-second seamless loop of slow drone-style moves over three Thoddoo aerial photos, with `assets/hero-thoddoo-poster.jpg` as the still shown while it loads (and for visitors who turn off motion). To use real drone footage later, replace these two MP4 files with the same names.

## Island photo credits
The `assets/thoddoo-*.jpg` photos are of Thoddoo and come from Unsplash under the Unsplash License (free for commercial use, no attribution required; credited on the Thoddoo page anyway): Adam Juman (@jumanjiphotos), Aaim Zameer (@aimview, `thoddoo-farm-lane`) and SnapSaga (@catauggie, `thoddoo-boat-sunset`).

## Water-activities video
`assets/marine-life.mp4` (1080p) and `assets/marine-life-720.mp4` (phones) are a 10-second seamless loop of 60 fps underwater clips played at half speed. It appears in the "Under the water" section on the Home and Thoddoo pages, and only loads and plays while that section is on screen. The clips come from Pexels under the Pexels License (free for commercial use, no attribution required): Dii Holidays (snorkeller with manta), JUN HO LEE (turtle, reef fish) and Vikas Patel (manta, Maldives). Apart from the Maldives manta, the clips are general Indian Ocean marine life, not filmed at Thoddoo, so the section is captioned "Marine life of the Maldives and Indian Ocean".

## "Book direct" window and app install
- A "Book direct for a better rate" window opens 2.5 seconds after a visitor arrives, once per visit (not on Contact or Privacy). Its WhatsApp button uses the number set at the top of `site.js`. The code is the block marked `"book direct" window` in `site.js`.
- `site.webmanifest` with `icon-192.png`, `icon-512.png` and `icon-maskable-512.png` lets phones offer "Install Rindhali Thoddoo" so guests can add the site to their home screen like an app.

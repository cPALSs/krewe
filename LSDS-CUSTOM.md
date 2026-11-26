# LSDS Adoption & Remaining Custom Code (`krewe`)

Wired onto `cPALSs/design-system@f5abee5` (`vendor/lsds/` + `lsds.lock.json`).

## What was wired

- **Theme & Shell:** All 7 static HTML pages (`/`, `/golden-harvest/`, `/history/`, `/fund/`, `/media/`, `/media/eglny-2026/`, `/media/golden-harvest-2026/`) set `data-ls-theme="verdant"` and `data-ls-scheme="dark"`, link `/vendor/lsds/lsds.css` and `/vendor/lsds/themes/verdant.css` before `/site.css`, and load `/vendor/lsds/lsds.iife.js` at the end of `<body>`. `/vendor/lsds/fonts/metropolis.css` is intentionally skipped so Krewe keeps its existing Fraunces + Be Vietnam Pro typography.
- **Lightbox:** Migrated the custom photo/video/YouTube viewer (`#photo-gallery-lightbox`, `ensurePhotoLightbox`, `initPhotoGalleryLightbox`, `pauseGalleryLightboxVideo`, `clearGalleryLightboxYoutube`, `showGalleryLightboxYoutube`, `galleryWatchOnYoutubeLabel`, and `.photo-lightbox*` CSS) to the LSDS lightbox primitive (`data-ls-lightbox`, `data-ls-lightbox-group="parade-gallery"`, `data-ls-lightbox-src`, `data-ls-lightbox-video`, `data-ls-lightbox-poster`, `data-ls-lightbox-youtube`, `data-ls-lightbox-alt`). Dropped redundant lightbox chrome i18n keys (`gallery.lightboxLabel`, `gallery.lightboxVideoLabel`, `gallery.close`, `gallery.prevItem`, `gallery.nextItem`, `gallery.prevPhoto`, `gallery.nextPhoto`, `gallery.watchOnYoutube`) because LSDS provides built-in `en`/`vi` labels from `<html lang>`.

## Line counts (before → after)

| File | Before | After | Delta |
|---|---:|---:|---:|
| `site.css` | 2,764 | 2,593 | -171 (-6.2%) |
| `site.js` | 2,070 | 1,893 | -177 (-8.6%) |

## Remaining custom CSS / JS

| Area | Location | Notes / future DS candidate |
|---|---|---|
| **Palette & typography tokens** | `site.css` (`:root`) | Still defines `--ink`, `--jade`, `--jade-deep`, `--jade-mid`, `--gold`, `--font-display` (Fraunces), `--font-body` (Be Vietnam Pro); can bridge to `--ls-*` tokens in a future pass. |
| **Buttons** | `site.css` (`.btn`, `.btn-primary`, `.btn-ghost`), HTML | Custom button styles remain; candidate for `.ls-btn*`. |
| **Header & mobile nav drawer** | `site.css` (`.site-header`, `.site-nav*`), `site.js` | Custom nav + EN/VI language toggle; candidate for LSDS `nav-shell` + `lang-switch`. |
| **Doc layout & scroll-spy** | `doc-scroll.js`, `site.css` (`.doc-layout`, `.toc*`) | Used on `/golden-harvest/` and `/history/`; candidate for LSDS `doc-layout` + `initDocScroll`. |
| **Home hero carousel, History carousels, Formation diagram, Wishlist, Photo gallery grid** | `site.css`, `site.js` | Page-specific editorial layouts and media cards; gallery cards (`.photo-gallery*`) intentionally kept as-is and wired to `data-ls-lightbox`. |

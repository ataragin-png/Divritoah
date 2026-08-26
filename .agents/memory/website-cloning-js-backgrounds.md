---
name: Cloning sites with JS-driven background images
description: How to find the real hero/background image on a site when webFetch or raw HTML fetch only turns up unrelated decorative images.
---

When cloning a site's hero/background imagery, a plain `fetch`/webFetch of the raw HTML can surface the wrong images entirely — e.g. a small decorative graphic embedded in a contact form, or a gallery thumbnail — while the actual full-bleed hero photo is injected by a JS slideshow/carousel widget and never appears as a static `<img src>` or inline `style` in the served HTML.

**Why:** Many page builders (Wix and similar) implement hero backgrounds as a rotating set of `background-image` divs applied via JS after load, sometimes with hashed filenames (`bg-<hash>.jpg`) that have no relation to the `<img>` tags found in initial markup.

**How to apply:** If a downloaded "hero" image doesn't visually match the live screenshot, don't guess further from HTML text — launch Playwright (chromium is already available under `/nix/store/.../playwright-browsers-chromium/chromium-*/chrome-linux/chrome`, install `playwright` via pip if missing), load the page, wait a few seconds for JS, then `document.querySelectorAll('*')` and read `getComputedStyle(el).backgroundImage` for every element to collect all real background URLs. Cross-check against the earlier screenshot to pick the right one(s).

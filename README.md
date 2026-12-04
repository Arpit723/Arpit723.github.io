# Add AmazonMini screenshots to Arpit723.github.io

This package adds the three AmazonMini SwiftUI screenshots to the AmazonMini
project card in your portfolio, using the same gallery style as the AI Journal
and Interview Prep cards.

## What changed

1. Three new files in `assets/`:
   - `assets/amazon-mini-1.png` — product listing with category filters
   - `assets/amazon-mini-2.png` — product detail with reviews and quantity picker
   - `assets/amazon-mini-3.png` — cart with quantity steppers and checkout
2. `index.html` — a screenshots gallery added to the AmazonMini card,
   right after the "Source code" link:

```html
<div class="shots" aria-label="AmazonMini screenshots">
  <figure data-file="assets/amazon-mini-1.png"><img src="assets/amazon-mini-1.png" alt="AmazonMini product listing with category filters" onerror="this.parentElement.classList.add('missing')"></figure>
  <figure data-file="assets/amazon-mini-2.png"><img src="assets/amazon-mini-2.png" alt="AmazonMini product detail with reviews and quantity picker" onerror="this.parentElement.classList.add('missing')"></figure>
  <figure data-file="assets/amazon-mini-3.png"><img src="assets/amazon-mini-3.png" alt="AmazonMini cart with quantity steppers and checkout" onerror="this.parentElement.classList.add('missing')"></figure>
</div>
```

No CSS changes were needed — the page already has the `.shots` gallery style.

## How to apply (Option A — easiest, apply the patch)

Copy this folder to your Mac, then in Terminal:

```bash
cd /Users/arpitparekh/Documents/GitHub/Arpit_Portfolio_Repo/Arpit723.github.io
git apply /path/to/amazon-mini-screenshots.patch
git add assets/amazon-mini-1.png assets/amazon-mini-2.png assets/amazon-mini-3.png index.html
git commit -m "Add AmazonMini screenshots"
git push
```

The patch is based on the current GitHub HEAD of `Arpit723.github.io`
(commit `61483c5` — "Update resume PDF link"). If `git apply` reports a
conflict because your local copy has uncommitted edits, use Option B instead.

## How to apply (Option B — copy files manually)

1. Copy `assets/amazon-mini-1.png`, `amazon-mini-2.png`, `amazon-mini-3.png`
   into the `assets/` folder of your repo.
2. Open `index.html` from this package, find the `<article class="project">`
   block for **AmazonMini**, and copy the `<div class="shots">...</div>` block
   (shown above) into your `index.html`, right after the "Source code" link line.
3. Commit and push:

```bash
cd /Users/arpitparekh/Documents/GitHub/Arpit_Portfolio_Repo/Arpit723.github.io
git add assets/amazon-mini-*.png index.html
git commit -m "Add AmazonMini screenshots"
git push
```

## Verify after pushing

Open https://arpit723.github.io — the AmazonMini card should now show the three
phone screenshots in a horizontal row. GitHub Pages may take a minute or two to
rebuild. If a screenshot is missing, check the file names are exactly
`amazon-mini-1.png`, `amazon-mini-2.png`, `amazon-mini-3.png` in `assets/`
(the names are case-sensitive).

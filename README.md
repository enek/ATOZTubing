# ATOZ Tubing Services

Source for the ATOZ Tubing Services Ltd. website: **https://www.atoztubingservices.com/**

It's a static site in a single `index.html` file (HTML, CSS and a small script all in that one file) plus the images in `img/`. There are no frameworks, no build step, no server code and no database. The only outside resource is the Barlow font from Google Fonts.

---

## How it's hosted

The site is served for free by **GitHub Pages** directly from this repository.

| Item | Value |
|---|---|
| Hosting | GitHub Pages |
| Branch that is published | **`gh-pages`** |
| Custom domain | `www.atoztubingservices.com` (set by the `CNAME` file on `gh-pages`) |
| Build process | None — files are served exactly as committed |

> **Important:** only the `gh-pages` branch is live. The `master` branch is an old copy of the starting template (its `CNAME` still points to `atoz.enek.net`) and is **not** what visitors see. Make all website changes on `gh-pages`.

### Custom domain / DNS

The `CNAME` file in the root of `gh-pages` tells GitHub Pages which domain to answer for. Don't delete or rename it, or the custom domain will stop working.

The domain's DNS (managed at the domain registrar / DNS provider for `atoztubingservices.com`) must point at GitHub Pages:

- `www` → `CNAME` record to `enek.github.io`
- Apex `atoztubingservices.com` (optional, redirects to `www`) → `A` records to GitHub's Pages IPs: `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`

GitHub's current values are documented here: [Managing a custom domain for your GitHub Pages site](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/managing-a-custom-domain-for-your-github-pages-site).

The Pages settings (published branch, custom domain, "Enforce HTTPS") live in the repo under **Settings → Pages**. See [Configuring a publishing source for your GitHub Pages site](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site).

---

## How to modify the website

Any commit pushed to `gh-pages` is published automatically, usually within a minute or two. You can check progress under the repo's **Actions** tab (the "pages build and deployment" run).

### Option 1 — Edit in the browser (small text changes)

1. Go to https://github.com/enek/ATOZTubing and switch the branch selector to **`gh-pages`**.
2. Open the file (usually `index.html`) and click the pencil (Edit) icon.
3. Make the change, then click **Commit changes** and commit directly to `gh-pages`.
4. Wait a minute or two, then reload https://www.atoztubingservices.com/ (hard refresh with Ctrl+Shift+R / Cmd+Shift+R if you still see the old version).

To replace an image or brochure, open the `img/` or `files/` folder on `gh-pages` and use **Add file → Upload files**. Uploading a file with the **same name** replaces it without needing any HTML changes.

### Option 2 — Edit locally (larger changes)

```bash
git clone https://github.com/enek/ATOZTubing.git
cd ATOZTubing
git checkout gh-pages

# preview locally at http://localhost:8000
python3 -m http.server 8000

# after editing
git add .
git commit -m "Describe the change"
git push origin gh-pages
```

Preview locally before pushing — whatever is pushed to `gh-pages` goes live.

---

## Where things are

The site has five "pages" — Home, Thread Cop, ESP Spooling Divisions, Careers and Contact. They're all in `index.html`, each in its own `<div class="view" id="view-...">`, and the script at the bottom of the file shows one at a time. Each page has its own link: `/#threadcop`, `/#esp`, `/#careers`, `/#contact`.

| What you want to change | Where |
|---|---|
| Page title and search-engine description | Top of `index.html` (`<title>` and `<meta name="description">`) |
| Text on any page | `index.html`, inside that page's `view-...` block |
| Phone number / email | `index.html` — search for `tel:+17809032869` and `safety_hr@` (each appears in several places) |
| Footer | Bottom of `index.html` (`<footer>`) |
| Colours, fonts, spacing | The `<style>` block at the top of `index.html` (the colours are the `--` variables at the start; the second set is for dark mode) |
| Logo | `img/atoz-logo.png` (`img/ATOZLOGO.ai` is the Illustrator source file) |
| Browser-tab icon | `img/favicon-32.png` and `img/favicon.png` — the green drop cut from the logo |
| Photos | `img/truck-hero.jpg`, `img/truck-gallery.jpg` (ATOZ's own truck); `img/wellhead.jpg`, `img/thread-inspection.jpg`, `img/esp-spooling.jpg` (AI-generated illustrations; the Photos section intro says so) — uploading a file with the same name replaces it |
| Old service brochures | `files/brochure1.pdf`, `files/brochure2.pdf` — no longer linked from the site, kept in case anyone has the direct link |

The new site has no contact form and no map. The old site's Jotform form (ID `62876919236268`) and Google Maps API key are no longer used and can be retired in their own accounts.

---

## Troubleshooting

- **Change isn't showing:** confirm you committed to `gh-pages` (not `master`), check the Actions tab for a failed build, then hard-refresh the browser.
- **Site shows a GitHub 404 or the domain stops working:** check that the `CNAME` file still exists on `gh-pages` and contains `www.atoztubingservices.com`, and that **Settings → Pages** still lists that custom domain.
- **HTTPS warning:** in **Settings → Pages**, make sure "Enforce HTTPS" is ticked. GitHub issues the certificate automatically once DNS is correct.

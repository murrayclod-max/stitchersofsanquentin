# Stitchers of San Quentin — Website

Single-page site for the Stitchers of San Quentin fabric arts program.
Built with plain HTML/CSS (no build step, no dependencies).

## Files

- `index.html` — the website
- `CNAME` — tells GitHub Pages to serve on stitchersofsanquentin.org
- `images/` — all photos used on the site

## Deploy to GitHub Pages

1. Create a new GitHub repo (e.g., `stitchersofsanquentin`).
2. Upload all these files at the root of the repo.
3. Repo → Settings → Pages → Source: `main` branch, folder `/ (root)` → Save.
4. In GoDaddy DNS for `stitchersofsanquentin.org`, set these records:
   - Four **A records** (host `@`) pointing to:
     - `185.199.108.153`
     - `185.199.109.153`
     - `185.199.110.153`
     - `185.199.111.153`
   - One **CNAME record** (host `www`) pointing to `USERNAME.github.io`
5. Back in GitHub Settings → Pages, wait for "Enforce HTTPS" checkbox to become
   available (15 min – 1 hour after DNS propagates), then tick it.

## Editing

- Copy text: edit `index.html` directly. Sections are clearly commented
  (HERO, PROGRAM, PULL QUOTE, JOURNEY, LEGACY, GALLERY, HELP, FOOTER).
- Photos: drop a new image into `images/` and update the `<img src="">` in the HTML.
- Kit descriptions and Amazon links: search the HTML for `KIT 1`, `KIT 2`, `KIT 3`.
- Colors: CSS variables at the top of the `<style>` block (look for `--claret`,
  `--emerald`, `--marigold`, etc.).

## Before launch

- [ ] Confirm beanies photo is actually from San Quentin (residents are in white uniforms).
- [ ] Confirm "70+ active, 300+ waitlist" numbers with Charlotte.
- [ ] Verify all three Amazon wish list links resolve correctly.
- [ ] Aunt Charlotte signs off on the copy and photo usage.

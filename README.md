# DomainHaven website

The project website for [DomainHaven](https://github.com/domainhaven): a self-hosted, open-source tool that brings all your domains across all registrars into one place.

The site is built with [markdown-pages.js](https://github.com/schreibtischhelden/markdown-pages.js): plain Markdown files, rendered and sanitised in the browser. There is no build step and nothing is loaded from external servers.

## Structure

| Path | Purpose |
| :--- | :--- |
| `index.html` | The only HTML page; loads the library and the styles |
| `home.md` | Home page (set as `MarkdownPages.homeUrl` in `assets/js/config.js`, so this README stays the repository description) |
| `header.md`, `footer.md` | Header and footer on every page |
| `pages/*.md` | Further pages, linked as `?page=name` (e.g. `pages/about.md` → `?page=about`) |
| `assets/css/tokens.css` | Brand design tokens (`--dh-*`), copied from the `brand` repository |
| `assets/css/site.css` | Page styles, using only the token roles |
| `assets/img/` | Logo mark (also the favicon) and wordmarks, copied from the `brand` repository |
| `lib/markdown-pages/` | markdown-pages.js as a Git submodule – never edit files in here |
| `.github/dependabot.yml` | Opens a pull request when markdown-pages.js changes |
| `.nojekyll` | Stops GitHub Pages from running Jekyll over the Markdown files |

The brand files are copies, not links. When the brand changes, copy them again.

From markdown-pages.js the site uses `markdown-pages.js` and `assets/user-scripts.js` (light/dark toggle). The library's Pico-based `user-styles.css` is deliberately not loaded; the look comes from the brand tokens.

## Clone

The library is a submodule, so clone with:

```sh
git clone --recurse-submodules <url>
```

After a plain clone, run `git submodule update --init`.

## Preview locally

Pages are loaded with `fetch()`, which does not work from `file://`. Start any static web server in this folder, for example:

```sh
python -m http.server 8000
```

Then visit <http://localhost:8000>.

## Deployment

The site is published with GitHub Pages at <https://domainhaven.dev>:

- **Settings → Pages → Source:** *Deploy from a branch*, branch `main`, folder `/ (root)`. Pages checks out the public submodule automatically.
- **Custom domain:** `domainhaven.dev`, set by the `CNAME` file in this repository. Keep **Enforce HTTPS** on; `.dev` domains only work over HTTPS.
- **DNS** for the apex domain: `A` records to `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153` and `AAAA` records to `2606:50c0:8000::153`, `2606:50c0:8001::153`, `2606:50c0:8002::153`, `2606:50c0:8003::153`. Optionally a `CNAME` record `www` → `domainhaven.github.io.`
- Verify `domainhaven.dev` in the organisation settings (**Settings → Pages → Verified domains**) so no other account can claim it.

## Documentation

The documentation lives in the `domainhaven` repository under `docs/`. It will be mirrored into a `docs/` folder here by CI later; markdown-pages.js then serves it as `?docs=name` without further changes.

## To do

- Self-host Inter (the page uses the system font fallback until then)

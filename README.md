# NEXT-Competition.github.io

The organisation's landing page, served at <https://next-competition.github.io/>.

This repository is **only the landing page**. It is static — no build step, no
Jekyll, no Actions workflow. GitHub Pages serves the default branch at the root,
so a merge to `main` is the deploy.

## Where everything actually lives

| URL | Comes from | Published by |
|---|---|---|
| `/` | this repository | Pages, from the default branch |
| `/RoverSoftware/` | `RoverSoftware` → `docs/` (mdBook) | `RoverSoftware/.github/workflows/docs.yml` → its own `gh-pages` |
| `/RoverSoftware/apt/` | `RoverSoftware` → `packaging/` (`.deb`) | `RoverSoftware/.github/workflows/release.yml` → the same `gh-pages` |

Both of those are published by the `RoverSoftware` repository into **its own**
`gh-pages` branch. Nothing in this repository pushes to them, and nothing there
pushes to here — which is why neither side needs a cross-repository token.

> Because they are separate GitHub Pages sites, `/RoverSoftware/` requires Pages
> to be enabled on that repository: **Settings → Pages → Deploy from a branch →
> `gh-pages` / (root)**. If the handbook links here 404, that is the first thing
> to check.

## Layout

```
index.html          the landing page
404.html            styled not-found, also served for /RoverSoftware/* if Pages is off
assets/site.css     the console design tokens, same ones the handbook theme uses
assets/fonts/       Archivo + JetBrains Mono, vendored — no CDN request
assets/img/         screenshots, copied from the handbook's src/img/
.nojekyll           serve paths beginning with an underscore verbatim
```

## Editing

Open `index.html`. It is one file with no templating; the install commands are
literal so that what the page shows is exactly what you would type.

Two things are duplicated from `RoverSoftware` on purpose, and drift if that
repository changes:

- the **apt install commands**, which must match the release notes generated in
  `.github/workflows/release.yml`;
- the **package table**, which must match `packaging/debian/control` and
  `packaging/basestation/control`.

Both are version-independent, so they only need revisiting if the repository
URL, the suite (`stable main`) or a package name changes.

## Local preview

```bash
python3 -m http.server 8000
```

Then open <http://localhost:8000>. The `/RoverSoftware/` links will 404 locally —
they resolve only on the deployed site.

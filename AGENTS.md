# AGENTS.md

Guidelines for AI agents working on this repository.

## Project Overview

Personal website and blog of **Kevin Valmorbida** (Software Engineer), hosted at
[kevinvalmo.github.io](https://kevinvalmo.github.io).

The site is intentionally built with **plain HTML and CSS only** — no frameworks,
no build pipeline, no package manager, no bundler. Every file served is the file
as written. Keep it that way.

## Repository Structure

```
.
├── .github/
│   └── workflows/
│       ├── build-deploy.yaml   # GitHub Actions: deploy to GitHub Pages on push to main
│       └── check-links.yaml    # Link checker (lychee): on push and weekly, never blocks deploys
├── about/
│   └── index.html              # Redirects to / (kept for old links)
├── blog/
│   ├── index.html              # Blog listing (post cards)
│   ├── back-to-simplicity.html
│   ├── enhanced-software-engineers.html
│   └── my-first-post.html
├── design/
│   └── index.html              # Design system documentation, linked from the footer ("Colophon")
├── public/
│   ├── style.css               # Single shared stylesheet
│   ├── fonts/                  # Self-hosted woff2 fonts (Instrument Sans, Instrument Serif) and their OFL licences
│   ├── *.jpg                   # Hero / thumbnail images (full and .low variants)
│   ├── *.avif                  # AVIF copy of each hero image, served first via <picture>
│   ├── *-icon.png, *-icon.svg  # Icons of the app and the open source projects (home page cards)
│   ├── favicon.svg             # Favicon (modern browsers)
│   └── apple-touch-icon.png    # 180×180 icon for iOS home screens
├── 404.html                    # Custom 404 page (served by GitHub Pages)
├── index.html                  # Home / About page (photo, intro, about, projects, latest posts, contact)
├── favicon.ico                 # Legacy favicon (browsers and crawlers request /favicon.ico)
├── feed.xml                    # Atom feed of the blog (hand-written)
├── sitemap.xml                 # Sitemap (hand-written), also lists the Function Injection (/function-injection/) and dbmcp (/dbmcp/) sites, each from its own repo
├── robots.txt
├── llms.txt                    # For AI assistants: who Kevin is, the open source projects, the apps, the posts (hand-written)
├── AGENTS.md                   # This guide (not deployed)
├── _post-template.html         # Template for new blog posts (not deployed)
├── .editorconfig
└── .nojekyll                   # Disables Jekyll if the Pages source is ever a branch
```

## Tech Stack

| Layer       | Technology                        |
|-------------|-----------------------------------|
| Markup      | Plain HTML5                       |
| Styling     | Plain CSS3 (custom properties)    |
| Hosting     | GitHub Pages                      |
| CI/CD       | GitHub Actions                    |
| Build step  | **None**                          |
| Dependencies| **None**                          |

## Architecture

- **No framework, no SSG, no bundler.** There is no `package.json`, no `node_modules`,
  no compilation step. Every `.html` file is served as-is.
- **Single stylesheet**: pages in a subdirectory link to `../public/style.css`, the root
  `index.html` to `public/style.css`. Do not add additional stylesheets or inline `<style>`
  blocks unless absolutely necessary.
- **Paths**: assets (CSS, images, icons) use relative paths, so pages still render when
  opened straight from disk. Navigation links are root-absolute (`/blog/`, `/design/`).
  **Exception: `404.html` must use root-absolute paths everywhere** (`/public/style.css`),
  because GitHub Pages serves it at whatever URL was requested.
- **Design tokens**: colours, spacing and layout sizes (`--container-width`,
  `--container-wide`, `--container-hero`, `--hero-height`) are defined as CSS custom
  properties in `:root` inside `style.css`. Always use those variables; never hardcode colour
  hex values in HTML or in new CSS rules (for translucent variants use `color-mix()` on a
  token; inline SVG draws with `currentColor`), and use only `--space-*` tokens for margins,
  paddings and gaps.
- **Fonts**: Instrument Serif (headings) and Instrument Sans (text) are self-hosted as latin
  `woff2` subsets in `public/fonts/`, declared with `@font-face` at the top of `style.css`,
  with their SIL OFL licences beside them. Never link a font CDN. Every page preloads the two
  upright faces (`instrument-sans.woff2`, `instrument-serif.woff2`) with
  `<link rel="preload" as="font" type="font/woff2" crossorigin>` right before the stylesheet,
  and the faces use `font-display: fallback`: together they keep the system font from
  flashing when moving between pages. The preload `href` must resolve to the same URL the
  CSS asks for, and `crossorigin` is required, or the font is downloaded twice.
- **Header and footer**: every page starts with one header row: the site name (linking to
  `/`) on the left, the main nav pills (Blog, About) on the right. It scrolls with the page.
  Every page ends with the dark footer: the credits and the text links Colophon (`/design/`),
  RSS, LinkedIn and GitHub. Secondary pages such as `/design/` are linked from the footer, not
  from the main nav.
- **Section headings** open with a markdown `##` in the accent red, added by CSS
  (`.container h2`, `.section-title`): never type it in the HTML.
- **Dark scheme**: `style.css` remaps the same `--color-*` tokens inside
  `@media screen and (prefers-color-scheme: dark)`. When adding a colour token, add its
  dark value there too and document both on the design page.
- **Images** live in `public/`. Each image has a full version (`*.jpg`, cropped to 2:1,
  max 1440px wide, JPEG quality ~80) used in article heroes and as `og:image`, an AVIF copy
  of it (`*.avif`, same size, AVIF quality ~55) that the hero `<picture>` serves first, and
  a thumbnail (`*.low.jpg`, cropped to 16:9 at 640×360, quality ~75) used in post cards.
  Always set `width`/`height` on `<img>`; hero images get `fetchpriority="high"`. In
  `blog/index.html` the first two post cards (the first row of the grid, visible without
  scrolling) load eagerly; the other thumbnails, and all three on the home page, get
  `loading="lazy"`. The home page opens with `rifugio-campogrosso` as its hero photo.
- **Structured data**: the home page (`ProfilePage` + `Person`) and every post
  (`BlogPosting`) carry a `<script type="application/ld+json">` block. It is data for
  search engines, not code: no JavaScript runs anywhere on the site. The home page also
  lists the open source projects (`SoftwareSourceCode`), each with the same `@id` its own
  site uses (`/function-injection/#library`, `/dbmcp/#source`) and the `Person` as author,
  so that the sites point at each other.
- **A new project site** (its own repo, served under `/<project>/`) is linked from four
  places here: a project card in "Things I've built" in `index.html`, the JSON-LD of `index.html`,
  `sitemap.xml` and `llms.txt`. If the meta description names the projects, it too (100–160
  characters).
- **Routing**: GitHub Pages serves `index.html` from each directory and resolves
  extensionless URLs, so `/blog/back-to-simplicity` serves `blog/back-to-simplicity.html`.
  **Post URLs are extensionless everywhere** (internal links, `canonical`, `og:url`,
  share links, feed, sitemap). The root `index.html` is the home/About page;
  `about/index.html` redirects to `/`.
- **`.nojekyll`** must remain at the repository root. The Actions-based deploy does not run
  Jekyll anyway (and leaves dotfiles out of the artifact), but the file keeps files starting
  with `_` working if the Pages source is ever switched back to a branch.

## Deployment

Deployment is fully automated via `.github/workflows/build-deploy.yaml`:

1. Triggered on every push to the `main` branch (or manually via `workflow_dispatch`).
2. `AGENTS.md` and `_post-template.html` are deleted from the runner's checkout, then the
   repository is uploaded as a GitHub Pages artifact (dotfiles excluded).
3. The artifact is deployed to the `github-pages` environment, one deployment at a time.

`.github/workflows/check-links.yaml` checks internal and external links with lychee on
every push and every Monday. It runs separately, so a broken link never blocks a deploy.

There is no staging environment. **Changes merged to `main` are live immediately.**

## Code Style

Follow `.editorconfig` for all files:

- **Encoding**: UTF-8 (no BOM)
- **Indentation**: 2 spaces (no tabs)
- **Trailing newline**: always insert one at end of file
- **Trailing whitespace**: always trim (except in `.md` files)

HTML/CSS conventions observed across the codebase:

- Comments use `<!-- Section name -->` to delimit major blocks (Header, Content, Footer).
- Class names are kebab-case (e.g., `post-card`, `hero-image-wrap`).
- All pages share the same header/footer structure — keep them consistent. The current
  page's nav link (or footer link, for `/design/`) carries `aria-current="page"`.
- Decorative emoji and arrows (`↗`, `→`) inside links and text are wrapped in
  `<span aria-hidden="true">`.
- Every public page's `<head>` contains: `<title>` ("Page — Kevin Valmorbida"),
  `meta description`, `link rel="canonical"`, `og:type`, `og:site_name`, `og:title`,
  `og:description`, `og:image` with `og:image:width`, `og:image:height` and
  `og:image:alt`, `og:url`, `twitter:card`, the favicon links, the feed
  `link rel="alternate"` and the two font preloads. **`og:image`, `og:url` and `canonical` must be absolute URLs**
  (`https://kevinvalmo.github.io/...`): social networks do not resolve relative paths.
- `meta description` and `og:description` are **100–160 characters**: LinkedIn's Post
  Inspector warns below 100, Google truncates snippets above ~160.
- The root `index.html` carries the `google-site-verification` meta tag for Google Search
  Console. **Never remove it**, or the site loses its verified ownership.

## Adding a New Blog Post

1. Copy `_post-template.html` to `blog/<slug>.html` and follow the checklist at its top.
2. Replace every `{{PLACEHOLDER}}`: title, subtitle (short, shown under the title),
   description (100–160 characters, for meta and Open Graph), slug, dates (ISO and human),
   hero image and its dimensions, tags, read-time estimate, and the body content — the
   JSON-LD block included.
3. Place the images in `public/`: `<name>.jpg` (2:1), `<name>.avif` (AVIF copy of the
   `.jpg`) and `<name>.low.jpg` (16:9, 640×360).
4. Add the post card to the top of `blog/index.html` following the existing pattern
   (thumbnail uses the `.low.jpg` variant). The first two cards load eagerly: the new card
   has no `loading="lazy"`, the card pushed to third place gets it.
5. Add the post card to "From the blog" in `index.html` and drop the oldest (keep the three
   newest): same markup as the listing, with an `<h3>` title, no tags, `loading="lazy"`.
6. Add an `<entry>` to `feed.xml` (newest first) and bump the feed's `<updated>`.
7. Add the post URL to `sitemap.xml`.

## What Agents Must NOT Do

- **Do not introduce any build tool, framework, or package manager** (no npm, no Vite,
  no Tailwind CLI, no Jekyll, no Next.js, etc.).
- **Do not add external CSS or JS CDN links** to pages.
- **Do not create additional stylesheets.** Extend `public/style.css` instead.
- **Do not hardcode colours.** Use the existing CSS custom properties.
- **Do not commit secrets, API keys, or personal data** beyond what is already public.
- **Do not modify `.nojekyll`** or remove it.
- **Do not alter the CI/CD workflows** without an explicit request from the owner.
- **Do not reformat or refactor files unrelated to the task at hand.**

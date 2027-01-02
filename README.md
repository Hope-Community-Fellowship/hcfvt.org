# Hope Community Fellowship website

Static website for Hope Community Fellowship in Addison, Vermont. Built with
[Hugo](https://gohugo.io/) and deployed with GitHub Actions to GitHub Pages.
This README is for developers and maintainers.

- Live site: <https://hcfvt.org/>
- Custom domain: `hcfvt.org` (apex domain), set in the repository's Pages
  settings. `www.hcfvt.org` and the GitHub Pages URL redirect to it. See
  [Custom domain and canonical link](#custom-domain-and-canonical-link).

## Stack

- **Hugo 0.173.2 extended**, pinned in `.github/workflows/gh-pages.yml`. There
  is no Node/npm build.
- **Theme:** [`alpha-church`](https://github.com/funkydan2/alpha-church) in
  `themes/alpha-church` (git submodule). Do not edit the theme. Override
  templates in `layouts/` and styles in `static/css/site.css`.
- **Hosting:** GitHub Pages via GitHub Actions.
- **Assets:** self-hosted fonts, a Font Awesome subset, and no Google Fonts.
  The only third-party script is the optional Google Analytics tag
  (`[params.analytics].ga4`).

## Quick start

```bash
git clone --recurse-submodules https://github.com/Hope-Community-Fellowship/hcfvt.org.git
cd hcfvt.org
hugo server --baseURL http://localhost:1313/
```

Open <http://localhost:1313/>. If you cloned without submodules, run
`git submodule update --init --recursive` first. Use Hugo extended 0.173.2.

The `--baseURL` flag sets the canonical link and `og:url` to the local
address; plain `hugo server` also works now that `baseURL` has no subpath.

Production-like build (same base URL that GitHub Pages uses today):

```bash
hugo --minify --cleanDestinationDir --destination public
```

`config.toml` sets `baseURL` to `https://hcfvt.org/`. The workflow overrides it
with `--baseURL "${{ steps.pages.outputs.base_url }}/"`, so links, the
canonical link, and `og:url` match the address where Pages serves the site.
Hugo caches generated files in `resources/`; `resources/`, `public/`, and
`.hugo_build.lock` are gitignored. There is no test suite. The basic check is
that `hugo` finishes without warnings or errors, then review the pages in a
browser.

## Repository map

| Path | Purpose |
| --- | --- |
| `config.toml` | Site settings: menu, contact details, address and worship values (JSON-LD), analytics ID, footer text, banner image, social links, custom CSS list. |
| `content/` | Page text and front matter. `_index.md` drives the home page; every other `.md` file is one page. |
| `layouts/` | Project overrides of theme templates; see [Templates and layout overrides](#templates-and-layout-overrides). |
| `assets/img/` | Source photos. Hugo resizes and converts them to WebP at build time. |
| `static/img/` | Files copied as-is. |
| `static/css/` | `icons.css` (Font Awesome subset) and `site.css` (site design). |
| `static/fonts/` | Self-hosted text fonts, subset icon fonts, and license files. |
| `themes/alpha-church/` | Upstream theme submodule. Leave it unmodified. |
| `.github/workflows/gh-pages.yml` | Build and deploy workflow. |
| `LICENSE` | License terms. |

## Templates and layout overrides

Hugo picks a file in `layouts/` before the same file in the theme:

- `layouts/baseof.html` - wraps inner page content in
  `<main id="main-content" tabindex="-1">`, then adds the footer and scripts.
- `layouts/index.html` - home page: banner, "Church on Sunday" card (static map
  and Google Maps link), feature cards, feature image, "Get in touch!" call to
  action. It bypasses `baseof.html`, so it has its own `<main>` wrapper.
- `layouts/single.html` - copy of the theme single page, changed for `.Title`
  and the responsive `<picture>` featured image.
- `layouts/404.html` - 404 content. Its home link uses `site.Home.RelPermalink`
  instead of a hard-coded `/`, so it works at the domain root and under a
  subpath such as the old GitHub Pages URL.
- `layouts/robots.txt` - allows crawlers and points to `sitemap.xml`.
- `layouts/_partials/header.html` - `<head>`: title, description, canonical
  link, Open Graph/Twitter tags, favicon, the Google tag (when configured), and
  a small `Church` JSON-LD block (name, address, share image, Sunday start and
  end time, phone, email, site URL, social links). It strips the theme CSS's
  Google Fonts and Font Awesome `@import` lines, builds the minified theme CSS
  with Hugo Pipes, and loads `params.customCSS` (`css/icons.css`, then
  `css/site.css`).
- `layouts/_partials/nav.html` - opens `<body>`, outputs the skip link,
  `#page-wrapper`, brand, and desktop menu. Marks the current page with
  `.active` and `aria-current="page"`.
- `layouts/_partials/mobilebar.html` - fixed top bar at 900 px and below, and
  the slide-out `#navPanel` menu. Inline JavaScript builds the panel from the
  desktop menu links and handles focus, `inert`, `aria-expanded`, Escape,
  outside clicks, and swipe. It moves itself right after the skip link.
- `layouts/_partials/banner.html` - home hero: title, subtitle, buttons, and
  the responsive banner photo.
- `layouts/_partials/footer.html` - brand, tagline, meeting line, social links,
  and copyright. It closes `#page-wrapper`.
- `layouts/_partials/contact.html` - phone and email buttons (`tel:` and
  `mailto:`) with icons, used in the home call to action.
- `layouts/_partials/picture.html` - responsive `<picture>` helper; see
  [Images](#images).
- `layouts/_partials/scripts.html` - only closing `</body>` and `</html>`.

Things to watch:

- `nav.html` opens `<body>` and `#page-wrapper`; `footer.html` closes them.
- `nav.html` sets the body class (`landing home` or `page-<name>`). Page CSS
  uses those classes, for example `body.home` and `body.page-whattoexpect`.
- The "What to expect" menu item is the outlined visitor button. CSS matches
  it by URL: `$isCta` and `.nav-cta` in `nav.html`, and
  `#navPanel .link[href*="whattoexpect"]` in `site.css` (also the forced-colors
  section). Update all of these if the button moves to another page.

### Updating the theme

The theme is pinned by the submodule commit. To update it:

```bash
git submodule update --remote themes/alpha-church
```

Then check the project files that depend on theme files:

- Compare `themes/alpha-church/layouts/single.html` with `layouts/single.html`
  and copy over any theme changes (keep `.Title` and the picture partial).
- Run `hugo` and confirm `layouts/_partials/header.html` still removes the
  Google Fonts and Font Awesome imports. The `replaceRE` patterns match the
  exact lines in the theme's `assets/css/main.css`; update the patterns if the
  theme changes them.
- If Font Awesome changes version or import path, update `static/css/icons.css`
  and rebuild the subset fonts (see
  [Add or change an icon](#add-or-change-an-icon)).
- Review the site in a browser, especially the home page (which overrides the
  theme index) and the mobile menu.

## Content and configuration

- **Page text:** edit `content/*.md`. Front matter fields in use are `title`,
  `description` (meta description and share text), and optional `images`
  (featured image path in `assets/img/`).
- **Home page:** `content/_index.md` holds the banner buttons, "Church on
  Sunday" text, four feature icons, feature image, and call to action.
- **Menu:** `[[menu.main]]` entries in `config.toml` (`name`, `url`, `weight`).
- **Home page title:** `[params].homeTitle` is added after the site name in the
  home page browser title and share title.
- **Church info:** `[params.contact]` holds phone and email. `[params.address]`
  (street, city, region, postal, country) and `[params.worship]` (day, time,
  endTime) feed the `Church` JSON-LD in `header.html`. `[params.footer].meeting`
  is the time and address line shown on every page; `[params.footer].directions`
  is the directions link for that line. Keep the meeting text and directions
  link in step with `[params.address]`. `[params.footer].copyright` is the
  copyright line. `[[params.links]]` holds
  footer social links (only Facebook now) and the JSON-LD `sameAs` links.
- **Analytics:** `[params.analytics].ga4` holds the Google Analytics 4
  Measurement ID (`G-...`). The Google tag (`gtag.js`) is added to `<head>` on
  every page. Set it to an empty string to load no Google tag.
- **Add a page:** create `content/my-page.md` with `title`, `description`, and
  body text, then add it to `[menu]` in `config.toml` if it should appear in
  the menu. Page URLs come from the file name, for example `/goodnews/`.
  `hugo new content/my-page.md` also works, but the archetype
  (`archetypes/default.md`) sets `draft: true`; remove that line (or set
  `draft: false`) before the page can be deployed.
- **Calendar file:** `static/hope-community-fellowship-sunday-service.ics` is
  the weekly Sunday service calendar file (10:00 to 11:15 AM). The home page and
  What to expect page link to it. Update the file if the time, address, or event
  details change, and keep it in step with `[params.worship]`.
- **Bible verses:** quoted verses use the Legacy Standard Bible (LSB). The
  quoted words are plain text in `content/*.md`; the theme's `bible_version`
  setting only controls Bible popup scripts, which this site does not load, so
  it cannot change the quoted text. Pages that quote the LSB end with the
  `scripture-notice` shortcode (`layouts/_shortcodes/scripture-notice.html`),
  which renders the required LSB copyright notice with links to LSBible.org
  and 316publishing.com. Update the quoted text, labels, and notice if the
  translation changes.

## Images

- **Processed photos (`assets/img/`)** go through
  `layouts/_partials/picture.html`. Reference them by path under `assets/`, for
  example `img/globe_optimized.jpg` in page `images:` front matter,
  `[params.banner].image`, or `[[feature_images.tile]].image`. Current files:
  `banner_optimized.jpg`, `freely-10057_optimized.jpg` (Children's Ministry),
  `globe_optimized.jpg`, `mountaincross_optimized.jpg`,
  `openbible_optimized.jpg`.
- The `picture` partial makes WebP files at 480, 800, and 1000 px (quality 72),
  keeps the original JPEG as fallback, and fails the build if the asset is
  missing. Parameters: `path`, `sizes`, `alt`, `loading`, `fetchpriority`.
- Each call passes a `sizes` string that matches how wide the image shows in
  the layout. If you change a layout width, update the matching `sizes` in
  `layouts/single.html`, `layouts/index.html`, or
  `layouts/_partials/banner.html`.
- **Copied files (`static/img/`):** `share.jpg` (1200x630 social share image;
  if replaced, update width, height, and alt text in `header.html`),
  `map-addison.jpg` (static map on the home page, links to Google Maps), and
  `biblestudy_optimized.jpg` (unused legacy image).

## Styles, fonts, and icons

CSS load order on every page:

1. `style.main.css` - theme CSS bundled and minified by `header.html`.
2. `css/icons.css` - small Font Awesome subset.
3. `css/site.css` - the site's full design. Put visual changes here, not in the
   theme.

`themes/alpha-church/assets/css/main.css` starts with imports for Google Fonts
(Source Sans Pro) and Font Awesome 7.3.1 (`all.min.css`). `header.html` removes
both lines while building `style.main.css`.

**Text fonts** are self-hosted in `static/fonts/`: Fraunces for headings and
Source Sans 3 for body text. Their `@font-face` rules are in `site.css`; the
license texts are `OFL-Fraunces.txt` and `OFL-SourceSans3.txt`.

**Icons:** `static/css/icons.css` defines only the icons in use, and the fonts
are subset copies in `static/fonts/fa-solid-subset.woff2` and
`static/fonts/fa-brands-subset.woff2`.

| Class | Type | Used for |
| --- | --- | --- |
| `fa-phone`, `fa-envelope` | solid | Home call-to-action buttons |
| `fa-handshake-angle`, `fa-church`, `fa-comments`, `fa-heart-pulse` | solid | Home feature cards |
| `fa-angle-down` | solid | Menu dropdowns (kept for future submenus) |
| `fa-facebook` | brands | Footer social link |

### Add or change an icon

1. Find the class and codepoint in
   `themes/alpha-church/assets/css/fontawesome/css/all.css` (Font Awesome Free
   7.3.1).
2. Add a rule to `static/css/icons.css`, for example
   `.fa-star { --fa: "\f005"; }`.
3. Rebuild the subset font so the glyph exists. Install fontTools and Brotli
   (`pip install fonttools brotli`), then run `pyftsubset` from the repository
   root. Current solid subset:
   ```bash
   pyftsubset themes/alpha-church/assets/css/fontawesome/webfonts/fa-solid-900.woff2 \
     --unicodes="U+F086,U+F095,U+F0E0,U+F107,U+F21E,U+F4C4,U+F51D" \
     --flavor=woff2 --output-file=static/fonts/fa-solid-subset.woff2
   ```
   Add the new codepoint (for example `U+F005` for `fa-star`) to the list. For
   brand icons, subset `fa-brands-400.woff2` to
   `static/fonts/fa-brands-subset.woff2` (currently `U+F09A`).
4. Check that the icon draws in the browser. License details:
   `themes/alpha-church/assets/css/fontawesome/LICENSE.txt`.

## Accessibility notes

- "Skip to content" is the first focusable item on every page and points to
  `#main-content`. `<main>` has `tabindex="-1"` and a `scroll-margin-top` that
  matches the fixed header height (76 px on desktop, 64 px on mobile), so the
  page title stays visible below the header after the jump.
- While the mobile menu is open, `#page-wrapper` and the skip link are `inert`;
  the mobile bar (brand and menu button) stays usable. Escape closes the menu
  and focus returns to the menu button.
- Focus outlines come from `site.css`, including a forced-colors section for
  Windows High Contrast mode. The page language is set from
  `params.languageCode` (`en-US`).
- Keyboard check after template changes: press Tab, confirm "Skip to content"
  shows, press Enter, and confirm focus lands in `<main>` with the title
  visible below the header.

## Deployment

- Push to `master` runs `.github/workflows/gh-pages.yml`. It checks out the
  repository with submodules, installs Hugo 0.173.2 extended, configures Pages,
  runs `hugo --minify --baseURL "${{ steps.pages.outputs.base_url }}/"`,
  uploads the artifact, and deploys with `actions/deploy-pages`.
- Pull requests run only the build job. You can also run the workflow by hand
  with `workflow_dispatch`.
- In the repository's GitHub Pages settings, the source must be "GitHub
  Actions". With a GitHub Actions workflow, the custom domain is set only in
  the Pages settings; a `CNAME` file has no effect.

### Custom domain and canonical link

The site is served at `https://hcfvt.org/` (apex domain). `www.hcfvt.org` and
the GitHub Pages URL
(`https://hope-community-fellowship.github.io/hcfvt.org/`)
redirect to it. The repository is named `hcfvt.org`, which matches the site
address. Because the site uses a custom domain, a later repository rename will
not change the live address; only the GitHub Pages URL changes.

`config.toml` sets `baseURL` to `https://hcfvt.org/`, and every page has
`<link rel="canonical">` and `og:url` set to `.Permalink`. The workflow
overrides the base URL with the Pages `base_url` output, which follows the
custom domain in the repository's Pages settings. Keep the two in step.

Current setup:

- DNS at Cloudflare: `hcfvt.org` has four `A` records for `@`, pointing to
  `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, and
  `185.199.111.153`. `www` is a `CNAME` to
  `hope-community-fellowship.github.io`. All records are **DNS only** (grey
  cloud); the Cloudflare proxy stops GitHub from getting an HTTPS certificate.
- The custom domain is set only in the repository's Pages settings (Settings →
  Pages → Custom domain). Do not add a `static/CNAME` file; the workflow
  ignores it.
- Domain verification is separate from serving: add the `TXT` record from
  organization settings → Pages → Add a domain (step 1 below) and keep it. It
  stops other GitHub accounts from using the domain; the site serves without
  it.

To connect another domain:

1. Register the domain. To protect it from takeover, verify it first: open your
   GitHub account or organization settings, go to Pages → Add a domain, add
   the `TXT` record GitHub shows, and click **Verify**. Keep the `TXT` record.
2. Set it as the custom domain in the repository's Pages settings (Settings →
   Pages → Custom domain). Do this before you change DNS.
3. At the DNS provider, add the records GitHub lists: four `A` records for the
   apex to the GitHub Pages IPs above, and a `CNAME` to
   `hope-community-fellowship.github.io` for `www` and any other subdomain.
   GitHub redirects between the apex domain and `www`. Keep records **DNS
   only** if the provider offers a proxy, as in the current setup above.
4. Wait for the DNS check to pass. A new domain can take a few minutes to a few
   hours to show up in DNS. A "domain does not exist" answer can stay cached
   for up to one hour, so the GitHub error can stay after the records are
   correct. When the check passes, GitHub issues the HTTPS certificate. Then
   turn on **Enforce HTTPS** in Pages settings.
5. Set `baseURL` in `config.toml` and the "Live site" line at the top of this
   README to the new domain, then commit and push to `master`.
6. Open a page and confirm the canonical link shows `https://<new-domain>/...`.

## License

`LICENSE` covers the site: the text, photos, and logo belong to Hope Community
Fellowship, all rights reserved. Third-party parts keep their own licenses:

- Theme: Creative Commons Attribution 3.0 Unported
  (`themes/alpha-church/LICENSE.md`).
- Font Awesome: see
  `themes/alpha-church/assets/css/fontawesome/LICENSE.txt`.
- Fraunces and Source Sans 3: SIL Open Font License 1.1
  (`static/fonts/OFL-Fraunces.txt`, `static/fonts/OFL-SourceSans3.txt`).

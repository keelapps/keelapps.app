# Maintaining this site

Conventions for editing keelapps.app. The rules that carry consequences beyond
this repository — the frozen URLs and the in-force legal text — are in
[`README.md`](README.md); this file is how the site is built and checked.

## Why the paths look like this

Pages are laid out as `/<app>/<document>/` rather than `/<app>-<document>.html`:

```
/accesslens/privacy/
```

Marketplace listings and app install flows link to these URLs, and a submitted
privacy policy URL is awkward to change afterwards. Keeping app and document as
separate path segments means a second app is a new directory rather than a new
repository, and moving to the custom domain was a `CNAME` file — the paths, and
therefore every URL already handed to Atlassian, stayed exactly as they were.

## Adding a page

Drop an `index.html` at the right path and push. There is nothing to build.
Copy the `<head>` block, an empty `<header class="masthead"></header>` and a
footer holding only the page's `<p class="footer__fine">`, then run
`tools/make-chrome`. Without a build step there is no include mechanism, so
the chrome is repeated in every file — and written there by that script rather
than by hand.

## The chrome is generated

`tools/make-chrome` writes the parts more than one page carries:

- the masthead — the lockup, the app a page belongs to and that app's three
  pages, and its "Try it free" button once it has a Marketplace listing (or
  "Install free" when the app has an `<slug>/install/` page instead, as
  Bitbucket apps do: they install from the developer console);
- the footer — every app by product, then the page's own fine print, which it
  reads back out of the page and keeps;
- the home page's catalog, between `<!-- fleet:begin -->` and `<!-- fleet:end -->`;
- the list of guides, between `<!-- guides:begin -->` and `<!-- guides:end -->`:
  all of them on `/guides/`, the newest six on the home page. A new guide only
  needs its `<h1>`, its meta description and its
  `<p class="manual__meta">Jira Cloud · Updated <time …>` line;
- each product page's "Guides on …" row, between `<!-- app-guides:begin -->`
  and `<!-- app-guides:end -->`: every guide that links to that app's
  Marketplace listing, so a guide reaches its product page by linking to the
  listing. A Bitbucket app's page carries no listing link (it installs from
  `/<slug>/install/`), so for those a link to `/<slug>/` in the guide's
  `<article>` counts instead. A page with no such guide keeps the two markers and nothing between;
- each product page's "more apps" row, between `<!-- related:begin -->` and
  `<!-- related:end -->`;
- the theme colours, the two font preloads and the Google tag in every `<head>`;
- the UTM tags on every link to the Atlassian Marketplace (below);
- the home hero's shelf of app icons by product, between `<!-- shelf:begin -->`
  and `<!-- shelf:end -->`.
- for an app listed in `DOCS` (AccessLens, Satchel and Mail Templates for
  Jira), the documentation sidebar between `<!-- docs-toc:begin -->` and
  `<!-- docs-toc:end -->`, the previous/next links between `<!-- docs-pager:begin -->`
  and `<!-- docs-pager:end -->`, and on `/<slug>/docs/` the list of every page
  between `<!-- docs-index:begin -->` and `<!-- docs-index:end -->`.

### Documentation split into one page per question

AccessLens, Satchel and Mail Templates for Jira keep `/<slug>/docs/` as a
Get started page and put each question on its own page under it
(`/satchel/docs/delete-attachments/`), so a search for that question lands on
the page that answers it. `DOCS` at the top of the docs section in
`tools/make-chrome` is the reading order and the sidebar labels. A new page is
an `index.html` with the two markers, its `<h1>` and a meta description, plus
a row in `DOCS`; the script refuses a docs page that is not listed. The other
apps still have one documentation page each.

### Get started in three steps

Every app's documentation opens with three numbered steps (`<ol class="steps">`),
worded like the app's own Get started page so the site and the app say the
same thing. Each step carries the production screenshot of that screen in a
`<figure class="step-shot">`, linked to the file so a click opens it full size.
The files are `assets/screenshots/docs/<slug>-<n>.webp`: cropped from the 2x
production captures in the app repo's `docs/brand/screenshots/production/`,
about 1760 px wide, webp quality 82. Give each `<img>` its real `width` and
`height`, `loading="lazy"`, and alt text that says what the screen shows. Only
production captures with demo data: never a dev site, and never a screen that
shows something the app no longer allows. A step with no such capture yet goes
without a picture.

## What's new and the 404 page

`/changelog/` lists the changes a buyer would care about, newest month first.
An entry goes in only once it is live: merged and deployed to production, so
a change sitting on main waiting for a deploy waits here too. Each row is an
`<li class="change">` with its kind (New, Improved, Fixed, Security,
Quality), the apps it touched as icon links, and one or two plain sentences;
link the jira.atlassian.com ticket it answers when there is one. Leave out
wording tweaks, dependency updates and anything only we would notice.

`404.html` is what GitHub Pages (and the Cloudflare preview) serves for an
address it cannot find. `tools/make-chrome` writes its masthead, footer and
shelf of app icons like any other page. Its small script offers the likely
page for an address that names an app the long way, such as
`/accesslens-for-jira/` → `/accesslens/`.

## Atlassian's icons and ours

Two kinds of icon tie the site to the Marketplace, and neither is drawn here:

- **Product icons** (`assets/atlassian/`): Jira, Confluence and Bitbucket, as
  Atlassian ships them in `@atlaskit/logo`. They sit beside the product's name
  — filters, card product lines, footer headings, a product page's "Works in" —
  and nowhere else. Never recolour them or set them next to the Keelapps mark;
  `assets/atlassian/README.md` has the source and the rules.
- **App icons** (`assets/apps/<slug>.svg`): each app's Marketplace icon, copied
  from its repository's `docs/brand/app-icon.svg`. They appear on the app's
  card, in its masthead crumb, at the top of its product page and on the home
  page's shelf, so a buyer who found the app in Marketplace search sees the
  same tile here. A new app needs its icon copied in.

A card carries no copy of its own. Its headline is the product page's `<h1>`,
its demo length the page's `VideoObject` duration, its way in — "Get it on
Marketplace", "Install free" or a "Coming soon" mark — whether the page's intro
links to a listing or an install page, and its picture whatever
`tools/make-card-images` made from the app's card source. What is true of every
app is not repeated on every card; the hero says it once. Edit the product page,
then:

```sh
tools/make-card-images          # only if a card source changed
tools/make-chrome               # rewrite the chrome in every page
tools/make-chrome --check       # non-zero if any page has drifted
```

### The card's picture

Twelve screenshots of twelve different screens only read as a set when each
shows the same amount of interface at the same scale, framed the same way. So
a card does not show the product page's `og:image` shrunk down: it shows a
window onto the app, and the window is fixed.

- **The source** is `assets/screenshots/cards/source/<slug>.png`: exactly
  560 × 373 CSS pixels of the app's own screen, captured at a device scale
  of 2 (1120 × 747). It starts at the top-left of the app's surface — its
  heading or panel, or the page title for an app that lives in the byline —
  and holds no Jira or Confluence navigation, no sidebar, no modal backdrop,
  no other app's UI and no personal name. Production install, current release.
  `tools/make-card-images` has the full rules and refuses a source of the
  wrong shape.
- **The frame** is `site.css`: a deep-water plate — the ground the Marketplace
  cards and the demo posters use, lifted to the tint on the dark plate — with
  the interface set 7% in from the left and 10% down, running off the right
  and bottom edges. Nothing about the frame is baked into the image. A phone
  gets the pictures too.

The home page's hero shows three of the same images as windows: one app for each
Atlassian product, all the same size, so that no app reads as the lead.

### The product page's two screens

Under "What it does", each product page shows two more screens
(`.screens` in `product.css`), on the same plate and by the same rules as a card
source: 560 × 373 CSS pixels at a device scale of 2, production install, current
release, demo data only. They live in `assets/screenshots/features/<slug>-1.webp`
and `-2.webp`. Pick the two screens the demo poster does not show, and caption
each with what the reader is looking at. Coverage and Releases carry their
second picture further down instead.

When an app's interface changes, replace its card source, its demo poster and
these two together, or the page shows two versions of the app at once.

Adding an app is a row in `APPS` at the top of `tools/make-chrome`, its three
pages, a card source, and those two scripts. The home page counts the fleet in words ("Fourteen
apps, each for one job.", "See all fourteen apps"). Those are copy and change by
hand.

## Marketplace links carry UTM tags

Every `<a>` that leads to `marketplace.atlassian.com` gets four tags from
`tools/make-chrome`, so the Marketplace's attribution reports and GA say which
page, and which button on it, sent a visitor:

| Tag | Value |
| --- | --- |
| `utm_source` | `keelapps.app` |
| `utm_medium` | `referral`, always |
| `utm_campaign` | the page: its path with `/` as `-` (`accesslens-docs`, `guides-jira-permission-audit`), or `home` |
| `utm_content` | where on the page: `masthead`, `hero`, `pricing`, `cta`, `card` (an app card's "Get it on Marketplace"), `body`, `footer` |

The medium is always `referral` because that is a word GA's default channel
groups know. It used to name the kind of page (`product`, `guide`, `home`), and
the Marketplace property filed every such visit under "Unassigned". The kind of
page is still readable from the campaign: an app slug alone is a product page,
`-docs` and `-privacy` are its documents, `guides-…` is a guide.

Write Marketplace links in a page without tags and run `tools/make-chrome`; it
replaces whatever tags a link already has, and `--check` fails on a link that
is missing them. The JSON-LD in `<head>` stays untagged.

Links posted elsewhere use the same four names. An Atlassian Community answer:
`utm_source=atlassian-community&utm_medium=referral&utm_campaign=<thread number>`,
plus `utm_content` naming the app when the answer links a listing.

## Analytics, and leaving our own visits out

Every page loads the Google tag for `G-P880MM0XEG`. The block in `<head>` is
written by `tools/make-chrome`, so edit it there, not in a page.

Open any page with `?internal=1` once in a browser you use for the site, and
that browser is marked as ours: the mark is `keelapps-internal=1` in
localStorage, and from then on the tag's `config` call carries
`traffic_type: 'internal'`, which the property's *Internal Traffic* data filter
excludes. `?internal=0` removes the mark. It is per browser profile, so do it
once in each browser and on each phone you look at the site from. A browser that
blocks site data simply stays unmarked.

The mark only reaches keelapps.app. Our own visits to the Marketplace listings
are measured by Atlassian's page, which this site cannot tag.

## The page is a cross-section

Every page is drawn as a hull cut at the waterline. The masthead, and on the
home and product pages the hero below it, sit on the tint (`--color-tint`) —
above the waterline. The hero's bottom rule is the waterline. The home page
sets the mark on it, keel hanging into the fleet; a product page sets its demo
across it, half above and half below. Everything under it is on the canvas,
and each page has at most one *deep* band (`.deep` in `site.css`) where the
plate inverts: the home page's four shared principles, a product page's
availability and call to action.

## Video embeds

A product demo is embedded as an `<iframe>` carrying **both** `src` and `srcdoc`.
Browsers render the `srcdoc` document and never fetch `src`, so the page loads
with no third-party request; the `srcdoc` is a same-origin page — `about:srcdoc`
inherits this site's base URL — holding the app's screenshot from
`assets/screenshots/` and a "Watch the demo, 1:06" button in one corner, clear of
the screen's own content, all wrapped in a link to the embed URL with
`autoplay=1`. Clicking navigates the iframe itself to YouTube. That click is the
first and only request to a third party, and it is the visitor's.

Copy the block from any live product page. The `<figure>` carries `id="demo"`:
the hero's "Watch the demo" link and every app card's "Demo" link point there,
so the only way to YouTube is still the visitor's click on the poster. Three
rules:

- The poster is a screenshot already in `assets/screenshots/`. Never a YouTube
  thumbnail — that would be a third-party request on load.
- Always `www.youtube-nocookie.com`, for both `src` and the link inside `srcdoc`.
- No script, and no bare YouTube iframe. The facade is the only embed form here.

The `srcdoc` document cannot see `root.css`, so its two colours are written out:
`#0F2536` (navy) and `#F4EFE6` (cream) — the same two materials, nothing new.
Cream is the tint the hero sits on, so the poster still matches the band it
straddles.

## Comparison tables

On a phone a table with four or five columns would push our own column off the
right edge, so under 44em `product.css` stacks each row: the question, then one
line per option. The label on each line is a `data-label` attribute that
`tools/make-chrome` copies from the column headings. Write the table as a plain
`<table class="compare">` and run the script.

## Search engines

`robots.txt` allows everything and points at `sitemap.xml`, which lists every
`index.html` in the tree. Nothing regenerates it on push, so after adding or
editing a page:

```sh
tools/make-sitemap              # rewrite sitemap.xml; run last, commit with the edit
tools/make-sitemap --check      # non-zero if a page is missing from it
```

A page's `<lastmod>` is the date of the last commit that changed what the page
says, not the last commit that touched the file. The masthead, footer, "more
apps" row, `<head>` boilerplate and UTM tags are left out of the comparison:
`tools/make-chrome` rewrites them on every page at once, and a sitemap that
dates all 49 pages to the same day is one search engines stop trusting.

IndexNow tells Bing (which feeds Copilot and ChatGPT search) and the other
IndexNow engines about changed pages within minutes of a deploy, instead of
waiting for the next crawl. `.github/workflows/indexnow.yml` runs after every
successful GitHub Pages deploy of `main` and calls `tools/indexnow`, which
submits each page whose `index.html` changed since the previous deploy, plus
`llms.txt`. Pages missing from `sitemap.xml` (the `noindex` install and
thank-you pages) are never submitted. Nothing to do by hand. To preview or resubmit:

```sh
tools/indexnow --dry-run origin/main~1 origin/main   # list the URLs, send nothing
```

Run the workflow by hand (Actions, IndexNow, Run workflow) to submit every URL
in `sitemap.xml`. The key file `a9964848687fb73b79acadd822f565ff.txt` at the
root proves we own the host: keep it, and keep its contents equal to its name.
Bing Webmaster Tools shows the submissions under IndexNow.

`coverage/llms-full.txt` and `releases/llms-full.txt` are plain-Markdown
references for AI coding tools, indexed by Context7 (context7.com) as their
own libraries. `coverage/llms-full.txt` is the pipe README
(`reporter/pipe/README.md` in coverage-for-bitbucket) plus the app's merge
checks and limits: when a pipe release changes the README or the version,
update it with the docs page. Context7 re-reads them on its own schedule; a
refresh can be asked for on the library's page there. `coverage/context7.json`
and `releases/context7.json` prove we own those two libraries (Context7's
claim check): keep them, unchanged.

The title of a product page leads with what people search for, then the app's
name (`Recurring tasks in Jira Cloud, on any schedule — Recur for Jira`). Its
`og:title` says the same. The demo's `VideoObject` keeps its own name.

Each product page ends with a Questions section: four questions people ask an AI
assistant or a search engine about the job the app does, each answered in two or
three sentences that name the app. Write them between `<!-- faq:begin -->` and
`<!-- faq:end -->` as `<h3>` question, `<p>` answer. `tools/make-chrome` rebuilds
the page's `FAQPage` block in `<head>` (between `<!-- faq-ld:begin -->` and
`<!-- faq-ld:end -->`) from those pairs, so never edit that block by hand. Every
answer restates something the page or the app's code already proves; a new claim
needs its source first, the same as anywhere else on the site.

Each live product page carries a hand-written `application/ld+json` block in its
`<head>` — a `SoftwareApplication` with its demo as a `VideoObject` — next to the
generated `FAQPage` above, and the home page
an `Organization`. It is data, not script: nothing executes and nothing is
fetched. Three rules:

- `name` is the app's current Marketplace listing name, `alternateName` the
  short name the page itself uses. Rename the listing, rename it here.
- `description` and `image` repeat the page's own meta description and
  `og:image`. There is no second set of copy to keep in step.
- The `Offer` says what `pricing-line` says. A coming-soon page gets no block
  until it has a listing to point `installUrl` at.

## CSS

Seven flat files, loaded in this order. Each page links the first four plus its
own:

| File | Contains |
| --- | --- |
| `reset.css` | Zeroing. Must load first so everything after it wins. |
| `root.css` | Design tokens only. No selector but `:root`. |
| `elements.css` | Unclassed element baseline — a page with only these three is already readable and on-brand. |
| `site.css` | Masthead, breadcrumb, buttons, eyebrow, the deep band, the app card, footer, asides, tables, pagination. |
| `home.css` / `product.css` / `manual.css` | One per page type. `manual.css` serves both docs and privacy. |

`elements.css` uses only bare tag selectors, so any component rule beats it on
specificity and nothing ever needs `!important`.

### Fonts

Outfit and Geist Mono are served from `assets/fonts/`: the Latin subsets of the
variable fonts from Google Fonts, about 55 KB together, each beside its SIL
Open Font License. `root.css` declares them, every page preloads both, and
`font-display: swap` shows the fallback in each stack until they arrive.
Characters outside the subset — the arrows in pagination — come from the
fallback face. Nothing is fetched from Google at run time.

### The palette is two colours, on white

From the Keelapps brand guide: navy and cream, plus coral for the ballast bulb
in the mark and **nothing else** — not links, not buttons, not emphasis. On the
light plate the reading ground is white, the ground of the Marketplace and of
Jira and Confluence themselves, and cream is the accent: the masthead, the hero
and the one principles band sit on it. On the dark plate navy is the ground and
cream the ink, as before. Every neutral on the site is ink at an alpha.

Two consequences worth knowing before editing:

- **Links carry no colour.** They are ink with an underline that darkens on
  hover. A coloured link would be a third material.
- **`--color-ink-faint` is 2.8:1 and must not carry text.** It is for the
  generated station numbers and list markers, which repeat what is beside them.
  Use `--color-ink-muted` (5.2:1) for anything a person has to read. Decoration
  that has to be faint — the slash in the masthead, the station
  numbers — is generated content, not text.
- **The deep band has its own dilutions.** On the inverted plate the ground is
  ink, so muted and faint text there is `--color-canvas-muted` and
  `--color-canvas-faint`, the ground at the same alphas.

## Checks before pushing

```sh
tools/check-legal-text          # in-force legal text is byte-identical vs HEAD
```

Each published privacy policy is wrapped in `<!-- legal:begin -->` /
`<!-- legal:end -->` sentinels and listed in the script's `PAGES`. Restyling and
re-tagging inside the sentinels is fine; rewording is not. The script diffs the
extracted prose and exits non-zero on any change, so a reword has to be
deliberate — and has to happen in the app repository at the same time.

A page newly added to `PAGES` fails until the commit that adds it lands. That
commit is the baseline; the failure is the script working, not a mistake.

```sh
tools/check-contrast.js         # paste into a devtools console, both schemes
```

Returns every text node below WCAG AA for its size, resolving alpha against what
it is actually painted on. Empty array is clean.

```sh
tools/make-chrome --check       # masthead, footer, cards and <head> up to date
```

The masthead is byte-identical across an app's three pages and differs between
apps; the footer's fleet is identical everywhere and its fine print is each
page's own. `--check` fails on any page that no longer matches what the script
would write.

## Local preview

```sh
python3 -m http.server 8000
```

Use a server, not `file://` — every stylesheet and asset is referenced from the
site root and those paths do not resolve under the file protocol.

## Previews

The live site is GitHub Pages: a push to `main` publishes keelapps.app, and
nothing below changes that. Cloudflare only serves previews, so a pull request
can be looked at before it is merged.

`wrangler.jsonc` describes the repository root as a static-assets Worker with
no script of its own, and `.assetsignore` keeps everything that is not the site
out of the upload — the tools, the Markdown, `CNAME`, the dot-directories. With
the repository connected to Workers Builds in the Cloudflare dashboard, every
push to a branch other than `main` uploads a preview version and the pull
request gets its `workers.dev` link. There is nothing to build, so the build
command is empty.

To try the same thing locally, `npx wrangler dev` serves exactly what a preview
would. Asset paths are site-absolute, so a preview works at the root of any
host; every page's canonical link still names keelapps.app.

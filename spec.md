# Cambodia Bible website: specification

This document describes what the site at **https://cambodiabible.app** does, how it is built, and the rules for adding to it. It describes the site as it stands in the repository; the open issues at the end list places where the code and this spec disagree or where a decision is still needed.

## 1. Purpose

Cambodia Bible publishes Scripture apps and other resources for the minority languages of Cambodia. The website:

1. Lets a visitor pick a language and find every place to get Scripture in that language: app stores, online readers, YouVersion, Bible.is, partner sites, keyboards, books and social media pages.
2. Hosts the privacy policies that Google Play and the Apple App Store require for Cambodia Bible's apps.
3. Hosts direct downloads (beta APKs, audio timing files) that are not yet in a store.
4. Points readers to the fonts they need to display the scripts.

Audience: speakers of these languages and the people who serve them, often on Android phones and slow connections. Store reviewers read the privacy pages.

## 2. Technology and hosting

| Item | Value |
|---|---|
| Framework | Astro (`astro` ^7.4), `output: "static"` |
| Site URL | `https://cambodiabible.app` (set in `astro.config.mjs`) |
| Hosting | Cloudflare Pages, connected to this GitHub repo |
| Build command | `npm run build` |
| Output directory | `dist/` |
| Runtime JavaScript | None. Every page is plain HTML and CSS. |
| Dependencies | Astro only. No CSS framework, no client-side libraries, no analytics on the website. |

Local commands: `npm install`, `npm run dev`, `npm run build`, `npm run preview`.

Constraints:

- The site must stay fully static. No server code, adapter, or client-side JavaScript unless there is a clear need.
- Files in `public/` are served as is at the site root (`public/badges/x.png` → `/badges/x.png`).
- Any `index.html`, `privacy.html`, `header.jpg` or `logoimage512.png` at the repository root is a leftover from the old GitHub Pages site. Astro does not serve them (see §9).

## 3. Source layout

```
astro.config.mjs            Astro config (static output, site URL)
src/
  layouts/SiteLayout.astro  Shared page shell: <head>, header, nav, banner, footer
  pages/
    index.astro             /              Language grid
    [language].astro        /<slug>/       One page per language
    about.astro             /about/
    fonts.astro             /fonts/
    privacy.astro           /privacy/      General privacy policy (PrivacyPolicy with no app)
    [app]/privacy.astro     /<app>/privacy/  Per-app privacy policy
  components/
    StoreBadge.astro        One link badge (store, online reader, partner site…)
    PrivacyPolicy.astro     Privacy policy text, general or per-app depending on props
  data/
    languages.js            List of languages (name + slug)
    apps.ts                 List of apps that get a privacy page
  styles/global.css         All site styles
public/
  header.jpg                Banner image
  logoimage512.png          Logo, favicon, and language card icon
  badges/                   Store and partner logos used by StoreBadge
  kachok/                   Kachok downloads (APK, timing files zip)
```

## 4. Pages and routes

All URLs end in a trailing slash (Astro's default directory output).

### 4.1 Shared layout (`SiteLayout.astro`)

Every page uses this layout. Props:

| Prop | Default | Use |
|---|---|---|
| `title` | `"Cambodia Bible"` | `<title>` and the banner heading. When the title is the default, the banner shows "Scriptures and language resources" instead. |
| `description` | `"Scripture resources for the languages of Cambodia."` | `<meta name="description">` |
| `currentPath` | `""` | Marks the matching nav link with `aria-current="page"` |

The layout renders, in order:

1. **Header**: logo and "Cambodia Bible" linking home; nav with Home, About, Fonts, Privacy.
2. **Banner**: `header.jpg` with a dark green left-to-right gradient, a gold "CAMBODIA BIBLE" kicker and the page title as `<h1>`.
3. **Main**: the page's content.
4. **Footer**: home link, tagline, link to `/privacy/`.

`<html lang="en">`, theme colour `#f5f2eb`, favicon `/logoimage512.png`.

### 4.2 Home `/`

- Heading "Choose a language".
- A grid of cards, one per entry in `languages.js`, in file order. Each card shows the logo, the language name and an arrow, and links to `/<slug>/`.
- Grid: 4 columns; 2 columns at 760px and below.

### 4.3 Language pages `/<slug>/`

Generated from `languages.js` by `getStaticPaths`. Current languages:

| Language | Slug | Resources shown |
|---|---|---|
| Brao | `brao` | YouVersion; Keyman keyboard |
| Bunong | `bunong` | Button linking to bvp-bunong.org |
| Cham | `cham` | Google Play (FCBH), online reader, Bible.is, two Kalaam Apps Google Play apps |
| Jarai | `jarai` | Google Play, App Store (JKB and Scripture Earth), online reader, two YouVersion versions; then Jarai Songs (Play and App Store), Bloom Library, three Facebook pages, Keyman keyboard |
| Kachok | `kachok` | Download buttons: Android APK (beta) and Ruth timing files zip |
| Khmer | `khmer` | Google Play, App Store, YouVersion |
| Kuy | `kuy` | YouVersion, Bible.is |
| Krung | `krung` | Google Play, App Store, online reader, Bible.is |
| Tampuan | `tampuan` | Google Play (Kalaam), YouVersion, online reader, Bible.is, eBible.org; then Tampuan Reader (ICC) |

Page structure:

- Page title `"<Name> Scripture"`.
- "← All languages" link back to `/`.
- A centred panel with the logo, "LANGUAGE RESOURCES" eyebrow, the language name as `<h2>`, and one line of intro text.
- Resource links, chosen by `language.slug === "…"` blocks inside `[language].astro`.
- When a language has two kinds of resources (Scripture, then other material such as songs, keyboards or partner sites), they go in two badge groups separated by `<hr class="resource-divider">`. Scripture comes first.
- A language with no block shows only the intro text.

### 4.4 About `/about/`

Short prose about Cambodia Bible and a link back to the home page for choosing a language.

### 4.5 Fonts `/fonts/`

Explains that display depends on the device and script, what to do when characters show as boxes, and links to:

- Busra font (SIL): https://software.sil.org/busra/download/
- Mondulkiri fonts (SIL): https://software.sil.org/mondulkiri/

### 4.6 Privacy policies

Both privacy pages render the same component, `PrivacyPolicy.astro`, so they always carry the same text and "last updated" date.

**General policy `/privacy/`** (linked in the nav and footer). Rendered with no `appName`: it applies to all Scripture apps published by `DEFAULT_DEVELOPER` and refers to "a Scripture app" throughout.

**Per-app policy `/<app>/privacy/`.** One page per entry in `src/data/apps.ts`. Google Play and Apple require a privacy policy URL that names the specific app and developer, which the general page does not do. These pages are not linked from the nav; their URLs go into the store listings.

The policy covers storage permission (for audio downloads), the non-identifying analytics that may be collected (device type, OS version, approximate city or country, books read) and sent to Google Analytics when online, that no personally identifiable information is collected, use, protection, no selling or sharing beyond trusted providers, consent, changes, and contact.

`App` fields:

| Field | Required | Meaning |
|---|---|---|
| `slug` | yes | URL segment, e.g. `jkb` → `/jkb/privacy/` |
| `name` | yes | App title **exactly** as on the store listing |
| `developer` | no | Developer name on the listing; defaults to `DEFAULT_DEVELOPER` (`"Cambodia Bible"`) |
| `androidId` | no | Google Play package name; listed on the page when set |
| `iosName` | no | App Store name when it differs from `name` |

Constants at the top of `PrivacyPolicy.astro`: `LEGAL_ENTITY` (empty), `CONTACT_EMAIL`, `WEBSITE`, `LAST_UPDATED`. The contact email must match the developer email on the store listing. Email links are wrapped in `<!--email_off-->` so Cloudflare does not obfuscate them.

Current apps: `jkb` → "JKB Jarai ព្រះគម្ពីរ​ចារាយ".

## 5. The `StoreBadge` component

Every outbound resource link on a language page is a `StoreBadge`. Badges go inside `<div class="resource-actions store-badges">`.

| `type` | Look | Default screen-reader label |
|---|---|---|
| `google` | Official Google Play badge image | "Get {name} on Google Play" |
| `apple` | Official App Store badge SVG | "Download {name} on the App Store" |
| `online` | Black badge, globe icon, "Read it / Online" | "Read {name} online" |
| `youversion` | Black badge, YouVersion logo, "Read it on / YouVersion" | "Read {name} on YouVersion" |
| `bibleis` | Black badge, Bible.is logo, "Listen on / Bible.is" | "Listen to {name} on Bible.is" |
| `site` | Light pill with the organization's `logo` and `text`, border and text in `color` (default ICC green) | "Read {name} on {text}" |

Props: `type`, `href`, `name` (used only in the label) are required. Optional: `appTitle` and `developer` (caption under the badge; copy them exactly from the store listing, including Khmer script), `logo`, `text`, `color` (for `site`), `label` (overrides the automatic label; use it when "Read … on …" reads wrongly, e.g. Facebook pages or keyboards).

All badges open in a new tab with `rel="noreferrer"`. The black badges are sized to match the 54px Apple badge; the Google Play PNG is shown at 80px with −13px margins to trim its built-in padding.

For a plain local download (e.g. Kachok), use `<a class="button" href="/…" download>` instead of a badge.

## 6. Visual design

Defined in `src/styles/global.css`; no other stylesheets.

- Colours: background `#f5f2eb`, panels `--paper #fffefa`, text `#242d2a`, `--green #245d4a`, `--green-dark #193f35`, `--gold #d3a85e`, `--muted #64716b`.
- Type: headings in Georgia (serif), body in Avenir Next / Segoe UI (sans-serif). Khmer and minority-language text relies on the reader's system fonts.
- Content width `min(1120px, 100% − 3rem)`; prose, privacy and language pages are capped at 800px.
- Breakpoints: 760px (nav wraps, grid to 2 columns), 420px (narrower margins, footer stacks).
- Minimum width 320px. `prefers-reduced-motion` disables transitions.

## 7. Accessibility requirements

- Decorative images use `alt=""`; badges carry a meaningful `alt` or `aria-label`.
- The current nav item has `aria-current="page"`.
- The banner has `role="img"` and an `aria-label`.
- Hover effects also apply on `:focus-visible`.
- New pages and components must keep these rules.

## 8. How to make common changes

**Add a language.** Add `{ name, slug }` to `src/data/languages.js` in the order it should appear. Add a `language.slug === "<slug>"` block in `src/pages/[language].astro` with its badges. Update the language list in `about.astro` and in the `index.astro` description.

**Add a resource to a language.** Add a `StoreBadge` to that language's block. Copy app title and developer exactly from the store listing. If the badge needs a new logo, put it in `public/badges/`.

**Add an app privacy page.** Add an entry to `apps` in `src/data/apps.ts`. Check the page at `/<slug>/privacy/`, then put that URL in the Play Console and App Store Connect.

**Change the privacy policy text.** Edit `PrivacyPolicy.astro` and update `LAST_UPDATED`. The change applies to `/privacy/` and every per-app page. Text that mentions the app should use `{app}` (mid-sentence) or `{App}` (sentence start) so it reads correctly in both versions.

**Host a download.** Put the file in `public/<language>/` and link it with a `download` button. Large binaries make the repo larger every time they change, so remove superseded versions.

**Deploy.** Push to `main`; Cloudflare Pages builds and publishes.

## 9. Open issues

These are places where the code and this spec disagree, or where a decision is needed:

1. **Kachok missing from text.** `about.astro`, the `index.astro` meta description and `README.md` list eight languages and leave out Kachok.
2. **Tampuan YouVersion link** points to the generic `https://www.bible.com/app`, not to the Tampuan version.
3. **Legacy root files.** `index.html`, `privacy.html`, `PrivacyPolicy.md`, `header.jpg` and `logoimage512.png` at the repo root are from the old GitHub Pages site and are not served by Astro. If no store listing still uses the old URLs, delete them.
4. **Bunong** uses a plain button rather than a `site` badge, unlike other partner sites.
5. **Hard-coded resources.** Language resources live in `if` blocks in one page file. With nine languages this works; if the list grows, move resources into `languages.js` as data and render them in a loop.
6. **`lang` attribute.** Pages are marked `lang="en"` although captions include Khmer script. Consider `lang="km"` on Khmer spans so screen readers and font fallback handle them correctly.

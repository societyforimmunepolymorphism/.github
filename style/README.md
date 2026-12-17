# SIP shared style ("Antibody")

One stylesheet for every Society for Immune Polymorphism web surface (HFX Submit, PHYCUS, future sites). Chosen in [issue #9](https://github.com/societyforimmunepolymorphism/.github/issues/9).

Files:

- `sip.css`: tokens (CSS custom properties) and components. Plain CSS. No build step, no web fonts, no CDN.
- `ecosystem.json`: canonical labels and default destinations for the shared public navigation.
- `ecosystem-nav.html`: copyable static navigation example.
- `ficus.svg`: the small ficus mark (pot plus three leaves) for footers.
- `preview.html`: static page that exercises every component. Open it in a browser next to `sip.css`.

Look: deep purple header, a four-colour logo stripe under it (sky 40%, orange 20%, green 20%, purple 20%), pill nav and buttons, 12px cards, pill badges, lavender footer, system font stack. Dark mode follows `prefers-color-scheme`. Motion is off under `prefers-reduced-motion: reduce`. A print stylesheet drops the nav and prints link URLs.

## Usage

```html
<link rel="stylesheet" href="sip.css">

<header class="sip-header">
  <div class="sip-wrap sip-bar">
    <a class="sip-brand" href="/">App name <small>Society for Immune Polymorphism</small></a>
    <nav class="sip-nav" aria-label="Main"><ul>
      <li><a href="/a" aria-current="page">Active</a></li>
      <li><a href="/b">Other</a></li>
    </ul></nav>
  </div>
</header>
<div class="sip-stripe" role="presentation"></div>
<main class="sip-wrap" id="main">...</main>
<footer class="sip-footer"><div class="sip-wrap">...</div></footer>
```

Components: `.btn` (also bare `button` and `.button`) with `.secondary`, `.danger`, `.small`; `.badge` with `.ok`, `.attn`, `.info`, `.err`; `.card`, `.card-grid`; `.table-wrap > table`; form elements (styled by element); `.messages > .message`; `.sip-footer`; `.sip-ficus` (inline SVG, see `preview.html`).

Nav pills use `white-space: nowrap`; when there are too many for one line the row of pills wraps, never the text inside a pill. Mark the current page with `aria-current="page"`.

## Tokens

| Token | Light | Dark | Use |
| --- | --- | --- | --- |
| `--sip-sky` | `#66d7fc` | same | stripe, active pill, dark-mode primary button |
| `--sip-orange` | `#ff922a` | same | stripe, ficus pot |
| `--sip-green` | `#008200` | same | stripe |
| `--sip-purple` | `#9872b2` | same | stripe |
| `--sip-lime` | `#7ffa4d` | same | accent (not used for text) |
| `--sip-sky-ink` | `#0a6a8c` | same | links, primary button |
| `--sip-orange-ink` | `#a34c00` | same | secondary button, attention badge |
| `--sip-green-ink` | `#006b00` | same | ok badge |
| `--sip-purple-ink` | `#5e3f7c` | same | info badge, focus ring (light) |
| `--sip-bg` / `--sip-surface` | `#ffffff` | `#16111f` / `#211a2e` | page, cards |
| `--sip-ink` / `--sip-muted` | `#1f1a29` / `#5f5870` | `#eee9f6` / `#bdb4cf` | text |
| `--sip-line` | `#ddd5ea` | `#3d3350` | borders |
| `--sip-header-bg` | `#33264a` | `#241a38` | header |
| `--sip-footer-bg` | `#f7f4fb` | `#1e1829` | footer, table head, code |
| `--sip-link` | `#0a6a8c` | `#7fdcfd` | links |
| `--sip-focus` | `#5e3f7c` | `#7fdcfd` | focus ring (`#66d7fc` inside the header) |
| `--sip-radius`, `--sip-pill` | `12px`, `999px` | same | shape |
| `--sip-font` | system-ui stack | same | type |

Override tokens on `:root` in an app stylesheet loaded after `sip.css`; do not edit the vendored copy.

## Contrast (WCAG 2.1 AA)

Computed with the WCAG relative-luminance formula. Text needs 4.5:1, focus ring and form borders 3:1. All pairs pass; none of the colours in the mockup needed adjusting.

| Pair | Light | Dark |
| --- | --- | --- |
| Body text on page | 16.96 | 15.54 |
| Muted text on page / footer | 6.74 / 6.19 | 9.34 / 8.70 |
| Link on page | 6.08 | 11.96 |
| Header text / nav text / header subtitle | 13.84 / 10.61 / 8.43 | 16.41 / 12.58 / 9.99 |
| Active pill (`#10303c` on sky) | 8.40 | 8.40 |
| Primary button | 6.08 | 9.60 |
| Secondary button | 5.35 | 8.44 |
| Badge ok / attn / info | 5.81 / 4.97 / 6.99 | 10.04 / 8.34 / 8.75 |
| Error text | 7.88 | 10.91 |
| Danger button | 8.15 | 9.20 |
| Focus ring (page / header) | 8.47 / 8.37 | 11.96 / 8.37 |
| Form border | 5.49 | 4.96 |

The raw logo colours are not used for text on white (sky 1.65:1, orange 2.2:1). The stripe and ficus are decorative.

## Vendoring and version pinning

Apps copy `sip.css` into their own static files and serve it themselves. Nothing loads from this repository at runtime.

1. Copy `style/sip.css` from a specific commit or release tag of this repository.
2. Keep the header comment and add one line under it: `Vendored from societyforimmunepolymorphism/.github@<commit-sha> (v<version>)`.
3. Put app-specific rules in a separate file loaded after `sip.css`.
4. To update, copy again from a newer commit, update the commit line, and review the diff. The `Version:` line in the file header follows semantic versioning: a minor bump adds components or tokens, a major bump renames or removes them.

## Ecosystem navigation

Copy `ecosystem-nav.html` above the site header and use the labels and order in `ecosystem.json`. Set `aria-current="true"` on the current service (or `page` for the exact page); remove it from the example when it does not apply. Keep this navigation public and give each application a single configurable value for each external destination.

The White Paper and Documentation destinations are planned PHYCUS routes and may not yet be available; the white paper has not been published here. Update the configuration and copied markup when destinations change.

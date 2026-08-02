# SKR Advisory — Website

A 4-page static website for a boutique consulting firm, built with plain HTML, CSS, and vanilla JavaScript. No build step, no framework, no dependencies to install.

> **This is a placeholder template.** The firm name, copy, team bios, email, phone number, and social links are all fictional. Replace them with real content before launch (see [Customization](#customization) below).

## Pages

| File | Purpose |
|---|---|
| `index.html` | Home — hero, service teasers, 3-step process, proof stats, quote, CTA |
| `about.html` | About — founding story, values, team grid |
| `services.html` | Services — detailed offering breakdown, engagement-structure table |
| `contact.html` | Contact — info block and inquiry form |
| `styles.css` | Shared stylesheet (design tokens, layout, components) |
| `script.js` | Shared behavior (mobile nav, scroll reveal, contact form handling) |

## Running it locally

No build tools or server required — just open a file in a browser:

```
open index.html
```

Or, for a more accurate preview (some browsers restrict local file access for fonts/fetch), serve it with a simple local server:

```bash
# Python
python3 -m http.server 8000

# Node
npx serve .
```

Then visit `http://localhost:8000`.

## Deploying

Since this is a static site, it can be hosted anywhere that serves plain files:

- **Netlify / Vercel** — drag-and-drop the folder, or connect a Git repo
- **GitHub Pages** — push to a repo and enable Pages on the branch
- **Any static host / CDN / S3 bucket** — upload the files as-is

No environment variables or server-side code are required.

## Customization

### 1. Replace placeholder content
Search each HTML file for:
- Firm name ("SKR Advisory") and tagline
- `hello@skradvisory.example` and the phone number (appears in the contact info block and both footers)
- Team member names, roles, and bios in `about.html`
- The client quote in `index.html`
- Social links (`#` placeholders in the footer)

### 2. Wire up the contact form
The form in `contact.html` (`#contact-form`) currently only shows a placeholder confirmation message via `script.js`. To make it functional, either:
- Point the `<form>` at a service like [Formspree](https://formspree.io) or [Basin](https://usebasin.com) (add their `action` URL and remove the JS `preventDefault` handling), or
- Replace the `submit` handler in `script.js` with a `fetch()` call to your own backend endpoint.

### 3. Adjust the design tokens
All colors, fonts, and spacing live as CSS custom properties at the top of `styles.css`:

```css
:root {
  --color-bg: #EDEEEA;
  --color-accent: #96723A;
  --color-teal: #234E48;
  --font-display: "Newsreader", serif;
  --font-body: "IBM Plex Sans", sans-serif;
  --font-mono: "IBM Plex Mono", monospace;
  ...
}
```

Changing a token updates it site-wide. Fonts are loaded from Google Fonts via a `<link>` tag in each page's `<head>`.

### 4. Swap the hero illustration
The home page hero is a hand-built inline SVG (a blueprint-style diagram) inside `index.html`. It can be edited directly, or replaced entirely with an image — swap the `<svg>...</svg>` block for an `<img>` tag.

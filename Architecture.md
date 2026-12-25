# Architecture

EzScout is a Next.js static export. Everything is rendered at build time into `out/`, and GitHub Pages serves the files. There is no server, no API and no database.

## Folder structure

```text
src/
  app/
    (en)/            layout and page of the English site, at /
    (pl)/pl/         page of the Polish site, at /pl/, with its own layout in (pl)/
    csp.ts           Content-Security-Policy, delivered as a meta tag
    fonts.ts, fonts/ self-hosted font subsets with Polish letters
    global-not-found.tsx   the 404 page
    globals.css      design tokens and all styles
  components/        the page, its header and footer, and the interactive part
public/              icons, manifests, robots.txt, sitemap.xml, llms.txt, pwa.js, sw.js, a11y/, support/
docs/                pictures of the README
```

## Main modules

| File | What it does |
| --- | --- |
| [`src/components/StronaGlowna.tsx`](https://github.com/dawidolko/EzScout-Platform-NextJS/blob/main/src/components/StronaGlowna.tsx) | Every section of the page, for both languages |
| [`src/components/tresc.ts`](https://github.com/dawidolko/EzScout-Platform-NextJS/blob/main/src/components/tresc.ts) | All texts: packages, process, figures, FAQ |
| [`src/components/Drawings.tsx`](https://github.com/dawidolko/EzScout-Platform-NextJS/blob/main/src/components/Drawings.tsx) | Inline SVG drawings: position map, tactical move, paper clip, centre circle |
| [`src/components/FormularzKontaktu.tsx`](https://github.com/dawidolko/EzScout-Platform-NextJS/blob/main/src/components/FormularzKontaktu.tsx) | The enquiry form and its validation |
| [`src/components/SiteHeader.tsx`](https://github.com/dawidolko/EzScout-Platform-NextJS/blob/main/src/components/SiteHeader.tsx), [`SiteFooter.tsx`](https://github.com/dawidolko/EzScout-Platform-NextJS/blob/main/src/components/SiteFooter.tsx) | Header and footer |

![The EzScout hero: the headline over a match photograph with three numbered notes](https://raw.githubusercontent.com/dawidolko/EzScout-Platform-NextJS/main/docs/screenshots/hero.webp)

## How a page is made

```mermaid
flowchart LR
  T[tresc.ts<br/>texts in two languages] --> S[StronaGlowna.tsx<br/>every section]
  S --> E["/ (English)"]
  S --> P["/pl/ (Polish)"]
  E --> B[next build<br/>output: export]
  P --> B
  B --> O[out/] --> H[GitHub Pages]
```

## Key decisions

- **One page component, two languages.** Each route passes its own texts to the same `StronaGlowna`, so the two versions cannot drift apart in structure.
- **A form that sends nothing.** The site has nowhere to send data, so the form checks the name, the e-mail address and the length of the message in the browser and says that nothing was sent. Errors are texts tied to their fields with `aria-describedby`.
- **Drawings in code.** The position map and the tactics board are SVG components, so they stay sharp and need no image files.
- **Policy in a meta tag.** GitHub Pages cannot send response headers, so [`csp.ts`](https://github.com/dawidolko/EzScout-Platform-NextJS/blob/main/src/app/csp.ts) puts the Content-Security-Policy into the document.
- **Fonts from the site itself.** No request leaves the domain for a font.

See [[Deployment]] for the workflow that builds and publishes the site.

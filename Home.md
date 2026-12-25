# EzScout

![EzScout: a picture of the project above a band with its logo, its name and ezscout.dawidolko.pl](https://raw.githubusercontent.com/wiki/dawidolko/EzScout-Platform-NextJS/images/banner.jpg)

EzScout is a portfolio project: a one-page product site for a football scouting service offering scouting reports and match analysis to clubs, agents and coaching staff. It is designed as a confidential scouting file lying open on a pitch, with packages, the process, results, a FAQ and an enquiry form.

There is no backend and no database. The site is a Next.js static export served by GitHub Pages; only the mobile menu and the enquiry form run in the browser. The form validates input and states plainly that nothing is sent.

**Live site:** https://ezscout.dawidolko.pl

## Features

- Hero laid out as an open report: position map, typed rating sheet, margin notes and a stamped verdict
- Four packages shown as rows of a ledger, each with matches watched and delivery time
- Process section drawn as a chalk tactics board, a results record and a FAQ
- CSS-only FAQ using `<details>` and `<summary>`
- Enquiry form with browser-side validation, errors bound with `aria-describedby` and `aria-invalid`, status announced via `aria-live`
- English at `/`, Polish at `/pl/`
- Self-hosted font subsets (Besley, Courier Prime, Caveat) with Polish coverage, an accessibility panel, a service worker and install button (PWA)

![The four scouting packages in rows, the most ordered one on green](https://raw.githubusercontent.com/dawidolko/EzScout-Platform-NextJS/main/docs/screenshots/oferta.webp)

![The three steps of an order on a green surface](https://raw.githubusercontent.com/dawidolko/EzScout-Platform-NextJS/main/docs/screenshots/jak-dzialamy.webp)

## Code layout

| Path | Role |
| --- | --- |
| `src/app/(en)/`, `src/app/(pl)/pl/` | The two language routes with metadata and JSON-LD |
| `src/components/StronaGlowna.tsx` | Every section of the page |
| `src/components/tresc.ts` | All copy in both languages (packages, process, figures, FAQ) |
| `src/components/Drawings.tsx` | Inline SVG drawings: position map, tactical move, paper clip, centre circle |
| `src/components/FormularzKontaktu.tsx` | Enquiry form with client-side validation |
| `src/app/csp.ts` | Content-Security-Policy delivered as a meta tag |
| `src/app/globals.css` | Design tokens and materials |

## Tech stack

- Next.js 16 (App Router, `output: 'export'`), React 19
- TypeScript 5, Tailwind CSS 4 (`@tailwindcss/postcss`)
- GitHub Actions and GitHub Pages

## Pages

- [[Getting Started|Getting-Started]]
- [[Deployment]]
- [[FAQ]]
- [[Support]]

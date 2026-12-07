# FAQ

### Does the enquiry form send anything?
No. The site is static and has nowhere to send data. `FormularzKontaktu.tsx` prevents the submit, validates the fields in the browser and shows a message that nothing was sent.

### Which language is at the root?
English is served at `/` and Polish at `/pl/` (`src/app/(en)/page.tsx` and `src/app/(pl)/pl/page.tsx`).

### `npm run lint` does not work. Why?
The script calls `next lint`, which Next.js 16 no longer provides, and ESLint is not in `devDependencies`. Use `npm run typecheck` (the CI gate) instead.

### Can I use `npm run start`?
`next start` serves a server build, but this project uses `output: 'export'`. Preview the export with `npm run build && npm run serve`.

### Where do I change the packages or FAQ text?
In `src/components/tresc.ts`. All copy for both languages lives there, so editing the offer does not touch markup.

### Why is the Content-Security-Policy a meta tag?
GitHub Pages cannot set response headers, so `src/app/csp.ts` is rendered as a meta tag.

### Why does the workflow push to `gh-pages` and also deploy an artifact?
So the site publishes whichever Pages source the repository uses. See [[Deployment]].

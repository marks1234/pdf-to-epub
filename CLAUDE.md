# Working in pdf-to-epub

React 18 + TypeScript PWA that merges PDFs and converts them to EPUB in the browser, plus a
Patreon-to-EPUB Chrome extension in `extensions/patreon-epub/`. Merging to `main` deploys the app to
GitHub Pages. This repository is public.

## Commands
- Check before every commit: `npm test && npm run lint && npm run build && npm run build:extension`. CI runs the same on pull requests.

## Rules
- Public repository: no personal files, cookies, tokens, or text from real books or Patreon posts in code, tests or PRs.
- Files never leave the user's device. No uploads, analytics or backend.
- The production build must keep terser with its reserved names (see the comment in `vite.config.ts`). Removing them breaks EPUB output in production only, where tests won't show it. After touching the build, convert a real PDF with `npm run preview`.
- No `linear-gradient` in book CSS: one disables Kindle Enhanced Typesetting for the whole book.
- Keep the NCX next to the EPUB 3 nav; Kindle needs it.
- Conversion runs in `src/workers/convert.worker.ts`, off the main thread. A bad input file must not fail the rest of the batch.
- `src/lib/` is mostly pure. Fix a text bug there with a failing test first.
- The site is served from `/pdf-to-epub/` (`BASE` in `vite.config.ts`).

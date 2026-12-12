# QA Playground

A deliberate practice site for test automation: fifteen pages of odd widgets,
timing, frames, shadow DOM and a mock API. Own theme, own origin.

**Live:** https://qa.332321.xyz · Source: this repository

## What it is

Plain HTML, CSS and JavaScript. No build step, no framework, no runtime
dependencies. The repository is the deployable artifact.

- `index.html` — the module hub
- `accessibility.html`, `api-mock.html`, `data-tables.html`, `downloads.html`,
  `dynamic.html`, `forms.html`, `frames.html`, `inputs.html`,
  `interactive.html`, `nested-frame.html`, `selection.html`, `shadow-dom.html`,
  `storage.html`, `upload.html` — the practice pages
- `privacy.html` — what it stores
- `qa-playground.css`, `qa-playground.js` — the shared styles and helpers
- `data.json` — the mock API payload
- `assets/` — shared tokens, base, themes, accessibility, shell, icons, and the
  download fixtures

Some pages are intentionally awkward: delayed elements, stale nodes, broken
labels, frames inside frames and an API that can fail. That is the exercise.

## Run locally

```bash
python3 -m http.server 8199
# http://127.0.0.1:8199/
```

## Deploy

Cloudflare Workers static assets. `wrangler.jsonc` sets the asset directory and
the custom domain, so a merge to `main` deploys through Workers Builds;
`npx wrangler deploy` does the same by hand.

---

## License

Copyright (C) 2026 Aravinth Shanmugam ([@Aravinth-Earth](https://github.com/Aravinth-Earth))

This program is free software: you can redistribute it and/or modify it under the
terms of the GNU Affero General Public License as published by the Free Software
Foundation, either version 3 of the License, or (at your option) any later version.

This program is distributed in the hope that it will be useful, but WITHOUT ANY
WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS FOR A
PARTICULAR PURPOSE. See the GNU Affero General Public License for more details.

You should have received a copy of the GNU Affero General Public License along
with this program. If not, see <https://www.gnu.org/licenses/>.

Full text: [LICENSE](LICENSE).

# AGENTS.md — application-shell

This is a SpyneJS application. **Before writing or modifying any SpyneJS code in this repo, read `node_modules/@spynejs/grammar/AGENTS.md`** — it is the working contract for the SpyneJS Grammar installed with this project (`@spynejs/grammar`, stackVersion v50-r12): the fetch discipline, the ambient rules, and the task-recognition table that routes a task to the cards and records that govern it. The Grammar itself lives under `node_modules/@spynejs/grammar/grammar/` — `trees.md` routes a task, `cards/` are the operations, `records/` are the constructions, `01-mental-model.md` is what kind of thing everything is; `manifest.json` at the package root is the machine-readable index.

If `node_modules/@spynejs/grammar` is missing, run `npm install` first — the Grammar is a declared devDependency, and SpyneJS code should not be authored without it.

## This repo specifically

- All page content lives in `src/static/data/app.model.json`; the route tree lives in `config.channels.ROUTE` in `src/index.js`. Adding a page is a data edit (see the Grammar's `author-app-model-node` card), not a new view class.
- `npm start` — dev server; `npm test` — web-test-runner suite; `npm run build` — production build; `npm run build:static` — the build to deploy (see Deploying).
- `debug` in `src/index.js` follows the build: on under `npm start`, off in `npm run build`, and the CMS and the console load the same way. The framework's warnings are written only while debug is on, so read them under `npm start`, not in a build.

## Deploying

A reader that does not run JavaScript (a search engine's first pass, a link preview, an agent's fetch) must be given each page's own HTML. `npm run build` alone gives every address the same file. So build a site for deployment with the static build:

- `npm run build:static` builds the app and then writes, into `dist/`, one `index.html` per page with that page's own title, description, canonical address and text, and from the same pass a Markdown file per page, `llms.txt`, `llms-full.txt`, `sitemap.xml` and `robots.txt`. It runs the built app in Node; it starts no browser and downloads none.
- Before it will run, set the site's public address in `src/static/data/app.model.json`: `"site": { "url": "https://example.com", "image": "/assets/static/imgs/og-placeholder.png" }`. `site.url` is required and the build stops without it. `site.image` is the picture a shared link shows (an address, or a path under the site). It starts as the template's placeholder, a plain picture with no words: put the site's own in `src/static/imgs/` (1200 by 630 is the size a preview asks for) and name it here. Never leave it empty.
- A page's title is its `title` in the model, written as "title | the site's title"; the home page has the site's title alone. The site's title and description are the `<title>` and the description in `src/index.tmpl.html`. A page's node may carry a `description` of its own; one without it gets the site's. Do not write a description the person did not give you or that the page's own words do not say.
- **Rebuild whenever content changes.** The pages' files are written at build time. After any edit to `app.model.json`, a template or a view, run `npm run build:static` again before deploying.
- The host must serve a page's own file where there is one and `index.html` where there is not. `HOSTING.md` has the rule and a prompt to give a hosting tool.

The build prints a report, saved as `static-report.json` at the project's root (it is not part of the site, and `.gitignore` names it): each route, what was written, and what could not be, with the reason. Read it after every run.

- If every route is complete, you are done. Say nothing of the full build.
- If routes are incomplete, the report's last line counts them and names `npm run build:static:full`, which draws those routes in a real browser. Tell the person which routes are incomplete and why, as the report says it, and ask once whether to run the full build. It needs `playwright-core`, which is deliberately not in `package.json`: the command is `npm install --no-save playwright-core` (about 14 MB), and it drives Chrome or Edge already on the machine, so no browser is downloaded and `package.json` does not change.
- Never install `playwright-core` or run `build:static:full` without a yes. After a no, do not ask again until the report's incomplete routes change.

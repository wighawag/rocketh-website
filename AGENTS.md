# setup

`pnpm i`

# frontend

in ./web
for typescript checks: `pnpm check`
for tests: `pnpm test`
for formatting: `pnpm format:check` (`pnpm format` to fix)
for the build: `pnpm build` (vite build, then `docs-engine/postbuild.js`: public folder and search index)
for end-to-end tests: `pnpm test:e2e` (builds first, then drives the built site)

## Svelte conventions

- **`.svelte` files must be logic-less or logic-minimal.** They should only render UI and wire props/stores together. Small presentational conveniences are fine (a display formatter, a class toggle, a UI-only animation, local open/closed modal state). Anything else, business/domain logic, async calls, data fetching/derivation, non-trivial computation, filtering/sorting/aggregating domain data, network error handling, belongs in a plain `.ts` module (a helper, a store, or a service) that the component imports.

- **Never create `.svelte.ts` files.** Do not use Svelte runes (`$state`, `$derived`, `$effect`, ...) outside of `.svelte` components. Put reusable logic in plain `.ts` files and expose reactivity with Svelte stores (`writable`/`readable`/`derived` from `svelte/store`). Components consume those stores with the `$store` syntax and own any `$effect`/lifecycle wiring themselves.

- Logic lives in `.ts`, reactivity crosses the boundary as stores. Prefer factory functions that return `{subscribe, ...actions}`.

The second of these (no `.svelte.ts` file, no rune outside a `.svelte` component) is checked by `web/test/svelte-conventions-boundary.test.ts`. The first is deliberately left to review: it is about the KIND of code, not its size, and every mechanical proxy for it fires on the wrong things.

## The framework boundary

- **Only `web/src/lib/kit` may import `$app/*`.** Everything under `web/src/lib/core` takes what it needs from the framework as a parameter (`PathResolver`, `ServiceWorkerEnvironment`), and `web/src/routes/**` and the worker's entry `web/src/service-worker/index.ts` are exempt because they are the framework's own surface (SvelteKit designates the worker's entry and hands it its manifest there). The public environment comes through one module, `web/src/lib/kit/env.ts` (the only importer of `$app/env/public`), which nothing under `core/` imports. `web/test/framework-boundary.test.ts` enforces this, and `web/src/lib/kit/README.md` explains the scope, including what the rule deliberately does not cover.

- **`web/src/lib/index.ts` is where the app is composed**, which is why it may import `./kit/*` (the framework's adapters and the public environment). Anything that composes THIS app belongs there rather than in `core/`.

## The docs engine

This template renders a folder of Markdown (`docs/` by default, set in `web/docs.config.js`) as the site. README.md documents it for users; these are the rules for changing it.

- **Three layers, kept apart.** `web/docs-engine/` is Node code that runs inside Vite (config, Markdown pipeline, site model, Vite plugin, post-build). `web/src/lib/core/docs/` is framework-free browser `.ts` (navigation, table of contents, search, embeds, feed, types). `web/src/lib/docs/` holds the Svelte components, which render what `core/docs` computes. Do not import `docs-engine` from `src/`, except `src/lib/core/docs/types.ts` and `props.ts`, which both sides share and which must stay free of runtime dependencies.
- **Content is never compiled as Svelte.** A page is an HTML string rendered with `{@html}`. Do not add a path that feeds Markdown to the Svelte compiler: that is what makes `{` in prose safe.
- **Content is trusted.** Raw HTML is rendered unsanitised, on the stated assumption (README, "Raw HTML") that the content is reviewed like code. A change that renders content from elsewhere must add sanitising in the same change.
- **Embeds go through the registry** (`web/src/lib/embeds/index.ts`), never through Svelte in Markdown.
- **Links must keep failing the build when they are dead.** The engine reports them with file and line (`DocsSite.check()`), and the prerender crawl in `kit.config.ts` is the second net. Do not loosen either to get a build through: fix the content.
- **Test the engine without Vite.** `DocsSite` and the Markdown functions take plain values; their tests are in `web/test/docs-engine/`, and the end-to-end suite is `web/e2e/tests/docs.e2e.ts`.
- **Dev servers**: `pnpm web:dev` serves search from an in-memory index. Stop what you start.

## Code inherited from the template

`template-svelte` is the root of a tree of templates, and a project made from any of them inherits `web/src/lib/core`, `web/src/lib/kit` and the two boundary tests above, in most cases byte-identical. Do not edit them for one project's convenience: every local edit is a conflict in each later update. A change that any project made from the same template would want belongs in that template (the highest one where it still makes sense), and comes back to the project as an update (`TEMPLATE-TREE.md` says how a project takes one).

A docs site made from this template should normally change only `web/docs.config.js`, `web/src/web-config.json`, `web/src/lib/embeds/`, the theme tokens in `web/src/app.css` and `web/static/`, plus its content. A fix or feature in the docs engine, `core/docs` or the docs components that is not specific to that site belongs in `template-svelte-docs`.

# rocketh.dev (this repository)

This repository is the SITE of rocketh.dev, made from `template-svelte-docs` (the `stem` remote). The CONTENT is the rocketh repository's Markdown (`index.md`, `documentation/`, `hardhat-deploy/`, `public/`), read from a rocketh checkout: `ROCKETH_DIR` when set, else the sibling `../rocketh`. See README.md.

- **Content changes go to rocketh, not here.** A page, a sidebar (`<section>/_sidebar.yaml`), a logo: all in the rocketh repository.
- **Site-specific changes stay here; anything generic goes to the template first** (a pull request on `template-svelte-docs`), then comes down through `stem`. What is site-specific is listed in README.md, "What is specific to this site". Extra Vite behaviour goes in `web/vite.plugins.ts`, never in `vite.config.ts`.
- **The playground is never an npm release.** `web/vite.plugins.ts` aliases `@rocketh/playground` to the build in the rocketh checkout, so build it there first: `pnpm i && pnpm docs:widgets` in rocketh.
- **Checks** need a built rocketh checkout: in `web/`, `pnpm check`, `pnpm test`, `pnpm format:check`, `pnpm build`, `pnpm test:e2e`. Point them at a rocketh worktree with `ROCKETH_DIR=<path>`.
- **Deployment** is rocketh's `.github/workflows/deploy.yml`, which pins a commit of this repository. A change here reaches rocketh.dev only through a rocketh pull request that moves that pin and names the commit it was verified against.
- **Files dropped from the template** are listed with their reason in `.offshoot-omissions`; keep it in step (`pnpm exec offshoot tree check omissions stem/main`).

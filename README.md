# rocketh-website

The site of [rocketh.dev](https://rocketh.dev), the documentation of [rocketh](https://github.com/wighawag/rocketh) and hardhat-deploy.

This repository holds the SITE, and the articles. The documentation (the Markdown pages, the logos and social cards) lives in the rocketh repository, next to the code it documents: `index.md`, `documentation/`, `hardhat-deploy/` and `public/` at its root, and the playground widget is built from its `packages/rocketh-playground`. A change to a page is a pull request on rocketh, not here.

The articles are the exception, and live in `articles/` here: a page of the documentation describes the code and changes with it, while an article is a dated piece about the project and belongs to the site. They are listed at `/articles/`, linked from the header, and in the feed at `/feed.xml`. An article is a Markdown file with a `title` and a `date` in its frontmatter (see the template's README, "Articles"); it links to the documentation by site path (`/documentation/unknown-signers/`), and the build checks those links against the rocketh checkout like any other. An article with `draft: true` stays here but is left out of the build (the dev server still shows it, marked as a draft), and while no article is published the articles page says "Coming soon.".

It is made from [template-svelte-docs](https://github.com/wighawag/template-svelte-docs), tracked as the `stem` remote: an improvement that is not specific to rocketh.dev goes to the template first and comes down from there. [`TEMPLATE-TREE-NODE.md`](https://github.com/wighawag/template-svelte/blob/main/TEMPLATE-TREE-NODE.md) says how this repository takes an update from the template, and [`TEMPLATE-TREE.md`](TEMPLATE-TREE.md) what it inherits.

## How it is built and deployed

rocketh.dev is GitHub Pages of the rocketh repository. Its `.github/workflows/deploy.yml` checks out rocketh and this repository side by side, at a commit of this repository it pins, builds the playground in the rocketh workspace, builds this site against that checkout, and publishes `web/build`. So:

- a change to rocketh's content is live on the next push to rocketh's `main`;
- a change here, a new article included, is live once rocketh's workflow is pointed at the new commit of this repository, in a rocketh pull request that says what it was verified against.

## Working on it

Clone both repositories side by side, which is the default layout:

```bash
git clone https://github.com/wighawag/rocketh
git clone https://github.com/wighawag/rocketh-website
cd rocketh && pnpm i && pnpm docs:widgets   # the playground, built from rocketh
cd ../rocketh-website && pnpm i
pnpm web:dev        # dev server, with hot reload and search
pnpm build          # static site in web/build/
pnpm serve          # serve the build
```

From rocketh, `pnpm docs:dev`, `pnpm docs:build` and `pnpm docs:preview` do the same for a rocketh checkout (see its CONTRIBUTING.md), which is the usual way to preview a content change.

Another rocketh checkout (a worktree, a branch) is one variable, resolved against the current directory:

```bash
ROCKETH_DIR=~/dev/worktrees/rocketh/my-branch pnpm build
```

From `web/`: `pnpm check`, `pnpm test`, `pnpm format:check`, and `pnpm test:e2e` (builds, then drives the built site against the rocketh content, the playground included).

It needs Node.js 24 or later and pnpm 11 (the exact version is `packageManager` in `package.json`; `corepack enable` provides it); the dev server is at <http://localhost:5173> (vite prints the address). `pnpm verify`, from the root, is the type check, the unit tests and the build. In a fresh clone, run `pnpm exec offshoot tree fetch-stems` once before it: one of its tests compares this repository with the template, and fails until it has been fetched.

## What is specific to this site

| Where                                | What                                                                                                                                                       |
| ------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `web/docs.config.js`                 | Where the rocketh checkout is (`ROCKETH_DIR`, else `../rocketh`), which of its files are pages, the sections, the articles folder, the one redirect that is not the content's, the edit and GitHub links. |
| `web/open-in-playground/`            | The "Open in playground" link, the `codeBlockAction` of `web/docs.config.js` (`code-block-action.js`): a sample whose fence is marked `playground=<example>/<path>` links to play.rocketh.dev with every file of the checkout's `examples/playground/<example>/`, that file selected, and without the playground's Counter sample (`contracts/Counter.sol` and `deploy/01_deploy_counter.ts`), so the reader sees the example alone (the link's `base: "bare"`). `overlay-link.js` is a hand port of the playground's link encoder, held to its two shared test vectors (`web/test/open-in-playground/`). A missing example or file, or a link over the playground's 32 KB cap, fails the build with the page and line. |
| `articles/`                          | The articles (`articles` in `web/docs.config.js`, a folder of their own), with their own edit link to this repository.                                       |
| `web/src/web-config.json`            | The site's name, description and canonical URL.                                                                                                            |
| `web/vite.plugins.ts`                | `@rocketh/playground` resolved to the build in the rocketh checkout, never to an npm release. The agent skills (rocketh's `skills/<name>/SKILL.md` and `references/*.md`) served raw at `/skills/`.                                                              |
| `web/src/lib/embeds/index.ts`        | `<rocketh-playground>`, registered as a custom element.                                                                                                    |
| `web/e2e/tests/rocketh.e2e.ts`       | The site's end-to-end suite: every address the previous site served (a page, or a forwarding page that lands on one), the sidebar as the content declares it, the articles (list, edit link, feed), code groups, containers, a sample's "Open in playground" link, search, the playground, the theme, small screens. |
| `web/static/icon.png`                | The icon, from rocketh's `public/icon.png`.                                                                                                                |
| `.offshoot-omissions`                | What this repository drops from the template (its sample content, sample embeds and their suite), and why.                                                 |

The sidebar order is the content's: a `_sidebar.yaml` in each section folder of rocketh.

## Old addresses

Every page the previous VitePress site served still answers at its address: as the page, or as a forwarding page to where it moved. When rocketh moves a page, the redirect goes in rocketh's `_redirects.yaml` (the template's `redirectsFile`), in the same commit as the move, so no state of rocketh's `main` has a page without its old address or a redirect without its page. `redirects` in `web/docs.config.js` holds only what is not about the content: `/introduction/`, where VitePress published the repository README, forwards to that README on GitHub. See "Redirects" in the template's README for the format, anchors included.

The end-to-end suite (`web/e2e/tests/rocketh.e2e.ts`) checks every one of those addresses without restating where any of them leads: it reads the sidebars from the `_sidebar.yaml` files of the rocketh checkout, and follows each forwarding page of the build to the page it lands on (it does not read `_redirects.yaml`), so it passes against rocketh's `main` across a restructure of its pages.

## The engine

How pages are written (frontmatter, containers, code groups, links), the navigation, search, embeds, redirects and link checking are the template's, and documented in [its README](https://github.com/wighawag/template-svelte-docs#readme). This file is site-specific on purpose: when the template's README changes, a merge from `stem` keeps this one.

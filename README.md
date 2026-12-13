# Gatsby Starter Portfolio: Cara

This repository is a copy of [LekoArts' Gatsby Starter Portfolio: Cara](https://github.com/LekoArts/gatsby-starter-portfolio-cara). It is a one-page portfolio starter built on Gatsby and the `@lekoarts/gatsby-theme-cara` theme. The original documentation is preserved in [UPSTREAM_README.md](UPSTREAM_README.md), and the original 0BSD license and attribution remain in [LICENSE](LICENSE).

The checked-in site still contains the starter's example content, including the `Jane Doe` introduction. It has not been customized into a personal portfolio, and no original theme or application authorship is claimed here.

## Purpose and behavior

The starter provides a colorful portfolio page with parallax motion and animated shapes through its installed Gatsby theme. The local repository configures that theme, supplies one example content override, and carries static icons and a social preview image. Most layout and motion implementation lives in the external `@lekoarts/gatsby-theme-cara` dependency rather than in this repository.

The theme supplies the intro, projects, about, and contact sections. The local `intro.mdx` file shadows the theme's default introduction. Additional section overrides can be placed in the same theme-shadowing directory, as explained in the original documentation.

## Repository structure

| Path | Role |
| --- | --- |
| `gatsby-config.js` | Sets site metadata and configures the Cara theme, Analytics, manifest, offline support, hosting plugins, and optional bundle analysis. |
| `src/@lekoarts/gatsby-theme-cara/sections/intro.mdx` | Example intro override using Gatsby theme shadowing. |
| `static/` | Favicon, app icons, and banner assets from the starter. |
| `package.json` and `yarn.lock` | Scripts and the dependency set for Gatsby 2, React 16, and the Cara theme. |
| `UPSTREAM_README.md`, `CHANGELOG.md`, `LICENSE` | Original project guidance, release notes, and 0BSD license. |

## Local setup

Install a Node.js version compatible with this older Gatsby 2 dependency tree and Yarn Classic, then run:

```sh
yarn install
yarn develop
```

Gatsby's development server normally serves the site at `http://localhost:8000`. `yarn build` creates a production build, and `yarn serve` serves that build. These commands come from `package.json`; this copy has not been freshly installed or built during this documentation update.

To change the visible introduction, edit `src/@lekoarts/gatsby-theme-cara/sections/intro.mdx`. For projects, about, or contact content, add corresponding MDX shadow files under the same `sections` directory. Review the upstream theme-shadowing guidance before changing theme components. Replace the starter's icons, banner, manifest names, and site metadata before deploying a personal site.

`gatsby-config.js` reads `.env` through `dotenv`. It uses `GOOGLE_ANALYTICS_ID` if supplied and enables static bundle analysis when `ANALYSE_BUNDLE` is set. No environment file is included here.

## Current limits

- The checked-in introduction remains generic example text; the repository does not document a deployed personal portfolio.
- Most user interface code is supplied by the upstream theme package. This repository mainly demonstrates configuration and theme shadowing.
- The dependency set is older (`gatsby` 2 and `react` 16 in `package.json`), so current Node compatibility and a clean production build need verification before deployment.
- There is no test script in `package.json`, and no automated test result is claimed here.

For original usage details, theme links, examples, and upstream support information, see [UPSTREAM_README.md](UPSTREAM_README.md). Credit and license remain with LekoArts.

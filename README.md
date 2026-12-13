# Gatsby Starter Portfolio: Cara

A one-page portfolio starter built on Gatsby and the `@lekoarts/gatsby-theme-cara` theme. This copy is based on [LekoArts' Gatsby Starter Portfolio: Cara](https://github.com/LekoArts/gatsby-starter-portfolio-cara). The original documentation is preserved in [UPSTREAM_README.md](UPSTREAM_README.md), with its 0BSD license and attribution in [LICENSE](LICENSE).

The checked-in site includes the starter's example `Jane Doe` introduction, a useful starting point for editing the portfolio content.

## Purpose and behavior

The starter provides a colorful portfolio page with parallax motion and animated shapes through its installed Gatsby theme. The local repository configures that theme, supplies one example content override, and carries static icons and a social preview image. The theme dependency supplies the layout and motion implementation.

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

Install Node.js and Yarn Classic for the Gatsby 2 dependency tree, then run:

```sh
yarn install
yarn develop
```

Gatsby's development server serves the site at `http://localhost:8000` by default. `yarn build` creates a production build, and `yarn serve` serves that build.

To change the visible introduction, edit `src/@lekoarts/gatsby-theme-cara/sections/intro.mdx`. For projects, about, or contact content, add corresponding MDX shadow files under the same `sections` directory. Review the upstream theme-shadowing guidance before changing theme components. Replace the starter's icons, banner, manifest names, and site metadata before deploying a personal site.

`gatsby-config.js` reads `.env` through `dotenv`. It uses `GOOGLE_ANALYTICS_ID` if supplied and enables static bundle analysis when `ANALYSE_BUNDLE` is set.

For original usage details, theme links, examples, and upstream support information, see [UPSTREAM_README.md](UPSTREAM_README.md). Credit and license remain with LekoArts.

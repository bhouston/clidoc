# clidoc website

<p align="center">
  <a href="https://codecov.io/gh/bhouston/clidoc"><img src="https://codecov.io/gh/bhouston/clidoc/branch/main/graph/badge.svg" alt="coverage"></a>
  <a href="https://github.com/bhouston/clidoc/actions/workflows/verify.yml"><img src="https://raw.githubusercontent.com/bhouston/clidoc/verifyscript-badges/verified.svg" title="Repository verification coverage" alt="VerifyScript verified coverage"></a>
</p>

The Docusaurus site lives in `packages/docs` and uses [clidoc.ben3d.ca](https://clidoc.ben3d.ca/) as its canonical URL. Run `pnpm docs:build` at the repository root to regenerate the CLI reference from the CLI definitions, generate the core API pages from TSDoc, and build the site. Run `pnpm --filter @clidoc/docs dev` for local development after the references have been generated. Set `SITE_URL` or `BASE_URL` when building for a different host or path.

## GitHub Pages deployment

Browser smoke test: run `pnpm --filter @clidoc/docs test:browser` after `SITE_URL=http://127.0.0.1 BASE_URL=/ pnpm docs:build` and installing Chromium with `pnpm --filter @clidoc/docs exec playwright install chromium`.

The `Deploy website to GitHub Pages` workflow (`.github/workflows/pages.yml`) runs from the Release workflow after each published release, and can also be dispatched manually. It checks out the release tag (the latest `v*` tag by default), runs `pnpm docs:build` with `CLIDOC_VERSION` set from that tag, uploads `packages/docs/build` as a Pages artifact, and deploys it to the `github-pages` environment with the built-in `GITHUB_TOKEN`. No container, registry, or cloud credentials are involved.

Builds use `https://clidoc.ben3d.ca/` for canonical links and the sitemap. See [RELEASING.md](../../RELEASING.md#github-pages) for the one-time Pages, custom domain, and Cloudflare DNS configuration.

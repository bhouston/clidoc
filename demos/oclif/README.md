# oclif demo

<p align="center">
  <a href="https://codecov.io/gh/bhouston/clidoc"><img src="https://codecov.io/gh/bhouston/clidoc/branch/main/graph/badge.svg" alt="coverage"></a>
  <a href="https://github.com/bhouston/clidoc/actions/workflows/verify.yml"><img src="https://raw.githubusercontent.com/bhouston/clidoc/verifyscript-badges/verified.svg" title="Repository verification coverage" alt="VerifyScript verified coverage"></a>
</p>

Run `pnpm --filter @clidoc/demo-oclif build`, then `pnpm --filter @clidoc/demo-oclif start greet Ada --tag demo` to run the command or `pnpm --filter @clidoc/demo-oclif start __opencli` to print its OpenCLI document as JSON. The conversion reads the same metadata shape emitted into oclif's `manifest.json`.

Generate the OpenCLI file with `pnpm --filter @clidoc/demo-oclif start docgen --output cli.json`, or render Markdown directly with `pnpm --filter @clidoc/demo-oclif start docgen --format markdown --output reference.md`. Install the validator with `npm install -g @clidoc/cli`, then run `clidoc validate cli.json`. The hidden `__opencli` subcommand prints the same document for machine discovery.

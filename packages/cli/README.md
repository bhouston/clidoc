<p align="center">
  <a href="https://clidoc.ben3d.ca" target="_blank" rel="noopener noreferrer">
    <img alt="clidoc logo" src="https://raw.githubusercontent.com/bhouston/clidoc/main/packages/docs/static/img/icon-512.png" height="96">
  </a>
</p>
<br/>
<p align="center">
  <a href="https://npmjs.com/package/@clidoc/cli"><img src="https://img.shields.io/npm/v/@clidoc/cli.svg" alt="npm package"></a>
  <a href="https://www.npmtrends.com/@clidoc/cli"><img src="https://img.shields.io/npm/dw/@clidoc/cli.svg" alt="npm downloads"></a>
  <a href="https://codecov.io/gh/bhouston/clidoc"><img src="https://codecov.io/gh/bhouston/clidoc/branch/main/graph/badge.svg" alt="coverage"></a>
  <a href="https://github.com/bhouston/clidoc/actions/workflows/verify.yml"><img src="https://raw.githubusercontent.com/bhouston/clidoc/verifyscript-badges/verified.svg" title="Repository verification coverage" alt="VerifyScript verified coverage"></a>
  <a href="https://discord.gg/vSYc5CfRWH"><img src="https://img.shields.io/badge/chat-discord-blue?style=flat&logo=discord" alt="discord chat"></a>
  <a href="https://clidoc.ben3d.ca"><img src="https://img.shields.io/badge/docs-read-blue?style=flat" alt="documentation"></a>
</p>
<br/>

# @clidoc/cli

> Validate OpenCLI documents and render docs, completions, and MCP tools.

- ✅ Offline Schema Validation
- 📝 Markdown Reference Output
- 🐚 Bash, Zsh, and Fish Completions
- 🤖 MCP Tools and Stdio Server
- 🧩 Embeddable with runCli

Validate your CLI's OpenCLI document and turn it into a Markdown reference, shell
completions or MCP tools, all from one command-line tool. Node 22.12+; ESM only.

[Read the Docs to Learn More](https://clidoc.ben3d.ca).

## Getting Started

The CLI being documented provides its own `docgen` command (see [`@clidoc/yargs`](https://www.npmjs.com/package/@clidoc/yargs), [`@clidoc/commander`](https://www.npmjs.com/package/@clidoc/commander), [`@clidoc/oclif`](https://www.npmjs.com/package/@clidoc/oclif)), the
human-facing entry point. Install clidoc globally to validate and render the resulting file:

```sh
npm install -g @clidoc/cli
mycli docgen --output cli.json
clidoc validate cli.json
clidoc markdown cli.json --output reference.md
```

`mycli __opencli` is the hidden, machine-facing discovery subcommand, matching
upstream OpenCLI's Go libraries, including its `-o`/`--out <file>` flag
(`mycli __opencli --out cli.json`); omitted, it writes to stdout like
`clidoc docgen`/`clidoc markdown` do when their own
`--output` is omitted. clidoc dogfoods this exact workflow on itself:
`clidoc docgen` and `clidoc __opencli` both describe the `clidoc` binary. Invalid
input or command usage exits with status 1. `--help` describes command
arguments, and `--version` prints the installed package version.

Commands are separate files registered through `yargs-file-commands`, matching
the `hdrify` approach. `cliDocument()` derives this tool's OpenCLI document from
those same definitions. `runCli(argv)` supports embedding without exiting the
calling process; it rejects on invalid input.

See the [repository guide](https://github.com/bhouston/clidoc/tree/main#readme) and
[command reference](https://clidoc.ben3d.ca/docs/cli/reference).

## Why / compared to alternatives

- **Hand-written reference pages** drift from the real flags; this renders Markdown from a document generated from your command definitions.
- **`--help` only** can't be validated, searched as a site, or turned into completions and MCP tools. A validated OpenCLI document can.
- **`oclif readme`** is oclif-specific and writes into a README. `clidoc` works from an OpenCLI file, so any CLI that can emit one is covered.

## Related packages

- [`@clidoc/core`](https://www.npmjs.com/package/@clidoc/core): the library behind these commands.
- Generate the document: [`@clidoc/yargs`](https://www.npmjs.com/package/@clidoc/yargs), [`@clidoc/commander`](https://www.npmjs.com/package/@clidoc/commander), [`@clidoc/oclif`](https://www.npmjs.com/package/@clidoc/oclif).
- Publish it: [`@clidoc/docusaurus`](https://www.npmjs.com/package/@clidoc/docusaurus) or [`@clidoc/vitepress`](https://www.npmjs.com/package/@clidoc/vitepress).

## Shell completion

Generate standalone Bash, Zsh, and Fish scripts for clidoc or any validated OpenCLI
JSON/YAML document:

```sh
clidoc completion bash                    # clidoc itself; script on stdout
clidoc completion zsh -i mycli.json -o mycli.zsh
clidoc completion fish -o ~/.config/fish/completions/clidoc.fish
```

For Bash, activate with `source <(clidoc completion bash)`. For Zsh, run
`source <(clidoc completion zsh)` after `autoload -Uz compinit; compinit`.
Use `--binary name` to register an alternative executable name. Generated scripts
need neither Node nor clidoc at completion time. Regenerate them after CLI changes.
See the [completion guide](https://clidoc.ben3d.ca/docs/completion) for
persistent installation, supported syntax, and limitations.

## MCP tools and stdio server

```sh
clidoc mcp cli.json --output tools.json
clidoc mcp cli.json --serve --executable /absolute/path/to/mycli
```

Exporting does not execute the CLI. Serving requires an explicit trusted
executable and validates every tool invocation. The bridge uses conventional
long options and `--` before positional arguments; see the
[MCP guide](https://clidoc.ben3d.ca/docs/mcp) for the serialization contract,
client configuration, limits, and supported spec features.

Library users can import `compileMcpTools`, `createMcpServer`, and `serveMcp`
from `@clidoc/cli/mcp`.

## Contribution

See [Contributing Guide](https://github.com/bhouston/clidoc/blob/main/CONTRIBUTING.md).

## License

MIT

## Author

[Ben Houston](https://ben3d.ca), Sponsored by [Land of Assets](https://landofassets.com).

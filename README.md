# mcp-schema-lint

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![CI](https://github.com/Trysac/u023-mcp-schema-lint/actions/workflows/ci.yml/badge.svg)](https://github.com/Trysac/u023-mcp-schema-lint/actions/workflows/ci.yml)

Lint MCP tool definitions against the 2025-11-25 tool name rules, input schema structure, description quality and token budgets, with text and JSON reports

## Problem

MCP tools with vague descriptions, invalid names, untyped parameters or huge schemas make agents pick the wrong tool, fail on clients with stricter name rules and waste context tokens. These problems often go unnoticed until behaviour degrades. mcp-schema-lint checks a saved `tools/list` document against ten rules and suggests a fix for each finding, so the check can run in CI. It does not connect to servers; it only reads JSON.

## Install

Not published to npm yet. Build it from a clone, then install it from the local path:

```sh
git clone https://github.com/Trysac/u023-mcp-schema-lint.git
cd u023-mcp-schema-lint && npm ci && npm run build
cd ../your-project && npm install ../u023-mcp-schema-lint
```

Imports keep the package name: `import { ... } from "@trysac/mcp-schema-lint"`.

Requires Node.js 20 or newer. The package ships ES modules with TypeScript declarations and has no runtime dependencies. The library in `src/index.ts` does not import any `node:` module, so it also runs in browsers.

## Usage

```ts
import { lintTools, formatText } from "@trysac/mcp-schema-lint";

const report = lintTools({
  tools: [{ name: "get user", description: "Fetch a user.", inputSchema: { type: "object" } }],
});
console.log(formatText(report));
```

The input is a `tools/list` result `{ tools: [...] }` or a bare array of tool objects. `formatText` prints one line per finding and a final summary line such as `2 errors, 1 warnings`.

### Configuration

| Option | Default | Description |
|---|---|---|
| `minDescriptionChars` | 20 | Descriptions with fewer code points warn `description-quality`. |
| `maxToolTokens` | 800 | Token budget of one tool. |
| `maxTotalTokens` | 8000 | Token budget of the whole list. |
| `rules` | none | Map of rule id to `'error'`, `'warning'` or `'off'`. |

Token estimates are `Math.ceil(JSON.stringify(x).length / 4)`. A negative or non-finite numeric option throws `RangeError`. An unknown rule id or an invalid level throws `LintInputError` with code `UNKNOWN_RULE`.

### Limits

Input is limited to 5 MiB of serialized JSON, 1000 tools and 64 levels of nesting. Findings are capped at 10 000. Beyond that cap the first 10 000 findings in sort order are kept, `truncated` is `true`, the error and warning counts still cover all findings, and `formatText` prints `output truncated to 10000 findings` before the summary.

## API

| Export | Signature | Description |
|---|---|---|
| `lintTools` | `(input: unknown, config?: LintConfig) => LintReport` | Lints a tools list. Throws `LintInputError` or `RangeError`. |
| `formatText` | `(report: LintReport) => string` | One line per finding, then a summary line. Control characters in untrusted fields are replaced by `?`. |
| `formatJson` | `(report: LintReport) => string` | The report as JSON with a 2-space indent. |
| `RULES` | `readonly { id, defaultSeverity, description }[]` | The ten rules with their default severity. |
| `LintInputError` | `class extends Error` | `code` is `NOT_A_TOOLS_LIST`, `TOO_LARGE`, `TOO_DEEP` or `UNKNOWN_RULE`. |
| `Finding`, `LintConfig`, `LintReport`, `Severity` | types | Report and configuration shapes. |

Each finding has `ruleId`, `severity`, `tool`, `path` (an RFC 6901 JSON Pointer), `message` and `suggestion`.

## Rules

| Id | Default | Checks |
|---|---|---|
| `name-format` | error | Name is 1 to 128 characters of `A-Z a-z 0-9 _ - .`, as in MCP 2025-11-25. |
| `name-portability` | warning | Name does not match `^[a-zA-Z0-9_-]{1,64}$`, the stricter pattern of the Anthropic and OpenAI tool APIs. |
| `name-duplicate` | error | A tool name is used by more than one tool in the list. |
| `description-missing` | error | Tool has no description or a blank one. |
| `description-quality` | warning | Description is shorter than `minDescriptionChars`, equals the tool name ignoring case, or is one of `does stuff`, `tool`, `helper`, `todo`. |
| `schema-root` | error | `inputSchema` is missing, is not an object, or its `type` is not `object`. |
| `required-undefined` | error | A `required` entry is not a string or names a property not declared in `properties`, including `allOf`, `anyOf` and `oneOf` branches. |
| `param-type-missing` | warning | A property declares no `type`, `enum`, `const`, `$ref`, `anyOf`, `oneOf` or `allOf`. |
| `param-description-missing` | warning | A property has no description. |
| `size-budget` | warning | A tool exceeds `maxToolTokens`, or the list exceeds `maxTotalTokens`. |

`$ref` targets are not resolved.

## Why not MCP Inspector

MCP Inspector is an interactive debugger for connecting to a server and calling its tools. mcp-schema-lint is a non-interactive linter that reads a saved `tools/list` document, returns findings and sets an exit code, so it fits CI pipelines.

## CLI

Run it from a clone of this repository:

```sh
npm ci && npm run build
node dist/bin.js tools.json --format text
```

Arguments: `FILE [--format text|json] [--strict] [--config FILE] [--max-tool-tokens N]`, where `FILE` is a saved `tools/list` result. The `bin` field of `package.json` points at `dist/bin.js`.

Exit codes: `0` no errors, `1` errors found or warnings with `--strict`, `2` unreadable file, invalid JSON, invalid configuration, input error or usage error. The file size is checked against 5 MiB before parsing.

## Agent skill

`skill/mcp-schema-lint/` is an agent skill (`SKILL.md` plus references and a script) for Claude Code, Codex and Cursor. It lints a saved `tools/list` JSON file with the same ten rules and the same token estimate, using only Python 3 and its standard library, so it needs neither Node.js nor an npm install. Copy the folder into your agent's skills directory and ask the agent to review your MCP tool definitions, or run it directly:

```sh
python3 skill/mcp-schema-lint/scripts/lint_tools.py tools.json --strict
```

It reads one local file and makes no network calls. The scope is the same as the library: it reports findings and suggestions and does not resolve `$ref`.

## Security

The threat model and the limits of the input handling are described in [docs/SECURITY.md](docs/SECURITY.md).

## Development

```sh
npm install
npm test
```

Test layout and coverage rules are described in [docs/TESTING.md](docs/TESTING.md).

## License

[MIT](LICENSE) © 2026 Miguel Gomez

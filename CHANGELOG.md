# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to
[Semantic Versioning](https://semver.org/spec/v2.0.0.html). Entries are derived from Conventional Commits.

## [Unreleased]

### Added

- Added the `@trysac/mcp-schema-lint` library and CLI: ten lint rules for MCP tool names, input schemas, descriptions and token budgets, with text and JSON reports.
- Added the `skill/mcp-schema-lint/` agent skill: `SKILL.md`, rule references and a standard-library Python script that applies the ten lint rules to a saved `tools/list` file without installing the npm package.
- Initial project structure from the factory utility template.

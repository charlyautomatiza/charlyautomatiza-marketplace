<p align="center">
  <a href="https://www.youtube.com/c/CharlyAutomatiza?sub_confirmation=1"><img alt="YouTube" src="https://img.shields.io/badge/CharlyAutomatiza-Youtube-FF0000.svg" style="max-height: 300px;"></a>
  <a href="https://discord.gg/wwM9GwxmRZ"><img alt="Discord" src="https://img.shields.io/badge/CharlyAutomatiza-Discord-5865F2.svg?style=flat" style="max-height: 300px;"></a>
  <a href="https://x.com/char_automatiza"><img alt="X" src="https://img.shields.io/badge/@char__automatiza-X-000000.svg?style=flat" style="max-height: 300px;"></a>
  <a href="https://www.linkedin.com/in/gautocarlos/"><img alt="LinkedIn" src="https://img.shields.io/badge/Carlos%20Gauto-LinkedIn-0077B5.svg" style="max-height: 300px;"></a>
  <a href="https://charlyautomatiza.tech"><img alt="Website" src="https://img.shields.io/badge/Website-charlyautomatiza.tech-4285F4.svg?style=flat" style="max-height: 300px;"></a>
</p>

# CharlyAutomatiza Marketplace

> Official marketplace catalog for Claude AI plugins by CharlyAutomatiza.

## Overview

This repository acts as a centralized catalog for all Claude plugins maintained by CharlyAutomatiza. It follows the separation of concerns principle: this repo handles **discovery and governance**, while individual plugin repositories handle **plugin code and documentation**.

## Available Plugins

| Plugin | Description | Repository |
|--------|-------------|------------|
| `grafana-k6` | Claude Skills for k6 performance testing — interactive planning, executor selection, script validation, and multi-environment configuration | [charlyautomatiza/grafana-k6-plugin](https://github.com/charlyautomatiza/grafana-k6-plugin) |

## Installation

### Add this marketplace to Claude

```bash
/plugin marketplace add charlyautomatiza/charlyautomatiza-marketplace
```

### Install a plugin from the marketplace

```bash
/plugin install grafana-k6
```

### Or install directly from the plugin repository

```bash
npx skills add charlyautomatiza/grafana-k6-plugin
```

## Plugin Catalog

The catalog is defined in [`.claude-plugin/marketplace.json`](.claude-plugin/marketplace.json).

Each plugin entry includes:
- `name` — unique identifier
- `source` — GitHub repository reference
- `description` — human-readable summary
- `metadata` — version, category, and license

## Onboarding a New Plugin

1. Ensure the plugin repository has a valid `.claude-plugin/plugin.json`.
2. Add a new plugin entry to `.claude-plugin/marketplace.json`.
3. Define a version strategy (`unpin`, `ref`, or `sha`).
4. Verify installation in a clean environment.
5. Open a PR with the plugin purpose documented and maintainer identified.

## License

MIT

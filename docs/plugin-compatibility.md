# Plugin compatibility and release status

DayTrading.Monster uses stable package ID `codex-market-skills`.

## Current source: 0.2.1

Standalone installation and plugin distribution use the same root `skills/` files. `plugin/` contains only documentation. The root manifest and `build_plugin.py` package the complete public workflows, references and scripts without a second adapted skill tree.

Runtime capability depends on available tools, dependencies, network and user authorization; it is not restricted by ChatGPT or Codex branding. Private references remain outside the repository and archive. See [maintenance](plugin-maintenance.md).

## Publication boundary

0.2.1 removes the retired DTM US analyst-rating feed from the US stock move workflow. Other analyst-news sources and US analysis capabilities remain available. The last verified public plugin release is 0.2.0 (published on 2026-10-16); the 0.2.1 source and package do not update that release until the platform approves and publishes the new version. Current submission receipts are maintained outside public artifacts.

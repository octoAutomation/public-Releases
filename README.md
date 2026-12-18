# Public Releases

Compiled tools we build in-house, released here once they hit a stable version.

Each tool has its own folder with a README describing what it does and a link to its
latest GitHub Release (where the downloadable build lives). The license here at the
repo root (Apache License 2.0) is the default for everything in this repo; a tool's
own folder can carry a different `LICENSE` if that tool ships under different terms —
check the tool's folder before you rely on the top-level one.

## Tools

| Tool | Download | Version | What it does |
|---|---|---|---|
| [plc-code-reader](plc-code-reader/) | [plc-code-reader-0.2.0-windows-x64.zip](https://github.com/octoAutomation/public-Releases/releases/download/plc-code-reader-v0.2.0/plc-code-reader-0.2.0-windows-x64.zip) | [0.2.0](https://github.com/octoAutomation/public-Releases/releases/tag/plc-code-reader-v0.2.0) | Opens an exported PLC program (Schneider `.zef`/`.xef`, Rockwell `.L5K`, Siemens TIA Portal V15.1 `.zap15_1` archive) and shows its logic, tags and hardware in your browser. Read-only, local-only. |
| [c4-lens](c4-lens/) | [c4lens-0.5.1.tgz](https://github.com/octoAutomation/public-Releases/releases/download/c4-lens-v0.5.1/c4lens-0.5.1.tgz), [offline](https://github.com/octoAutomation/public-Releases/releases/download/c4-lens-v0.5.1/c4lens-0.5.1-offline.tgz) | [0.5.1](https://github.com/octoAutomation/public-Releases/releases/tag/c4-lens-v0.5.1) | Offline C4 architecture-as-code tool: write the model in text, open an interactive diagram from disk, export SVG and PNG, compare architecture states in a 3D Layers view, and let a coding agent update it over MCP. Needs Node 22.22.3 or newer. |

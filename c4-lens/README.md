# C4Lens

C4Lens turns a text model of your software architecture into an interactive diagram you open straight from disk.
You write the model in the `.c4` DSL. It draws C4 views, keeps hand-made layouts when the model changes, exports SVG and PNG for READMEs and wikis, and lets a coding agent read and update the model through MCP.

It runs locally and works offline. No server and no account are needed.

![C4Lens viewer showing the starter model's views grouped by C4 level](screenshots/viewer.png)

A view exported as SVG or PNG, here the system context of C4Lens itself:

![C4 system context diagram exported by C4Lens](screenshots/context-diagram.png)

A model can also hold several states of the architecture (legacy, waves, target). The Layers view stacks them so you can see what changes between them:

![Layers view: four states of a container view stacked as tilted sheets, with lines joining each changed element](screenshots/layers.png)

Get the latest build from the [Releases page](../../releases?q=c4-lens) (tagged `c4-lens-v<version>`).

## Install

Requires [Node.js](https://nodejs.org) 22.22.3 or newer.

1. Download `c4lens-<version>.tgz` from the release.
2. Install it:

   ```bash
   npm install -g ./c4lens-<version>.tgz
   ```

3. Check it: `c4lens --version`

`npm install` still downloads C4Lens's dependencies from the npm registry. On a machine that can't reach it (behind a proxy or offline), npm waits with no output. Use the offline build instead: download `c4lens-<version>-offline.tgz`, which carries its dependencies (Windows, macOS and Linux on x64 and arm64), and run:

```bash
npm install -g ./c4lens-<version>-offline.tgz --offline
```

It is about 17 MB and takes up to a minute to unpack.

To update, download the newer `.tgz` and run the same command. To remove it, run `npm uninstall -g c4lens`.

## Use it

In the repo you want to document:

```bash
c4lens init
c4lens build
```

`init` writes a starter model with a context, container, component and dynamic view at `docs/architecture/model/model.c4`, a `c4lens.config.json`, and a `.mcp.json` entry so Claude Code finds the MCP server. Nothing existing is overwritten unless you pass `--force`. `build` writes `docs/architecture/index.html`; open it in a browser.

The guides ship with the package. Run `c4lens guide` to list them and `c4lens guide getting-started` for a 15-minute tutorial. `c4lens --help` lists the commands.

## Your data

C4Lens reads the files in your repo and writes its output beside them. It makes no network calls of its own.

## Use responsibly

It is provided as-is, with no warranty.

## License

Apache License 2.0. See [LICENSE](LICENSE). Third-party components and credits are listed in [NOTICE](NOTICE).

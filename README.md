# Drgn-Lrd.github.io

The home page for Drgn_Lrd's 3D printing tools, served at https://drgn-lrd.github.io/.

It explains each tool and links to it. The tools themselves stay in their own repos and keep their own addresses:

| Menu | Tool | Address |
| --- | --- | --- |
| Forges | BracketForge | drgn-lrd.github.io/BracketForge/ |
| Forges | SwitchForge | drgn-lrd.github.io/SwitchForge/ |
| Optimizers | PrintOptimizer | drgn-lrd.github.io/PrintOptimizer/ |
| Optimizers | MeshPainter | drgn-lrd.github.io/MeshPainter/ |
| (shared code) | mesh-kit | drgn-lrd.github.io/mesh-kit/ |

The menu at the top of every page, the tool list it shows and the shared colors live in
[mesh-kit](https://github.com/Drgn-Lrd/mesh-kit) under `site/`. To add a tool, add it to `mesh-kit/site/tools.js`
and give it a card here.

Static files only, no build step. Pages publishes from `main`, root folder.

Two rules keep the other sites safe:
- **No custom domain on this repo.** A custom domain here would move every project site under it.
- **No folder here named like a repo** (GameNight, PowerShell-Academy, PrintOptimizer, SwitchForge and so on), because it would
  compete with that repo's own site.

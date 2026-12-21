# CAD quickstart

## Without a coding agent

Choose a model from [CATALOG.md](CATALOG.md), then read its notes and preview. Extract the verified model ZIP from the [v0.1.0 release](https://github.com/mattward5500/aid-cad-reference-library/releases/tag/v0.1.0). The top folder is `AiD CAD Reference Library/`; within it, go to `models/<id>/`. The STEP is the reference for a CAD import, and the 3MF is for a slicer or mesh-based check.

A signed-in GitHub CLI can retrieve the exact asset from this private repo:

```sh
gh release download v0.1.0 --repo mattward5500/aid-cad-reference-library --pattern 'AiD-CAD-Reference-Library-v0.1.0.zip'
```

In Fusion, SOLIDWORKS or FreeCAD, use the app’s STEP import to view the geometry. Inspect component and body boundaries, units, and any reference-only hardware or keep-outs. Rebuild in a separate native design if you need parameter-driven edits. No Fusion, SOLIDWORKS or FreeCAD import/rebuild is marked verified in this release.

## With a coding agent

Give your agent access to the checkout and the target CAD app if available, then paste:

> Use the AiD CAD Reference Library as design reference for this brief. Start with AGENTS.md and index.json. Pick at most three models, explain what to borrow, and only download the model pack if you need to inspect geometry. Build natively in my chosen CAD app and record one parameter-change test. Flag anything you cannot run. Do not modify the reference library.

The same handoff works for a tool that can read repository files; live CAD execution depends on its connection to the target app and the actions that connection exposes.

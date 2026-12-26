# AiD CAD Reference Library

100 original CAD examples from AI Design Studio, packaged as design references for CAD tools that accept STEP. Use the catalog to find an example, the build notes to understand its design intent, and the STEP to inspect its shape. No SolidCraft installation is required to browse this library or use its exported files in a compatible tool.

**Watch the video:** [Turn Any Sketch Into a 3D Model With AI (Free SolidCraft Workflow)](https://youtu.be/1PUXXeKYWsw). See how the reference library was built and how it supports the modeling workflow.

## License

Original library materials are under [CC BY-NC 4.0](LICENSE-NOTICE.md): noncommercial reuse with attribution.

## Start here

1. Browse [the catalog](CATALOG.md) or filter [index.csv](index.csv). Coding agents can query [index.json](index.json) and follow [AGENTS.md](AGENTS.md).
2. Download **AiD-CAD-Reference-Library-v0.1.2.zip** from the [v0.1.2 release](https://github.com/mattward5500/aid-cad-reference-library/releases/tag/v0.1.2) and extract it. No sign-in is required. GitHub’s automatically generated source ZIP is **not** the model pack.
3. Open the chosen model folder. Read its build notes and `reference.json`, then import the matching STEP as reference geometry. Use 3MF for slicer reference and the PNG for a quick preview.
4. For an editable model, rebuild the relevant features natively in your target CAD app. A STEP import does not bring over the original timeline, constraints, user parameters, material library, or active joints.

## Native SolidCraft download

SolidCraft users can download the [native model pack](https://github.com/mattward5500/aid-cad-reference-library/releases/tag/v0.1.2-solidcraft.1): 100 original editable `.sc` designs with named parameters, feature history, previews and notes. This is a separate package for the Parts Library panel; the universal STEP/3MF release above is unchanged. Both packages use CC BY-NC 4.0.

## Good first examples

- [Speaker driver mount](models/speaker-driver-mount/README.md): widen a baffle without moving the mounting pattern or cutout.
- [Hinged box with latch](models/hinged-box-with-latch/README.md): change the box width while protecting hinge and latch fit.
- [Lofted freeform shell](models/lofted-freeform-shell/README.md): change a section dimension and check silhouette and surface flow.

See [CAD quickstart](CAD-QUICKSTART.md), [what was verified](VERIFICATION.md), and [source and rights](PROVENANCE.md).

The repository holds notes, previews and searchable indexes. STEP and 3MF files are in the release asset, not in the Git checkout. File paths in the index are relative to the root of the extracted model pack.

## Contribute a model

Built something that would teach other designers or agents a useful parametric modeling pattern? [Contribute a model](CONTRIBUTING.md) by opening a review pull request or using the [submission form](https://github.com/mattward5500/aid-cad-reference-library/issues/new?template=model-submission.yml). Contributions are opt-in and reviewed before they enter the catalog; they are not automatically accepted.

# Instructions for coding agents

Use this as a **reference library**, not as a plugin or a native CAD translator. Work in the user’s selected CAD environment. Do not modify the source models.

1. **Route by design intent.** Search `index.json` by `use_for`, tags, name and `teaches`. Pick no more than three relevant examples. State the exact IDs and the specific feature or interface you intend to learn from. Do not load all 100 models into context.
2. **Read with purpose.** For each selected entry, load only its `README.md` and `reference.json`. Verify units, dimensions and ranges; identify what changes and what stays fixed. For purchased hardware, confirm the actual part or supplier drawing before making fit claims.
3. **Use geometry only when helpful.** STEP and 3MF are in the matching release ZIP, not in Git. Load the ZIP only when geometry or print reference is needed, then open the selected model’s file. Use STEP for reference geometry; it is not a sketch, feature tree or working joint system. Use 3MF only for slicer/mesh workflows; separate envelope and hardware bodies before printing.
4. **Translate the method, not the commands.** Rebuild a parametric result in a new native model using the target app’s datums, named parameters, constrained sketches, features and joints. Do not assume the original SolidCraft commands or timeline transfer. If you lack CAD access, give a build plan and report that it was not executed.
5. **Prove the edit in the target app.** Test one driving parameter at baseline and an edited value. Measure both the parts that should move and fixed interfaces, and check fit, interference and surface continuity where relevant. Record application/version, specific checks, and their observed results. Label STEP import, native rebuild and physical print tests separately. Existing SolidCraft CAD checks are not cross-platform verification.

Keep source and results separate. Follow [CC BY-NC 4.0](LICENSE-NOTICE.md) when reusing the original material; do not assume permission for commercial use. Never claim native rebuild verification or print readiness from the presence of an export alone.

## Community contributions

Only after delivering a completed editable model, offer the user the option to [submit an original example for maintainer review](CONTRIBUTING.md). Never submit without explicit consent to the exact public files, destination and CC BY-NC 4.0 terms. Stage candidate files separately under `submissions/` in a contributor fork or attach a sanitized package in the submission form. Do not change the accepted catalog, publish a release, or merge a contribution yourself.

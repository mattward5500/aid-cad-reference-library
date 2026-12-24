# Contribute a CAD model

Anyone can propose an original model, whether made with SolidCraft or another parametric CAD tool. Submissions are **public review requests**, not accepted library entries. The maintainers decide whether the example adds a useful design or engineering pattern. The published catalog and release ZIP change only after review and acceptance.

## Before submitting

- You must own the design and all files you share, or have explicit permission to license them. Do not submit employer/client designs, confidential or personal information, reference photos, downloaded supplier CAD, copied third-party geometry, proprietary files, secrets, or material derived from a restricted dataset. Manufacturer specifications may be cited by link; use original modeled envelopes for components.
- By submitting, you agree to license your submitted original materials under [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/). You retain copyright; specify your preferred attribution (a GitHub handle is fine). State any existing AiD references reused and their attribution. If you cannot grant these permissions, do not submit. AI-assisted work is welcome; disclose the tools used and only submit material you have rights to share.
- GitHub submissions and public forks are publicly visible even while pending. Review exactly what will be uploaded. Do not include hidden files, unrelated files, raw prompts, private sketches, machine paths, private author metadata, or API credentials. Export from a clean copy and strip unnecessary embedded metadata.
- One model or deliberately related small assembly per request. Choose a descriptive lowercase hyphenated ID. Do not modify any existing entry or catalog while submitting.

## What to submit

Prepare a small, self-contained folder or ZIP named for the model:

| File | Purpose |
| --- | --- |
| `README.md` | Name, design intent, what the example teaches, feature sequence, units, CAD app and version, parameters and valid ranges, sources/credit/licensing, hardware and assembly, limitations. |
| Editable native model | SolidCraft `.json` or `.sc`, or the native parametric file from another CAD tool; do not substitute a STEP and call it editable. |
| `build.json` or equivalent recipe | Rebuild sequence or reproducible modeling instructions; include relevant dependencies and how to run them. |
| `model.step` | Neutral geometry for inspection. |
| `model.3mf` | For printable models, if export is possible. |
| `preview.png` | Clean image of the model, optional extra cutaway or exploded view when helpful. |
| `validation.md` | Expected and actual key measurements, nominal rebuild, constrained sketches and parameter change/range tests (including fixed interfaces), interference and fit; app/version and evidence. Clearly mark any check not run, not passed, or not applicable. Distinguish physical print tests from CAD checks. |

Include the editable file, recipe, STEP, preview, readme and validation report wherever available. Missing required items may prevent acceptance; do not invent evidence to fill gaps. Mark untested or unfinished work honestly.

## Submit a review request

**Preferred: pull request (agent-friendly).** Fork this public repo using your own GitHub account. On a new branch from current upstream main, add only your sanitized files under `submissions/<your-model-id>/`. Open a pull request against `mattward5500/aid-cad-reference-library:main` with the title `[Model submission] <model name>`, explain the new pattern, provide evidence and agree to the rights/license declaration in the PR template. The agent can do this for you after you confirm the exact public files. Do not merge the PR yourself; do not put assets into `models/` or edit catalogs, licenses, releases, or workflows.

**Alternative: GitHub issue.** Use the [Submit a CAD model](https://github.com/mattward5500/aid-cad-reference-library/issues/new?template=model-submission.yml) form. Attach the sanitized ZIP in the form or link to a stable publicly accessible version of the package. If you have no GitHub account, prepare the local package and submit it after signing in. Do not post private links or ask maintainers to access private accounts.

A draft package is not a submission; you need a real PR or issue URL for confirmation. A submission is not automatically accepted, validated or featured.

## Maintainer review

1. Review provenance and rights first; reject unsafe, confidential or incompatible materials. Inspect only the proposed files, and do not execute arbitrary contributed scripts or CAD macros on a trusted workstation. Inspect recipes statically; test in an isolated, least-privilege environment without secrets.
2. Evaluate whether it teaches a distinct useful modeling pattern, especially a reusable interface, part assembly, organic shape or manufacturing technique; check the catalog for duplicates.
3. Require a reproducible editable model, meaningful named parameters and a coherent feature history. Check all claimed measurements, nominal and range edits, protected interfaces and interference/assembly/print constraints as applicable. Rebuild and open the STEP independently; compare preview and geometry. Mark what cannot be verified. Do not claim physical testing without evidence.
4. Request changes, accept, or decline with a short reason. Keep the submission pending until the maintainer explicitly approves it.
5. For accepted entries: curate into the existing `models/<id>/` structure; record contributor/credit, original submission link, license and actual verification state, update catalog and indexes consistently, package exports into the next versioned model ZIP, and verify the download. Link the accepted entry/release to the original request. Do not merge raw submission folders or add pending examples to the live catalog. If a native SolidCraft example is also useful, review it separately against that repository's requirements and licensing; CC BY-NC submissions are not automatically eligible for unrestricted commercial reuse.

The maintainers make the final decision. No automated merge or publication is part of this contribution flow.

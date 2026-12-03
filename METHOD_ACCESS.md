# Method access

This repository reports what was found when rubric judges on two public
benchmarks were checked on the criteria whose right verdict is arithmetic. Under
The Consilience's protect-first policy (3 December 2026), the method and code that
produced these findings are withheld from the public repository. They are
available to reviewers and collaborators on request.

## What is withheld

- the tool's code (`src/`, `tests/`, `pyproject.toml`);
- the command and method docs (`docs/`);
- the study's scripts, adapters and prompts (`studies/judge-check-2026/pilot/`,
  `studies/judge-check-2026/adapters/`);
- the raw run artifacts, which contain the judge prompts, the model call records
  and the built test responses (`studies/judge-check-2026/results/`);
- the detailed build and move records that describe how the test is constructed
  (the study write-up, `CHANGELOG.md`, `PROVENANCE.md`, `AUDIT_MOVE.md`, and the
  product and arithmetic audits).

## What stays public here

- the findings on one page (`RESULTS.md`);
- the preregistrations (`studies/judge-check-2026/PREREGISTRATION_*.md`);
- the independent recount of the reasoning experiment and its limits
  (`studies/judge-check-2026/AUDIT_REASONING.md`).

The published findings name the public benchmarks that were checked (DRACO, by
Perplexity, and DiscoverPhysics) and carry their numbers with the limits stated.

## Commitment hash

The removed bundle for this pass is committed to:

```
sha256 = 8429dd7b3a7918d4c2d1f84b575ab4d8636add7683c4cda9656d3066cdaf874e
```

The hash is SHA-256 over the sorted `path␠␠sha256(file)` list of the removed files
(two spaces between path and hash), the same form used across the other
Consilience repositories. The per-file list is held privately in
`consilience-docs/docs/ip-protection/REMOVED_MANIFEST.md`. Anyone holding the
originals can recompute it and confirm exactly what was withheld.

## Contact

Anuja Khatri, anuja@theconsilience.io

Method details are available to reviewers and collaborators on request.

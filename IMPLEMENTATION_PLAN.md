# v0.91 implementation and migration

| Gate | Delivery | Evidence required |
| --- | --- | --- |
| M0 | Local recovery, source review, architecture | Skill discovery, source references |
| M1 | Python service and React client | Locked setup and persistent project reload |
| M2 | Reviewable mission extraction | SI conversions, unknowns, contradictions |
| M3 | Conventional electric demonstrator | Inspect regenerated dimensions, camera and selection |
| M4 | Educational numerical analysis | Reference case, raw results, failure states, comparison |
| M5 | Design Exchange | Revised package, validation, decision, stale-base rejection |
| M6 | Bench prototype | Part topology, clearance and alignment checks |
| M7 | Integrated workstation | Report and navigation review |
| M8 | Release review | Test log, remaining risks and scope |

## Source map and reuse assessment

- Bunny cb6dcafa3c8764c9d727a241ad61a2d61d32aba8, backend/app. Migrate pure aircraft/wing_math identities, analysis/atmosphere and requirements/extractor unit vocabulary into aeris. Verify against the historical 2 m trapezoid. Preserve its FastAPI, React, Three.js stack. Replace per-run JSON registry with transactional revisions. Its docs/evidence/p3_verify_vspaero.txt verifies a bare-wing sweep. Exclude the five dirty solver/geometry files and pending full-aircraft tests.
- Testy local snapshot, aeris/geometry.py and runs/20261203-181109/report.md. Adapt cosine-spaced section sampling and baseline comparisons. Keep constraints explicit. Omit flying-wing search and range scoring because they assume a different airframe and energy model.
- AntiGravity f929e9446956a97c786c7c747461fd0964a878ca docs/ARCHITECTURE.md informs project persistence, evidence and CAD inspection. Treat untracked XFOIL artifacts as historical inputs only.

## Risk register

| Risk | Control |
| --- | --- |
| Unverified native binaries or low RAM | Keep numerical solver local and bounded, isolate optional external runs |
| Revision races and inconsistent evidence | Check parent revision inside write transaction and bind runs to immutable snapshots |
| Untrusted packages or stale geometry | Strict schema, size limits, exact file inventory, regenerate derived data, review before saving |
| Implied physical approval | Mark domain, model limits, unresolved checks and prototype-only scope in UI and exports |
| UI and export drift | Derive both from the same component meshes |

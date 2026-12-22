# Aries V0.91

Release report for AERIS v0.91, a local engineering workstation for educational fixed-wing aircraft studies. The release candidate takes a written mission brief through structured requirements, editable concept geometry, aerodynamic screening, revision comparison, and evidence-backed reporting.

![Kestrel E1 in the AERIS Design Studio](images/studio.png)

## What the release demonstrates

| Workflow | What v0.91 supports |
| --- | --- |
| Requirements | Extracts quantities and source phrases, normalizes units, and flags missing or conflicting inputs. |
| Design Studio | Regenerates a conventional electric aircraft concept. Users can inspect components, edit parameters, and save revisions. |
| Analysis | Runs an isolated-wing lifting-line calculation and an optional XFOIL section study. Results retain their inputs, method, execution status, and limitations. |
| Design Exchange | Exports a structured design package. It checks a returned bench fixture proposal and shows the changes for approval. |
| Prototype inspection | Checks nominal alignment, face separation, envelope dimensions, and closed mesh volume. Exports a millimetre STL of the bench plate. |
| Reports and assistant | Exports Markdown, JSON evidence, and a GLB concept model. A local Qwen assistant answers questions using recorded results. |

## Kestrel E1

The demo uses a 2 m span, 0.25 m root chord, 0.15 m tip chord, 20 m/s cruise speed, and 4 kg mass. The planform area is **0.400 m²** and the aspect ratio is **10.0**. The 24-mode lifting-line calculation produced an induced drag coefficient of **0.0052634**. XFOIL 6.99 produced five section points for NACA 2412 at Reynolds number ≈ 279,540. At 0°, the section lift coefficient was **0.2396** and the section drag coefficient was **0.00816**.

The lifting-line result covers the isolated wing. The XFOIL result covers a two-dimensional section. Aircraft trim, stability, range, structural performance, and real-world fit remain unevaluated. [Engineering report](evidence/kestrel-e1-report.md) · [Run records and native output](evidence/kestrel-e1-evidence.json)

## Screenshots

### Analysis with native XFOIL output

![Wing analysis and XFOIL section results](images/analysis.png)

### Bench fixture after revision approval

![Bench assembly and fit inspection panel](images/bench.png)

### Mobile bench inspection

<img src="images/mobile.png" width="360" alt="Bench assembly on a narrow mobile viewport">

### Kestrel E1 planform

![Kestrel E1 top-view schematic](images/planform.svg)

## Verification

The production build passed. **25 Python tests** and **one Chromium end-to-end workflow** passed. The browser test covered requirements intake, geometry editing, analysis, and report export, then rejected and approved a returned package in a test database. A separate local Qwen test proposed a 90 to 95 mm plate-width change. AERIS reviewed that proposal and preserved the saved demonstration revision pending human approval. [Verification and reproducibility details](TESTING.md) · [Known limitations](docs/limitations.md)

## Project records

- [Architecture](ARCHITECTURE.md) · [Design decisions](docs/decisions.md)
- [Implementation and migration](IMPLEMENTATION_PLAN.md) · [Milestone tracker](docs/plan.md)
- [Acceptance criteria](docs/acceptance.md) · [Verification log](docs/verification.md)
- [Changelog](CHANGELOG.md) · [Roadmap](ROADMAP.md) · [Workstation guide](docs/workstation.md)
- [Aircraft concept GLB](evidence/kestrel-e1.glb) · [Bench plate STL in mm](evidence/bench-plate-mm.stl)

# Architecture decision records

## ADR-001 · Separate v0.91 workspace · Accepted

Keep all newly authored work in v0.91 and cite historical sources by snapshot and revision where available. In-place development would blur the provenance of historical results and risk altering archived versions. Reuse therefore requires identifying a source and checking what it actually demonstrated.

## ADR-002 · Separate engineering evidence from interpretation · Accepted

The domain owns requirements, assumptions, and constraints. Deterministic models and tool adapters own numerical results. The interface and AI consume typed records and explain them. A single untyped result channel would erase the distinction between predicted, simulated, observed, and unavailable values. Contracts must carry method, source, status, units, and revision.

## ADR-003 · First implementation baseline · Accepted

Bunny provides the working requirements, OpenVSP/VSPAERO, and interface reference. Testy provides a screening and search reference. Use Bunny's pure engineering modules and software stack. The dirty full-aircraft changes, native binding differences and the exchange revision contract called for new orchestration. Scope the conventional electric model to conceptual simulation. See [migration plan](../IMPLEMENTATION_PLAN.md).

## ADR-004 · Geometry · Accepted

Use one indexed-mesh pipeline with NumPy section lofts, Trimesh inspection and Manifold booleans for circular fixture bores. Testy’s sampling approach works directly here. OpenVSP was available through the vsp interpreter, while the Python 3.12 binding failed to load. It remains a separate vehicle-modeling option. CadQuery uses OCP/OpenCascade and supports parametric solids and STEP. The global CadQuery import failed on NumPy bool8. A B-rep workflow warrants its own interoperability tests. [CadQuery](https://cadquery.readthedocs.io/en/latest/intro.html) · [OpenVSP](https://openvsp.org/)

PicoGK's C# API and viewer examples use a managed project. The inspected native runtime for the 2.x line uses C++ and OpenVDB. ShapeKernel adds base shapes, fields and lattice workflows. AERIS would need a separate worker, explicit voxel resolution, unit conversion and a surface extraction tolerance. Halving cell spacing multiplies dense volume cell count by eight. Sparse storage changes actual costs. No local runtime benchmark ran and the dotnet SDK list was empty. The current solids use explicit surfaces and simple bores. Defer the worker until an implicit geometry case can justify the extra processing. [PicoGK](https://github.com/leap71/PicoGK) · [C# entry point](https://picogk.org/doc/) · [Runtime](https://github.com/leap71/PicoGKRuntime) · [ShapeKernel](https://github.com/leap71/LEAP71_ShapeKernel)

Encode constraints and geometry relationships in original AERIS modules. LEAP 71's public descriptions motivated this separation. Noyron is proprietary. [Technology](https://leap71.com/tech/) · [Noyron](https://leap71.com/Noyron/)

## ADR-005 · Analysis fidelity · Accepted

Use a small, inspectable Fourier collocation solve for the isolated wing and optional XFOIL viscous section sweeps. Persist the native polar, execution log and input script. These address distinct questions and do not establish aircraft trim. VSPAERO needs an independently checked full geometry path. SU2, OpenFOAM and CalculiX were absent from the host PATH and exceed this demonstration's validation scope. [XFOIL documentation](https://web.mit.edu/drela/Public/web/xfoil/xfoil_doc.txt)

## ADR-006 · Local assistance and exchange · Accepted

Choose guided evidence queries with optional loopback Ollama. The language model has read-only project context. The exchange schema admits a narrow parameter proposal and preserves all original artifacts. The database holds original digests and the user approves a specific returned archive. A digest detects changed bytes and supplies no signer identity. [Ollama chat API](https://docs.ollama.com/api/chat)

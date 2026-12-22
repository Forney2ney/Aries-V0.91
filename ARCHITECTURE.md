# Workstation architecture

One local FastAPI process serves the built React and Three.js client. SQLite stores projects, immutable design revisions and analysis records. A typed specification owns SI parameters, declared requirements and the frame. One geometry service generates named meshes for inspection, measurements and STL exchange. The numerical adapter reads the same planform and cruise condition. Every stored result carries its method and limitations. The assistant may read project records and propose changes. Only explicit save or approval writes a revision.

Exchange uses a versioned snapshot with a restricted return proposal. A returned package is checked against its local base. Geometry and checks regenerate before approval. Foreign evidence is outside the trust boundary. See [the implementation plan](IMPLEMENTATION_PLAN.md) for migration and risks.

## Code map

| Module | Responsibility |
| --- | --- |
| aeris/main.py | Loopback API, local assistant, static client and downloads |
| aeris/domain.py and extractor.py | Typed specification, units, source phrases and requirements |
| aeris/geometry.py | Airframe lofts, generic fixture, STL and GLB read-back |
| aeris/analysis.py, wing_math.py and atmosphere.py | Numerical wing model, atmospheric inputs and XFOIL adapter |
| aeris/store.py | Local revision checksums, atomic parent checks, run and handoff records |
| aeris/exchange.py | Package schema, immutable snapshot checks, proposed edits and report |
| src/App.tsx, Viewer.tsx and data.ts | React workspaces, Three.js interaction and client contracts |

The right-handed scene frame is X aft, Y starboard and Z up. Geometry uses metres and the inspector uses millimetres. GLB maps coordinates to (Y, Z, X) for a Y-up viewer. STL coordinates use millimetres by convention. The bench assembly has a separate origin and contributes no aircraft mass or aerodynamic surface.

## Exchange v1

The server publishes manifest.schema.json, design.schema.json and proposal.schema.json inside each ZIP. The original project ID, revision and random receipt bind the archive to a local export. The manifest inventory covers every other file. A returned package can change only proposal.json and its digest. The review endpoint performs schema validation, compares the saved inventory, checks design identity, regenerates meshes, reopens the plate STL and returns the difference and warnings. Approval resubmits the same bytes with their review digest and verifies the head inside a SQLite write transaction. A stale or altered return requires a new review. No agent-provided executable is run.

# Verification log

## M0 development harness

Host used Windows PowerShell, Python 3.12.10, pytest 9.1.1, and Codex CLI 0.179.0. These versions identify the observed setup. The commands below use tools already present on the host and require no application dependency installation.

| Check | Outcome | Evidence |
| --- | --- | --- |
| Skill catalog inspection | Pass | The host skill catalog includes skill-creator and general-purpose skills. Workspace search found an IB documentation skill and dependency-provided FastAPI skills. No matching AERIS project skills existed in v0.91. |
| Skill format and layout | Pass | Bundled quick validator accepted eight of eight files after the QA description was narrowed. Each skill lives at .agents/skills/<skill-name>/SKILL.md. |
| Native Codex prompt discovery | Pass | After the sandbox denied the temp path, an approved local prompt-input check returned True for the v0.91 heading and all eight skill names. Automatic activation across fresh sessions remains unmeasured. |
| Independent routing evaluation | Pass | Nine metadata-first requests routed as expected. Bodies were then checked for behavior. See cases below. |
| Historical tests | Pass | Bunny 146 passed. Testy 48 passed. Test selection and working directories are listed below. |
| Application environment | Pass | Project-local uv and npm installs, build, API and Chromium evidence are in [TESTING.md](../TESTING.md). |

### Representative routing

| Request | Expected and selected primary skill |
| --- | --- |
| Reconstruct why a revised tail is mirrored | Computational Geometry |
| Reopen a STEP export and match its manifest revision | Design Exchange |
| Diagnose an exit with no native polar | Simulation Integration |
| Trace assumed coefficients in a candidate ranking | Engineering Data Integrity |
| Verify evidence for an archived Bunny run | Repo Archaeology |
| Recheck a current mission-to-report regression | Verification QA |
| Make solver status readable in candidate comparison | UI UX Visualization |
| Assign ownership of the geometry-to-solver revision contract | Systems Architecture |
| Schedule a calendar reminder | No AERIS skill |

The review identified a metadata overlap on standalone file-format round-trips. QA now describes application acceptance and regression, leaving exchange-format round-trips to Design Exchange.

### Reproduce the setup checks

From the v0.91 directory in PowerShell, run the installed skill-creator validator. It requires Python and PyYAML as provided on the observed host.

```powershell
$validator = Join-Path $env:USERPROFILE '.codex/skills/.system/skill-creator/scripts/quick_validate.py'
Get-ChildItem -Directory -LiteralPath '.agents/skills' | ForEach-Object {
    python -B $validator $_.FullName
    if ($LASTEXITCODE) { throw "Invalid skill $($_.Name)" }
}
codex debug prompt-input 'Inspect AERIS mission requirements.'
```

The native discovery probe should expose the root instructions and eight AERIS skill entries in the prompt context. Discovery alone does not establish automatic selection.

From Bunny, run the first test command. From Testy, run the second. These selections check representative historical behavior without running the external solver or writing pytest cache and bytecode to the snapshots.

```powershell
python -B -m pytest -p no:cacheprovider -q backend/tests/unit/test_requirements.py backend/tests/unit/test_models_roundtrip.py backend/tests/unit/test_wing_math.py backend/tests/unit/test_derivations.py
python -B -m pytest -p no:cacheprovider -q tests/test_aero.py tests/test_geometry.py tests/test_section.py
```

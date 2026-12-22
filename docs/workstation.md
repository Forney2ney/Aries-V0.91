# Workstation guide · AERIS v0.91

These commands apply to the AERIS v0.91 application workspace. Review a written brief, edit a parametric electric aircraft concept, inspect individual parts, run a wing calculation or optional XFOIL section study, compare revisions and export the evidence.

## Start on Windows

From this directory with Python 3.12, uv, Node 24 and npm 12 available, prepare a fresh checkout in PowerShell.

```powershell
uv sync --locked
npm ci
npm run build
.venv\Scripts\python -m uvicorn aeris.main:app --host 127.0.0.1 --port 8911
```

Open [AERIS](http://127.0.0.1:8911). After setup, use **Start AERIS.bat** to reopen or restart the workstation. The final command also works. The service serves the built client. Rebuild after frontend edits. The default database is .local/aeris.sqlite. Set AERIS_DB for a separate database. Back up the database with the server stopped to retain projects, history, runs and exchange receipts.

## Walkthrough

1. Open Kestrel E1, or choose **New project**. Enter a name and use the example or write “Electric airplane, 2 m wingspan, cruise speed 72 km/h, mass 4 kg.” Select **Interpret brief**. Resolve errors in the text and interpret again. Check every extracted value and source before generating the baseline.
2. Pick a component in the tree or viewport. Drag to orbit, right-drag to pan and scroll to zoom. The ruler uses two mesh surface points. The section tool clips at the centre plane. Internal guides are illustrative. Edit dimensions in mm, then preview and save a revision.
3. Run **Analysis** on each saved variant. Compare the recorded methods and warnings in **Compare**. The revision badge opens earlier snapshots. The project selector supports loading and duplicating saved designs.
4. **Reports** provides Markdown, JSON evidence and a GLB concept assembly. Inline SVG views require a Markdown viewer that permits SVG. The **Bench** tab handles the independent prototype fixture, imported STL reference and plate export.
5. Open **Design Exchange** on the newest revision. Export the ZIP. Supply the package to a chosen agent or test the documented procedure locally with a new output filename.

```powershell
.venv\Scripts\python tools\revise.py original.zip returned.zip
```

Select the returned ZIP in the same project and inspect the differences and fit checks. Approval appends a new revision. Rejection discards the pending proposal. Each returned package requires its original database receipt and current base revision. The example script performs exactly one deterministic fixture edit. Only use it with your own AERIS exports. To ask a running offline model for the edit, add `--ollama qwen2.5:3b` to the example command. The script checks the complete returned object against the calculated target before writing the archive.

## Optional local integrations

- Set AERIS_XFOIL to a trusted XFOIL executable, or put the full path in .local/xfoil.path. The analysis runs in a temporary directory. The app saves native output and status in the project. A configured path does not guarantee execution.
- Press **?** to open Assistant. Guided review uses saved data directly. For model-generated explanations, start Ollama on 127.0.0.1:11434 and choose an installed local model via AERIS_LOCAL_MODEL or .local/model.txt. The backend sends a bounded project summary and question to that loopback endpoint on explicit requests. Use an offline local model. The assistant cannot write revisions.
- Keep personal data and secrets out of project fields and imported files. Inspect package contents before sharing. Credentials and machine configuration have no place in the exchange schema.

See [testing](../TESTING.md), [architecture](../ARCHITECTURE.md), [implementation and migration](../IMPLEMENTATION_PLAN.md), [limits](limitations.md) and [roadmap](../ROADMAP.md). Computational screening and bench checks provide educational evidence only. Human review is required.

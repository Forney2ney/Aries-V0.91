# Release verification · v0.91

## Reproduce

After [application setup](docs/workstation.md), run from the workspace root.

```powershell
.venv\Scripts\python -X utf8 -m pytest -q
.venv\Scripts\ruff check aeris tools tests
npm run build
npm test
```

Playwright uses a separate timestamped SQLite database and loopback port 8917. The browser test needs its matching Chromium installation. This host already had build 1243. Browser screenshots are written to .local. When XFOIL is configured, the test exercises the actual executable and requires section results. The unconfigured case and incomplete polar handling are separate API tests.

## Release candidate evidence · 22 December 2026

| Area | Observed result |
| --- | --- |
| Setup | Windows 11, Python 3.12.10, uv 0.12.8, Node 24.19.0, npm 12.2.3, Git 2.55.0. Initial probe showed 20 logical processors and 15.64 GiB RAM with approximately 2.2 GiB available. Local uv environment, npm clean install and production build succeeded. |
| Python | 25 passed, 0 failed, 0 skipped. Ruff checks passed. A Starlette warning concerns future TestClient HTTP dependency compatibility. |
| UI | 1 Chromium end-to-end test passed, 0 failed, 0 skipped. Verified mission intake, component selection, wireframe toggling, two wing runs across revisions, native XFOIL, comparison, Markdown download, package export, rejection, approval, reload and 95 mm bench state. Inspected desktop and mobile captures. |
| Geometry | Three parameter sets produced 13 closed oriented volumes each. Plate STL millimetre read-back and GLB component and bounds checks passed. Ruler, clipping and arbitrary imported topology have limited coverage. |
| Engineering | The 2 m, 0.25/0.15 m trapezoid produced 0.4 m² and aspect ratio 10. At 20 m/s and 4 kg, required CL was 0.40027. The 24-mode isolated-wing solution gave induced CD 0.0052634 and relative lift-slope difference 0.000426 against 12 modes. These are numerical consistency checks. |
| External solver | The sandboxed executable encountered Windows DLL relocation error 623. A local run outside that sandbox exited 0. XFOIL 6.99 produced five NACA 2412 viscous section points at Re approximately 279540 and Mach 0.05877. Section CL at 0° was 0.2396 and CD was 0.00816. The status retains a warning for model scope and convergence review. |
| Assistant | Loopback Qwen 2.5 3B correctly identified the saved zero-degree section CL and the limits of a two-dimensional calculation. This single check does not establish general response accuracy. |
| AI exchange | A first model attempt produced 0.14 m for a 0.09 m plate plus 5 mm. An independent target check rejected it. After including the calculated target explicitly, the same local model returned 0.095 m with unchanged bore and thickness. The production review endpoint reported one changed field, 17.5 mm side margin and 2 mm face gap. The demo retained R1. The browser test separately exercised approval and rejection on an isolated database. |
| Failure handling | Tests cover missing, invalid and conflicting quantities, unsupported configurations, missing solver, invalid native output, Mach-domain failure, corrupted storage, stale saves, package changes, failed approval binding and stale returns. |
| Startup | The live server answered HTTP 200. Launcher detection and the reopen path were checked with the browser launch call intercepted. The complete double-click startup sequence was not automated. |

The Vite client bundle triggers a size advisory. npm blocked esbuild's postinstall script and the installed binary completed the build. The local Windows sandbox denied Vite realpath and isolated loopback services. Approved host execution provided build and test evidence.

## Evidence locations

The [engineering report](evidence/kestrel-e1-report.md) and [revision evidence](evidence/kestrel-e1-evidence.json) record the demo. The JSON includes the XFOIL input, native polar and solver log, and the wing model's Fourier coefficients. See the [workstation guide](docs/workstation.md) for the local package procedure. A returned package depends on its original receipt.

[Known limitations](docs/limitations.md) and the [milestone tracker](docs/plan.md) identify the unverified scope.

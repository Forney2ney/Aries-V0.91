# Kestrel E1 · R1
Project fb11b53a4f444a6f8825283f4ec5a10c · AERIS 0.91.0
Educational simulation only. Human review required. No flight, structural or manufacturing approval.

## Mission and requirements
Compare educational design revisions under the supplied constraints.
Electric fixed-wing UAV with a maximum wingspan of 2 m, cruise speed 20 m/s, mass 4 kg, altitude 0 m and range 15 km.

| Requirement | Value | Source |
|---|---|---|
| wingspan | <= 2.0 m | maximum wingspan of 2 m |
| cruise_speed | = 20.0 m/s | cruise speed 20 m/s |
| aircraft_mass | = 4.0 kg | mass 4 kg |
| propulsion | = electric  | Electric |
| cruise_altitude | = 0.0 m | altitude 0 m |
| range | = 15000.0 m | range 15 km |
| payload | Unknown | Unknown |
| endurance | Unknown | Unknown |
| battery_capacity | Unknown | Unknown |
| max_speed | Unknown | Unknown |
| stall_speed | Unknown | Unknown |
| aircraft_type | = fixed-wing aircraft  | fixed-wing |

## Design overview
Conventional electric concept · X aft / Y starboard / Z up
Planform area 0.4000 m² · Aspect ratio 10.000
Dimensions in metres, ribs as a count. Values are design inputs.
- span = 2.0
- root = 0.25
- tip = 0.15
- length = 1.35
- ribs = 4
- fixture_width = 0.09
- thickness = 0.004
- bore = 0.006
- offset = 0.0
- gap = 0.002
## Top view · schematic
![Kestrel E1 top-view planform](../images/planform.svg)

## Components and bounds
| Assembly | Component | XYZ (mm) | Triangles | Closed |
|---|---|---|---|---|
| Airframe | Fuselage | 1350.00 × 170.00 × 187.00 | 860 | True |
| Airframe | Canopy | 348.30 × 124.00 × 104.00 | 1280 | True |
| Airframe | Spinner | 110.00 × 74.00 × 74.00 | 1280 | True |
| Airframe | Propeller | 12.00 × 267.35 × 355.09 | 2560 | True |
| Airframe | Port wing | 250.00 × 1000.00 × 30.40 | 1116 | True |
| Airframe | Starboard wing | 250.00 × 1000.00 × 30.40 | 1116 | True |
| Internal | Rib guides | 234.82 × 1816.87 × 28.55 | 2528 | True |
| Internal | Bulkhead guide | 4.00 × 108.00 × 92.00 | 12 | True |
| Internal | Spar guide | 12.00 × 1860.00 × 9.00 | 12 | True |
| Airframe | Horizontal tail | 190.00 × 520.00 × 22.80 | 476 | True |
| Airframe | Vertical fin | 210.00 × 25.20 × 215.00 | 636 | True |
| Bench | Bench fixture | 90.00 × 55.00 × 4.00 | 404 | True |
| Bench | Reference component | 60.00 × 36.00 × 14.00 | 404 | True |

## Assumptions and review
NACA 2412 section approximation
ISA troposphere
Concept geometry and internal guides are unverified.
Plate material Unknown. Z gap 2.00 mm. Bench envelopes and nominal alignment only. No general self-intersection, tolerance, strength or printability assessment.

## Analysis evidence
### XFOIL · Completed with warnings
~~~json
{
  "assumptions": [
    "NACA 2412 section approximation",
    "ISA troposphere",
    "Concept geometry and internal guides are unverified."
  ],
  "command": "xfoil.exe",
  "configuration": "PLOP\nG F\n\nNACA 2412\nPANE\nOPER\nVISC 279539.7\nMACH 0.058773\nITER 150\nPACC\nsection.pol\n\nASEQ -2 6 2\nPACC\n\nQUIT\n",
  "convergence": "All five requested points written. Inspect iteration log.",
  "date": "2026-12-22T12:42:54.319450+00:00",
  "exit_code": 0,
  "id": "b54303941f4d490886d5d26c184765aa",
  "inputs": {
    "Mach": 0.05877271037320436,
    "Re": 279539.6967326106,
    "altitude_m": 0,
    "area_m2": 0.4,
    "density_kg_m3": 1.225,
    "mac_m": 0.20416666666666666,
    "mass_kg": 4.0,
    "required_CL": 0.4002714285714285,
    "speed_m_s": 20.0
  },
  "limitations": "Wing or section screening only. Excludes full-aircraft drag, trim, stall, stability and range.",
  "method": "XFOIL",
  "metrics": {
    "Section CD at 0°": 0.00816,
    "Section CL at 0°": 0.2396
  },
  "model": "XFOIL 6.99",
  "project": "fb11b53a4f444a6f8825283f4ec5a10c",
  "revision": 1,
  "status": "Completed with warnings",
  "version": "0.91.0",
  "warnings": [
    "Two-dimensional viscous section only. Transition and convergence require review."
  ]
}
~~~
### Prandtl lifting line · Completed
~~~json
{
  "assumptions": [
    "NACA 2412 section approximation",
    "ISA troposphere",
    "Concept geometry and internal guides are unverified."
  ],
  "configuration": "Symmetric trapezoid, incompressible, untwisted, section slope 2π/rad. Lift equals weight.",
  "convergence": {
    "max_residual": 6.661338147750939e-16,
    "slope_change_12_to_24": 0.00042603101906957264
  },
  "date": "2026-12-22T12:42:54.301296+00:00",
  "id": "158a3762b57143ef8ac60dd167079331",
  "inputs": {
    "Mach": 0.05877271037320436,
    "Re": 279539.6967326106,
    "altitude_m": 0,
    "area_m2": 0.4,
    "density_kg_m3": 1.225,
    "mac_m": 0.20416666666666666,
    "mass_kg": 4.0,
    "required_CL": 0.4002714285714285,
    "speed_m_s": 20.0
  },
  "limitations": "Wing or section screening only. Excludes full-aircraft drag, trim, stall, stability and range.",
  "method": "Prandtl lifting line",
  "metrics": {
    "Incidence above zero lift (deg)": 4.4517826449221225,
    "Induced CD": 0.0052633554503819365,
    "Lift slope / rad": 5.1516134874586275,
    "Span efficiency": 0.9689393855176963
  },
  "model": "Odd Fourier modes • AERIS 0.91.0",
  "project": "fb11b53a4f444a6f8825283f4ec5a10c",
  "revision": 1,
  "status": "Completed",
  "version": "0.91.0",
  "warnings": []
}
~~~
## Revision history
- R1 · 2026-12-22T12:28:54.814053+00:00 · Example project · 2f16fd7f98be58c2ee970ecacaad9dd19430eebb18502fca8b9ba47aa49acba3
## Files and outstanding checks
Exchange contains concept.glb (metres, Y up), plate.stl (mm), design.json and run records. Recheck interfaces, model fidelity, material and independent measurements. Range and endurance remain unevaluated.
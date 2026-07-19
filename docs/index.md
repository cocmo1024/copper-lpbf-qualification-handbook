# Copper LPBF Qualification Handbook

Copper LPBF projects fail most often at the interfaces between design, material condition, process planning, inspection, and purchasing. A CAD file can be geometrically complete while the manufacturing request is still unquotable or untestable.

This handbook defines a minimum handoff package that lets an engineer answer four questions before committing cost:

1. **What material state is actually required?** “Copper” is not a sufficient material specification. Pure copper, CuCrZr, CuCr1Zr, and dispersion-strengthened copper routes have different processability, conductivity, strength, and heat-treatment dependencies.
2. **Can the geometry be built, depowdered, inspected, and finished?** A passage that is printable but cannot be cleared or inspected is not a production-ready feature.
3. **What evidence proves the part is acceptable?** Relative density alone does not prove thermal, electrical, pressure, leak, fatigue, or flow performance.
4. **Where is the stop/go boundary?** The first article should have explicit acceptance gates and an exit path when the requested evidence cannot be produced economically.

## Minimum review package

| Area | Minimum information | Why it matters |
|---|---|---|
| Material | Alloy, powder specification, requested final condition | Prevents as-built and heat-treated properties from being mixed |
| Geometry | STEP or 3MF, revision, units, build-critical features | Establishes the controlled geometry |
| Drawing | Datums, critical dimensions, tolerances, surfaces, threads | Separates CAD nominal shape from acceptance requirements |
| Internal passages | Diameter or hydraulic diameter, length, turns, outlets, cleaning path | Determines depowdering, CT, flow, and blockage risk |
| Post-processing | Stress relief, solution/age route, HIP, machining, coating | Defines the state in which properties and dimensions are accepted |
| Inspection | CT scope, density method, conductivity method, leak/pressure/flow targets | Converts claims into measurable evidence |
| Commercial scope | Quantity, first-article quantity, required reports, schedule | Prevents evidence requirements from appearing after quotation |

## Decision sequence

1. Freeze the requested function and the final material condition.
2. Mark every build-critical and acceptance-critical feature.
3. Prove powder escape, cleaning access, and inspection access.
4. Define post-processing before assigning final dimensions.
5. Select evidence that measures the real failure mode.
6. Run a first article with witness coupons and explicit stop/go gates.

For teams that want an implementation-oriented intake checklist, see the related [Copper LPBF RFQ checklist](https://copper3dp.com/rfq/). Commercial affiliation is disclosed: the maintainers operate Copper3DP. The rest of this handbook remains vendor-neutral and self-contained.

## Non-goals

This handbook does not publish laser power, scan speed, hatch, contour, or atmosphere settings as universal recipes. Those values are meaningful only inside a controlled machine/material/calibration context and should be qualified by the manufacturing organization.

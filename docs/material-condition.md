# Material identity and final condition

## Do not quote “copper” as a single material

A defensible request identifies both the nominal alloy and the state in which acceptance testing occurs. At minimum, record:

- alloy designation and permitted chemistry range;
- powder supplier, lot, particle-size distribution, and reuse state when traceability is required;
- machine family, laser wavelength class, layer thickness, and parameter-set revision;
- build orientation and witness-coupon orientation;
- stress relief, solution treatment, aging, HIP, or other thermal route;
- machining or surface-removal state before testing; and
- test temperature and method.

## Pure copper and CuCrZr are different decision routes

Pure copper is normally selected when conductivity dominates and strength requirements are modest. CuCrZr is normally selected when the part must retain more mechanical strength while preserving useful conductivity after a controlled heat treatment. The trade is not captured by the alloy name alone: the final heat-treatment route can materially change conductivity, hardness, yield strength, elongation, and residual stress.

Do not copy a single conductivity or tensile value into a drawing without naming:

- the final condition;
- the test method and direction;
- the specimen source and orientation;
- the test temperature; and
- whether the number is typical, minimum, or guaranteed.

## Evidence hierarchy

Use the strongest affordable evidence for the actual risk:

1. **Lot- and build-specific test result** from a witness coupon produced with the part.
2. **Qualified process-window result** tied to the same alloy, machine family, layer thickness, orientation, and final condition.
3. **Supplier datasheet value** with explicit condition and method.
4. **Literature value** used only as a screening assumption.

A literature value can support early feasibility work, but it should not silently become a production acceptance limit.

## Minimum material record

```yaml
material:
  alloy: CuCrZr
  specification: buyer-defined chemistry or recognized specification
  powder_lot_traceability: required
  final_condition: solution-treated-and-aged
  acceptance_test_temperature_c: 23
  conductivity:
    method: specify method
    direction: specify direction or isotropic claim basis
    requirement_type: minimum-or-report-only
  mechanical:
    tensile_orientation: specify
    hardness_method: specify
```

The YAML is an intake structure, not a claim that one test method or limit fits every program.

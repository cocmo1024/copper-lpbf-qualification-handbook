# RFQ intake schema

The following example is intentionally conservative. It captures decision inputs without prescribing a universal process recipe.

```yaml
project:
  part_name: copper cold plate
  revision: A
  quantity:
    first_article: 2
    production: 25

material:
  alloy: CuCrZr
  final_condition: solution-treated-and-aged
  buyer_specification: attach or identify

geometry:
  model_file: part.step
  drawing_file: part-rev-a.pdf
  units: mm
  build_orientation_constraint: supplier-proposed-with-approval
  critical_features:
    - id: CH-01
      type: internal_passage
      minimum_hydraulic_diameter_mm: buyer-to-complete
      cleaning_access: inlet-and-outlet-defined
      ct_required: true
    - id: SF-01
      type: sealing_face
      final_process: machine
      surface_finish_requirement: drawing-defined

post_processing:
  stress_relief: supplier-proposed
  hip: decision-required
  heat_treatment: final-condition-defined
  machining: drawing-defined
  cleaning_record_required: true

acceptance:
  dimensional_report: required
  ct_scope: all-internal-passages
  density:
    status: report-only-or-limit-to-be-defined
  conductivity:
    condition: final
    status: report-only-or-limit-to-be-defined
  leak_test:
    medium: buyer-to-complete
    pressure: buyer-to-complete
    hold_time: buyer-to-complete
    allowable_loss: buyer-to-complete
  flow_test:
    fluid: buyer-to-complete
    temperature: buyer-to-complete
    flow_rate: buyer-to-complete
    maximum_pressure_drop: buyer-to-complete

evidence:
  witness_coupons: required
  build_record: required
  heat_treatment_certificate: required
  nonconformance_route: buyer-approval-required

exit_conditions:
  - no_verified_powder_escape_path
  - required_ct_resolution_not_achievable
  - machining_datum_or_tool_access_missing
  - functional_test_interface_undefined
```

Replace every `buyer-to-complete` field before treating the request as acceptance-ready.

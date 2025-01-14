## Dynamic simulation

### Inputs

Replace : 
- `add_alpha_beta_load` with `add_base_load` with _LoadAlphaBeta_ as `model_name`
- `add_one_transformer_load` with `add_load_one_transformer`
- `add_generator_synchronous_three_windings` with `add_synchronous_generator` with _GeneratorSynchronousThreeWindings_ as `model_name`
- `add_generator_synchronous_three_windings_proportional_regulations` with `add_synchronous_generator` with _GeneratorSynchronousThreeWindingsProportionalRegulations_ as `model_name`
- `add_generator_synchronous_four_windings` with `add_synchronous_generator` with _GeneratorSynchronousFourWindings_ as `model_name`
- `add_generator_synchronous_four_windings_proportional_regulations` with `add_synchronous_generator` with _GeneratorSynchronousFourWindingsProportionalRegulations_ as `model_name`
- `add_current_limit_automaton`  with `add_overload_management_system`

### Output Variables

Replace `CurveMapping::add_curve` and `CurveMapping::add_curve` with `OutputVariableMapping::add_dynamic_model_curves`.

### Results

SimulationResult::status now returns a DynamicSimulationStatus enum instead of 'Ok' / 'Not ok' string.
# Research Insights

## 1. Calibration and physics: retain parameter and predictive-interval meaning

- **Disturbances and online calibration.** The [stochastic-volatility RBPF](https://doi.org/10.1016/j.enbuild.2026.117997) explicitly models disturbances associated with parasitic learning from unmeasured heat gains. Grey-box model selection combines statistical tests with physical interpretation, while NeuralBES evaluates responses to changes in HVAC inputs. Together, these approaches extend calibration from predicted outputs to parameters and dynamic responses.

  Under matched excitation and disturbances, track prediction error, parameter drift, input–output responses, and interval coverage together. This can reveal how models allocate variation between interpretable dynamics and stochastic disturbances. Testing weather changes and equipment operation separately can guide model selection for control and diagnosis.

- **Parameter sets and interval outputs.** Error-domain generation studies compare parameter ensembles with measurements. [Five probabilistic hybrid models](https://doi.org/10.1016/j.enbuild.2025.116838) compare coverage and interval width under conformal calibration, while Model Universe uses parameter distributions to train controllers. These approaches connect model identification, forecast risk, and policy robustness.

  Starting from the same observations, construct parameter ensembles, generate prediction intervals, and build training environments. Record observation coverage, interval width, and policy performance under held-out dynamics at each stage. This traces how calibration information moves through model, prediction, and control interfaces.

- **Structures, fields and decisions.** [Neural RC estimation](https://arxiv.org/abs/2604.05904) retains thermal-network parameters, [wall PINO](https://arxiv.org/abs/2607.25668) predicts fields and material rankings, and [federated PINN](https://doi.org/10.1007/s44515-026-00031-z) constrains shared dynamics. Physical information supplies observable intermediate outputs.

  Evaluate identifiability, response direction, rollout stability and design ranking under shared perturbations, then connect a common controller. Ablations and high-fidelity spot checks locate the priors that improve data efficiency and preserve useful decision responses.

## 2. Transfer and adaptation: specify source buildings and deployment information budgets

- **Source-building scale and update modules.** [Layer-wise TFT transfer](https://doi.org/10.1016/j.enbuild.2025.116935) adjusts variable-selection, recurrent, and attention modules separately. Multi-source transfer for shopping malls adds submetering, while seasonal memory uses histories across years. Transfer performance therefore depends on source-building selection, available inputs, and the modules allowed to adapt.

  Fix target-label availability, submeter access, and update counts, then vary source selection and fine-tuning modules independently. This separates gains from transferred representations, metering information, and adaptation compute. Holding out entire buildings and continuous time periods, with per-building gain distributions, can characterize where each strategy applies.

  [Thermal-GEMs](https://doi.org/10.1145/3744256.3812565) varies source count and history, [cross-building TFT](https://arxiv.org/abs/2605.29733) varies freezing, and the [residential physics transformer](https://arxiv.org/abs/2605.01364) conditions on static attributes. Source data, target labels and structural information provide complementary resources.

  Build a source-count×history×target-days matrix, adding attribute and control-mode holdouts. Record error, intervals, trainable parameters and compute to map selection boundaries, keeping real buildings and simulated homes separate.

- **Historical retrieval and deployment information.** [WeL-RAC](https://arxiv.org/abs/2610.31959) corrects a fixed forecaster using weather–load analogues; continuing-learning approaches update thermal representations. These paths use explicit historical evidence and parameter changes, respectively.

  Match banks, training history and issued weather across retrieval, tuning and combined strategies. Record source cases, correction directions, rejection thresholds and update costs, reporting rare regimes and harmful retrieval separately.

  The [university benchmark](https://arxiv.org/abs/2610.12638) identifies retrospective weather and pairs57 evaluation days. [WeL-RAC](https://arxiv.org/abs/2610.31959) aligns weather with horizons, while [BEMEval](https://arxiv.org/abs/2602.16926) exposes documentation-field provenance.

  Retain creation time, validity time, units and source for every input. Compare retrospective observations, issued forecasts, reconstructed fields and missing inputs. Fit preprocessing on training data and use shared test dates, reporting errors, coverage and preparation costs by building.

## 3. Geometry and cities: evaluate coverage and ranking at the output scale

- **Time-varying form and climate response.** [SENSE](https://doi.org/10.1145/3770855.3819041) jointly generates building heights and annual energy representations; [DySENSE](https://arxiv.org/abs/2611.17878) adds month and climate conditions to dynamic synthesis. The generated object expands from an annual spatial distribution to an energy field that varies over time.

  Keep urban form fixed, exchange climate conditions, and test extreme weather across years to examine the effect of temporal conditioning. Regional totals, individual-building meters, and hourly peaks provide complementary spatial, object-level, and temporal evaluations. Connecting these scales can identify the planning and operational tasks supported by the synthesized outputs.

- **Geometric simplification and compute budgets.** Thermal-response clustering organizes zones by thermal behavior, while pixel-based zoning uses spatial geometry. A [detailed-versus-simplified geometry comparison](https://doi.org/10.1016/j.enbuild.2026.117839) shows different sensitivities in whole-building and zone loads. The value of geometric detail is therefore tied to the scale of the target output.

  Fix construction and operating conditions, then compare whole-building energy, zone peaks, daylight control, and retrofit rankings under the same compute budget. Separate window-side, core, and complex boundary regions to identify where additional modeling detail has the greatest effect on the intended output.

- **City totals and building-level rankings.** The [urban error-balancing study](https://doi.org/10.1016/j.buildenv.2025.113886) distinguishes error cancellation, batch stability, and individual-building accuracy. DELFT-UBEM validates by archetype and postcode, while earlier window-to-wall-ratio work tracks changes in retrofit shortlists. Regional accounting and individual-building decisions therefore have different evaluation objects.

  At similar aggregate error, compare per-building error distributions, sensitivity to regional partitions, and retrofit rankings. These comparisons can identify configurations suited to urban accounting or building-level screening. Stratifying by building type, age, and data coverage can turn validation results into more specific application choices.

## 4. Data and excitation: connect training sources to real operation

- **Synthetic data and independent metering.** Monthly-meter calibration can support hourly data generation. A graph-based urban archetype reports 2.77% error against full-resolution simulation, while [DemAEndGAN](https://doi.org/10.1016/j.enbuild.2026.117334) generates stochastic hourly demand. The synthesis target, calibration inputs, and reference model jointly define the interpretation of these results.

  Hold out real meters or independent high-fidelity scenarios, and compare peaks, distribution tails, and design rankings to evaluate transfer to practical tasks. Stratify by season and load event, then fix training-set size when testing downstream models. This can locate the sources of benefit from data augmentation.

- **Excitation coverage and predictive control.** [BuilDyn](https://doi.org/10.1145/3765611.3815432) makes excitation configurable; the [zero-shot MPC study](https://arxiv.org/abs/2609.12853) evaluates control costs across32 simulated targets. Transfer conditions include the states explored by source controls alongside source-building count.

  Fix buildings and simulation duration across routine, random and task-directed excitation, sharing predictors and MPC. Report state coverage, rollout error, violations and objective costs together, stratified by climate and actuator capacity.

## 5. Evaluation and risk: connect verification resources to concrete benefits

- **Reliability routing and verification.** [Selective conformal routing](https://doi.org/10.1016/j.enbuild.2026.118170) sends high-risk building periods to a fallback model or human review, changing the sample distribution handled by the automated system. Retained-sample coverage, prediction error, and fallback cost jointly describe this operational mechanism.

  Plot automation rate, coverage, and total cost together, with random routing and scale-only gating as controls, to quantify the contribution of risk scoring. Tracking routing rates for new buildings and seasonal changes can also guide review budgets and model-update timing.

- **Aggregate errors and task benefits.** [PIF-Net](https://arxiv.org/abs/2604.13714) uses patches and error weighting, the [university benchmark](https://arxiv.org/abs/2610.12638) separates day types, and [wall PINO](https://arxiv.org/abs/2607.25668) tests material rankings. Peaks, holidays and design selection motivate different objectives.

  Match budgets and report MAE, tail errors, peak timing, calibration and decision ranking together. Stratify by day and operating regime, using paired daily or building-level intervals to support choices through both local and aggregate outcomes.


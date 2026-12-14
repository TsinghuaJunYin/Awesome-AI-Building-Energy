# Study comparisons

Reported methods and study conditions are paired with concrete follow-up comparisons. The comparison field describes proposed experimental designs.

## Hypercube: A hybrid physics-learning framework for rapid, robust urban building energy modeling

[Paper](https://doi.org/10.1016/j.apenergy.2026.128467) · Publication / issue: 2026-12

Hypercube converts GIS footprints, heights, and uses into facade segments, clusters geometric/contextual attributes, and combines representatives with physics simulation.

**Study setting:** The reported 28-fold comparison belongs to the specified workflow. District totals, individual-building errors, preprocessing, and complete runtime retain separate measures.

**Comparison:** Measure preprocessing, clustering, representative simulation, and complete runtime beside district totals and building-error quantiles.

## DySENSE: Dynamic Spatiotemporal ENergy Synthesis and Emulation with Satellite Imagery

[Paper](https://arxiv.org/abs/2611.17878) · First arXiv: 2026-11-13

DySENSE uses a separate energy VAE and U-ViT denoising, fixes the image latent, and changes month/climate conditions to generate monthly class maps.

**Study setting:** Ten classes include background; labels aggregate at 100 m. Tile holdout, unseen year/city, monthly peaks, and hourly demand are separate tests.

**Comparison:** Hold out years and complete cities in addition to tiles; fit class bins only with training data.

## From optimization to generation: A machine learning and morphology-constrained GAN framework for improving energy and thermal performance in residential clusters

[Paper](https://doi.org/10.1016/j.scs.2026.108004) · First online: 2026-10-11 · Publication / issue: 2026-11

Trains a performance surrogate on 5,466 cluster models, links SHAP and NSGA-II to a morphology-constrained GAN, and resimulates generated candidates before TOPSIS ranking.

**Study setting:** Morphology parameters, generated geometry, physical resimulation, and weighted ranking form successive outputs; preference weights are explicit comparison factors.

**Comparison:** Recompute generated geometries independently and vary objective weights after matching the search budget.

## AutoBEM: A scalable framework for nationwide building energy simulation and retrofit evaluation in the United States

[Paper](https://doi.org/10.1016/j.scs.2026.107700) · Publication / issue: 2026-10-01

AutoBEM combines GIS, prototypes, OpenStudio/EnergyPlus, and HPC; the paper reports 122.9 million buildings,97.8% stock coverage,151 measures, and present/future typical weather.

**Study setting:** Generated-model coverage, measured validation, archetype assumptions, and scenario-based retrofit outcomes retain separate denominators.

**Comparison:** Separate generated coverage, runnable models, metered validation, and scenario outcomes by building type.

## Automated urban energy assessment: From thermal flyover to AI-driven retrofit prioritization for sustainable cities

[Paper](https://doi.org/10.1016/j.scs.2026.107589) · Publication / issue: 2026-09-15

Thermal-SAM extracts building/annular image features; the study separates EUI regression using non-leaking EPC covariates from anomalous-record diagnosis.

**Study setting:** After excluding EUI above 1000, the main regression has 1,190 records. EPC-derived EUI, meter energy, ordinary regression, and tail triage retain distinct reference quantities.

**Comparison:** Compare non-leaking covariates, thermal features, and anomalous-tail triage with meter labels where available.

## SENSE: Satellite-based ENergy Synthesis for Sustainable Environment

[Paper](https://doi.org/10.1145/3770855.3819041) · First arXiv: 2026-05-18 · First online: 2026-08-08 · Publication / issue: 2026-08-08

SENSE generates satellite images from roads/density and decodes height and annual energy classes, supporting low-label synthetic augmentation.

**Study setting:** Four energy classes include background. Two-kilometre tile totals, class mIoU, continuous building values, and hourly peaks retain distinct measurement units.

**Comparison:** Keep full-data generation and twenty-percent-real-data augmentation protocols separate and test independent cities.

## A cross-building few-shot energy load forecasting framework via transferable temporal learning and residual correction

[Paper](https://doi.org/10.1016/j.enbuild.2026.117530) · Publication / issue: 2026-07-15

CFTR combines operational/physical features, inverse-RMSE weighted tree models, and hour-to-season residual correction with leave-building-out evaluation.

**Study setting:** A continuous 3%–10% target prefix supports calibration. Source buildings, target labels, normalization, residual fitting, and final future tests have separate information budgets.

**Comparison:** Align target-prefix duration and seasonal coverage before comparing residual correction and source selection.

## Robust multi-horizon building energy forecasting under anomalous and missing BEMS data via a lightweight and interpretable patch-based predictor

[Paper](https://doi.org/10.1016/j.jobe.2026.117046) · Publication / issue: 2026-07-15

BEPP separates Isolation-Forest preprocessing and deterministic mitigation from channel-independent patches, separable convolutions, and dual trend/fluctuation heads.

**Study setting:** Tests cover 24–336 hours with controlled corruption. Error normalization, units, repair benefits, and backbone benefits are separate quantities.

**Comparison:** Cross preprocessing and predictor choices under the same corruption, scaling, and building/time split.

## RESCAST-100K: A Comprehensive Dataset for Cross-Domain Residential Load and Indoor Temperature Forecasting

[Paper](https://neurips.cc/virtual/2026/poster/139420) · First arXiv: 2026-06-01

RESCAST-100 K combines approximately 100,000 homes at 15-minute resolution with total load, HVAC load, and indoor temperature targets.

**Study setting:** Simulated households and measured homes are separate sources. Domain shifts, missing covariates, and the three separately evaluated targets define benchmark tasks.

**Comparison:** Cross domain shift with missing covariates at a fixed home split and target-label budget.

## Cross-building energy consumption forecasting with deep transfer learning

[Paper](https://doi.org/10.1016/j.jobe.2025.114695) · Publication / issue: 2026-01-01

Extracts shared features and compares five adaptation strategies, including freezing Transformer layers while updating CNN and fully connected layers.

**Study setting:** The case favors twelve months of source and two months of target data; target labels and season coverage accompany its transfer-improvement measure.

**Comparison:** Match target labels, season, trainable parameters, and early stopping across adaptation strategies.

## The Smart Buildings Control Suite: A Diverse Open Source Benchmark to Evaluate and Scale HVAC Control Policies for Sustainability

[Paper](https://neurips.cc/virtual/2026/poster/139484) · First arXiv: 2024-10-02

Combines six years across eleven buildings with lightweight simulators and modular physics-guided networks for policy evaluation.

**Study setting:** Replay temperature accuracy, simulated closed-loop results, equipment constraints, comfort weights, energy, and carbon have separate evaluation roles.

**Comparison:** Hold control-action ranges and seasons out, then evaluate closed-loop constraints separately from replay fit.

## BuildingsBench: A Large-Scale Dataset of 900K Buildings and Benchmark for Short-Term Load Forecasting

[Paper](https://papers.nips.cc/paper_files/paper/2023/hash/3f17bf868966df01ca125e5bbc9ee24e-Abstract-Datasets_and_Benchmarks.html) · First arXiv: 2023-06-30

BuildingsBench pretrains on 900,000 simulated buildings and evaluates zero-shot and fine-tuned forecasts on seven open sources with over 1,900 real buildings.

**Study setting:** Synthetic pretraining and measured evaluation remain isolated. Commercial/residential behavior, target labels, and feedback history define transfer conditions.

**Comparison:** Match simulation count while varying behavioral diversity; resample complete measured buildings.

## The Building Data Genome Project 2, energy meter data from the ASHRAE Great Energy Predictor III competition

[Paper](https://doi.org/10.1038/s41597-020-00712-x) · First arXiv: 2020-06-03 · First online: 2020-10-27 · Publication / issue: 2020-10-27

Provides hourly 2016–2017 data for 1,636 non-residential buildings and 3,053 meters, with metadata, weather, and cleaning context.

**Study setting:** The competition subset has 1,449 buildings and 2,380 meters. Meter hierarchy, energy/water channels, time zones, and split identities remain explicit.

**Comparison:** Resolve meter hierarchy, units, time zones and building identity before any train/test split.

## Accurate quantitative estimation of energy performance of residential buildings using statistical machine learning tools

[Paper](https://doi.org/10.1016/j.enbuild.2012.03.003) · First online: 2012-03-09 · Publication / issue: 2012-06

Uses eight geometric/window/orientation features and Ecotect labels to compare statistical models for heating and cooling loads.

**Study setting:** Rows represent simulated combinations. Base-form holdouts, climate transfer, operational bills, and real buildings retain distinct tasks.

**Comparison:** Compare random combinations and base-form holdouts under the same preprocessing and simulator conditions.

## Building optimization testing framework (BOPTEST) for simulation-based benchmarking of control strategies in buildings

[Paper](https://doi.org/10.1080/19401493.2021.1986574) · Publication / issue: 2021

Organizes reference models, boundaries, control APIs, and KPIs for comparing building-control strategies.

**Study setting:** Simulator version, actuator/sensor assumptions, occupancy, scenario, and deployed-device tests retain separate conditions.

**Comparison:** Fix simulator version, weather, occupancy and action constraints before comparing controller models.

## Enrichment of building energy models using error domain constrained generative machine learning

[Paper](https://doi.org/10.1016/j.aei.2025.104018) · Publication / issue: 2026-01

Generates parameter sets while representing a system-error domain, comparing inverse and discrepancy-free approaches.

**Study setting:** Parameter concentration, error-domain assumptions, predictive accuracy, and independent measurements retain separate roles.

**Comparison:** Compare parameter concentration with independent predictive accuracy and discrepancy-domain sensitivity.

## Partially stochastic deep learning with uncertainty quantification for building thermal modeling

[Paper](https://doi.org/10.1016/j.buildenv.2025.114118) · Publication / issue: 2026-02-01

Combines LSTM structure and Bayesian neural components for temperature predictions and uncertainty assessment.

**Study setting:** Buildings, forecast horizons, interval calibration, and downstream control are separate validation units.

**Comparison:** Compare width, empirical coverage, horizon and building holdout at a fixed calibration budget.

## Systematic review and empirical assessment of submodels of physical processes in low-order gray box energy models of commercial buildings

[Paper](https://doi.org/10.1016/j.buildenv.2026.115174) · Publication / issue: 2026-11-01

Reviews and tests occupancy, internal gains, ventilation/infiltration, convection, and latent-load submodels and interactions.

**Study setting:** The empirical setting is campus chilled-water data from April–October 2022. Climate, heating operation, and new campuses define external conditions.

**Comparison:** Cross subprocesses and their interactions, then add a heating-season or external-campus test.

## Physics-informed RC–MLP modelling for building thermal prediction

[Paper](https://doi.org/10.1016/j.enbuild.2026.118134) · Publication / issue: 2026-11-01

Selects 4 R 3 Cusing accuracy and parameter reasonableness, fixes RC parameters, and fits horizon-specific MLP residuals.

**Study setting:** Calibration-period matching, residual structure, physical parameters, inference cost, and complete MPC cost are separate outputs.

**Comparison:** Hold RC parameters fixed while varying residual-calibration seasons and forecast horizons.

## High-resolution weather-guided surrogate modeling for data-efficient cross-location building energy prediction

[Paper](https://doi.org/10.1016/j.enbuild.2026.117251) · Publication / issue: 2026-05-15

Encodes 168-hourweather sequences and design variables with temporal networks, comparing single/two-location training.

**Study setting:** Weekly output, hourly load, unseen weather, held-out geometry, and new locations define different tasks.

**Comparison:** Cross held-out locations and designs with identical weather visibility and weekly output definitions.

## Privacy-preserving transfer learning framework for building energy forecasting with fully anonymized data

[Paper](https://doi.org/10.1016/j.apenergy.2026.127600) · Publication / issue: 2026-06

Uses contrastive time-series features to choose similar sources, pretrains TiDE, and adapts with limited target data.

**Study setting:** Two months of target observations are used. Central anonymized data flow and federated local storage define different deployment constraints.

**Comparison:** Separate source selection and fine-tuning while matching anonymized data and label access.

## A scalable, automatic, and evolutionary algorithm for calibrating urban building energy models

[Paper](https://doi.org/10.1016/j.scs.2026.107428) · Publication / issue: 2026-07

Uses CMA-ES/HDE and individual-building parameter ranges to guide grouped urban calibration.

**Study setting:** At CVRMSE below 25%,the reported individual calibration success is 43%. Aggregate agreement and individual confidence retain separate denominators.

**Comparison:** Report individual success and error distributions alongside aggregate fit and parameter plausibility.

## NeuralBES: A Differentiable, Control-Aware Emulator for Scalable Building Energy Modeling

[Paper](https://neurips.cc/virtual/2026/poster/154743) · Publication / issue: 2026

NeuralBES maps metadata to bounded RC parameters using a shared encoder, parallel scans, and prediction/correction for annual thermal simulation.

**Study setting:** Point error, HVAC duty cycles, physical responses, climates, and control inputs remain separate tests; the formal NeurIPS version supplies the paper identity.

**Comparison:** Vary metadata quality, physical bounds and scan implementation while fixing training data and control inputs.

## AI-enabled building energy model generation and domain randomization for control policy learning

[Paper](https://doi.org/10.1016/j.buildenv.2025.113815) · Publication / issue: 2026-01-01

Constructs probabilistic building-model sets from limited information and samples environments for policy training.

**Study setting:** Coverage of model assumptions, reward robustness, and real operation differ. The reported 17% concerns reward 95% confidence-interval length.

**Comparison:** Compare fixed and randomized models using equal policy interactions and a held-out model set.

## Integrating physics-based and data-driven approaches for probabilistic building energy modeling

[Paper](https://doi.org/10.1016/j.enbuild.2025.116838) · First arXiv: 2025-07-23 · Publication / issue: 2026-02-15

Compares five physics/data combinations and calibrates quantiles with conformalized quantile regression.

**Study setting:** Room grouping, calibration budget, season/building shifts, interval width, coverage, and exchangeability define interpretation.

**Comparison:** Match conformal calibration sizes and evaluate each room, season and complete-building transfer separately.

## Calibration of urban building energy model using smart meter data for district peak load prediction

[Paper](https://doi.org/10.1016/j.apenergy.2025.127348) · Publication / issue: 2026-03-15

Uses CityBES with enriched inputs and smart-meter patterns for summer peaks and flexibility analysis.

**Study setting:** Customer coverage, individually verified buildings, district peaks, year separation, and winter conditions retain their original scopes.

**Comparison:** Retain district and building metrics under another-year holdout and extreme-weather stratification.

## Predict the element instead of the sequence: ResNet surrogate method for very accurate predictions of hourly building energy

[Paper](https://doi.org/10.1016/j.apenergy.2026.127739) · Publication / issue: 2026-06-15

Predicts one hour using recent eight-hour weather and short schedule pieces; compares one-weather and 112-weathertraining with thirty unseen weather files.

**Study setting:** Simulated hourly targets, thermostat transitions, peak errors, and prototype transfer are separate tests.

**Comparison:** Stratify thermostat switches and peak hours at the same unseen-weather and prototype split.

## A scalable probabilistic meta-model framework for accelerating Monte Carlo-based thermal performance analysis of small-to-medium-sized commercial buildings in six European regions under climate uncertainty

[Paper](https://doi.org/10.1016/j.jobe.2026.115881) · Publication / issue: 2026-04

Combines Latin-hypercube sampling, Bayesian tuning, tree ensembles, and 700 high-fidelity Monte Carlo reference cases.

**Study setting:** Over 600,000 surrogate draws measure sampling behavior. Surrogate bias, tail errors, and reference-simulation counts retain separate budgets.

**Comparison:** Track high-fidelity calls, surrogate draws, tail error and sampling convergence as separate budgets.

## A data informativeness evaluation method for grey-box modeling of building thermal dynamics

[Paper](https://doi.org/10.1016/j.enbuild.2026.117103) · Publication / issue: 2026-04

Compares training/prediction inputs through mode similarity, variation range, and weighted Euclidean distance.

**Study setting:** The prediction-period inputs are known while targets are unknown. Deployable sample selection respects that input visibility.

**Comparison:** Match training duration while varying excitation and operating-mode coverage using deployment-visible inputs.

## Adapting to change: A comparison of continual and transfer learning for modeling building thermal dynamics under concept drifts

[Paper](https://doi.org/10.1016/j.enbuild.2025.116868) · First arXiv: 2025-08-29 · Publication / issue: 2026-03-01

Compares continual learning, repeated transfer, and retraining, combining new observations with the previous year's same-season memory.

**Study setting:** History availability, known retrofit events, automatic drift detection, recovery time, forgetting, storage, and update cost are separate factors.

**Comparison:** Cross known versus detected change points with memory selection and update/storage costs.

## A BIM-based adaptive surrogate framework for efficient uncertainty quantification in building energy simulation

[Paper](https://doi.org/10.1016/j.enbuild.2026.118098) · Publication / issue: 2026-11-01

Uses adaptive sparse polynomial chaos with staged envelope, behavioral, and window-ratio uncertainties.

**Study setting:** Inputs expand from six to thirteen to fourteen under Dublin climate. Sensitivity ordering depends on archetype, distributions, and climate.

**Comparison:** Recompute sensitivity for each climate/archetype/input distribution and test held-out physical simulations.

## Automated urban archetypes: Integrating urban morphology and topology for scalable urban building energy modeling

[Paper](https://doi.org/10.1016/j.enbuild.2026.117504) · Publication / issue: 2026-07-01

Learns geometry/use/spatial graph representations and groups 4,170 blocks into four archetypes to reduce simulation.

**Study setting:** City energy error 2.77% is relative to full-resolution simulation; block R² is 0.622. Measured individual-building accuracy is another reference task.

**Comparison:** Compare district totals, block structure and building ranks against both full simulation and available measurements.

## Implications of geometry simplification in dynamic building energy modeling: Comparative analysis of detailed and simplified geometries

[Paper](https://doi.org/10.1016/j.enbuild.2026.117839) · Publication / issue: 2026-10-01

Compares zone-level thermal loads and whole-building energy under geometry reduction.

**Study setting:** Whole-building CVRMSE≤6.5% is case-specific. Local peaks, equipment sizing, comfort, and runtime deserve companion measurements.

**Comparison:** Allocate geometric detail by local load, equipment peak and whole-building energy at fixed systems.

## Impact of stochastic modelling of windows operation on residential building energy simulation and rating

[Paper](https://doi.org/10.1016/j.enbuild.2026.117009) · Publication / issue: 2026-03-15

Compares seven data-driven opening models with local/cross-climate training and default rules.

**Study setting:** Temperate eight-apartment and subtropical forty-one-home data define training contexts; behavior timing and simulated rating changes retain separate targets.

**Comparison:** Cross climate-matched and transferred behavior models with the same physical dwelling and default-rule baseline.

## Synthetic data generation and energy consumption prediction in district building energy modeling

[Paper](https://doi.org/10.1016/j.enbuild.2025.116716) · Publication / issue: 2026-01-15

Calibrates a dynamic district model with monthly measurements, then trains predictors on generated hourly series, attributes, and weather.

**Study setting:** Hourly surrogate CVRMSE 1.5% and monthly calibration 11.9% belong to different models and reference resolutions.

**Comparison:** Use independent hourly meters to separate monthly agreement, synthetic shape and predictor fit.

## Intra-hour interval forecasting combined with concept drift adaptation for electric energy demand at residential level

[Paper](https://doi.org/10.1016/j.knosys.2026.116956) · Publication / issue: 2026-10-25

Combines Hoeffding trees, ADWIN, and conformal intervals for independent multi-horizon demand forecasts.

**Study setting:** The target is low-voltage aggregate load. Statistical drift, physical event logs, aggregate size, and interval coverage receive separate evaluations.

**Comparison:** Cross aggregate size and horizon, then score drift with event logs where available.

## Balancing effects of uncertain parameters on the accuracy and stability of urban building energy modeling

[Paper](https://doi.org/10.1016/j.buildenv.2025.113886) · Publication / issue: 2026-01

Uses EPC, census, and location-service inputs for envelope, HVAC efficiency, occupancy, and lighting distributions.

**Study setting:** Aggregate error cancellation, sample convergence, individual errors, parameter dependence, and measurement origins receive separate analysis.

**Comparison:** Keep input distributions and dependence explicit, measuring positive/negative error cancellation and individual rankings.

## DELFT-UBEM: An automated database-driven pipeline for district-scale building energy modeling, demonstrated on Dutch district retrofit

[Paper](https://doi.org/10.1016/j.enbuild.2026.118345) · First online: 2026-10-05 · Publication / issue: 2026-12-15

Maps age, use, and energy labels to physical parameters, then builds geometry/IDF models and scenarios.

**Study setting:** Thirty-five archetypes and approximately 3,000 buildings across sixty-three postal areas support aggregated validation. Local regulations, weather, and stock inputs define transfer.

**Comparison:** Hold regions and years out and separate registry mapping, prototype assumptions and metered aggregation.

## Transfer learning techniques on temporal fusion transformers for short-term building load forecasting under limited data conditions

[Paper](https://doi.org/10.1016/j.enbuild.2025.116935) · Publication / issue: 2026-03-01

Compares full tuning with adaptation of variable-selection, recurrent, and attention modules under source/target similarity changes.

**Study setting:** Both domains use labels. Trainable parameter count, target duration, season, and negative-transfer cases accompany aggregate gains.

**Comparison:** Compare module updates at equal target labels, seasons and trainable parameter counts, including negative transfer.

## Enhancing short-term building energy consumption prediction through multi-source transfer learning with similarity measurement and sub-metering

[Paper](https://doi.org/10.1016/j.jobe.2025.115133) · Publication / issue: 2026-02

Combines similarity measures, two-stage source selection, multi-source adaptation, and end-use information for limited-history/missing-submeter tasks.

**Study setting:** The study uses 2023 hourlydata and sixteen similarity measures. Extra meter channels, source labels, target labels, and module updates are separate resources.

**Comparison:** Cross source selection and submeter availability with fixed target-label budgets.

## Uncertainty-aware explainable multi-horizon building load forecasting with reservoir computing

[Paper](https://doi.org/10.1016/j.enbuild.2026.118389) · Publication / issue: 2026-12-15

Combines reservoir computing, Monte Carlo dropout, OOD detection, and local explanation with predictive intervals.

**Study setting:** Width, coverage, shift detection, and attribution retain separate scores. First-online and 2026-12-15 issue dates have separate metadata fields.

**Comparison:** Evaluate actual coverage after OOD shifts and keep local explanations separate from intervention tests.

## Automating the interpretation of building energy simulations: A visual analytics workflow with BEPVis

[Paper](https://doi.org/10.1016/j.enbuild.2026.117624) · Publication / issue: 2026-08

BEPVis parses simulation outputs into heat-balance, energy, and comfort charts and compares tool-supported analysis.

**Study setting:** Postprocessing correctness, usability, expert decisions, model accuracy, and measured energy outcomes receive separate evaluations.

**Comparison:** Compare expert decisions on identical model outputs and audit calculation/chart correctness separately.

## Toward high-fidelity nearly-zero energy building models: a multi-stage calibration framework using optimization algorithm and sub-hourly field data

[Paper](https://doi.org/10.1016/j.enbuild.2025.116717) · Publication / issue: 2026-01

Calibrates indoor states, thermal loads, and energy sequentially to reduce compensating parameter errors.

**Study setting:** Observation availability, each physical layer's fit, parameter identification, and seasonal prediction retain separate budgets and tests.

**Comparison:** Compare staged calibration with total-meter-only fitting under equal measurement and optimization budgets.

## High-resolution spatiotemporal urban building energy modeling for sustainable cities: An LCZ-scale clustering-based archetype bottom-up approach

[Paper](https://doi.org/10.1016/j.buildenv.2026.114716) · Publication / issue: 2026-07-15

Repeatedly clusters within local-climate blocks, increases archetype diversity, includes shading/weather, and aggregates by area.

**Study setting:** LCZ grouping, archetype count, shadows, local weather, and building-level measured accuracy are separate ablations.

**Comparison:** Vary LCZ grouping, archetype count, shading and UWG boundaries one factor at a time.

## A physics-guided multi-task framework for joint forecasting of heating load and return temperatures at building-side district heating substations

[Paper](https://doi.org/10.1016/j.buildenv.2026.115090) · First online: 2026-08-05 · Publication / issue: 2026-10

Uses log-mean temperature difference, effectiveness, channel attention, ModernTCN, and physical losses for heat-load/return-temperature tasks.

**Study setting:** Joint output accuracy, constraint formulation, strict conservation, and network-control savings have different verification conditions.

**Comparison:** Compare physical features, attention and physical losses independently under the same operational test periods.

## Voxel Shader – An efficient shadow calculation approach for urban building energy modeling

[Paper](https://doi.org/10.1016/j.enbuild.2026.117135) · Publication / issue: 2026-04

Voxel Shader combines hierarchical voxels and parallel ray marching for varied urban geometry.

**Study setting:** Resolution, hardware, preprocessing, memory, shading accuracy, and propagated energy effects form a complete runtime/quality comparison.

**Comparison:** Include preprocessing, voxel resolution, hardware and energy-error propagation in the comparison.

## Building energy forecast routing for grid-responsive BEMS: Selective conformal screening under operational uncertainty

[Paper](https://doi.org/10.1016/j.enbuild.2026.118170) · Publication / issue: 2026-11-15

Builds conformal intervals and a calibration-fixed risk gate, routing high-risk periods to review/fallback.

**Study setting:** Among 1,104 buildings,the highest-risk 27.15% is routed away; retained coverage is 89.73%. Coverage-risk curves, conditional calibration, and all-period error are distinct outputs.

**Comparison:** Report retained and routed periods together and compare residual-only gates with full risk scoring.

## A monthly-adaptive sky temperature model for the Mediterranean area based on symbolic regression: development, validation and impact on building energy simulations

[Paper](https://doi.org/10.1016/j.enbuild.2025.116910) · Publication / issue: 2026-02-15

Uses symbolic regression on longwave-derived sky temperature, holds other years out, and tests two TRNSYS prototypes.

**Study setting:** Temporal transfer in Mediterranean climates, new climates, sky-boundary accuracy, and building-load effects retain separate references.

**Comparison:** Hold complete years and external climates out before attributing load effects to a boundary correction.

## Scheduled adaptive recalibration for sustainable and accurate demand forecasting in urban building energy management

[Paper](https://doi.org/10.1016/j.scs.2026.107783) · Publication / issue: 2026-10

Combines warm-start WGAN-GP, PSO hyperparameter search, and validation-calibrated GBM mixing.

**Study setting:** The mixing stage provides most reported relative improvement; additional recalibration, target labels, tuning, and update cost receive separate ablations.

**Comparison:** Compare unchanged models, validation mixing and full scheduled updates with equal labels and tuning time.

## A deep-learning framework for predicting building heat load with hyperparameter optimisation and physics-constrained post-processing

[Paper](https://doi.org/10.1016/j.enbuild.2026.117783) · Publication / issue: 2026-09-15

Tunes five model families and sets predicted load to zero when the boiler is off.

**Study setting:** The approximately 40 m²case uses the past 24 hours for next-hour prediction. Future switch-state access, zero-load frequency, and output correction define the added information.

**Comparison:** Compare identical predictors with/without state correction, exposing future-state visibility and zero-load frequency.


## Source information, physical structure and deployment

| Study | Representation and mechanism | Controlled comparison |
| --- | --- | --- |
| [A Model-Agnostic Correction Framework for Short-Term Building Load Forecasting](https://arxiv.org/abs/2610.31959) | WeL-RAC retrieves cases using recent load states and horizon-aligned weather summaries, then blends their subsequent loads with base forecasts while retaining forecaster weights. | Fix the forecaster and compare load, weather and fused retrieval. Enforce forecast-time availability for banks and weather, reporting routine, extreme and failure cases separately. |
| [An End-to-end Building Load Forecasting Framework with Patch-based Information Fusion Network and Error-weighted Adaptive Loss](https://arxiv.org/abs/2604.13714) | LOF cleaning and SVM-SHAP selection organize inputs. Shared patch GRUs and gated fusion encode temporal patterns; EWAL adjusts penalties with prediction error. | Fit cleaning and selection on training data. Match search budgets while replacing patches, gating and loss, reporting peaks, ramps and load-stratified errors. |
| [Thermal-GEMs: Generalized Models for Building Thermal Dynamics](https://doi.org/10.1145/3744256.3812565) | Compares four multi-source architectures with pretrained time-series models, varying source-building count, history length and seasonal fine-tuning. | Build a source-count×history-length×target-label matrix. Match capacity and tuning budgets, evaluating error, compute and control costs by season and building type. |
| [BuilDyn: Excitation-Driven Data Generation for Building Thermal Dynamics Modeling and Control](https://doi.org/10.1145/3765611.3815432) | FMU wrappers and a BuilDyn class organize building sampling, controls and configurable excitation. Walkers probe state–action space at specified intervals. | Fix simulation time and building parameters across routine, random and task-directed excitation. Evaluate state coverage and control outcomes with shared predictors and MPC. |
| [A Physics-Informed Neural Operator for Thermal Ranking of Low-Cost Wall Materials in Hot-Dry Climates](https://arxiv.org/abs/2607.25668) | Crank–Nicolson solutions provide references for an FNO-based PINO mapping parameters to temperature fields with heat-equation constraints. | Match high-fidelity samples and training budgets. Evaluate fields, peaks, lag and rankings, with solver spot checks across climates and explicit coupling to whole-building models. |
| [BEMEval-Doc2Schema: Benchmarking Large Language Models for Structured Data Extraction in Building Energy Modeling](https://arxiv.org/abs/2602.16926) | KVOR evaluates overlap with reference key–value schemas across zero/few-shot prompts and EPC/HPXML structures. | Hold out documents and source projects. Preserve units, missing fields and constraints; report KVOR, schema validity, simulation execution and physical-output differences separately. |
| [Neural Parameter Estimation of RC Thermal Building Models for Model Predictive Control](https://arxiv.org/abs/2604.05904) | Neural estimation embeds RC equations in training; multi-source pretraining improves initialization and data efficiency. Comparisons include genetic-algorithm RC estimation and black-box networks. | Match history length and parameter bounds across scratch, pretrained and genetic estimators. Record identifiability, long-rollout error, solve time and closed-loop cost. |
| [Uncertainty-Aware Transfer Learning for Cross-Building Energy Forecasting: Toward Robust and Scalable District-Level Energy Management](https://arxiv.org/abs/2605.29733) | TFT compares four freezing strategies with Monte Carlo Dropout intervals and a Transfer Robustness Index for cross-domain performance. | Vary target days and report error, coverage, width and training cost. Add building pairs and climate holdouts, comparing frozen and full tuning on shared test periods. |
| [Very Exciting: Zero-Shot Model Predictive Control of Buildings via Excitation-Based Generalized Transfer Learning Models](https://arxiv.org/abs/2609.12853) | General thermal models pretrained on excited source operation enter target MPC directly. Comparison with routine source data tests transfer through control outcomes. | Match source simulation and MPC budgets. Compare rankings by prediction error and control cost, decomposing state coverage, violations, energy and comfort terms. |
| [Toward a foundational thermal model for residential buildings](https://arxiv.org/abs/2605.01364) | A decoder transformer combines derivative enrichment, Euler integration and RoPE with IDF-derived static properties for cross-building temperature dynamics. | Hold out buildings, climates and controls separately with fixed source subsets and history. Evaluate one-step, rollout and control performance, retaining static-feature provenance and deployment availability. |
| [Machine Learning and Time-Series Foundation Models for Day-Ahead Electricity Forecasting in a University Building](https://arxiv.org/abs/2610.12638) | Chronological validation compares statistical methods, XGBoost, LSTM and TimesFM by day type, fitting and inference cost. Weather covariates are retrospective observations. | Compare target-only, retrospective-weather and issued-weather inputs on shared dates. Report holiday error and preparation cost, then expand buildings while retaining paired daily uncertainty. |
| [Physics-Informed Global Model Development via Federated Learning for Indoor Temperature Prediction Toward Advanced Building Control](https://doi.org/10.1007/s44515-026-00031-z) | A global RC model supplies physics constraints in neural loss while federated aggregation shares dynamics. A held-out zone tests client transfer. | Match local data, networks and rounds; ablate RC loss and hold out complete zones. Extend to cross-building tests, reporting sharing, privacy mechanisms and control objectives separately. |

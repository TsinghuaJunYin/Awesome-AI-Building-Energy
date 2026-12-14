# Awesome AI for Building Energy Modeling

**Papers · Code · Datasets · Metrics · Research Insights**

Physical and hybrid thermal models, load transfer, design surrogates, urban stock models, synthetic data, calibration, and control benchmarks.   
 
[Research synthesis](docs/research-brief.md) · [Study comparisons](docs/evidence.md) · [Data and metrics](docs/benchmarks.md) · [Paper notes](docs/papers.md) · [Code and data](docs/software.md) · [JSON](data/papers.json) · [CSV](data/papers.csv)

[![Joint generation of static cities and dynamic energy maps](assets/figures/dysense-framework-fig01.png)](assets/figures/dysense-framework-fig01.png)

**Joint generation of static cities and dynamic energy maps.** DySENSE encodes static morphology and monthly climate conditions separately, using joint denoising to generate satellite imagery and aligned energy maps.

Figure 1 · Kailai Sun et al. · [Paper](https://arxiv.org/html/2611.17878v1) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

**Research resources:** [Data and metrics](docs/benchmarks.md) · [Author code and implementations](docs/software.md) · [Source index](docs/by-source.md)

## Contents

- [News](#news)
- [Research Insights](#research-insights)
- [Papers](#papers)
  - [Reviews](#reviews)
  - [Physical and hybrid models](#physical-and-hybrid-models)
  - [Load forecasting and transfer](#load-forecasting-and-transfer)
  - [Design surrogates and optimization](#design-surrogates-and-optimization)
  - [Urban modeling and synthesis](#urban-modeling-and-synthesis)
  - [Data and simulation tools](#data-and-simulation-tools)

## Data and metrics

[Data and metrics](docs/benchmarks.md) · [JSON](data/study-protocols.json) · [CSV](data/study-protocols.csv)

[![Understand the composition of buildings and meters](assets/figures/building-data-genome-2-2020-fig-01.jpg)](assets/figures/building-data-genome-2-2020-fig-01.jpg)

**Understand the composition of buildings and meters.** Building Data Genome 2 metadata distributions describe building use, area, time zones and meter types, providing context for splits and generalization.

Figure 1 · Clayton Miller et al. · [Paper](https://doi.org/10.1038/s41597-020-00712-x) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)



## Code and data

[Code and data](docs/software.md) · [Publication index](docs/by-source.md)


## News


- **2026-12-13:** Added 3 attributed paper figures connecting methods, results and evaluation.

- **2026-12-11 · Evaluation protocols:** Added 31 study comparisons covering graph forecasting, image-to-energy modeling, thermal identification, city-model production and transfer. Input/output definitions connect building, zone, station and scenario evaluations.

- **2026-12-11 · Evaluation scales:** Expanded comparisons of facade-segment simulation, envelope verification, cluster generation and cross-building adaptation. Building counts, generated candidates, calibration labels and forecast horizons accompany the method descriptions.

- **2026-12-10:** Added twelve studies linking excited source data, thermal foundation models, neural RC estimation, retrieval correction and forecast-time information. New comparisons track source/target budgets, physical responses and closed-loop outcomes.

- **2026-12-10 · Physical structure and decision scale:** connect [latent-disturbance filtering](https://doi.org/10.1016/j.enbuild.2026.117997), [seasonal memory](https://doi.org/10.1016/j.enbuild.2025.116868), and [selective risk routing](https://doi.org/10.1016/j.enbuild.2026.118170) through parameter stability, future-period adaptation, and automation coverage. Study protocols retain target-label and independent-measurement budgets.

## Research Insights

### 1. Calibration and physics: retain parameter and predictive-interval meaning

- **Disturbances and online calibration.** The [stochastic-volatility RBPF](https://doi.org/10.1016/j.enbuild.2026.117997) explicitly models disturbances associated with parasitic learning from unmeasured heat gains. Grey-box model selection combines statistical tests with physical interpretation, while NeuralBES evaluates responses to changes in HVAC inputs. Together, these approaches extend calibration from predicted outputs to parameters and dynamic responses.

  Under matched excitation and disturbances, track prediction error, parameter drift, input–output responses, and interval coverage together. This can reveal how models allocate variation between interpretable dynamics and stochastic disturbances. Testing weather changes and equipment operation separately can guide model selection for control and diagnosis.


[![Organizing calibration and perturbation tests through weather distributions](assets/figures/building-data-genome-2-2020-fig-02.jpg)](assets/figures/building-data-genome-2-2020-fig-02.jpg)

**Organizing calibration and perturbation tests through weather distributions.** Complete cloud-cover, temperature, dew-point, precipitation, pressure and wind panels retain their units. Use these distributions to define calibration and held-out weather segments and the environmental range available to the model.

Figure 2 · Clayton Miller et al. · [Paper](https://doi.org/10.1038/s41597-020-00712-x) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **Parameter sets and interval outputs.** Error-domain generation studies compare parameter ensembles with measurements. [Five probabilistic hybrid models](https://doi.org/10.1016/j.enbuild.2025.116838) compare coverage and interval width under conformal calibration, while Model Universe uses parameter distributions to train controllers. These approaches connect model identification, forecast risk, and policy robustness.

  Starting from the same observations, construct parameter ensembles, generate prediction intervals, and build training environments. Record observation coverage, interval width, and policy performance under held-out dynamics at each stage. This traces how calibration information moves through model, prediction, and control interfaces.


[![Checking probability transformations in original load units](assets/figures/buildingsbench-2023-fig-05.png)](assets/figures/buildingsbench-2023-fig-05.png)

**Checking probability transformations in original load units.** Three panels pair the inverse-Box-Cox distribution with its Gaussian approximation on a kWh axis. Right-skew differences in the wider distribution motivate checking probability tails, RPS computation and interval coverage together.

Figure 5 · Patrick Emami et al. · [Paper](https://papers.nips.cc/paper_files/paper/2023/hash/3f17bf868966df01ca125e5bbc9ee24e-Abstract-Datasets_and_Benchmarks.html) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **Structures, fields and decisions.** [Neural RC estimation](https://arxiv.org/abs/2604.05904) retains thermal-network parameters, [wall PINO](https://arxiv.org/abs/2607.25668) predicts fields and material rankings, and [federated PINN](https://doi.org/10.1007/s44515-026-00031-z) constrains shared dynamics. Physical information supplies observable intermediate outputs.

  Evaluate identifiability, response direction, rollout stability and design ranking under shared perturbations, then connect a common controller. Ablations and high-fidelity spot checks locate the priors that improve data efficiency and preserve useful decision responses.


[![Tracing meter–temperature associations across months](assets/figures/building-data-genome-2-2020-fig-05.jpg)](assets/figures/building-data-genome-2-2020-fig-05.jpg)

**Tracing meter–temperature associations across months.** Complete heatmaps retain monthly Spearman rank correlations by meter type. Electricity and water keep their respective measurement units; stratify calibration samples by seasonal association, then check model responses under shared excitation.

Figure 5 · Clayton Miller et al. · [Paper](https://doi.org/10.1038/s41597-020-00712-x) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

### 2. Transfer and adaptation: specify source buildings and deployment information budgets

- **Source-building scale and update modules.** [Layer-wise TFT transfer](https://doi.org/10.1016/j.enbuild.2025.116935) adjusts variable-selection, recurrent, and attention modules separately. Multi-source transfer for shopping malls adds submetering, while seasonal memory uses histories across years. Transfer performance therefore depends on source-building selection, available inputs, and the modules allowed to adapt.

  Fix target-label availability, submeter access, and update counts, then vary source selection and fine-tuning modules independently. This separates gains from transferred representations, metering information, and adaptation compute. Holding out entire buildings and continuous time periods, with per-building gain distributions, can characterize where each strategy applies.

  [Thermal-GEMs](https://doi.org/10.1145/3744256.3812565) varies source count and history, [cross-building TFT](https://arxiv.org/abs/2605.29733) varies freezing, and the [residential physics transformer](https://arxiv.org/abs/2605.01364) conditions on static attributes. Source data, target labels and structural information provide complementary resources.

  Build a source-count×history×target-days matrix, adding attribute and control-mode holdouts. Record error, intervals, trainable parameters and compute to map selection boundaries, keeping real buildings and simulated homes separate.


[![Separating source-building scale from parameter scale](assets/figures/buildingsbench-2023-fig-03.png)](assets/figures/buildingsbench-2023-fig-03.png)

**Separating source-building scale from parameter scale.** Four commercial-building panels vary pretraining building count and model size separately and report NRMSE and RPS. Retained 95% stratified-bootstrap intervals for the median can be read alongside target-building fine-tuning budgets.

Figure 3 · Patrick Emami et al. · [Paper](https://papers.nips.cc/paper_files/paper/2023/hash/3f17bf868966df01ca125e5bbc9ee24e-Abstract-Datasets_and_Benchmarks.html) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **Historical retrieval and deployment information.** [WeL-RAC](https://arxiv.org/abs/2610.31959) corrects a fixed forecaster using weather–load analogues; continuing-learning approaches update thermal representations. These paths use explicit historical evidence and parameter changes, respectively.

  Match banks, training history and issued weather across retrieval, tuning and combined strategies. Record source cases, correction directions, rejection thresholds and update costs, reporting rare regimes and harmful retrieval separately.

  The [university benchmark](https://arxiv.org/abs/2610.12638) identifies retrospective weather and pairs57 evaluation days. [WeL-RAC](https://arxiv.org/abs/2610.31959) aligns weather with horizons, while [BEMEval](https://arxiv.org/abs/2602.16926) exposes documentation-field provenance.

  Retain creation time, validity time, units and source for every input. Compare retrospective observations, issued forecasts, reconstructed fields and missing inputs. Fit preprocessing on training data and use shared test dates, reporting errors, coverage and preparation costs by building.

[![Compare pretraining with target-building fine-tuning](assets/figures/buildingsbench-2023-fig-04.svg)](assets/figures/buildingsbench-2023-fig-04.svg)

**Compare pretraining with target-building fine-tuning.** BuildingsBench compares pretrained and fine-tuned models across model sizes, with stratified-bootstrap intervals for median performance.

Figure 4 · Patrick Emami et al. · [Paper](https://arxiv.org/html/2307.00142v3) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

### 3. Geometry and cities: evaluate coverage and ranking at the output scale 

- **Time-varying form and climate response.** [SENSE](https://doi.org/10.1145/3770855.3819041) jointly generates building heights and annual energy representations; [DySENSE](https://arxiv.org/abs/2611.17878) adds month and climate conditions to dynamic synthesis. The generated object expands from an annual spatial distribution to an energy field that varies over time.

  Keep urban form fixed, exchange climate conditions, and test extreme weather across years to examine the effect of temporal conditioning. Regional totals, individual-building meters, and hourly peaks provide complementary spatial, object-level, and temporal evaluations. Connecting these scales can identify the planning and operational tasks supported by the synthesized outputs.


[![Aligning static urban form with monthly energy fields](assets/figures/dysense-monthly-energy-2026-fig-02.png)](assets/figures/dysense-monthly-energy-2026-fig-02.png)

**Aligning static urban form with monthly energy fields.** The figure pairs reference and generated imagery, monthly energy classes and changes relative to the annual minimum. Evaluate time conditioning over the complete monthly sequence and aggregate region-level and building-level outputs separately.

Figure 2 · Kailai Sun et al. · [Paper](https://arxiv.org/abs/2611.17878) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **Geometric simplification and compute budgets.** Thermal-response clustering organizes zones by thermal behavior, while pixel-based zoning uses spatial geometry. A [detailed-versus-simplified geometry comparison](https://doi.org/10.1016/j.enbuild.2026.117839) shows different sensitivities in whole-building and zone loads. The value of geometric detail is therefore tied to the scale of the target output.

  Fix construction and operating conditions, then compare whole-building energy, zone peaks, daylight control, and retrofit rankings under the same compute budget. Separate window-side, core, and complex boundary regions to identify where additional modeling detail has the greatest effect on the intended output.


[![Checking monthly means and peak months city by city](assets/figures/dysense-monthly-energy-2026-fig-05.png)](assets/figures/dysense-monthly-energy-2026-fig-05.png)

**Checking monthly means and peak months city by city.** Busan, New York and Washington separately pair reference and generated curves, retaining the original monthly-mean energy units. Peak month, magnitude and full seasonal shape complement the spatial-map evaluation.

Figure 5 · Kailai Sun et al. · [Paper](https://arxiv.org/abs/2611.17878) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **City totals and building-level rankings.** The [urban error-balancing study](https://doi.org/10.1016/j.buildenv.2025.113886) distinguishes error cancellation, batch stability, and individual-building accuracy. DELFT-UBEM validates by archetype and postcode, while earlier window-to-wall-ratio work tracks changes in retrofit shortlists. Regional accounting and individual-building decisions therefore have different evaluation objects.

  At similar aggregate error, compare per-building error distributions, sensitivity to regional partitions, and retrofit rankings. These comparisons can identify configurations suited to urban accounting or building-level screening. Stratifying by building type, age, and data coverage can turn validation results into more specific application choices.


[![Reading urban form and seasonal energy across cities](assets/figures/dysense-monthly-energy-2026-fig-03.png)](assets/figures/dysense-monthly-energy-2026-fig-03.png)

**Reading urban form and seasonal energy across cities.** Complete New York, Washington, Busan and Norfolk panels retain imagery, energy classes, seasonal examples and change scales. Record city identity, climate conditions and spatial holdout units together.

Figure 3 · Kailai Sun et al. · [Paper](https://arxiv.org/abs/2611.17878) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

### 4. Data and excitation: connect training sources to real operation

- **Synthetic data and independent metering.** Monthly-meter calibration can support hourly data generation. A graph-based urban archetype reports 2.77% error against full-resolution simulation, while [DemAEndGAN](https://doi.org/10.1016/j.enbuild.2026.117334) generates stochastic hourly demand. The synthesis target, calibration inputs, and reference model jointly define the interpretation of these results.

  Hold out real meters or independent high-fidelity scenarios, and compare peaks, distribution tails, and design rankings to evaluate transfer to practical tasks. Stratify by season and load event, then fix training-set size when testing downstream models. This can locate the sources of benefit from data augmentation.


[![Comparing generative augmentation on a fixed real test set](assets/figures/dysense-monthly-energy-2026-fig-04.png)](assets/figures/dysense-monthly-energy-2026-fig-04.png)

**Comparing generative augmentation on a fixed real test set.** Four panels compare Real, Static Mix and Dynamic Mix across training ratios, retaining mIoU, NMBE and CVRMSE definitions. The upper-left panel labels changes in percentage points; fixed test tiles and real-data budgets define the comparison.

Figure 4 · Kailai Sun et al. · [Paper](https://arxiv.org/abs/2611.17878) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **Excitation coverage and predictive control.** [BuilDyn](https://doi.org/10.1145/3765611.3815432) makes excitation configurable; the [zero-shot MPC study](https://arxiv.org/abs/2609.12853) evaluates control costs across32 simulated targets. Transfer conditions include the states explored by source controls alongside source-building count.

  Fix buildings and simulation duration across routine, random and task-directed excitation, sharing predictors and MPC. Report state coverage, rollout error, violations and objective costs together, stratified by climate and actuator capacity.

[![Temporal and meter-level variation in heatmaps](assets/figures/building-data-genome-2-2020-fig-03.jpg)](assets/figures/building-data-genome-2-2020-fig-03.jpg)

**Temporal and meter-level variation in heatmaps.** Daily readings are normalized within meter types to reveal seasonality, missingness and temporal variation; colors follow each panel's scaling.

Figure 3 · Clayton Miller et al. · [Paper](https://doi.org/10.1038/s41597-020-00712-x) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

### 5. Evaluation and risk: connect verification resources to concrete benefits

- **Reliability routing and verification.** [Selective conformal routing](https://doi.org/10.1016/j.enbuild.2026.118170) sends high-risk building periods to a fallback model or human review, changing the sample distribution handled by the automated system. Retained-sample coverage, prediction error, and fallback cost jointly describe this operational mechanism.

  Plot automation rate, coverage, and total cost together, with random routing and scale-only gating as controls, to quantify the contribution of risk scoring. Tracking routing rates for new buildings and seasonal changes can also guide review budgets and model-update timing.


[![Inspecting predictive samples across building load shapes](assets/figures/buildingsbench-2023-fig-02.png)](assets/figures/buildingsbench-2023-fig-02.png)

**Inspecting predictive samples across building load shapes.** All four commercial and residential panels retain reference curves and ten predictive-distribution samples. Inspect stable daily shapes, residential bursts and sample dispersion, then report error, probability quality and fallback cost together.

Figure 2 · Patrick Emami et al. · [Paper](https://papers.nips.cc/paper_files/paper/2023/hash/3f17bf868966df01ca125e5bbc9ee24e-Abstract-Datasets_and_Benchmarks.html) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **Aggregate errors and task benefits.** [PIF-Net](https://arxiv.org/abs/2604.13714) uses patches and error weighting, the [university benchmark](https://arxiv.org/abs/2610.12638) separates day types, and [wall PINO](https://arxiv.org/abs/2607.25668) tests material rankings. Peaks, holidays and design selection motivate different objectives.

  Match budgets and report MAE, tail errors, peak timing, calibration and decision ranking together. Stratify by day and operating regime, using paired daily or building-level intervals to support choices through both local and aggregate outcomes.

## Papers

### Reviews

- **[2026-11-01] [Systematic review and empirical assessment of submodels of physical processes in low-order gray box energy models of commercial buildings](https://doi.org/10.1016/j.buildenv.2026.115174)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2026.115174)

  Reviews and tests occupancy, internal gains, ventilation/infiltration, convection, and latent-load submodels and interactions.

- **[2026-11-01] [A state-of-the-art review of urban building energy model calibration: methods, applications, performance and perspectives](https://doi.org/10.1016/j.enbuild.2026.118130)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2026.118130)

  Compares calibration routes under temporal, spatial, and data constraints.

- **[2026-10] [A systematic review of machine learning based methods for applications in urban building energy modelling](https://doi.org/10.1016/j.enbuild.2026.118045)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2026.118045)

  Examines learning support for incomplete stock inputs, simulation costs, and urban modeling workflows.

- **[2026-09-15] [Navigating the accuracy-efficiency trade-off in urban building energy modelling: A systematic review](https://doi.org/10.1016/j.scs.2026.107665)** · *Sustainable Cities and Society*

  [Paper](https://doi.org/10.1016/j.scs.2026.107665)

  Organizes 103 studies through objectives, data, and resources, examining reported accuracy/efficiency strategies.

- **[2026-05] [A review of explainable data-driven building energy benchmarking at multiple time scales](https://doi.org/10.1016/j.enbuild.2026.117240)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2026.117240)

  Organizes benchmarking by explainability and temporal scale, including XAI and data practices.

- **[2026-01-01] [Progress of resistance-capacitance modeling in urban climate and building energy simulation](https://doi.org/10.1016/j.buildenv.2025.113768)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2025.113768)

  Organizes coupling targets, exchanged variables, geometry, reliability, and extensions to vegetation/moisture.

- **[2026-01] [Review of HVAC forecasting and control strategies for improved building performance](https://doi.org/10.1016/j.buildenv.2025.113797)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2025.113797)

  Organizes forecasting and control as successive stages with environment, energy, data quality, uncertainty, and simulation-to-real validation.

- **[2025-06-15] [Machine learning application in building energy consumption prediction: A comprehensive review](https://doi.org/10.1016/j.jobe.2025.112295)** · *Journal of Building Engineering*

  [Paper](https://doi.org/10.1016/j.jobe.2025.112295)

  Organizes 431 publications from 2012–2023 by building type, energy use, time scale, data, transfer, and standardization.

- **[2025-03-01] [A review of physics-informed machine learning for building energy modeling](https://doi.org/10.1016/j.apenergy.2024.125169)** · *Applied Energy*

  [Paper](https://doi.org/10.1016/j.apenergy.2024.125169)

  Classifies physical information in inputs, losses, network architectures, and integrated models.

- **[2023-07-05] [Energy modelling and control of building heating and cooling systems with data-driven and hybrid models—A review](https://doi.org/10.1016/j.rser.2023.113496)** · *Renewable and Sustainable Energy Reviews*

  [Paper](https://doi.org/10.1016/j.rser.2023.113496)

  Organizes data-driven/hybrid thermal models with MPC/RL, occupancy prediction, data needs, and implementation concerns.

- **[2022-06-01] [Data acquisition for urban building energy modeling: A review](https://doi.org/10.1016/j.buildenv.2022.109056)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2022.109056)

  Organizes data access, quality, cost, and cross-disciplinary methods for four urban model input groups.

- **[2022-04] [On the accuracy of Urban Building Energy Modelling](https://doi.org/10.1016/j.rser.2021.111976)** · *Renewable and Sustainable Energy Reviews*

  [Paper](https://doi.org/10.1016/j.rser.2021.111976)

  Classifies application, scale, inputs, computation, calibration, and validation, emphasizing dynamic and building-level errors.

- **[2021-03-01] [A review of machine learning in building load prediction](https://doi.org/10.1016/j.apenergy.2021.116452)** · *Applied Energy*

  [Paper](https://doi.org/10.1016/j.apenergy.2021.116452)

  Uses task, performance, and experience to connect applications, algorithms, sensing, preprocessing, and feature engineering.

- **[2020-12-01] [From concept to application: A review of use cases in urban building energy modeling](https://doi.org/10.1016/j.apenergy.2020.115738)** · *Applied Energy*

  [Paper](https://doi.org/10.1016/j.apenergy.2020.115738)

  Organizes four application families and matches minimum model/data requirements to decisions.

- **[2020-11] [Urban building energy modeling (UBEM) tools: A state-of-the-art review of bottom-up physics-based approaches](https://doi.org/10.1016/j.scs.2020.102408)** · *Sustainable Cities and Society*

  [Paper](https://doi.org/10.1016/j.scs.2020.102408)

  Compares inputs, outputs, workflows, applicability, and users, including standardized data/models/test cases.

- **[2020-01-15] [Ten questions on urban building energy modeling](https://doi.org/10.1016/j.buildenv.2019.106508)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2019.106508)

  Connects definitions, decision needs, stock inputs, tools, validation, and inter-system coupling.

- **[2020] [All you need to know about model predictive control for buildings](https://doi.org/10.1016/j.arcontrol.2020.09.001)** · *Annual Reviews in Control*

  [Paper](https://doi.org/10.1016/j.arcontrol.2020.09.001)

  Classifies modeling, co-simulation, optimization, solvers, and practical implementation stages.

- **[2019-07] [Modeling and forecasting building energy consumption: A review of data-driven techniques](https://doi.org/10.1016/j.scs.2019.101533)** · *Sustainable Cities and Society*

  [Paper](https://doi.org/10.1016/j.scs.2019.101533)

  Organizes preprocessing, building type, end use, horizon, evaluation, and single/combined predictors.

- **[2019-01] [Data analytics to improve building performance: A critical review](https://doi.org/10.1016/j.autcon.2018.10.020)** · *Automation in Construction*

  [Paper](https://doi.org/10.1016/j.autcon.2018.10.020)

  Examines acquisition, processing, semantic models, open data, and deployment barriers through literature and a two-day workshop.

- **[2016-02-15] [Urban building energy modeling – A review of a nascent field](https://doi.org/10.1016/j.buildenv.2015.12.001)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2015.12.001)

  Connects stock inputs, model generation, execution, and validation across building and district scales.

- **[2014-09] [A review of methods to match building energy simulation models to measured data](https://doi.org/10.1016/j.rser.2014.05.007)** · *Renewable and Sustainable Energy Reviews*

  [Paper](https://doi.org/10.1016/j.rser.2014.05.007)

  Compares manual/automatic model calibration and statistical tools under multiple uncertain inputs and limited measurements.

- **[2013-07] [State of the art in building modelling and energy performances prediction: A review](https://doi.org/10.1016/j.rser.2013.03.004)** · *Renewable and Sustainable Energy Reviews*

  [Paper](https://doi.org/10.1016/j.rser.2013.03.004)

  Organizes physical equations, statistical predictors, learning approaches, and required building information.

### Physical and hybrid models

- **[2026-11-01] [Physics-informed RC–MLP modelling for building thermal prediction](https://doi.org/10.1016/j.enbuild.2026.118134)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2026.118134)

  Selects 4 R 3 Cusing accuracy and parameter reasonableness, fixes RC parameters, and fits horizon-specific MLP residuals.

- **[2026-10-28] [Physics-Informed Global Model Development via Federated Learning for Indoor Temperature Prediction Toward Advanced Building Control](https://doi.org/10.1007/s44515-026-00031-z)** · *Architectural Research*

  [Paper](https://doi.org/10.1007/s44515-026-00031-z)

  A global RC model supplies physics constraints in neural loss while federated aggregation shares dynamics. A held-out zone tests client transfer.

- **[2026-10-01] [Physics-guided multimodal deep learning for thermal performance prediction of green building envelopes](https://doi.org/10.1016/j.buildenv.2026.115079)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2026.115079)

  Learns vegetation optical and substrate thermal parameters with heat-transfer and evapotranspiration-informed constraints.

- **[2026-10] [Preventing parasitic learning in online identification of building RC thermal models: A stochastic-volatility Rao–Blackwellized particle filter](https://doi.org/10.1016/j.enbuild.2026.117997)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2026.117997) · [Code](https://github.com/mramadane/Research_code)

  Uses stochastic-volatility states to adjust process covariance when unmeasured heat gains could be absorbed into RC parameters.

- **[2026-09-15] [A deep-learning framework for predicting building heat load with hyperparameter optimisation and physics-constrained post-processing](https://doi.org/10.1016/j.enbuild.2026.117783)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2026.117783)

  Tunes five model families and sets predicted load to zero when the boiler is off.

- **[2026-09-11] [Very Exciting: Zero-Shot Model Predictive Control of Buildings via Excitation-Based Generalized Transfer Learning Models](https://arxiv.org/abs/2609.12853)** · *arXiv*

  [Paper](https://arxiv.org/abs/2609.12853) · [PDF](https://arxiv.org/pdf/2609.12853)

  General thermal models pretrained on excited source operation enter target MPC directly. Comparison with routine source data tests transfer through control outcomes.

- **[2026-08-05] [A physics-guided multi-task framework for joint forecasting of heating load and return temperatures at building-side district heating substations](https://doi.org/10.1016/j.buildenv.2026.115090)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2026.115090)

  Uses log-mean temperature difference, effectiveness, channel attention, ModernTCN, and physical losses for heat-load/return-temperature tasks.

- **[2026-06-15] [From physics to machine learning in forecasting thermal load of a district-heated residential building: Assessment of different methods and influence of input data](https://doi.org/10.1016/j.enbuild.2026.117435)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2026.117435)

  Compares calibrated EnergyPlus, NARX, and empirical equivalent-temperature approaches.

- **[2026-05-15] [Machine learning-enhanced hybrid modeling approach for better identification of a building thermal network model and improved prediction](https://doi.org/10.1016/j.enbuild.2026.117285)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2026.117285)

  Combines grey-box dynamics and a neural unmeasured-disturbance predictor with statistical input/output and model-selection tests.

- **[2026-05-02] [Toward a foundational thermal model for residential buildings](https://arxiv.org/abs/2605.01364)** · *arXiv*

  [Paper](https://arxiv.org/abs/2605.01364) · [PDF](https://arxiv.org/pdf/2605.01364)

  A decoder transformer combines derivative enrichment, Euler integration and RoPE with IDF-derived static properties for cross-building temperature dynamics.

- **[2026-04-07] [Thermal-GEMs: Generalized Models for Building Thermal Dynamics](https://doi.org/10.1145/3744256.3812565)** · *BuildSys 2026*

  [Paper](https://doi.org/10.1145/3744256.3812565) · [PDF](https://arxiv.org/pdf/2604.16443)

  Compares four multi-source architectures with pretrained time-series models, varying source-building count, history length and seasonal fine-tuning.

- **[2026-04-07] [Neural Parameter Estimation of RC Thermal Building Models for Model Predictive Control](https://arxiv.org/abs/2604.05904)** · *arXiv*

  [Paper](https://arxiv.org/abs/2604.05904) · [PDF](https://arxiv.org/pdf/2604.05904)

  Neural estimation embeds RC equations in training; multi-source pretraining improves initialization and data efficiency. Comparisons include genetic-algorithm RC estimation and black-box networks.

- **[2026-04] [A data informativeness evaluation method for grey-box modeling of building thermal dynamics](https://doi.org/10.1016/j.enbuild.2026.117103)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2026.117103)

  Compares training/prediction inputs through mode similarity, variation range, and weighted Euclidean distance.

- **[2026-03-15] [Impact of stochastic modelling of windows operation on residential building energy simulation and rating](https://doi.org/10.1016/j.enbuild.2026.117009)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2026.117009)

  Compares seven data-driven opening models with local/cross-climate training and default rules.

- **[2026-02-15] [A monthly-adaptive sky temperature model for the Mediterranean area based on symbolic regression: development, validation and impact on building energy simulations](https://doi.org/10.1016/j.enbuild.2025.116910)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2025.116910)

  Uses symbolic regression on longwave-derived sky temperature, holds other years out, and tests two TRNSYS prototypes.

- **[2026-02-01] [Partially stochastic deep learning with uncertainty quantification for building thermal modeling](https://doi.org/10.1016/j.buildenv.2025.114118)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2025.114118)

  Combines LSTM structure and Bayesian neural components for temperature predictions and uncertainty assessment.

- **[2026-02-01] [Physics-informed neural networks with continuous-time thermal modelling for model predictive control of building energy systems in demand response](https://doi.org/10.1016/j.enbuild.2025.116864)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2025.116864)

  Learns first-order temperature dynamics and optimizes heat-pump modulation while varying physical weights and training amount.

- **[2026-02] [Uncertainty-aware hybrid modeling for spatial thermal forecasting in historic buildings with incomplete structural information](https://doi.org/10.1016/j.jobe.2026.115231)** · *Journal of Building Engineering*

  [Paper](https://doi.org/10.1016/j.jobe.2026.115231)

  Combines graph attention and Bayesian LSTM to model spatial dependence and multi-step temperature distributions.

- **[2026-01-01] [AI-enabled building energy model generation and domain randomization for control policy learning](https://doi.org/10.1016/j.buildenv.2025.113815)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2025.113815)

  Constructs probabilistic building-model sets from limited information and samples environments for policy training.

- **[2026-01-01] [Physics-informed neural ordinary differential equations for multi-zone residential thermal modeling](https://doi.org/10.1016/j.enbuild.2025.116623)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2025.116623)

  Uses physically masked neural ODEs for multi-zone dynamics, irregular samples, and heating/solar attribution.

- **[2026-01] [Enrichment of building energy models using error domain constrained generative machine learning](https://doi.org/10.1016/j.aei.2025.104018)** · *Advanced Engineering Informatics*

  [Paper](https://doi.org/10.1016/j.aei.2025.104018)

  Generates parameter sets while representing a system-error domain, comparing inverse and discrepancy-free approaches.

- **[2026-01] [Toward high-fidelity nearly-zero energy building models: a multi-stage calibration framework using optimization algorithm and sub-hourly field data](https://doi.org/10.1016/j.enbuild.2025.116717)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2025.116717)

  Calibrates indoor states, thermal loads, and energy sequentially to reduce compensating parameter errors.

- **[2026] [NeuralBES: A Differentiable, Control-Aware Emulator for Scalable Building Energy Modeling](https://neurips.cc/virtual/2026/poster/154743)** · *NeurIPS 2026*

  [Paper](https://neurips.cc/virtual/2026/poster/154743)

  NeuralBES maps metadata to bounded RC parameters using a shared encoder, parallel scans, and prediction/correction for annual thermal simulation.

- **[2025-08-01] [Combining physics-based and data-driven modeling for building energy systems](https://doi.org/10.1016/j.apenergy.2025.125853)** · *Applied Energy*

  [Paper](https://doi.org/10.1016/j.apenergy.2025.125853) · [Code](https://github.com/Leo-VK/hybrid_bem)

  Compares residual learning, auxiliary inputs, physical surrogates, and surrogate fine-tuning.

- **[2025-07-23] [Integrating physics-based and data-driven approaches for probabilistic building energy modeling](https://doi.org/10.1016/j.enbuild.2025.116838)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2025.116838) · [PDF](https://arxiv.org/pdf/2507.17526)

  Compares five physics/data combinations and calibrates quantiles with conformalized quantile regression.

- **[2025-06] [Autonomous in-situ modeling for virtual building models in digital twins](https://doi.org/10.1016/j.eswa.2025.127289)** · *Expert Systems with Applications*

  [Paper](https://doi.org/10.1016/j.eswa.2025.127289)

  AIM builds/calibrates virtual models when target observations are absent during modeling, with evaporator inlet temperature and secondary-side pressure examples.

- **[2022-05] [Physics informed neural networks for control oriented thermal modeling of buildings](https://doi.org/10.1016/j.apenergy.2022.118852)** · *Applied Energy*

  [Paper](https://doi.org/10.1016/j.apenergy.2022.118852) · [PDF](https://arxiv.org/pdf/2111.12066) · [Code](https://github.com/GargyaGokhale/PhysNet_Thermal_Models) · [Dataset](https://github.com/GargyaGokhale/PhysNet_Thermal_Models)

  PhysNet embeds RC knowledge in a neural architecture for multi-step thermal/power predictions and sample efficiency.

- **[2021-12-06] [Physically Consistent Neural Networks for building thermal modeling: Theory and analysis](https://doi.org/10.1016/j.apenergy.2022.119806)** · *Applied Energy*

  [Paper](https://doi.org/10.1016/j.apenergy.2022.119806) · [PDF](https://arxiv.org/pdf/2112.03212) · [Code](https://github.com/Cemempamoi/pcnn)

  PCNN combines linear physical and neural modules and proves specified response directions for control and external/neighbor temperatures.

- **[2016-03] [A pattern-based automated approach to building energy model calibration](https://doi.org/10.1016/j.apenergy.2015.12.026)** · *Applied Energy*

  [Paper](https://doi.org/10.1016/j.apenergy.2015.12.026) · [Project](https://eta-publications.lbl.gov/sites/default/files/tianzhen_hong_-_a_pattern-based_automated_approach_to_building_energy_model_calibration.pdf)

  Identifies general/seasonal discrepancy patterns and selects physical-model parameters using encoded expert rules.

- **[2014-04-01] [Handling model uncertainty in model predictive control for energy efficient buildings](https://doi.org/10.1016/j.enbuild.2014.03.057)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2014.03.057)

  Uses an unscented Kalman filter and compares MPC, robust MPC, and rules under model uncertainty.

- **[2013-01] [Building modeling as a crucial part for building predictive control](https://doi.org/10.1016/j.enbuild.2012.10.024)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2012.10.024)

  Connects energy-simulation tools with identification in a workflow for control-oriented building models.

- **[2011-07] [Identifying suitable models for the heat dynamics of buildings](https://doi.org/10.1016/j.enbuild.2011.02.005)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2011.02.005)

  Builds progressively richer physical models and selects through likelihood-ratio tests, residuals, and physical interpretation.

- **[1995-03] [Estimation of continuous-time models for the heat dynamics of a building](https://doi.org/10.1016/0378-7788(94)00904-x)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/0378-7788(94)00904-x)

  Uses discrete observations, Kalman-filter likelihood, and maximum likelihood to estimate continuous thermal models.

### Load forecasting and transfer

- **[2026-12-15] [Uncertainty-aware explainable multi-horizon building load forecasting with reservoir computing](https://doi.org/10.1016/j.enbuild.2026.118389)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2026.118389)

  Combines reservoir computing, Monte Carlo dropout, OOD detection, and local explanation with predictive intervals.

- **[2026-12-01] [Building energy prediction under future climate scenarios: A Hybrid multi-scale graph–temporal framework with physics-based corrections](https://doi.org/10.1016/j.enbuild.2026.118271)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2026.118271)

  Combines feature graphs and BiLSTM with empirical weather-energy, simplified thermal, and operational corrections.

- **[2026-11-15] [Component-wise similarity analysis and component-level transfer learning for building energy consumption prediction](https://doi.org/10.1016/j.enbuild.2026.118177)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2026.118177)

  Uses VMD, permutation importance, and weighted DTW to select sources and transfer Informer/BiLSTM branches.

- **[2026-11-15] [Building energy forecast routing for grid-responsive BEMS: Selective conformal screening under operational uncertainty](https://doi.org/10.1016/j.enbuild.2026.118170)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2026.118170)

  Builds conformal intervals and a calibration-fixed risk gate, routing high-risk periods to review/fallback.

- **[2026-10-25] [Intra-hour interval forecasting combined with concept drift adaptation for electric energy demand at residential level](https://doi.org/10.1016/j.knosys.2026.116956)** · *Knowledge-Based Systems*

  [Paper](https://doi.org/10.1016/j.knosys.2026.116956)

  Combines Hoeffding trees, ADWIN, and conformal intervals for independent multi-horizon demand forecasts.

- **[2026-10-22] [A Model-Agnostic Correction Framework for Short-Term Building Load Forecasting](https://arxiv.org/abs/2610.31959)** · *arXiv*

  [Paper](https://arxiv.org/abs/2610.31959) · [PDF](https://arxiv.org/pdf/2610.31959)

  WeL-RAC retrieves cases using recent load states and horizon-aligned weather summaries, then blends their subsequent loads with base forecasts while retaining forecaster weights.

- **[2026-10-15] [Understanding and improving building energy prediction via data characteristic analysis and adaptive training data reconstruction](https://doi.org/10.1016/j.enbuild.2026.117913)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2026.117913)

  Reconstructs training sets through energy-series similarity, then selects features/models and interprets predictions with SHAP.

- **[2026-10-08] [Machine Learning and Time-Series Foundation Models for Day-Ahead Electricity Forecasting in a University Building](https://arxiv.org/abs/2610.12638)** · *arXiv*

  [Paper](https://arxiv.org/abs/2610.12638) · [PDF](https://arxiv.org/pdf/2610.12638)

  Chronological validation compares statistical methods, XGBoost, LSTM and TimesFM by day type, fitting and inference cost. Weather covariates are retrospective observations.

- **[2026-10] [Large language model-enhanced multimodal fusion for building energy consumption forecasting](https://doi.org/10.1016/j.engappai.2026.115920)** · *Engineering Applications of Artificial Intelligence*

  [Paper](https://doi.org/10.1016/j.engappai.2026.115920)

  RECAP fuses time series and textual metadata through two-stage cross-attention and sparse lexical routing. Evaluation in one ultra-low-energy office reports an approximately 7% MSE improvement. 

- **[2026-10] [Scheduled adaptive recalibration for sustainable and accurate demand forecasting in urban building energy management](https://doi.org/10.1016/j.scs.2026.107783)** · *Sustainable Cities and Society*

  [Paper](https://doi.org/10.1016/j.scs.2026.107783)

  Combines warm-start WGAN-GP, PSO hyperparameter search, and validation-calibrated GBM mixing.

- **[2026-08-15] [A graph-based Seq2Seq framework for causal discovery and out-of-distribution forecasting in building energy systems](https://doi.org/10.1016/j.apenergy.2026.127998)** · *Applied Energy*

  [Paper](https://doi.org/10.1016/j.apenergy.2026.127998) · [Dataset](https://ibpsa.github.io/project1-boptest/)

  PCMCI discovers lagged relations, a GAT encodes them, and a generative Seq 2 Seq model predicts changing operating conditions.

- **[2026-07-15] [A cross-building few-shot energy load forecasting framework via transferable temporal learning and residual correction](https://doi.org/10.1016/j.enbuild.2026.117530)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2026.117530)

  CFTR combines transferable temporal learning with target-building residual correction, physical and operational features, and inverse-RMSE tree weighting. Five campus buildings support building-held-out evaluation with contiguous target prefixes for few-shot calibration.

- **[2026-07-15] [Robust multi-horizon building energy forecasting under anomalous and missing BEMS data via a lightweight and interpretable patch-based predictor](https://doi.org/10.1016/j.jobe.2026.117046)** · *Journal of Building Engineering*

  [Paper](https://doi.org/10.1016/j.jobe.2026.117046)

  BEPP separates Isolation-Forest preprocessing and deterministic mitigation from channel-independent patches, separable convolutions, and dual trend/fluctuation heads.

- **[2026-07] [Rethinking keys in data-driven short-term building energy predictions: Towards standardized methods for data preparation, model training and evaluation](https://doi.org/10.1016/j.aei.2026.104579)** · *Advanced Engineering Informatics*

  [Paper](https://doi.org/10.1016/j.aei.2026.104579)

  Uses measurements from 32 buildings for 24-hour-ahead prediction. Eight questions span data preparation, model training and performance evaluation, bringing preprocessing and evaluation choices into method comparison.

- **[2026-06-05] [Warming up cold starts for building energy forecasting: Federated training with Bayesian regularization and expectation-maximization](https://doi.org/10.1016/j.eswa.2026.131658)** · *Expert Systems with Applications*

  [Paper](https://doi.org/10.1016/j.eswa.2026.131658)

  Integrates domain generalization into federated training, using variational Bayesian regularization and expectation-maximization for cold-start forecasting in new buildings. Training-client and new-client performance are evaluated separately.

- **[2026-06] [Privacy-preserving transfer learning framework for building energy forecasting with fully anonymized data](https://doi.org/10.1016/j.apenergy.2026.127600)** · *Applied Energy*

  [Paper](https://doi.org/10.1016/j.apenergy.2026.127600) · [Code](https://github.com/bet-lab/PPTL) · [Dataset](https://github.com/EECi/Cambridge-Estates-Building-Energy-Archive)

  Uses contrastive time-series features to choose similar sources, pretrains TiDE, and adapts with limited target data.

- **[2026-05-28] [Uncertainty-Aware Transfer Learning for Cross-Building Energy Forecasting: Toward Robust and Scalable District-Level Energy Management](https://arxiv.org/abs/2605.29733)** · *arXiv*

  [Paper](https://arxiv.org/abs/2605.29733) · [PDF](https://arxiv.org/pdf/2605.29733)

  TFT compares four freezing strategies with Monte Carlo Dropout intervals and a Transfer Robustness Index for cross-domain performance.

- **[2026-05-15] [High-resolution weather-guided surrogate modeling for data-efficient cross-location building energy prediction](https://doi.org/10.1016/j.enbuild.2026.117251)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2026.117251)

  Encodes 168-hourweather sequences and design variables with temporal networks, comparing single/two-location training.

- **[2026-04-15] [Operational day-ahead load forecasting using graph-based data-driven urban building energy modeling](https://doi.org/10.1016/j.buildenv.2026.114384)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2026.114384)

  Combines GCN/GAT/GraphSAGE and temporal models, comparing adjacency, attention, residuals, and missing-data robustness.

- **[2026-04-15] [Machine learning-based forecasting of campus building energy consumption under climate change scenarios: Toward sustainable energy management](https://doi.org/10.1016/j.engappai.2026.114240)** · *Engineering Applications of Artificial Intelligence*

  [Paper](https://doi.org/10.1016/j.engappai.2026.114240)

  Uses TPE-tuned RF/MLP/LSTM, SHAP, and future-weather scenarios for longer-term consumption analysis.

- **[2026-04-15] [An End-to-end Building Load Forecasting Framework with Patch-based Information Fusion Network and Error-weighted Adaptive Loss](https://arxiv.org/abs/2604.13714)** · *arXiv*

  [Paper](https://arxiv.org/abs/2604.13714) · [PDF](https://arxiv.org/pdf/2604.13714)

  LOF cleaning and SVM-SHAP selection organize inputs. Shared patch GRUs and gated fusion encode temporal patterns; EWAL adjusts penalties with prediction error.

- **[2026-04] [A dynamic time warping-enhanced transfer learning framework for cooling load prediction in data-scarce buildings: a multi-building case study](https://doi.org/10.1016/j.enbuild.2026.117148)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2026.117148) · [Code](https://github.com/liujiakai-111/transfer-learning-building-energy)

  Uses enhanced DTW to select source buildings and compares LSTM/LightGBM adaptation and baselines.

- **[2026-03-15] [TSDAM: A time-series domain adaptation model for building energy prediction under data scarcity](https://doi.org/10.1016/j.enbuild.2026.117017)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2026.117017)

  Combines multi-scale temporal/weather attention, a Gaussian stochastic domain adapter, and adversarial training.

- **[2026-03-01] [Transfer learning techniques on temporal fusion transformers for short-term building load forecasting under limited data conditions](https://doi.org/10.1016/j.enbuild.2025.116935)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2025.116935)

  Compares full tuning with adaptation of variable-selection, recurrent, and attention modules under source/target similarity changes.

- **[2026-02] [Enhancing short-term building energy consumption prediction through multi-source transfer learning with similarity measurement and sub-metering](https://doi.org/10.1016/j.jobe.2025.115133)** · *Journal of Building Engineering*

  [Paper](https://doi.org/10.1016/j.jobe.2025.115133)

  Combines similarity measures, two-stage source selection, multi-source adaptation, and end-use information for limited-history/missing-submeter tasks.

- **[2026-01-01] [Cross-building energy consumption forecasting with deep transfer learning](https://doi.org/10.1016/j.jobe.2025.114695)** · *Journal of Building Engineering*

  [Paper](https://doi.org/10.1016/j.jobe.2025.114695)

  Uses CNN–Transformer features for cross-building forecasting, varies source and target data volumes, and compares five transfer strategies. Freezing the Transformer while adapting CNN and fully connected layers provides an effective configuration in the studied cases.

- **[2025-08-29] [Adapting to change: A comparison of continual and transfer learning for modeling building thermal dynamics under concept drifts](https://doi.org/10.1016/j.enbuild.2025.116868)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2025.116868) · [PDF](https://arxiv.org/pdf/2508.21615) · [Code](https://github.com/fabianraisch/Adapting_to_Change)

  Compares continual learning, repeated transfer, and retraining, combining new observations with the previous year's same-season memory.

- **[2012-03-09] [Accurate quantitative estimation of energy performance of residential buildings using statistical machine learning tools](https://doi.org/10.1016/j.enbuild.2012.03.003)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2012.03.003) · [Dataset](https://archive.ics.uci.edu/dataset/242/energy+efficiency)

  Uses eight geometric/window/orientation features and Ecotect labels to compare statistical models for heating and cooling loads.

- **[1995-10] [A prototype expert system for large scale energy auditing in buildings](https://doi.org/10.1016/0031-3203(94)00151-B)** · *Pattern Recognition*

  [Paper](https://doi.org/10.1016/0031-3203(94)00151-B)

  BEAMES combines expert-system logic and neural learning from earlier audit experience.

### Design surrogates and optimization

- **[2026-11-01] [A BIM-based adaptive surrogate framework for efficient uncertainty quantification in building energy simulation](https://doi.org/10.1016/j.enbuild.2026.118098)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2026.118098)

  Uses adaptive sparse polynomial chaos with staged envelope, behavioral, and window-ratio uncertainties.

- **[2026-11] [A Transferable and Interpretable CNN-Based Multimodal Framework Integrating Floor-Plan Images and Energy-Efficiency Features for Early-Stage Building Energy Modeling](https://doi.org/10.1016/j.aei.2026.105015)** · *Advanced Engineering Informatics*

  [Paper](https://doi.org/10.1016/j.aei.2026.105015)

  Combines CNN spatial features and MLP numerical efficiency parameters for energy prediction and interpretation.

- **[2026-10-01] [Multi-objective optimisation of building envelopes: A surrogate-assisted three-tier verification framework](https://doi.org/10.1016/j.buildenv.2026.115340)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2026.115340)

  Searches envelope designs with NSGA-III and Gaussian-process surrogates, linking analytical calculations, standards-based models and EnergyPlus/Radiance verification. External simulation evaluates 789 Pareto designs across three climate cases.

- **[2026-09-23] [Generative Residential Floor Plan Design Integrating Energy Performance Evaluation and Spatial-Functional Constraints](https://doi.org/10.59717/ipj.energy-use.2026.100068)** · *Energy Use*

  [Paper](https://doi.org/10.59717/ipj.energy-use.2026.100068)

  Connects a design corpus, rapid performance estimation, filtered examples, and constrained generation in the GreenPlanner method family.

- **[2026-09] [Hierarchical graph representation and interpretable operational carbon emission assessment of residential spatial layouts using Graph Residual Fusion Network: An automated design support framework](https://doi.org/10.1016/j.aei.2026.104723)** · *Advanced Engineering Informatics*

  [Paper](https://doi.org/10.1016/j.aei.2026.104723)

  Uses a Graph Residual Fusion Network to predict operating carbon and support early design analysis.

- **[2026-07-28] [A Physics-Informed Neural Operator for Thermal Ranking of Low-Cost Wall Materials in Hot-Dry Climates](https://arxiv.org/abs/2607.25668)** · *arXiv*

  [Paper](https://arxiv.org/abs/2607.25668) · [PDF](https://arxiv.org/pdf/2607.25668)

  Crank–Nicolson solutions provide references for an FNO-based PINO mapping parameters to temperature fields with heat-equation constraints.

- **[2026-06-15] [Predict the element instead of the sequence: ResNet surrogate method for very accurate predictions of hourly building energy](https://doi.org/10.1016/j.apenergy.2026.127739)** · *Applied Energy*

  [Paper](https://doi.org/10.1016/j.apenergy.2026.127739) · [Code](https://github.com/Florent-H/predict-element-instead-of-sequence)

  Predicts one hour using recent eight-hour weather and short schedule pieces; compares one-weather and 112-weathertraining with thirty unseen weather files.

- **[2026-06-01] [DemAEndGAN: Cross-modal hourly building energy demand prediction with autoencoders and generative adversarial networks](https://doi.org/10.1016/j.enbuild.2026.117334)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2026.117334) · [Code](https://github.com/bnutr/demAEndGAN)

  DemAEndGAN combines a geometry VAE and conditional GAN to generate hourly stochastic demand and explore latent visual properties.

- **[2026-06] [RCBldGH: Integrating enhanced RC thermal networks to parametric modeling and design for rapid building energy simulation and optimization](https://doi.org/10.1016/j.eswa.2026.131969)** · *Expert Systems with Applications*

  [Paper](https://doi.org/10.1016/j.eswa.2026.131969) · [Project](https://github.com/andersonspy/RCBldRH)

  RCBldGH links 7 R 1 Cnetworks, hourly solar/shading calculations, zone parameters, and geometry optimization.

- **[2026-04] [A scalable probabilistic meta-model framework for accelerating Monte Carlo-based thermal performance analysis of small-to-medium-sized commercial buildings in six European regions under climate uncertainty](https://doi.org/10.1016/j.jobe.2026.115881)** · *Journal of Building Engineering*

  [Paper](https://doi.org/10.1016/j.jobe.2026.115881)

  Combines Latin-hypercube sampling, Bayesian tuning, tree ensembles, and 700 high-fidelity Monte Carlo reference cases.

- **[2026-03-15] [Surrogate model evaluation and building energy benchmarking for commercial buildings](https://doi.org/10.1016/j.enbuild.2026.117033)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2026.117033)

  Uses polynomial Ridge interactions with filtering, transformations, and segmented features.

- **[2026-03] [AI-empowered prediction of office building energy use from single-view conceptual images for early-stage design](https://doi.org/10.1016/j.apenergy.2025.127289)** · *Applied Energy*

  [Paper](https://doi.org/10.1016/j.apenergy.2025.127289)

  ArchEnergy reconstructs a 3Drepresentation and uses voxel 3D-CNN features with masked-autoencoding and contrastive learning for energy prediction.

- **[2026-02-01] [A graph neural network-enhanced surrogate model for rapid optimization of carbon-efficient building thermal insulation systems](https://doi.org/10.1016/j.jobe.2026.115234)** · *Journal of Building Engineering*

  [Paper](https://doi.org/10.1016/j.jobe.2026.115234)

  Organizes geometry/material graphs for rapid prediction and insulation optimization with operational and material carbon.

- **[2025-12] [AI-empowered rapid energy feedback in early design: Impacts on performance, aesthetics, and knowledge development](https://doi.org/10.1016/j.enbuild.2025.116572)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2025.116572)

  Compares an initial unaided design phase with a subsequent MOOSAS-supported phase, reporting model-estimated EUI, aesthetics, and learning outcomes.

- **[2023] [How real-time energy feedback influences energy-efficiency and aesthetics of architecture design and judgement of architects: two design experiments](https://doi.org/10.26868/25222708.2023.1352)** · *Building Simulation 2023 · IBPSA*

  [Paper](https://doi.org/10.26868/25222708.2023.1352)

  MOOSAS studies design phases, EUI, aesthetics, and peer judgments before/after feedback; the 2023 paper reports 43 and 48 participants in two experiments.

- **[2021-12] [Multi-objective building design optimization considering the effects of long-term climate change](https://doi.org/10.1016/j.jobe.2021.102904)** · *Journal of Building Engineering*

  [Paper](https://doi.org/10.1016/j.jobe.2021.102904)

  Combines morphed weather, simulation databases, surrogates, and multi-objective search under RCP 4.5 and 8.5.

- **[2018-07-13] [Component-based machine learning for performance prediction in building design](https://doi.org/10.1016/j.apenergy.2018.07.011)** · *Applied Energy*

  [Paper](https://doi.org/10.1016/j.apenergy.2018.07.011)

  Trains wall, window, floor, roof, or zone submodels and composes them into structurally varied designs.

### Urban modeling and synthesis

- **[2026-12] [Hypercube: A hybrid physics-learning framework for rapid, robust urban building energy modeling](https://doi.org/10.1016/j.apenergy.2026.128467)** · *Applied Energy*

  [Paper](https://doi.org/10.1016/j.apenergy.2026.128467) · [Code](https://github.com/City-Syntax/hypercube)

  Converts GIS footprints, heights and uses into facade segments, then selects representative simulation units using geometry, context and program. Physics simulation supports stock-level energy analysis across 3,071 Paris buildings and 2,161 San Francisco buildings.

- **[2026-11-13] [DySENSE: Dynamic Spatiotemporal ENergy Synthesis and Emulation with Satellite Imagery](https://arxiv.org/abs/2611.17878)** · *arXiv*

  [Paper](https://arxiv.org/abs/2611.17878) · [PDF](https://arxiv.org/pdf/2611.17878) · [Project](https://huggingface.co/skl24/DySENSE) · [Code](https://github.com/kailaisun/DySENSE) · [Dataset](https://huggingface.co/datasets/skl24/MUSE2)

  DySENSE uses a separate energy VAE and U-ViT denoising, fixes the image latent, and changes month/climate conditions to generate monthly class maps.

- **[2026-11-01] [Development of the automatic thermal zoning methods to support urban building energy modeling](https://doi.org/10.1016/j.enbuild.2026.118143)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2026.118143)

  Uses pixels to form core/perimeter zones and remove narrow cores, separately testing daylight controls and floor multipliers.

- **[2026-10-15] [Temporal graph convolutional networks with morphological adjacency matrix: microclimate prediction for building energy modeling](https://doi.org/10.1016/j.enbuild.2026.118051)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2026.118051)

  Uses coordinates/morphology in graph adjacency and temporal graph convolution, comparing single/multi-station GRU baselines.

- **[2026-10-15] [An AI-augmented urban building energy Modeling framework integrating physics-based simulation, machine learning, and computer vision: The CityEnerTwin UBEM module](https://doi.org/10.1016/j.enbuild.2026.117984)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2026.117984)

  CityEnerTwin connects image-derived attributes, local stock templates, physical simulation, and predictive surrogates.

- **[2026-10-11] [From optimization to generation: A machine learning and morphology-constrained GAN framework for improving energy and thermal performance in residential clusters](https://doi.org/10.1016/j.scs.2026.108004)** · *Sustainable Cities and Society*

  [Paper](https://doi.org/10.1016/j.scs.2026.108004)

  Fits performance surrogates and SHAP analyses to 5,466 cluster samples from five climate zones. NSGA-II and morphology-constrained MCGAN translate optimized parameters into layouts. The Wuhan case generates 1,211 candidates and identifies 161 Pareto solutions for re-simulation and equal-weight TOPSIS evaluation.

- **[2026-10-01] [AutoBEM: A scalable framework for nationwide building energy simulation and retrofit evaluation in the United States](https://doi.org/10.1016/j.scs.2026.107700)** · *Sustainable Cities and Society*

  [Paper](https://doi.org/10.1016/j.scs.2026.107700) · [Dataset](https://doi.org/10.15485/2283980)

  AutoBEM combines GIS, prototypes, OpenStudio/EnergyPlus, and HPC; the paper reports 122.9 million buildings,97.8% stock coverage,151 measures, and present/future typical weather.

- **[2026-10-01] [Implications of geometry simplification in dynamic building energy modeling: Comparative analysis of detailed and simplified geometries](https://doi.org/10.1016/j.enbuild.2026.117839)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2026.117839)

  Compares zone-level thermal loads and whole-building energy under geometry reduction.

- **[2026-09-15] [Automated urban energy assessment: From thermal flyover to AI-driven retrofit prioritization for sustainable cities](https://doi.org/10.1016/j.scs.2026.107589)** · *Sustainable Cities and Society*

  [Paper](https://doi.org/10.1016/j.scs.2026.107589)

  Thermal-SAM extracts building and surrounding-ring features from mid-wave infrared flyovers. EPC-linked analysis organizes retrofit screening around large thermal–EPC discrepancies and follow-up building audits.

- **[2026-08-01] [A simulation-informed data-driven thermal zoning automation framework for urban building energy modeling with applications to community-scale and archetype-based modeling](https://doi.org/10.1016/j.enbuild.2026.117630)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2026.117630)

  Clusters simulated free-running temperature series with K-medoids/hierarchical methods and evaluates resulting UBEM against measured energy.

- **[2026-08-01] [Microclimate-integrated urban building energy modeling (MUBEM): Spatiotemporal analysis of climate-driven energy use in Shanghai and Singapore](https://doi.org/10.1016/j.buildenv.2026.114749)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2026.114749)

  Combines building simulation, geographic inputs, and WRF neighborhood weather to compare climate-sensitive energy.

- **[2026-07-15] [High-resolution spatiotemporal urban building energy modeling for sustainable cities: An LCZ-scale clustering-based archetype bottom-up approach](https://doi.org/10.1016/j.buildenv.2026.114716)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2026.114716)

  Repeatedly clusters within local-climate blocks, increases archetype diversity, includes shading/weather, and aggregates by area.

- **[2026-07-01] [Automated urban archetypes: Integrating urban morphology and topology for scalable urban building energy modeling](https://doi.org/10.1016/j.enbuild.2026.117504)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2026.117504)

  Learns geometry/use/spatial graph representations and groups 4,170 blocks into four archetypes to reduce simulation.

- **[2026-07] [A scalable, automatic, and evolutionary algorithm for calibrating urban building energy models](https://doi.org/10.1016/j.scs.2026.107428)** · *Sustainable Cities and Society*

  [Paper](https://doi.org/10.1016/j.scs.2026.107428)

  Uses CMA-ES/HDE and individual-building parameter ranges to guide grouped urban calibration.

- **[2026-05-18] [SENSE: Satellite-based ENergy Synthesis for Sustainable Environment](https://doi.org/10.1145/3770855.3819041)** · *KDD 2026 — AI for Sciences*

  [Paper](https://doi.org/10.1145/3770855.3819041) · [PDF](https://arxiv.org/pdf/2605.18101) · [Project](https://huggingface.co/skl24/SENSE) · [Code](https://github.com/kailaisun/GenAI4Urban-Energy) · [Dataset](https://huggingface.co/datasets/skl24/MUSE)

  SENSE generates satellite images from roads/density and decodes height and annual energy classes, supporting low-label synthetic augmentation.

- **[2026-05-01] [Urban-scale estimation of window-to-wall ratio from street view imagery via computer vision for improved building energy modeling](https://doi.org/10.1016/j.apenergy.2026.127549)** · *Applied Energy*

  [Paper](https://doi.org/10.1016/j.apenergy.2026.127549)

  Estimates facade window-to-wall ratios and evaluates manual labels and changes in UBEM outputs.

- **[2026-04] [Overcoming data scarcity by a probabilistic approach to consider future retrofit rates in urban building energy modeling](https://doi.org/10.1016/j.enbuild.2026.117168)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2026.117168)

  Assigns assumed future retrofit rates/depths probabilistically to individual buildings for stock-change modeling.

- **[2026-04] [Voxel Shader – An efficient shadow calculation approach for urban building energy modeling](https://doi.org/10.1016/j.enbuild.2026.117135)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2026.117135)

  Voxel Shader combines hierarchical voxels and parallel ray marching for varied urban geometry.

- **[2026-03-15] [Calibration of urban building energy model using smart meter data for district peak load prediction](https://doi.org/10.1016/j.apenergy.2025.127348)** · *Applied Energy*

  [Paper](https://doi.org/10.1016/j.apenergy.2025.127348)

  Uses CityBES with enriched inputs and smart-meter patterns for summer peaks and flexibility analysis.

- **[2026-03-01] [A scalable and efficient framework for city-scale building energy modeling with microclimate considerations](https://doi.org/10.1016/j.scs.2026.107187)** · *Sustainable Cities and Society*

  [Paper](https://doi.org/10.1016/j.scs.2026.107187)

  Combines neighborhood weather corrections, neighboring shadows, and urban energy models against original TMY conditions.

- **[2026-02-15] [Incorporating localized weather station data for microclimate-integrated urban building energy modeling: A campus-scale decarbonization study](https://doi.org/10.1016/j.buildenv.2025.114150)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2025.114150)

  Compares TMY, distance weighting, and height/density-aware station allocation in urban simulations.

- **[2026-02-01] [Quantifying urban building shading effect for data-driven building energy modeling](https://doi.org/10.1016/j.buildenv.2025.114011)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2025.114011)

  Compares orientation/time aggregation of shadow features with building/weather inputs and no historical energy.

- **[2026-01-15] [Synthetic data generation and energy consumption prediction in district building energy modeling](https://doi.org/10.1016/j.enbuild.2025.116716)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2025.116716)

  Calibrates a dynamic district model with monthly measurements, then trains predictors on generated hourly series, attributes, and weather.

- **[2026-01-15] [Diverse occupant behaviour and urban building heterogeneity to enhance urban building energy modelling](https://doi.org/10.1016/j.enbuild.2025.116721)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2025.116721)

  DOB-HUBS models behavior diversity, seasonal opening effects, and prospective capacity-price responses.

- **[2026-01] [Balancing effects of uncertain parameters on the accuracy and stability of urban building energy modeling](https://doi.org/10.1016/j.buildenv.2025.113886)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2025.113886)

  Uses EPC, census, and location-service inputs for envelope, HVAC efficiency, occupancy, and lighting distributions.

- **[2022-01] [A method for using street view imagery to auto-extract window-to-wall ratios and its relevance for urban-level daylighting and energy simulations](https://doi.org/10.1016/j.buildenv.2021.108108)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2021.108108)

  Compares building-specific window ratios with a uniform 40% assumption for energy, daylight, and retrofit priorities.

- **[2019-12] [A multi-layer approach for estimating the energy use intensity on an urban scale](https://doi.org/10.1016/j.cities.2019.102467)** · *Cities*

  [Paper](https://doi.org/10.1016/j.cities.2019.102467)

  Uses geometry and layered use/age/schedule templates with dynamic thermal simulation for urban EUI and retrofit scenarios.

### Data and simulation tools

- **[2026-12-01] [Prototype building energy modeling method with customized geometry and hierarchical parameter configuration](https://doi.org/10.1016/j.enbuild.2026.118240)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2026.118240)

  AutoBPS-Custom identifies closed spaces and inherits building/floor/space parameters with local type overrides.

- **[2026-11-15] [A nonparametric least squares method for flexible modeling and benchmarking of energy performance in school buildings](https://doi.org/10.1016/j.enbuild.2026.118185)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2026.118185)

  Represents non-monotonic/mixed-curvature relationships as sums of convex/concave functions with finite quadratic programs and regularization.

- **[2026-10-15] [Diagnosing peer-group misfit in registry-based urban building energy benchmarks](https://doi.org/10.1016/j.scs.2026.107903)** · *Sustainable Cities and Society*

  [Paper](https://doi.org/10.1016/j.scs.2026.107903)

  Crosses annual benchmark level, persistent load composition, and seasonal timing to identify heterogeneity within use labels.

- **[2026-10-05] [DELFT-UBEM: An automated database-driven pipeline for district-scale building energy modeling, demonstrated on Dutch district retrofit](https://doi.org/10.1016/j.enbuild.2026.118345)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2026.118345) · [Project](https://delftaubem.com/)

  Maps age, use, and energy labels to physical parameters, then builds geometry/IDF models and scenarios.

- **[2026-10] [CUBE: An open-source calculator for urban building energy enabling city-scale modeling and batch simulation](https://doi.org/10.1016/j.enbuild.2026.117969)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2026.117969) · [Code](https://zenodo.org/records/20426697)

  Integrates six tools for data fusion, geometry/topology repair, model generation, parallel execution, and spatial visualization.

- **[2026-09] [A data-driven iterative digital twin framework for dynamic building energy performance: Integrating virtual sensing and anomaly diagnosis](https://doi.org/10.1016/j.enbuild.2026.117763)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2026.117763)

  STAR connects rooms, equipment, walls, and sensors through sensing, diagnosis, optimization, and repeated data updates.

- **[2026-08-07] [ArchEGraph: A Large-Scale Graph Dataset for Geometry-Topology-Physics Aligned Building Energy Modeling](https://arxiv.org/abs/2608.06772)** · *arXiv*

  [Paper](https://arxiv.org/abs/2608.06772) · [PDF](https://arxiv.org/pdf/2608.06772)

  ArchEGraph aligns geometry, topology, weather, and zone loads in heterogeneous graphs, defining geometry/model and graph/energy tasks.

- **[2026-08] [Automating the interpretation of building energy simulations: A visual analytics workflow with BEPVis](https://doi.org/10.1016/j.enbuild.2026.117624)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2026.117624) · [Code](https://github.com/Vera-Piazzini/BEPVisTool)

  BEPVis parses simulation outputs into heat-balance, energy, and comfort charts and compares tool-supported analysis.

- **[2026-07] [Bench2X: A two-stage explainable AI framework for building end-use energy benchmarking](https://doi.org/10.1016/j.aei.2026.104529)** · *Advanced Engineering Informatics*

  [Paper](https://doi.org/10.1016/j.aei.2026.104529)

  Clusters buildings and predicts end uses with ensemble models, comparing grouping and task dependencies.

- **[2026-06-01] [RESCAST-100K: A Comprehensive Dataset for Cross-Domain Residential Load and Indoor Temperature Forecasting](https://neurips.cc/virtual/2026/poster/139420)** · *NeurIPS 2026 Evaluations and Datasets*

  [Paper](https://neurips.cc/virtual/2026/poster/139420) · [PDF](https://arxiv.org/pdf/2606.02852) · [Code](https://github.com/jdhruva03/RESCAST-100K) · [Dataset](https://github.com/jdhruva03/RESCAST-100K)

  RESCAST-100 K combines approximately 100,000 homes at 15-minute resolution with total load, HVAC load, and indoor temperature targets.

- **[2026-06] [Physics vs structure: A systematic benchmark of learning strategies for multi-zone building thermal dynamics](https://doi.org/10.1016/j.enbuild.2026.117472)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2026.117472)

  Benchmarks linear state-space models, MLPs, neural state-space models, neural ODEs and PCNNs using a high-fidelity multi-zone commercial-building emulator. Data budgets and zone coupling vary across short- and long-term prediction and runtime comparisons.

- **[2026-05-28] [BuilDyn: Excitation-Driven Data Generation for Building Thermal Dynamics Modeling and Control](https://doi.org/10.1145/3765611.3815432)** · *ACM Sustainability Week 2026*

  [Paper](https://doi.org/10.1145/3765611.3815432) · [PDF](https://arxiv.org/pdf/2605.29849) · [Code](https://github.com/felixmkoch/buildyn)

  FMU wrappers and a BuilDyn class organize building sampling, controls and configurable excitation. Walkers probe state–action space at specified intervals.

- **[2026-05] [Semi-automated reconstruction and editing of building energy models from vector floor plans](https://doi.org/10.1016/j.autcon.2026.106882)** · *Automation in Construction*

  [Paper](https://doi.org/10.1016/j.autcon.2026.106882)

  Extends wall lines, closes spaces, builds topology, and supports language edits to geometry/operation attributes.

- **[2026-04] [Satellite and digital image processing (SDIP) framework for enhancing community building energy model (CBEM) inputs](https://doi.org/10.1016/j.jobe.2026.115830)** · *Journal of Building Engineering*

  [Paper](https://doi.org/10.1016/j.jobe.2026.115830)

  Uses image processing and learning to obtain footprints, window ratios, and cooled-space fractions for energy models.

- **[2026-03-15] [BIM geometric error detection for building energy model generation](https://doi.org/10.1016/j.jobe.2026.115667)** · *Journal of Building Engineering*

  [Paper](https://doi.org/10.1016/j.jobe.2026.115667)

  Uses constructive-solid geometry to formalize three error classes, detect them, and export collaboration reports.

- **[2026-02-18] [BEMEval-Doc2Schema: Benchmarking Large Language Models for Structured Data Extraction in Building Energy Modeling](https://arxiv.org/abs/2602.16926)** · *arXiv*

  [Paper](https://arxiv.org/abs/2602.16926) · [PDF](https://arxiv.org/pdf/2602.16926)

  KVOR evaluates overlap with reference key–value schemas across zero/few-shot prompts and EPC/HPXML structures.

- **[2025-12-03] [Automating HVAC enrichment in building energy models from imperfect BIM data through topology completeness validation](https://doi.org/10.1016/j.apenergy.2025.127171)** · *Applied Energy*

  [Paper](https://doi.org/10.1016/j.apenergy.2025.127171)

  Uses ontology/knowledge graphs and terminal-zone, air-loop, and water-loop completeness rules to produce Ideal Load, Partial Match, and Perfect Match models.

- **[2024-10-02] [The Smart Buildings Control Suite: A Diverse Open Source Benchmark to Evaluate and Scale HVAC Control Policies for Sustainability](https://neurips.cc/virtual/2026/poster/139484)** · *NeurIPS 2026 Evaluations and Datasets*

  [Paper](https://neurips.cc/virtual/2026/poster/139484) · [PDF](https://arxiv.org/pdf/2410.03756) · [Project](https://smart-buildings-control-suite.github.io/) · [Code](https://github.com/google/sbsim) · [Dataset](https://www.tensorflow.org/datasets/catalog/smart_buildings)

  Combines six years across eleven buildings with lightweight simulators and modular physics-guided networks for policy evaluation.

- **[2023-06-30] [BuildingsBench: A Large-Scale Dataset of 900K Buildings and Benchmark for Short-Term Load Forecasting](https://papers.nips.cc/paper_files/paper/2023/hash/3f17bf868966df01ca125e5bbc9ee24e-Abstract-Datasets_and_Benchmarks.html)** · *NeurIPS 2023 Datasets and Benchmarks*

  [Paper](https://papers.nips.cc/paper_files/paper/2023/hash/3f17bf868966df01ca125e5bbc9ee24e-Abstract-Datasets_and_Benchmarks.html) · [PDF](https://arxiv.org/pdf/2307.00142) · [Project](https://natlabrockies.github.io/BuildingsBench/) · [Code](https://github.com/NatLabRockies/BuildingsBench) · [Dataset](https://data.openei.org/submissions/5859)

  BuildingsBench pretrains on 900,000 simulated buildings and evaluates zero-shot and fine-tuned forecasts on seven open sources with over 1,900 real buildings.


[![Retaining separate scaling curves for residential buildings](assets/figures/buildingsbench-2023-fig-07.png)](assets/figures/buildingsbench-2023-fig-07.png)

**Retaining separate scaling curves for residential buildings.** Four residential panels retain building scale, parameter scale, NRMSE and RPS with 95% stratified-bootstrap intervals for the median. Read them alongside commercial results while keeping building type, test buildings and load variability explicit.

Figure 7 · Patrick Emami et al. · [Paper](https://papers.nips.cc/paper_files/paper/2023/hash/3f17bf868966df01ca125e5bbc9ee24e-Abstract-Datasets_and_Benchmarks.html) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **[2023-01-23] [Utilizing domain knowledge: Robust machine learning for building energy performance prediction with small, inconsistent datasets](https://doi.org/10.1016/j.knosys.2024.111774)** · *Knowledge-Based Systems*

  [Paper](https://doi.org/10.1016/j.knosys.2024.111774) · [PDF](https://arxiv.org/pdf/2302.10784) · [Code](https://github.com/chenxiachan/Component_based_Machine_Learning) · [Dataset](https://data.mendeley.com/datasets/fctghwx3r9/2)

  Uses component/zone semantics to organize reusable submodels under small or inconsistent data.

- **[2021] [Building optimization testing framework (BOPTEST) for simulation-based benchmarking of control strategies in buildings](https://doi.org/10.1080/19401493.2021.1986574)** · *Journal of Building Performance Simulation*

  [Paper](https://doi.org/10.1080/19401493.2021.1986574) · [Code](https://github.com/ibpsa/project1-boptest)

  Organizes reference models, boundaries, control APIs, and KPIs for comparing building-control strategies.

- **[2020-06-03] [The Building Data Genome Project 2, energy meter data from the ASHRAE Great Energy Predictor III competition](https://doi.org/10.1038/s41597-020-00712-x)** · *Scientific Data*

  [Paper](https://doi.org/10.1038/s41597-020-00712-x) · [PDF](https://arxiv.org/pdf/2006.02273) · [Code](https://github.com/buds-lab/building-data-genome-project-2) · [Dataset](https://github.com/buds-lab/building-data-genome-project-2/tree/master/data)

  Provides hourly 2016–2017 data for 1,636 non-residential buildings and 3,053 meters, with metadata, weather, and cleaning context.


[![Retaining data-quality flags by meter type](assets/figures/building-data-genome-2-2020-fig-04.jpg)](assets/figures/building-data-genome-2-2020-fig-04.jpg)

**Retaining data-quality flags by meter type.** Meter types separately retain missing, zero, outlier and good-data flags. The colour scale encodes quality categories; retain cleaning rules and coverage before and after cleaning to connect training inputs to operational records.

Figure 4 · Clayton Miller et al. · [Paper](https://doi.org/10.1038/s41597-020-00712-x) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **[2013-03-13] [Modelica Buildings library](https://doi.org/10.1080/19401493.2013.765506)** · *Journal of Building Performance Simulation*

  [Paper](https://doi.org/10.1080/19401493.2013.765506) · [Code](https://github.com/lbl-srg/modelica-buildings)

  Provides reusable HVAC, multi-zone heat transfer, airflow, co-simulation, and exchange components.

- **[2001-04] [EnergyPlus: creating a new-generation building energy simulation program](https://doi.org/10.1016/s0378-7788(00)00114-6)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/s0378-7788(00)00114-6) · [Code](https://github.com/NatLabRockies/EnergyPlus)

  Combines zone heat/mass balances and modular systems for building simulation, supplying physical calculations and learning labels.


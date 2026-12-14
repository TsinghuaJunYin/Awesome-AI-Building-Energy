# Building energy modeling: structure, information budgets, and independent tests

Building-energy learning serves several linked decisions. A design surrogate approximates a physical solver, an operational forecaster estimates future demand or temperature, and an urban model compresses building stock for spatial and scenario analysis. Their weather inputs, hidden properties, target labels, and consequences of error differ. Keeping these conditions explicit makes a comparison useful for a concrete architectural or operational decision. [Paper notes](papers.md) · [Study comparisons](evidence.md) · [Data and metrics](benchmarks.md).

## From physical simulation to reusable learned models

[EnergyPlus](https://doi.org/10.1016/s0378-7788(00)00114-6) supplies heat/mass balance and system simulation. [The UCI design-load study](https://doi.org/10.1016/j.enbuild.2012.03.003) learns a static mapping from eight features to heating/cooling loads using 768 simulated parameter combinations from twelve base forms. [Grey-box identification](https://doi.org/10.1016/j.enbuild.2011.02.005) then brings likelihood tests, residual analysis, and physical interpretation into structure selection. These lines supply different baselines: solver approximation, model identification, and independently measured prediction.

[Component-based prediction](https://doi.org/10.1016/j.apenergy.2018.07.011) and [small-data composition](https://doi.org/10.1016/j.knosys.2024.111774) organize reusable component/zone submodels. [PhysNet](https://doi.org/10.1016/j.apenergy.2022.118852) embeds RC priors in control-oriented networks, while [PCNN](https://doi.org/10.1016/j.apenergy.2022.119806) establishes specified response-direction properties. New combinations of familiar components, new component parameters, and physical consistency can therefore be evaluated independently. A common experiment fixes labels and training budget, then crosses compositional and physical-information choices.

[BuildingsBench](https://papers.nips.cc/paper_files/paper/2023/hash/3f17bf868966df01ca125e5bbc9ee24e-Abstract-Datasets_and_Benchmarks.html) scales simulation pretraining and measured-building transfer. [RESCAST-100K](https://neurips.cc/virtual/2026/poster/139420) adds residential load and temperature with explicit domain/missing-input tasks. [NeuralBES](https://neurips.cc/virtual/2026/poster/154743) instead learns metadata-to-RC parameters for differentiable annual emulation. They extend different parts of the workflow: reusable representations, benchmark distributions, and executable thermal models.

## Choose an output and its reference quantity

Annual EUI, hourly power, weekly energy, zone temperature, operating carbon, and a runnable model are separate outputs. [Weather-sequence surrogates](https://doi.org/10.1016/j.enbuild.2026.117251) encode 168 hours of weather for weekly prediction. [Element-wise ResNet](https://doi.org/10.1016/j.apenergy.2026.127739) predicts a single simulated hour from recent weather and schedule fragments. [Layout/carbon graphs](https://doi.org/10.1016/j.aei.2026.104723) and [insulation-carbon surrogates](https://doi.org/10.1016/j.jobe.2026.115234) additionally depend on carrier, emission factors, material accounting, and lifetime assumptions.

A comparison first fixes the target, time resolution, normalization denominator, and physical or measured reference. It then reports local errors, peaks, annual totals, and candidate ranking where they matter. This makes surrogate accuracy meaningful to the design or control decision that uses it.

## Physical knowledge enters at identifiable locations

[The physics-informed review](https://doi.org/10.1016/j.apenergy.2024.125169) distinguishes physical inputs, losses, architectures, and integrated models. [PACA-PGML](https://doi.org/10.1016/j.buildenv.2026.115090) supplies heat-exchange features, attention, and physical losses. [Boiler-state postprocessing](https://doi.org/10.1016/j.enbuild.2026.117783) applies an output rule: zero prediction when the boiler is off. Each choice has a specific information requirement and mechanism.

[Physics versus structure](https://doi.org/10.1016/j.enbuild.2026.117472) compares five learning/identification families under the studied simulator, data amounts, and zone couplings. [RC–MLP](https://doi.org/10.1016/j.enbuild.2026.118134) fixes a selected physical model and corrects its residuals. A factorial comparison can match preprocessing, observations, horizons, and tuning, then vary physical structure and residual learning. Prediction error, response direction, parameter plausibility, and rollout stability can all be retained as outcomes.

For output rules, the operating state must be available when predicting. The boiler example uses eighteen simulated scenarios, approximately 40 m², and a 24-hour history for next-hour load. Reporting zero-load frequency and future-state access makes the added information visible beside the model change.

## Identification and disturbance attribution

[Latent-disturbance hybrid models](https://doi.org/10.1016/j.enbuild.2026.117285) and [stochastic-volatility RBPF](https://doi.org/10.1016/j.enbuild.2026.117997) address heat gains that might otherwise be absorbed into RC parameters. The latter adjusts process covariance when disturbance dominates. Semi-synthetic parameters and real-building dynamics supply different reference channels; predictive intervals, parameter drift, and input/output behavior help interpret each setting.

[Training informativeness](https://doi.org/10.1016/j.enbuild.2026.117103) connects operating similarity and variation range to prediction conditions. Its future-period inputs are known while targets remain unknown. Fixing training duration and varying excitation distinguishes data quantity from dynamic coverage. [The low-order subprocess study](https://doi.org/10.1016/j.buildenv.2026.115174) adds a matched comparison of gains, infiltration, convection, occupancy, and latent effects across sixty-six campus buildings using April–October 2022 chilled-water data.

## Calibration along the physical chain

[Pattern-guided calibration](https://doi.org/10.1016/j.apenergy.2015.12.026) uses monthly bill discrepancies to guide parameter adjustment. [Subhourly multi-stage calibration](https://doi.org/10.1016/j.enbuild.2025.116717) instead follows indoor states, thermal loads, and energy to reduce compensation. [Continuous-time identification](https://doi.org/10.1016/0378-7788(94)00904-x), [control-oriented modeling](https://doi.org/10.1016/j.enbuild.2012.10.024), and [adaptive robust MPC](https://doi.org/10.1016/j.enbuild.2014.03.057) show why excitation, model purpose, parameter uncertainty, and action constraints matter together.

At a fixed measurement budget, compare total-meter-only fitting with staged state/load/equipment calibration. Keep a future period, changed controller, or new season outside model selection. Parameter identifiability, predicted temperature, equipment load, and complete control cost then describe different benefits. [District-heated model comparisons](https://doi.org/10.1016/j.enbuild.2026.117435) provide a setting where operating policies change across periods, making that separation especially useful.

## Transfer budgets include labels, weather, and updated parameters

[CFTR](https://doi.org/10.1016/j.enbuild.2026.117530) uses five-campus-building holdouts and a 3–10% continuous target prefix. [CNN–Transformer transfer](https://doi.org/10.1016/j.jobe.2025.114695) varies source and target months and adaptation strategy. [PPTL](https://doi.org/10.1016/j.apenergy.2026.127600) uses two target months with anonymized source selection. These are concrete adaptation budgets that can be matched in hours, seasons, and labels.

[Layer-wise TFT](https://doi.org/10.1016/j.enbuild.2025.116935) separates variable-selection, recurrent, and attention updates; [submeter-assisted transfer](https://doi.org/10.1016/j.jobe.2025.115133) adds another information channel across thirteen malls and sixteen similarity measures. A paired comparison fixes target labels and trainable parameter count, then varies source selection and submeter availability. [Federated cold starts](https://doi.org/10.1016/j.eswa.2026.131658) and [stochastic domain adaptation](https://doi.org/10.1016/j.enbuild.2026.117017) can be placed in the same matrix after documenting inference inputs and target observations.

[Seasonal memory](https://doi.org/10.1016/j.enbuild.2025.116868) extends adaptation into repeated operation, using new data and the preceding year's matching season in five-to-seven-year simulations. Known retrofit events, detected statistical drift, and changing occupancy carry different information. Recovery time, forgetting, storage, and update cost make long-term adaptation measurable. [Scheduled recalibration](https://doi.org/10.1016/j.scs.2026.107783) adds a useful ablation: validation mixing, hyperparameter search, and scheduled updates receive separate contributions.

## Forecast robustness and reliable automation

[BEPP](https://doi.org/10.1016/j.jobe.2026.117046) separates anomaly/missing-data repair from its forecasting backbone across fifteen training and five external-site buildings at 24–336-hour horizons. A two-factor experiment compares preprocessing and predictor choices under identical corruption. MSE, RMSE, normalization, and physical units retain their exact definitions; the source's 20% anomaly example reports RMSE 0.853 to 0.729, while the approximately 27% improvement refers to MSE.

[Selective conformal routing](https://doi.org/10.1016/j.enbuild.2026.118170) adds a decision layer over residual forecasts. Across 1,104 BDG2 buildings, the highest-risk 27.15% of periods is routed away and retained empirical coverage is 89.73%. The comparison should include all periods, retained periods, fallback costs, and low-coverage buildings. Standard marginal and empirically selected coverage are different mathematical quantities. Residual-only gating supplies a strong paired baseline.

[Residential drift intervals](https://doi.org/10.1016/j.knosys.2026.116956) predicts aggregates of five to fifty homes, while [reservoir OOD intervals](https://doi.org/10.1016/j.enbuild.2026.118389) combines uncertainty with shift indicators. Width, coverage, target grouping, and actual event logs make the risk interpretation concrete. Selective automation is then evaluated through coverage-risk and review-budget curves.

## Parameter, output, and scenario uncertainty

[Generative discrepancy models](https://doi.org/10.1016/j.aei.2025.104018) describe parameter ensembles. [Five-way probabilistic hybrids](https://doi.org/10.1016/j.enbuild.2025.116838) compare output intervals in five rooms of one dwelling. [Model Universe](https://doi.org/10.1016/j.buildenv.2025.113815) randomizes model environments for policy training. Concentrated parameters, narrow intervals, and robust policies need their own independent tests.

[BIM-linked PCE](https://doi.org/10.1016/j.enbuild.2026.118098) expands uncertain variables from six envelope inputs to thirteen with behavior and fourteen with window ratio across four residential archetypes. [Stochastic window behavior](https://doi.org/10.1016/j.enbuild.2026.117009) changes simulated rating outcomes using local and transferred behavior models. [Campus climate scenarios](https://doi.org/10.1016/j.engappai.2026.114240) projects to 2028–2048. Each result depends on its input distributions, prototype, weather, and assumed operation. Robust retrofit ranking can be tested by varying these factors together and then resimulating selected candidates.

## Geometry and system information as engineering inputs

[BIM error detection](https://doi.org/10.1016/j.jobe.2026.115667), [HVAC topology enrichment](https://doi.org/10.1016/j.apenergy.2025.127171), [Vector2BEM](https://doi.org/10.1016/j.autcon.2026.106882), and [AutoBPS-Custom](https://doi.org/10.1016/j.enbuild.2026.118240) expose different conversion stages. A useful workflow retains detected errors, supplied dimensions, thermal spaces, topology, equipment mapping, and runnable-model outcomes. Manual input and failed conversions belong beside successful-model energy errors.

[Response-clustered zoning](https://doi.org/10.1016/j.enbuild.2026.117630) requires preliminary thermal simulation, while [pixel core/perimeter zoning](https://doi.org/10.1016/j.enbuild.2026.118143) uses geometric rules. [Geometry simplification](https://doi.org/10.1016/j.enbuild.2026.117839) reports whole-building CVRMSE at or below 6.5% in three cases, alongside zone-level differences. Geometry detail can therefore be allocated according to the intended output: zone peaks, equipment sizing, annual totals, or comfort. [RCBldGH](https://doi.org/10.1016/j.eswa.2026.131969) adds a parametric interface whose correlations and systematic load biases can be assessed separately.

## Urban reduction and the final decision scale

[Hypercube](https://doi.org/10.1016/j.apenergy.2026.128467) uses facade segments and representative simulation. [Graph archetypes](https://doi.org/10.1016/j.enbuild.2026.117504) compress 4,170 blocks into four groups, reporting 2.77% city error relative to full simulation and block R² of 0.622. These quantify fidelity to a reference model at two scales. A measured anchor supplies another validation layer.

[Evolutionary city calibration](https://doi.org/10.1016/j.scs.2026.107428) reports 43% individual success at CVRMSE below 25%, making the denominator visible beside aggregate fit. [Input-error balancing](https://doi.org/10.1016/j.buildenv.2025.113886) shows why convergence and cancellation deserve separate analysis. [Street-view window ratios](https://doi.org/10.1016/j.buildenv.2021.108108) connects similar city totals with changed retrofit lists. Annual planning, district peaks, and individual retrofit selection therefore receive their own errors and ranking measures.

[AMI district peaks](https://doi.org/10.1016/j.apenergy.2025.127348) uses another-year validation. [DELFT-UBEM](https://doi.org/10.1016/j.enbuild.2026.118345) uses registry/standards mapping with thirty-five archetypes and aggregated validation over sixty-three postal areas and roughly 3,000 buildings. [AutoBEM](https://doi.org/10.1016/j.scs.2026.107700) scales production to national stock and hypothetical measures. Generated coverage, runnable coverage, measured validation, and realized intervention outcomes retain separate counts.

## Weather, shading, and environmental boundaries

[WRF downscaling](https://doi.org/10.1016/j.buildenv.2026.114749), [local-station assignment](https://doi.org/10.1016/j.buildenv.2025.114150), and [LCZ archetypes](https://doi.org/10.1016/j.buildenv.2026.114716) introduce different neighborhood-weather information. [Morphology graph microclimate](https://doi.org/10.1016/j.enbuild.2026.118051) predicts weather from overlapping station windows; continuous-period and station holdouts preserve the independence of evaluation.

[Monthly sky temperature](https://doi.org/10.1016/j.enbuild.2025.116910) uses nine Italian stations and separate-year tests, then propagates a boundary change into two prototypes. [Voxel Shader](https://doi.org/10.1016/j.enbuild.2026.117135) addresses shadow geometry and computational cost; [shading descriptors](https://doi.org/10.1016/j.buildenv.2025.114011) studies coarse temporal/orientation summaries. Weather accuracy, shadow accuracy, and resulting building-load error can be measured successively while holding stock assumptions fixed.

## Synthetic data with independent anchors

[Monthly-calibrated synthetic demand](https://doi.org/10.1016/j.enbuild.2025.116716) distinguishes monthly meter fit from hourly surrogate fit: 11.9% and 1.5% CVRMSE belong to different layers. Independent hourly meters can test the missing intra-day reference. [DemAEndGAN](https://doi.org/10.1016/j.enbuild.2026.117334) adds image-conditioned stochastic demand, with hidden materials, systems, and schedules made explicit.

[SENSE](https://doi.org/10.1145/3770855.3819041) organizes annual class maps and tile totals; [DySENSE](https://arxiv.org/abs/2611.17878) adds monthly conditioning. The former's full-data generation and 20%-real-data augmentation are separate protocols. The latter's 2,565 initial tiles and 23,880 balanced monthly pairs are different units. Tile, city, year, and building holdouts can be crossed while holding real-label budgets fixed. Synthetic volume, diversity, tail behavior, and downstream real-data performance then become separately testable.

## Design feedback and architectural choices

[MOBO-Envelope](https://doi.org/10.1016/j.buildenv.2026.115340) separates analytical search quantities from higher-fidelity whole-building verification. [Morphology-constrained generation](https://doi.org/10.1016/j.scs.2026.108004) adds spatial realization and independent simulation after optimization. Comparing optimizer-selected and random candidates under the same high-fidelity budget makes selection bias measurable.

[Rapid feedback experiments](https://doi.org/10.1016/j.enbuild.2025.116572) and [their earlier design studies](https://doi.org/10.26868/25222708.2023.1352) connect EUI, aesthetics, peer judgments, and learning. Counterbalancing order and retaining fixed instructions can isolate tool feedback from practice. [Concept-image prediction](https://doi.org/10.1016/j.apenergy.2025.127289) and [performance-constrained layouts](https://doi.org/10.59717/ipj.energy-use.2026.100068) provide fast design interfaces whose hidden physical assumptions and method-family relations remain explicit. Design-model improvements and measured operating outcomes have separate references.

## Data semantics, peer groups, and useful outputs

[BDG2](https://doi.org/10.1038/s41597-020-00712-x) has 1,636 buildings and 3,053 meters; its competition subset has 1,449 and 2,380. Meter hierarchy, units, time zones, and point meanings precede model fitting. [Operational analytics](https://doi.org/10.1016/j.autcon.2018.10.020) and [data-acquisition reviews](https://doi.org/10.1016/j.buildenv.2022.109056) organize this engineering layer. [CUBE](https://doi.org/10.1016/j.enbuild.2026.117969) and [CityEnerTwin](https://doi.org/10.1016/j.enbuild.2026.117984) then connect data/model production and spatial analysis.

[Flexible school benchmarking](https://doi.org/10.1016/j.enbuild.2026.118185) changes the reference function; [peer-group misfit](https://doi.org/10.1016/j.scs.2026.107903) examines the comparison population. [BEPVis](https://doi.org/10.1016/j.enbuild.2026.117624) evaluates visual analysis with ten experts. These contributions can be assessed through calculation correctness, benchmark validity, decisions, and usability alongside prediction error. Purpose-specific validation connects a technically accurate model to an actionable result.


## An energy-modeling chain from source generation to deployment decisions

Transfer can be studied from data generation onward. BuilDyn supplies excitation interfaces, Thermal-GEMs varies source counts and general models, and zero-shot MPC tests transfer through target control. Retaining building sampling, policies and state coverage helps explain why equal history lengths produce different prediction and control outcomes.

Physical representations provide intermediate checks. Neural RC estimation outputs parameters; a physics transformer uses static attributes and integration; wall PINO predicts fields and rankings; federated PINN shares constrained dynamics. Each representation exposes objects for shared perturbation, rollout and budget comparisons.

Model selection also depends on target information. Updating455 output parameters for one building pair, evaluating247 simulated homes across controls, and comparing57 days from a university building establish different scopes. Source counts, history, target days and attribute availability form a useful resource matrix, with weather provenance and day-level uncertainty retained.

Retrieval and document extraction extend interfaces beyond network weights. WeL-RAC corrects fixed forecasts using cases, BEMEval evaluates schemas, and PIF-Net organizes cleaning, patches and error weighting. For each component, retain input provenance and fitting scope, then decompose aggregate error, peaks, intervals and downstream execution. Training histories, retrieved evidence and operational inputs become explicit resources with measurable costs.

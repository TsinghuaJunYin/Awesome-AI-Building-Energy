# Code, models, and data

## Hypercube: A hybrid physics-learning framework for rapid, robust urban building energy modeling

[Paper](https://doi.org/10.1016/j.apenergy.2026.128467) · [Code](https://github.com/City-Syntax/hypercube)

Hypercube converts GIS footprints, heights, and uses into facade segments, clusters geometric/contextual attributes, and combines representatives with physics simulation.

## DySENSE: Dynamic Spatiotemporal ENergy Synthesis and Emulation with Satellite Imagery

[Paper](https://arxiv.org/abs/2611.17878) · [PDF](https://arxiv.org/pdf/2611.17878) · [Project](https://huggingface.co/skl24/DySENSE) · [Code](https://github.com/kailaisun/DySENSE) · [Dataset](https://huggingface.co/datasets/skl24/MUSE2)

DySENSE uses a separate energy VAE and U-ViT denoising, fixes the image latent, and changes month/climate conditions to generate monthly class maps.

## AutoBEM: A scalable framework for nationwide building energy simulation and retrofit evaluation in the United States

[Paper](https://doi.org/10.1016/j.scs.2026.107700) · [Dataset](https://doi.org/10.15485/2283980)

AutoBEM combines GIS, prototypes, OpenStudio/EnergyPlus, and HPC; the paper reports 122.9 million buildings,97.8% stock coverage,151 measures, and present/future typical weather.

## A graph-based Seq2Seq framework for causal discovery and out-of-distribution forecasting in building energy systems

[Paper](https://doi.org/10.1016/j.apenergy.2026.127998) · [Dataset](https://ibpsa.github.io/project1-boptest/)

PCMCI discovers lagged relations, a GAT encodes them, and a generative Seq 2 Seq model predicts changing operating conditions.

## SENSE: Satellite-based ENergy Synthesis for Sustainable Environment

[Paper](https://doi.org/10.1145/3770855.3819041) · [PDF](https://arxiv.org/pdf/2605.18101) · [Project](https://huggingface.co/skl24/SENSE) · [Code](https://github.com/kailaisun/GenAI4Urban-Energy) · [Dataset](https://huggingface.co/datasets/skl24/MUSE)

SENSE generates satellite images from roads/density and decodes height and annual energy classes, supporting low-label synthetic augmentation.

## RESCAST-100K: A Comprehensive Dataset for Cross-Domain Residential Load and Indoor Temperature Forecasting

[Paper](https://neurips.cc/virtual/2026/poster/139420) · [PDF](https://arxiv.org/pdf/2606.02852) · [Code](https://github.com/jdhruva03/RESCAST-100K) · [Dataset](https://github.com/jdhruva03/RESCAST-100K)

RESCAST-100 K combines approximately 100,000 homes at 15-minute resolution with total load, HVAC load, and indoor temperature targets.

## The Smart Buildings Control Suite: A Diverse Open Source Benchmark to Evaluate and Scale HVAC Control Policies for Sustainability

[Paper](https://neurips.cc/virtual/2026/poster/139484) · [PDF](https://arxiv.org/pdf/2410.03756) · [Project](https://smart-buildings-control-suite.github.io/) · [Code](https://github.com/google/sbsim) · [Dataset](https://www.tensorflow.org/datasets/catalog/smart_buildings)

Combines six years across eleven buildings with lightweight simulators and modular physics-guided networks for policy evaluation.

## Utilizing domain knowledge: Robust machine learning for building energy performance prediction with small, inconsistent datasets

[Paper](https://doi.org/10.1016/j.knosys.2024.111774) · [PDF](https://arxiv.org/pdf/2302.10784) · [Code](https://github.com/chenxiachan/Component_based_Machine_Learning) · [Dataset](https://data.mendeley.com/datasets/fctghwx3r9/2)

Uses component/zone semantics to organize reusable submodels under small or inconsistent data.

## BuildingsBench: A Large-Scale Dataset of 900K Buildings and Benchmark for Short-Term Load Forecasting

[Paper](https://papers.nips.cc/paper_files/paper/2023/hash/3f17bf868966df01ca125e5bbc9ee24e-Abstract-Datasets_and_Benchmarks.html) · [PDF](https://arxiv.org/pdf/2307.00142) · [Project](https://natlabrockies.github.io/BuildingsBench/) · [Code](https://github.com/NatLabRockies/BuildingsBench) · [Dataset](https://data.openei.org/submissions/5859)

BuildingsBench pretrains on 900,000 simulated buildings and evaluates zero-shot and fine-tuned forecasts on seven open sources with over 1,900 real buildings.

## Physically Consistent Neural Networks for building thermal modeling: Theory and analysis

[Paper](https://doi.org/10.1016/j.apenergy.2022.119806) · [PDF](https://arxiv.org/pdf/2112.03212) · [Code](https://github.com/Cemempamoi/pcnn)

PCNN combines linear physical and neural modules and proves specified response directions for control and external/neighbor temperatures.

## Physics informed neural networks for control oriented thermal modeling of buildings

[Paper](https://doi.org/10.1016/j.apenergy.2022.118852) · [PDF](https://arxiv.org/pdf/2111.12066) · [Code](https://github.com/GargyaGokhale/PhysNet_Thermal_Models) · [Dataset](https://github.com/GargyaGokhale/PhysNet_Thermal_Models)

PhysNet embeds RC knowledge in a neural architecture for multi-step thermal/power predictions and sample efficiency.

## The Building Data Genome Project 2, energy meter data from the ASHRAE Great Energy Predictor III competition

[Paper](https://doi.org/10.1038/s41597-020-00712-x) · [PDF](https://arxiv.org/pdf/2006.02273) · [Code](https://github.com/buds-lab/building-data-genome-project-2) · [Dataset](https://github.com/buds-lab/building-data-genome-project-2/tree/master/data)

Provides hourly 2016–2017 data for 1,636 non-residential buildings and 3,053 meters, with metadata, weather, and cleaning context.

## A pattern-based automated approach to building energy model calibration

[Paper](https://doi.org/10.1016/j.apenergy.2015.12.026) · [Project](https://eta-publications.lbl.gov/sites/default/files/tianzhen_hong_-_a_pattern-based_automated_approach_to_building_energy_model_calibration.pdf)

Identifies general/seasonal discrepancy patterns and selects physical-model parameters using encoded expert rules.

## Accurate quantitative estimation of energy performance of residential buildings using statistical machine learning tools

[Paper](https://doi.org/10.1016/j.enbuild.2012.03.003) · [Dataset](https://archive.ics.uci.edu/dataset/242/energy+efficiency)

Uses eight geometric/window/orientation features and Ecotect labels to compare statistical models for heating and cooling loads.

## EnergyPlus: creating a new-generation building energy simulation program

[Paper](https://doi.org/10.1016/s0378-7788(00)00114-6) · [Code](https://github.com/NatLabRockies/EnergyPlus)

Combines zone heat/mass balances and modular systems for building simulation, supplying physical calculations and learning labels.

## Modelica Buildings library

[Paper](https://doi.org/10.1080/19401493.2013.765506) · [Code](https://github.com/lbl-srg/modelica-buildings)

Provides reusable HVAC, multi-zone heat transfer, airflow, co-simulation, and exchange components.

## Building optimization testing framework (BOPTEST) for simulation-based benchmarking of control strategies in buildings

[Paper](https://doi.org/10.1080/19401493.2021.1986574) · [Code](https://github.com/ibpsa/project1-boptest)

Organizes reference models, boundaries, control APIs, and KPIs for comparing building-control strategies.

## RCBldGH: Integrating enhanced RC thermal networks to parametric modeling and design for rapid building energy simulation and optimization

[Paper](https://doi.org/10.1016/j.eswa.2026.131969) · [Project](https://github.com/andersonspy/RCBldRH)

RCBldGH links 7 R 1 Cnetworks, hourly solar/shading calculations, zone parameters, and geometry optimization.

## Privacy-preserving transfer learning framework for building energy forecasting with fully anonymized data

[Paper](https://doi.org/10.1016/j.apenergy.2026.127600) · [Code](https://github.com/bet-lab/PPTL) · [Dataset](https://github.com/EECi/Cambridge-Estates-Building-Energy-Archive)

Uses contrastive time-series features to choose similar sources, pretrains TiDE, and adapts with limited target data.

## Predict the element instead of the sequence: ResNet surrogate method for very accurate predictions of hourly building energy

[Paper](https://doi.org/10.1016/j.apenergy.2026.127739) · [Code](https://github.com/Florent-H/predict-element-instead-of-sequence)

Predicts one hour using recent eight-hour weather and short schedule pieces; compares one-weather and 112-weathertraining with thirty unseen weather files.

## CUBE: An open-source calculator for urban building energy enabling city-scale modeling and batch simulation

[Paper](https://doi.org/10.1016/j.enbuild.2026.117969) · [Code](https://zenodo.org/records/20426697)

Integrates six tools for data fusion, geometry/topology repair, model generation, parallel execution, and spatial visualization.

## Combining physics-based and data-driven modeling for building energy systems

[Paper](https://doi.org/10.1016/j.apenergy.2025.125853) · [Code](https://github.com/Leo-VK/hybrid_bem)

Compares residual learning, auxiliary inputs, physical surrogates, and surrogate fine-tuning.

## Preventing parasitic learning in online identification of building RC thermal models: A stochastic-volatility Rao–Blackwellized particle filter

[Paper](https://doi.org/10.1016/j.enbuild.2026.117997) · [Code](https://github.com/mramadane/Research_code)

Uses stochastic-volatility states to adjust process covariance when unmeasured heat gains could be absorbed into RC parameters.

## Adapting to change: A comparison of continual and transfer learning for modeling building thermal dynamics under concept drifts

[Paper](https://doi.org/10.1016/j.enbuild.2025.116868) · [PDF](https://arxiv.org/pdf/2508.21615) · [Code](https://github.com/fabianraisch/Adapting_to_Change)

Compares continual learning, repeated transfer, and retraining, combining new observations with the previous year's same-season memory.

## DemAEndGAN: Cross-modal hourly building energy demand prediction with autoencoders and generative adversarial networks

[Paper](https://doi.org/10.1016/j.enbuild.2026.117334) · [Code](https://github.com/bnutr/demAEndGAN)

DemAEndGAN combines a geometry VAE and conditional GAN to generate hourly stochastic demand and explore latent visual properties.

## DELFT-UBEM: An automated database-driven pipeline for district-scale building energy modeling, demonstrated on Dutch district retrofit

[Paper](https://doi.org/10.1016/j.enbuild.2026.118345) · [Project](https://delftaubem.com/)

Maps age, use, and energy labels to physical parameters, then builds geometry/IDF models and scenarios.

## Automating the interpretation of building energy simulations: A visual analytics workflow with BEPVis

[Paper](https://doi.org/10.1016/j.enbuild.2026.117624) · [Code](https://github.com/Vera-Piazzini/BEPVisTool)

BEPVis parses simulation outputs into heat-balance, energy, and comfort charts and compares tool-supported analysis.

## A dynamic time warping-enhanced transfer learning framework for cooling load prediction in data-scarce buildings: a multi-building case study

[Paper](https://doi.org/10.1016/j.enbuild.2026.117148) · [Code](https://github.com/liujiakai-111/transfer-learning-building-energy)

Uses enhanced DTW to select source buildings and compares LSTM/LightGBM adaptation and baselines.


## BuilDyn: Excitation-Driven Data Generation for Building Thermal Dynamics Modeling and Control

[Paper](https://doi.org/10.1145/3765611.3815432) · [PDF](https://arxiv.org/pdf/2605.29849) · [Code](https://github.com/felixmkoch/buildyn)

The MIT author repository includes the buildyn package, notebooks and tests. FMU and BuilDyn classes organize simulations and sampling, supporting matched building, duration and excitation configurations.

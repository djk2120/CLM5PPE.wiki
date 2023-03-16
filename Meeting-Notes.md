# CLM5 PPE meeting notes

## March 16, 2023

Agenda
- Short status update on the various CLM-PPE projects
  - one-at-a-time paper officially 'in  prep'
    - can share figures, or can wait and share full draft
    - will be seeking input on diagnostics suite
  - conversation started with CISL re: interactive visualization hosting
  - two follow-on experiments in the pipeline to put online
    - extending current LHC to 2100
    - running default params for 80-member DART ensemble (Raeder et al. 2021)
  - proposing a parameter estimation cross-working group session for CESM workshop
- Exploring parametric dependence of climate feedbacks using a Perturbed Parameter Ensemble (PPE)
  - Saloua Peatier from CERFACS
  - Results from an atmospheric PPE, examining equilibrium climate sensitivity (ECS)

## February 16, 2023

Agenda
- (Re)Introduction to this group and the purpose of these meetings
  - Share updates on this project 
  - Hear from others on PPE-related projects
- LMWG recordings are [online](https://www.cesm.ucar.edu/events/working-groups/2023/land)
- Land DA Town Hall on [Machine Learning for Land Data Assimilation](https://land-da-community.github.io/events/) on Feb 22
- Brief simulation/analysis update
  - OAAT (one-at-a-time) paper in prep
  - LHC (latin hypercube) analysis underway
- Linnia Hawkins presents on LAI calibration approaches for the LHC ensemble. Slides are available [here](https://docs.google.com/presentation/d/1hukAOoDmyvLI4IR8764Mx2HLtRLjYgmf/edit?usp=sharing&ouid=109611552003549794346&rtpof=true&sd=true).
  - lh3194@columbia.edu

Notes
- Establish an ML-methodology for LAI calibration
- Hope to improve fluxes through vegetation structure
- ML-based emulators to interpolate beyond PPE simulations
- Thinking about what metrics to use (e.g., global mean, multiple objectives)
  - How to incorporate spatial variability 
- GP emulators have training considerations (e.g., covariance structure, hyperparameter tuning), but you also get measure of uncertainty
- Choosing metrics and tools for hyperparameter tuning
  - How sensitive is emulator response to hyperparameters?
  - Using covariance structure in hyperparameter to sample PFT-dependent parameters
- ILAMB has a new scoring methodology that tries to keep weighting away from the tropics
- Accounting for structural limitations
- Combining different metrics for multi-objective calibration
  - Equifinality challenges
- How to define uncertainty in observations?
  - Use obs uncertainty to weigh targets
- Stability of MCMC sampler chain is something to look at
- Pareto sampling for multi-objective optimization
- How to define parameter ranges or re-define based on optimization results
  - Coordination among traits in plants, can we use that to define covariance
- Biases in atmospheric forcing data
  - Use precip and temp as predictors in emulation
- This workflow has a lot of variation and possibility!

## October 27, 2022

Agenda
- Yifan Cheng presents on Arctic hydrology parameter optimization
  - yifanc@ucar.edu
  - paper still in review, will update when there's a doi

Notes
- Funded via NSF Navigating the New Arctic Project
  - in collaboration with indigenous communities
  - trying to move CESM towards more actionable science
- Developed an optimization workflow for CTSM
  - utilizing ASMO
  - medlynintercept
    - high values yield cold/misty summer in Alaska
    - constrained to [1,2e4] instead of [1,2e5]
  - improved general flow simulation in 13 of 15 basins
    - better high-flow (flood) predictions
    - degraded low-flow predictions
  - snow performance is similar
    - met forcing more important than params
- Regional Arctic Systems Model
  - running the optimized parameter set with coupled CTSM-WRF (mizuRoute)
  - manual WRF namelist perturbations
  - comprehensive terrestrial hydrology and hydrometeorology assessment
  - streamflow not degraded, actually improved in >half the basins
  - importantly, utilized a previous WRF simulation for downscaling
    - minimized the shock of offline-> coupled

## September 29, 2022

Agenda
- Land surface modeling summit report back
- CLM5 PPE status update (OAAT/LHC)
- Oct 27th meeting topic
- CESM coupled PPE update
  - Claire Zarakas and Abby Swann

Notes
- Land surface modeling summit
  - Sept 12-15th, Oxford, UK
  - presentations available [online](https://hydro-jules.org/lsms2022-resources)
  - Join the AIMES land data assimilation working group
    - https://land-da-community.github.io/
  - From Dave:
    - Dave and Eleanor Blythe will be organizing an international land modeling forum, which will be open / of interest to many involved here
    - Likely to contain working group on parameter estimation
      - many opportunities to collaborate/share across groups, including Columbia LEAP
      - e.g. https://github.com/duncanwp/ESEm
  - From Rosie:
    - Tristan Quaife will be presenting at the FATES modeling call on Nov 10th
      - land data assimilation (lavendar)
      - join fates google group: https://groups.google.com/g/fates_model
    - Kristoffer Aalstad gave a great talk recently on snow data assimilation
      - good candidate for an external presenter, here or at CLM meeting
- CLM5 PPE status update (OAAT/LHC)
  - Writing commences for OAAT, target: JAMES
  - Rerunning LHC
    - backup hiccup
    - fix GSWP3 bug
    - add krmax
  - Will save all restarts and spinup
- CESM coupled PPE update
  - Claire Zarakas (czarakas@uw.edu)
  - 18 parameters varied one-at-a-time
  - concentration driven, CAM6-CLM5-slab ocean
  - many interesting results!
    - large effects
    - zeta_max_stable not very important in coupled model
    - medlynslope often confusing
    - coupling affects carbon / water cycle means differently
    - coupling can erode and/or scramble IAV signals from the offline model
  - would have liked double the time to discuss
    - Claire will hopefully present again in the future



# CLM5 PPE meeting notes

## October 27, 2022

### Agenda
- We'll hear from Yifan Cheng on Arctic hydrology parameter optimization

## September 29, 2022

### Agenda
- Land surface modeling summit report back
- CLM5 PPE status update (OAAT/LHC)
- Oct 27th meeting topic
- CESM coupled PPE update
  - Claire Zarakas and Abby Swann

### Notes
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



# A revised version of Noah-MP dedicated to TPCSM

## Official version

Noah-MP<sup>®</sup> Community Model Repository

![noahmp_logo_update](https://github.com/NCAR/noahmp/assets/43385564/1fb47fc2-99bd-4360-9ed0-6d5656c29626)


[![DOI](https://zenodo.org/badge/236657733.svg)](https://zenodo.org/badge/latestdoi/236657733)

Noah-MP<sup>®</sup> is a widely-used state-of-the-art land surface model used in many research and operational weather/climate models (e.g., HRLDAS, WRF, MPAS, WRF-Hydro/NWM, NOAA/UFS, NASA/LIS, etc.).

This is the official Noah-MP land surface model unified repository for code downloading and contribution. Noah-MP is a community open-source model developed with the contributions from the entire scientific community. For development, maintenance, and release of the community Noah-MP GitHub code, please contact: Cenlin He (cenlinhe@ucar.edu).

Noah-MP model website: https://ral.ucar.edu/solutions/products/noah-multiparameterization-land-surface-model-noah-mp-lsm


## This version

includes the following updates

### Soil Organic Matter

```
&noah_mp
    opt_soil = 5,
    opt_pedo = 1,
```

It reuires the following corresponding static geographical data (when running WPS):

```
geogrid/GEOGRID.TBL.ARW:name = SOILCOMPDAI
```

Ref.

Sun, J., Y. Chen, K. Yang, H. Lu, L. Zhao, and D. Zheng, (2021) **Influence of Organic Matter on Soil Hydrothermal Processes in the Tibetan Plateau: Observation and Parameterization**, *J. Hydrometeor.*, 22, 2659–2674. DOI:[10.1175/JHM-D-21-0059.1](https://doi.org/10.1175/JHM-D-21-0059.1).

Sun, J., K. Yang, H. Lu, X. Zhou, X. Li, Y. Chen, W. Guo, and J. S. Wright, (2023) **Land–Atmosphere Feedbacks Weaken the Cooling Effect of Soil Organic Matter Property toward Deep Soil on the Eastern Tibetan Plateau**, *J. Hydrometeor.*, 24, 105–117. DOI:[10.1175/JHM-D-22-0074.1](https://doi.org/10.1175/JHM-D-22-0074.1).

### Bedrock

It reuires the following corresponding static geographical data: `soil_TPbedrock_data`


Ref.

Yue, S., Yang, K., Lu, H., Zhou, X., Chen, D., & Guo, W. (2021) **Representation of stony surface-atmosphere interactions in WRF reduces cold and wet biases for the Southern Tibetan Plateau**, *Journal of Geophysical Research: Atmospheres*, 126, e2021JD035291. DOI:[10.1029/2021JD035291](https://doi.org/10.1029/2021JD035291).

### Bare Ground Thermal Roughness

```
&noah_mp
    opt_sfc = 3,
```

Ref.

Yang, K., Koike, T., Fujii, H., Tamagawa, K., and Hirose, N. (2010) **Improvement of surface flux parametrizations with a turbulence-related length**, *Quarterly Journal of the Royal Meteorological Society*, 128(584), 2073-2087.

Zhou, X., Yang, K., Jiang, Y., Sun, J., Chen, Y., Li, X., et al. (2022) **The influence of bare ground thermal roughness length parameterization on the simulation of near-surface air and skin temperatures over the Tibetan Plateau**, *Journal of Geophysical Research: Atmospheres*, 127, e2022JD037245. DOI:[10.1029/2022JD037245](https://doi.org/10.1029/2022JD037245).

### Sss (Shallow Snow-Soil) Albedo Scheme

```
&noah_mp
    opt_alb = 4, ! (different from TPCSM-V2/-original, where 3 is assigned to activate this option)
```

Ref.

Wang, W.,  Yang, K.,  Zhao, L.,  Zheng, Z., and Moore, J. C. (2020) **Characterizing surface albedo of shallow fresh snow and its importance for snow ablation on the interior of the Tibetan Plateau**, *Journal of Hydrometeorology*, 21.

### Terrain-effect on Snow Coverage

```
&noah_mp
    fsno_ter = .true.,
```

Ref.

Zhou, X., Ding, B., Yang, K., Pan, J., Ma, X., Zhao, L., et al. (2023) **Reducing the cold bias of the WRF model over the Tibetan Plateau by implementing a snow coverage-topography relationship and a fresh snow albedo scheme**, *Journal of Advances in Modeling Earth Systems*, 15, e2023MS003626. DOI:[10.1029/2023MS003626](https://doi.org/10.1029/2023MS003626).

### Optimized LAI

```
&noah_mp
    dveg = 8,
```

### IMPED option for frozen soil permeability

```
&noah_mp
    opt_inf = 3,
```

Ref.

Yang, K., Yang, J., Zhaoye, P., Zhang, F., Zhang, G. and Wang, C. (2023) **Optimization and Validation of Soil Frozen‐Thawing Parameterizations in Noah‐MP**, *Journal of Geophysical Research: Atmospheres*, 128(23). DOI:[10.1029/2022jd038217](https://doi.org/10.1029/2022JD038217).

### VirtualFreezePoint instead of ConstFreezePoint

```
&noah_mp
    use_tvfrz = .true.,
```

Ref.

Yang, K., Yang, J., Zhaoye, P., Zhang, F., Zhang, G. and Wang, C. (2023) **Optimization and Validation of Soil Frozen‐Thawing Parameterizations in Noah‐MP**, *Journal of Geophysical Research: Atmospheres*, 128(23). DOI:[10.1029/2022jd038217](https://doi.org/10.1029/2022JD038217).

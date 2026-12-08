# Fire Spread Explorer (Scotland)

**Live site: https://rorymiles.github.io/fire-spread-site/**

Click anywhere in Scotland to select a potential ignition location and see how a fire could spread from it under different weather: today's 5-day
forecast, the worst summer and dormant-season days of recent years, and the worst days of UKCP18 climate projections
for 1981-2000, 2021-2040, 2041-2060 and 2061-2080. Fuel load and fuel type can be changed, and patches of fuel painted on.

Research prototype from the University of Edinburgh (SEPAL project). **The models are unvalidated: the fire behaviour it
calculates is indicative only and can be badly wrong. Use with caution; not for operational, safety or land management decisions.**

## How it works
Surface fire spread is Rothermel (1972) as implemented in the USFS Behave library, with published fuel models only:
the FireInSite UK fuel models and the UK heath model of Minsavage-Davis & Davies (2022) as modified by Belcher et al.
(2025). The fire travels across 50 m cells by minimum travel time. Full method, sources and limits: open the page and
see "Method, sources and limits".

## Data and credits
- **Land cover:** Scotland Habitat and Land Cover Map 2024, EUNIS level 2 (Space Intelligence in partnership with
  NatureScot). Contains NatureScot information licensed under the Open Government Licence v3.0.
- **Terrain:** OS Terrain 50. Contains OS data (c) Crown copyright and database right. Open Government Licence v3.0.
- **Roads, tracks and rivers:** (c) OpenStreetMap contributors, Open Database Licence (Geofabrik extract).
- **Forecast:** the SFDRS daily fire danger forecast (https://rorymiles.github.io/fire-danger-site/), from ECMWF IFS
  open data (CC BY 4.0); hourly cycle from Open-Meteo (CC BY 4.0).
- **Recent years:** ERA5-Land and ERA5, Copernicus Climate Change Service (CC BY 4.0).
- **Climate:** UKCP18 12 km regional projections, RCP8.5, (c) Crown copyright, Met Office, Open Government Licence v3.0.

---
*This repository is published from the build code by `05_publish.py`; every publish replaces its files.*

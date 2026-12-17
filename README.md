# Beneath Britain — Industrial Resources, 1750–2025

An interactive Tableau dashboard on how coal, metals, oil and gas built Britain's economy, and what replaced them as each one ran down.

**[View it live on Tableau Public →](https://public.tableau.com/app/profile/yixuan.huang3119/viz/Britain_in_Transition_test3/03IndustrialResources)**

![Beneath Britain dashboard](https://public.tableau.com/views/Britain_in_Transition_test3/03IndustrialResources.png?:showVizHome=no)

This is my chapter (03 · Industrial Resources) of *Britain in Transition*, a five-chapter group data story built for the MSc Business Analytics programme at Nanyang Technological University. This repository contains only my own chapter.

## The story

**Timeline.** Six milestones frame the story: coal powers the industrial take-off (1750) and peaks at 292 Mt with 1.1 million miners (1913); the coal industry is nationalised (1947); the first North Sea oil comes ashore (1975); domestic energy output peaks (1999); and by 2025, 43% of the energy Britain uses is imported.

**Headline cards.** Five KPIs, each with a mini-chart. Hover over one to trace the same series in the charts below:

| Card | Value |
| --- | --- |
| Coal at its peak | 292 Mt (1913) |
| Coal today | 0.12 Mt (2025), 99.96% below the peak |
| Coal's share of output | 0.1% (2025), down from 83.7% in 1970 |
| Net import dependence | 43.3% of energy used (2025) |
| Eight fields' share | 39.5% of 27.9 Mt UK oil output (2025) |

**I · Industrial foundations: two centuries of extraction**
- **A · The long retreat of coal (1913–2025).** Deep-mined vs opencast output, marked with the General Strike (1926), nationalisation (1947), the miners' strike (1984) and the last deep pit closing (2015).
- **B · Three industrial lives (1750–2012).** Tin, copper and iron ore, each indexed to its own peak = 100. Copper peaked in 1856, tin in 1871 and iron ore in 1942.

**II · The fuel transition: scale, mix and dependence since 1970**
- **C · From coalfield to oilfield, and down again.** A stream graph of domestic energy production by fuel; total output peaks at 298 Mtoe in 1999.
- **D · From one dominant fuel to a three-way split.** Waffle charts for 1970 vs 2025 (each square = 1% of production): coal 83.7% → 0.1%; oil 36.1%, gas 30.2%, nuclear & other 33.6% in 2025.
- **E · From exporter back to importer.** Net imports as a share of energy used; Britain was a net exporter every year from 1981 to 2003.

**III · Resource geography: where Britain's oil comes from today**
- **F · Britain's offshore frontier.** A map of 194 producing oil fields, with circle area = 2025 output.
- **G · Eight fields, two-fifths of the oil.** The top eight fields (led by Schiehallion, Clair Ridge and Mariner) produce 39.5% of UK oil; the other 186 produce the remaining 60.5%.

**Interactions:** hover over a headline card or its mini-chart to highlight it below; click a fuel or an oil field to link the views; click a bar in G to find that field on the map.

## Repository contents

```
Beneath_Britain.twbx      packaged Tableau workbook (data extract included, opens on its own)
data/                     the prepared datasets behind the charts
  02_coal_annual_1913_2025.csv
  03_historical_metals_index_1750_2012.csv
  04_domestic_energy_production_1970_2025.csv
  05_energy_net_import_dependency_1970_2025.csv
  07_leading_oil_fields_2025.csv
  08_energy_share_comparison_1970_2025.csv
  NSTA_oil_field_2025.csv
  NSTA_monthly_2025.csv
  atlas_geometry.csv      combined chart geometry used by the workbook
images/header_banner.png  dashboard header image
```

To open the workbook, use Tableau Desktop or the free Tableau Public app. It was built in Tableau 2026.2.

## Data sources

- UK Department for Energy Security and Net Zero (DESNZ): historical coal data, and *Digest of UK Energy Statistics (DUKES) 2026*, tables 1.1.2–1.1.3
- Clio Infra (2015): historical mining output for tin, copper and iron ore
- North Sea Transition Authority (NSTA): PPRS field production data, 2025
- Natural Earth: map boundaries

Chart scopes and time windows differ between sources; see the notes on the dashboard.

## Image credits

Header photos (tinted): *Pleasley Colliery headstocks* by Enchufla Con Clave, CC BY-SA 4.0; *North Sea oil rig* by Gary Bembridge, CC BY 2.0. Both via Wikimedia Commons.

## Author

Huang Yixuan (Lance)

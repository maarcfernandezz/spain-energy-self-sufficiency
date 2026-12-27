# Energy self-sufficiency of Spanish regions

How much of its own electricity demand does each Spanish autonomous community generate?
This project builds a monthly **self-sufficiency index** (generation / demand) for 2023–2024 from
Red Eléctrica (REE) data. It maps the index, breaks down renewable generation by technology, and
includes an interactive **Shiny** app to explore it.

*University project (Data Science degree, UPV · Proyecto II, 2025) — team work.*

## Key findings (mean monthly index, 2023–2024)

| Region | Index | Reading |
|---|---|---|
| Extremadura | 6.37 | Generates ~6× its demand, a large net exporter (nuclear + solar) |
| Castilla-La Mancha | 2.50 | Net exporter |
| Aragón | 2.23 | Net exporter (wind + solar) |
| Castilla y León | 1.99 | Net exporter |
| … | | |
| País Vasco | 0.36 | Strongly import-dependent |
| Cantabria | 0.21 | Strongly import-dependent |
| Madrid | 0.04 | Generates about 4% of what it consumes |

An index above 1 means the region produces more electricity than it consumes.

![Pumped-storage consumption by region](docs/figures/facets_bombeo.png)

## What is in the analysis

- Data quality checks: missing values by variable and region
- Self-sufficiency index by region and over time
- Choropleth map of Spain (GADM boundaries via `geodata` + `sf`)
- Renewable generation by technology: wind, solar PV, solar thermal, hydro and other renewables
- Storage: pumped hydro and battery charging
- Shiny app: renewable self-sufficiency by technology and year, on a map

## Run it

```r
install.packages(c("tidyverse", "sf", "geodata", "viridis", "lubridate", "shiny", "rmarkdown"))
rmarkdown::render("analysis.Rmd")
```

## Data

Monthly generation and balance by autonomous community, 2023–2024, from Red Eléctrica de España (REData).
`data/` contains the cleaned, merged CSVs (`variable, comunidad, fecha, valor`).

## Stack

R · tidyverse · ggplot2 · sf · geodata · Shiny · R Markdown

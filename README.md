# Has urban clover evolved? A common-garden experiment

*Study system: Evolution.*

**Provenance.** Simulated dataset built for BIOL 343 (Fall 2026), modelled on published studies of common-garden tests of adaptive evolution in urban populations of white clover (*Trifolium repens*). The values are not real measurements. Cite it in your report and presentation as: Colautti, R. I. (2026). *Simulated clover common garden dataset for the BIOL 343 Final Project.* Queen's University.

## The study

To test whether city life has caused genetic change in white clover, researchers collected seeds from six urban and six rural populations. Seeds from four mother plants (maternal families) per population were grown, three seedlings per family, in a common greenhouse on four benches, so that differences among plants reflect genetics rather than the environment where the seeds were collected. Each plant was tested for HCN production, and the length of its longest stolon (creeping stem) was measured every two weeks for twelve weeks. Each population's distance from the city centre and mean January temperature were also recorded. One week's measurements were taken by a volunteer with a different ruler.

## Files

`data/stolon_growth.csv` — one row per plant per measurement.

| Column | Meaning |
|---|---|
| `plant_id` | unique plant identifier (links to `plants.csv`) |
| `week` | weeks since transplanting |
| `stolon_cm` | length of the longest stolon (cm) |

`data/plants.csv` — one row per plant.

| Column | Meaning |
|---|---|
| `plant_id` | unique plant identifier |
| `family` | maternal family (seeds from the same mother plant) |
| `population` | source population (links to `populations.csv`) |
| `bench` | greenhouse bench |
| `cyanotype` | `HCN+` or `HCN-` |

`data/populations.csv` — one row per population.

| Column | Meaning |
|---|---|
| `population` | population code |
| `origin` | `urban` or `rural` |
| `dist_city_centre_km` | distance of the source population from the city centre (km) |
| `jan_mean_temp_C` | mean January air temperature at the source population (°C) |

## Questions

Explore the data, then design and run the analyses you need to answer these two questions. Justify every choice you make: how you cleaned and combined the files, which model you fitted and why, and how you checked it.

1. Have urban populations of white clover evolved different growth from rural populations?
2. Is there a growth cost of producing HCN?

## Background reading

See `READING.md` (one paper about this study system).

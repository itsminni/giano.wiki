# Giano

Giano reconstructs missing hourly observations in weather station records. It uses the station’s surrounding history, neighbouring stations and external weather fields. Each reconstructed series retains the original readings and records the method used for each estimate.

## Try Giano on three Swiss stations

With Git and uv installed, run the following commands in a terminal. Python 3.11 is the reference environment. The checkout includes the model weights and the example data. [Install uv](https://docs.astral.sh/uv/getting-started/installation/)

```sh
git clone https://github.com/itsminni/giano.git
cd giano
git checkout eb95a02
uv sync --locked --python 3.11
uv run --locked giano --input examples/noaa-2024/observations.csv --stations examples/noaa-2024/stations.csv --start 2024-03-01 --end-exclusive 2024-04-01 --local-context --station-reference --variables temperature --output runs/march.nc
```

The March output contains 1,803 measured temperatures and 429 estimates. Open the NetCDF and compare `temperature`, `temperature_filled` and `temperature_method` to see which hours were reconstructed. Choose a fresh output filename when repeating the command.

## Work with the model and the data

| What do you want to do? | Guide |
|---|---|
| Prepare a station network, choose units or understand why a value stayed missing | [Station data and reconstruction output](Input-and-output) |
| Understand how Giano combines station history, other instruments and external weather | [Model architecture](Giano-Architecture) |
| Explore the data in notebooks, train the ensemble and run it on real gaps | [Training and reproduction](Training-and-reproduction) |
| Compare Giano with a baseline and interpret the Trentino, Swiss and German results | [Evaluation and results](Model-and-evidence) |
| Measure how repaired histories affect a weather forecast | [Ridge forecast study](Downstream-Utility) |

## Results at a glance

With both station options enabled, Giano reconstructed missing temperatures in the historical Trentino evaluation with a mean absolute error of **1.894 °C** and station pressure with **4.358 hPa**. The same-hour figures for Giano 1.0 were 4.680 °C and 5.987 hPa.

In the eight-station Swiss study, Giano had lower average error than calibrated neighbours at every station for temperature, wind speed and direction during 7- and 30-day gaps. On six-hour gaps, interpolation gave lower error for temperature and wind speed. [All variables, controls and transfer results](Model-and-evidence)

The four notebooks use samples included with the repository. The full Trentino training and evaluation use the original observations and external weather fields. [Notebooks](https://github.com/itsminni/giano/tree/eb95a02450eb15a2bc57a3efde4be15e36edafab/notebooks) · [Meteotrentino dataset on Google Drive](https://drive.google.com/drive/folders/1DPsYf6dVRtCqxE3mDYAx4evTj0WASXK7?usp=sharing)

Giano began at FBK’s WebValley 2025 and reached the finals of the [Premio G.F. Marilli 2026](https://projects.hackersgen.com/progetti/2026). [WebValley challenge](https://webvalley.fbk.eu/challenge/) · [Final presentation](https://www.youtube.com/live/A7KIoiKSjnU)

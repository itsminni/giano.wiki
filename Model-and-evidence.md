# How accurate are the reconstructions?

## Historical evaluation in Trentino

We hid measurements at 16 Meteotrentino stations starting in March and September 2020. Gaps lasted 1 hour, 6 hours, 7 days, 30 days or 90 days. Each gap was replayed with neighbours reporting, external weather alone or no contemporary inputs. We compared estimates with hidden observations that passed the original quality check. The 480 outages include repeated station-hours across scenarios. Training used 2009–2010 and checkpoint selection used 2011. The project had examined the 2020 dates before developing the station-reference rules.

### Comparison with the first release on the same missing hours

| Hourly reconstruction MAE | Paired values | Interpolation | BiLSTM (WebValley 2025) | Giano 1.0 | Giano, station options off | Giano, both station options |
|---|---:|---:|---:|---:|---:|---:|
| Temperature, °C | 254,688 | 4.780 | 4.699 | 4.680 | 2.163 | 1.894 |
| Humidity, percentage points | 191,733 | 18.854 | 18.726 | 18.550 | 13.085 | 12.573 |
| Station pressure, hPa | 199,716 | 6.034 | 6.044 | 5.987 | 9.815 | 4.358 |
| Hourly precipitation, mm | 253,830 | 0.193 | 0.192 | 0.190 | 0.112 | 0.112 |

The BiLSTM column uses the `fair` benchmark variant of the WebValley 2025 prototype, retrained with the same input features as Giano 1.0. Long outages contribute more hours to the average. Giano beat 1.0 in 9 of 24 comparisons for one- or six-hour gaps and 32 of 36 for gaps of 7–90 days. The four long-gap losses occurred without contemporary inputs. Giano 1.0 used its neural prediction on 9.25% of paired hours and interpolation elsewhere. Wind had no common targets. [Paired scores](https://github.com/itsminni/giano/blob/eb95a02450eb15a2bc57a3efde4be15e36edafab/examples/trentino/release-comparison.csv) · [Scores by gap length and input regime](https://github.com/itsminni/giano/blob/eb95a02450eb15a2bc57a3efde4be15e36edafab/examples/trentino/station-context-scores.csv)

## Using local observations during reconstruction

The last column uses `--local-context --station-reference`. At T0153, these options reduced pressure MAE from 138.642 to 6.776 hPa without contemporary inputs. Across all stations in that regime, Giano scored 6.756 hPa versus 6.044 hPa for Giano 1.0. Filtering flagged humidity readings also reduced MAE at T0153 from 71.30 to 10.94 percentage points in the September 90-day outage with external weather alone. [Filling rules](Input-and-output) · [Station-level checks](https://github.com/itsminni/giano/blob/eb95a02450eb15a2bc57a3efde4be15e36edafab/examples/trentino/README.md)

We retained the published ensemble after a six-output retraining trial improved pressure and wind on the 2011 development cohort but worsened temperature, humidity and rain. On the Swiss check, its seven-day wind direction MAE rose from 66.70° to 79.62°.

### Swiss stations

Across eight Swiss stations in 2023–2024, Giano with local context had lower mean absolute error than offset-calibrated neighbours at every station for all three variables in both 7-day and 30-day outages. The table pools the paired hours from the 30-day outages. All three target variables were hidden together and the surrounding stations kept reporting.

| Variable | Giano | Calibrated neighbours | Temporal interpolation |
|---|---:|---:|---:|
| Temperature (°C) | 1.013 | 1.855 | 3.931 |
| Wind speed (m/s) | 1.062 | 1.301 | 1.599 |
| Wind direction (°) | 47.95 | 61.55 | 83.50 |

Six-hour gaps use the existing short-gap method. Interpolation scored better on wind speed (0.697 vs 1.606 m/s) and temperature (0.594 vs 0.668 °C), and tied Giano on wind direction (43.76°). The stations share eight outage start dates in a single region. [Study and reproduction](https://github.com/itsminni/giano/blob/eb95a02450eb15a2bc57a3efde4be15e36edafab/examples/swiss/README.md) · [Scores by station and duration](https://github.com/itsminni/giano/blob/eb95a02450eb15a2bc57a3efde4be15e36edafab/examples/swiss/station-context-scores.csv)

### External replication in Germany

At 16 stations around Hamburg and Munich, we hid observations on four seasonal dates in each of 2024 and 2025. With neighbours reporting, local context reduced error for temperature, humidity and pressure at all five tested durations in both regions and both years. During 30-day gaps it scored 0.792 °C, 5.364 percentage points and 0.566 hPa respectively. When all stations went silent for 30 days, the two modes returned the same estimates. [German study and data](https://github.com/itsminni/giano/blob/eb95a02450eb15a2bc57a3efde4be15e36edafab/examples/dwd/README.md) · [Scores by region and duration](https://github.com/itsminni/giano/blob/eb95a02450eb15a2bc57a3efde4be15e36edafab/examples/dwd/scores.csv)

### Final release test on 2026 observations

With the release frozen, we tested 432 outages across the same 16 German stations in a later year. With neighbours reporting, Giano beat interpolation for all six variables in 7-, 30- and 90-day outages. At 30 days, calibrated neighbours scored better on pressure and precipitation. In 30-day network-wide blackouts, interpolation scored better on wind and Giano underestimated precipitation volume. [Protocol, source receipts and full results](https://github.com/itsminni/giano/blob/eb95a02450eb15a2bc57a3efde4be15e36edafab/examples/dwd/README.md#final-release-test-on-2026-observations)

### When only one instrument fails

Giano masks all measurements from the target station during its outage. In the German study, exposing the other instruments at that station improved temperature but increased pooled humidity and pressure error. [Single-sensor evaluation](https://github.com/itsminni/giano/blob/eb95a02450eb15a2bc57a3efde4be15e36edafab/examples/dwd/README.md)

## Evaluating another network

Hide observed intervals that resemble the gaps you need to fill. Compare Giano, temporal interpolation and a neighbouring-station estimate on identical station-hours. Report error in the variable’s physical unit alongside the number of finite estimates. Measure wind direction by the shortest angular distance, so 359° and 1° differ by 2°.

To reproduce the Trentino results, use the original Drive data and run:

```sh
uv run --locked giano-evaluate --data data --local-context --station-reference --output runs/station-context
```

Omit the two station options to reproduce the ensemble with station options off. For the paired first-release comparison, export those predictions with `--save-predictions` and run `examples/trentino/compare_legacy.py` in the first-release environment. The 2011 and 2012 monthly checks for pressure and wind can be reproduced with `examples/trentino/evaluate_station_reference.py`. [Training and reproduction](Training-and-reproduction) · [Ridge forecast study](Downstream-Utility)

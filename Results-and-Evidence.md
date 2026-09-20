# Reconstruction results · Risultati di ricostruzione

[English](#english) · [Italiano](#italiano)

## English

### Summary

Validation on Meteotrentino: six variables, 13 gap patterns and five training
seeds (42–46). The table reports mean MAE across cases and seeds, in physical
units. Lower is better. [Evaluation protocol](Evaluation-Protocol#english).

| Variable | Giano | Fair BiLSTM | Legacy-style BiLSTM | Interpolation |
|---|---:|---:|---:|---:|
| Temperature (°C) | 0.68637 | 0.80757 | 1.00521 | 1.64003 |
| Humidity (%) | 4.40427 | 5.08388 | 6.97021 | 7.62291 |
| Pressure (hPa) | 0.38002 | 0.64807 | 1.17110 | 0.77195 |
| Precipitation (mm) | 0.13531 | 0.11793 | 0.15266 | 0.16837 |
| Wind speed (m/s) | 0.76806 | 0.76864 | 0.80724 | 0.82457 |
| Wind direction (°) | 41.18756 | 40.83235 | 42.23429 | 41.19027 |

Giano leads on temperature, humidity and pressure. Fair BiLSTM has the lowest
precipitation MAE. Wind speed is nearly tied and direction favours fair BiLSTM.

### Longer gaps and rain events

On consecutive 24-hour gaps, Giano reduces MAE relative to fair BiLSTM by
20.4% for temperature, 22.2% for humidity and 48.3% for pressure. For these
variables, the advantage grows between 6 and 24 hours.

Rain tells a different story depending on the metric. On 12-hour blocks,
Giano's event F1 is 0.684 versus 0.566 for fair BiLSTM, despite its higher
pointwise MAE.

### Full results

Notebook 02 reads `artifacts/evaluation/corrected_v2_release/`.
The summary is `analysis/validation_summary.json`. Detailed files contain
scores by station, window and gap type.

See also [forecast utility](Downstream-Utility#english) and the
[external-data test](Portability-to-New-Datasets#english).

## Italiano

### Sintesi

Validazione su Meteotrentino: sei variabili, 13 tipi di lacuna e cinque seed
di training (42–46). La tabella riporta il MAE medio su casi e seed, nelle unità
fisiche. Valori più bassi sono migliori.
[Protocollo di valutazione](Evaluation-Protocol#italiano).

| Variabile | Giano | BiLSTM fair | BiLSTM legacy-style | Interpolazione |
|---|---:|---:|---:|---:|
| Temperatura (°C) | 0.68637 | 0.80757 | 1.00521 | 1.64003 |
| Umidità (%) | 4.40427 | 5.08388 | 6.97021 | 7.62291 |
| Pressione (hPa) | 0.38002 | 0.64807 | 1.17110 | 0.77195 |
| Precipitazione (mm) | 0.13531 | 0.11793 | 0.15266 | 0.16837 |
| Velocità del vento (m/s) | 0.76806 | 0.76864 | 0.80724 | 0.82457 |
| Direzione del vento (°) | 41.18756 | 40.83235 | 42.23429 | 41.19027 |

Giano prevale su temperatura, umidità e pressione. La BiLSTM fair ha il MAE
più basso sulla precipitazione. La velocità del vento è quasi alla pari e la
direzione favorisce la BiLSTM fair.

### Lacune lunghe ed eventi di pioggia

Sulle lacune consecutive di 24 ore, Giano riduce il MAE rispetto alla BiLSTM fair
del 20.4% per la temperatura, del 22.2% per l'umidità e del 48.3% per la pressione.
Per queste variabili il vantaggio cresce fra 6 e 24 ore.

Per la pioggia il quadro cambia con la metrica. Sui blocchi di 12 ore,
l'F1 degli eventi di Giano è 0.684 contro 0.566 della BiLSTM fair, pur con
un MAE puntuale maggiore.

### Risultati completi

Il notebook 02 legge `artifacts/evaluation/corrected_v2_release/`.
Il riepilogo è `analysis/validation_summary.json`; i file dettagliati
contengono risultati per stazione, finestra e tipo di lacuna.

Vedere anche l'[utilità previsiva](Downstream-Utility#italiano) e la
[prova su dati esterni](Portability-to-New-Datasets#italiano).

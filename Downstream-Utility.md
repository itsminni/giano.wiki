# Forecast utility · Tool per le previsioni

[English](#english) · [Italiano](#italiano)

## English

Does reconstructing a weather history improve subsequent forecasts?
We compare the same Ridge forecaster with five inputs: complete history,
damaged history filled with the median of visible values, interpolation,
fair BiLSTM reconstruction and Giano reconstruction.

Ridge is fitted on complete training histories and stays fixed across methods:
only its input changes. It uses 72-hour histories, standardised lags and calendar
features (`alpha=1`) to predict 1, 6, 12 and 24 hours ahead.

### Experimental setup

- **Time split:** first 70% for training, final 15% for evaluation.
- **Sampling:** first 200 eligible forecast origins on a 24-hour grid,
  five paired seeds (42–46).
- **Gaps:** 30% random points, a 12-hour internal block, the final 12 hours,
  or a block sampled from training gaps, capped at their 95th percentile.

Methods share origins, masks and targets. Station and auxiliary inputs stop
at the forecast origin. Giano can use both sides of a gap within that past
window.

One station per variable is selected by complete test-window availability among
stations with enough training windows. Wind speed has no eligible station.
Each evaluated variable yields 80,000 records across seeds, masks, methods
and horizons.

### Overall results

Forecast MAE, averaged equally over seeds, masks and horizons. Units follow
the variable; direction uses circular error.

| Variable / station | Complete | Damaged | Interpolation | Fair BiLSTM | Giano |
|---|---:|---:|---:|---:|---:|
| Temperature (°C), T0088 | 1.12297 | 1.40292 | 1.34550 | 1.23191 | 1.18196 |
| Humidity (%), T0118 | 9.74674 | 11.92198 | 11.65386 | 10.29683 | 9.88585 |
| Pressure (hPa), T0103 | 1.28077 | 2.62593 | 1.69306 | 1.72031 | 1.43585 |
| Precipitation (mm), T0094 | 0.30062 | 0.29154 | 0.30179 | 0.29184 | 0.29639 |
| Wind direction (°), T0442 | 28.78987 | 29.23548 | 28.94213 | 38.74842 | 28.99114 |

Giano reduces MAE against damaged histories by **15.7% for temperature,
17.1% for humidity and 45.3% for pressure**, also beating interpolation and
fair BiLSTM on these overall averages.

Rain favours median filling and fair BiLSTM.

### Where the benefit comes from

For temperature, hiding the final 12 hours gives Giano a **32.1% MAE reduction
against median filling and 16.6% against fair BiLSTM**. Scores for station
T0088 by forecast horizon (°C):

| Forecast horizon | Damaged | Interpolation | Fair BiLSTM | Giano |
|---|---:|---:|---:|---:|
| +1 h | 1.675 | 2.252 | 1.482 | 0.951 |
| +6 h | 1.768 | 1.784 | 1.578 | 1.305 |
| +12 h | 2.139 | 1.641 | 1.425 | 1.377 |
| +24 h | 1.966 | 1.895 | 1.655 | 1.489 |

Fair BiLSTM instead has lower average temperature MAE on random-point and
internal-block gaps. Giano's overall advantage is driven mainly by terminal gaps.

Terminal-gap improvements over damaged histories also reach **29.9% for
humidity and 53.4% for pressure**. Pressure improves by **62.3%** under
random-point masking.

### Reproduction

```bash
uv run --locked giano-evaluate-downstream --config config.yaml --data-dir data/2-processed-v2 --variables temperature --imputeformer-checkpoint-dir checkpoints/corrected_v2_spectral/imputeformer --bilstm-checkpoint-dir checkpoints/corrected_v2/bilstm --seeds 42 43 44 45 46 --cases point:0.3 block:12 terminal:12 empirical:0.95 --max-origins 200 --output artifacts/evaluation/my-downstream/temperature.json
```

Change the variable and output filename for another run.
In `artifacts/evaluation/corrected_v2_downstream_v2/`,
`analysis/summary.json` holds overall results and `downstream/<variable>.json`
holds predictions, per-case scores and paired comparisons.
Notebook 03 explores these results by horizon and gap pattern.

## Italiano

Ricostruire uno storico meteo migliora le previsioni successive?
Confrontiamo lo stesso previsore Ridge con cinque input: storico completo,
storico danneggiato riempito con la mediana dei valori visibili, interpolazione,
ricostruzione BiLSTM fair e ricostruzione Giano.

Ridge è addestrato su storici completi del training e resta fisso fra i metodi:
cambia solo l'input. Usa storici di 72 ore, valori passati standardizzati e
caratteristiche di calendario (`alpha=1`) per prevedere 1, 6, 12 e 24 ore successive.

### Impostazione dell'esperimento

- **Suddivisione temporale:** primo 70% per il training, ultimo 15% per la valutazione.
- **Campionamento:** primi 200 istanti previsivi idonei su una griglia di 24 ore,
  cinque seed abbinati (42–46).
- **Lacune:** 30% di punti casuali, blocco interno di 12 ore, ultime 12 ore,
  oppure blocco estratto dalle lacune del training, limitato al loro 95° percentile.

I metodi condividono istanti, maschere e valori da prevedere. Gli input delle
stazioni e quelli ausiliari terminano all'istante di previsione. Giano può usare
entrambi i lati di una lacuna dentro quella finestra passata.

Si sceglie una stazione per variabile in base alle finestre complete di test,
fra quelle con sufficienti finestre di training. Per la velocità del vento
nessuna stazione soddisfa il criterio. Ogni variabile valutata produce 80.000
record fra seed, maschere, metodi e orizzonti.

### Risultati complessivi

MAE previsivo, mediato con uguale peso su seed, maschere e orizzonti.
Le unità seguono la variabile; la direzione usa l'errore circolare.

| Variabile / stazione | Completo | Danneggiato | Interpolazione | BiLSTM fair | Giano |
|---|---:|---:|---:|---:|---:|
| Temperatura (°C), T0088 | 1.12297 | 1.40292 | 1.34550 | 1.23191 | 1.18196 |
| Umidità (%), T0118 | 9.74674 | 11.92198 | 11.65386 | 10.29683 | 9.88585 |
| Pressione (hPa), T0103 | 1.28077 | 2.62593 | 1.69306 | 1.72031 | 1.43585 |
| Precipitazione (mm), T0094 | 0.30062 | 0.29154 | 0.30179 | 0.29184 | 0.29639 |
| Direzione del vento (°), T0442 | 28.78987 | 29.23548 | 28.94213 | 38.74842 | 28.99114 |

Giano riduce il MAE rispetto agli storici danneggiati del **15.7% per la
temperatura, del 17.1% per l'umidità e del 45.3% per la pressione**,
superando anche interpolazione e BiLSTM fair su queste medie complessive.

La pioggia favorisce mediana e BiLSTM fair.

### Da dove viene il vantaggio

Per la temperatura, nascondendo le ultime 12 ore, Giano riduce il MAE del
**32.1% rispetto alla mediana e del 16.6% rispetto alla BiLSTM fair**.
Risultati della stazione T0088 per orizzonte previsivo (°C):

| Orizzonte previsivo | Danneggiato | Interpolazione | BiLSTM fair | Giano |
|---|---:|---:|---:|---:|
| +1 h | 1.675 | 2.252 | 1.482 | 0.951 |
| +6 h | 1.768 | 1.784 | 1.578 | 1.305 |
| +12 h | 2.139 | 1.641 | 1.425 | 1.377 |
| +24 h | 1.966 | 1.895 | 1.655 | 1.489 |

La BiLSTM fair ha invece un MAE medio della temperatura inferiore sui punti
casuali e sui blocchi interni. Il vantaggio complessivo di Giano deriva soprattutto dalle lacune terminali.

Sulle lacune terminali, i miglioramenti rispetto agli storici danneggiati
raggiungono anche il **29.9% per l'umidità e il 53.4% per la pressione**.
La pressione migliora del **62.3%** con il mascheramento a punti casuali.

### Riproduzione

```bash
uv run --locked giano-evaluate-downstream --config config.yaml --data-dir data/2-processed-v2 --variables temperature --imputeformer-checkpoint-dir checkpoints/corrected_v2_spectral/imputeformer --bilstm-checkpoint-dir checkpoints/corrected_v2/bilstm --seeds 42 43 44 45 46 --cases point:0.3 block:12 terminal:12 empirical:0.95 --max-origins 200 --output artifacts/evaluation/my-downstream/temperature.json
```

Cambiare variabile e nome dell'output per un'altra esecuzione.
In `artifacts/evaluation/corrected_v2_downstream_v2/`,
`analysis/summary.json` contiene i risultati complessivi e
`downstream/<variable>.json` le previsioni, i risultati per caso e i confronti
abbinati. Il notebook 03 li esplora per orizzonte e tipo di lacuna.

# Evaluation protocol · Protocollo di valutazione

[English](#english) · [Italiano](#italiano)

## English

### What is compared

All methods receive the same hourly data, 72-hour windows and artificially
hidden observations. Error is measured only where the original value is known
and has been hidden for the experiment.

| Method | Recipe |
|---|---|
| Interpolation | Linear interpolation; circular for wind direction |
| BiLSTM legacy-style | One bidirectional layer, 64 hidden units, station/auxiliary inputs, sentinel masking and whole-window MSE |
| BiLSTM fair | Common features and masks, loss on hidden observations |
| Giano | ImputeFormer adaptation with interpolation residual and spectral regularisation |

The legacy-style baseline adapts the original temperature/wind-speed recipe
to the current hourly data. The fair BiLSTM uses the common features and masks.

### Splits and gaps

The aligned station panel is split chronologically 70/15/15 into training,
validation and test, with windows confined to their split. The reported common
comparison uses **validation**, with five independently trained seeds (42–46)
paired with the corresponding masking seeds.

The 13 cases are:

| Mask | Parameters |
|---|---|
| Random points | 10%, 30%, 50% |
| Consecutive block | 3, 6, 12, 24 hours |
| Simultaneous block across stations | 6, 12 hours |
| Terminal block at the end of the window | 6, 12, 24 hours |
| Empirical block | Length drawn from training-set natural gaps, capped at the 95th percentile and window limit |

Input normalisation uses visible observations. Auxiliary availability, station
groups and evaluation masks are shared across methods. Natural gaps remain
without a known target and do not contribute to reconstruction error.

### Metrics

MAE and RMSE are expressed in physical units. Direction uses circular errors.
The main summary averages cases and seeds equally within each variable.
Detailed analyses pair errors by seed, station and window, with hierarchical
bootstrap intervals.

Rain is also evaluated through event F1, volume bias and peak error.
The [forecast experiment](Downstream-Utility#english) asks a separate question:
whether a repaired history helps a fixed forecaster.

### Repeat the common benchmark

Run from the repository root with the release data and checkpoints available:

```bash
uv run --locked giano-benchmark-imputeformer --config config.yaml --data-dir data/2-processed-v2 --checkpoint-dir checkpoints/corrected_v2_spectral/imputeformer --training-seeds 42 43 44 45 46 --split val --max-batches 200 --variables temperature precipitation humidity pressure wind_speed wind_direction --output artifacts/evaluation/my-validation/giano.json
uv run --locked giano-benchmark-bilstm --config config.yaml --data-dir data/2-processed-v2 --checkpoint-dir checkpoints/corrected_v2/bilstm --variants legacy_retrained fair --training-seeds 42 43 44 45 46 --split val --max-batches 200 --variables temperature precipitation humidity pressure wind_speed wind_direction --output artifacts/evaluation/my-validation/bilstm.json
```

`--training-seeds` pairs independent checkpoints and masks;
`--seeds` varies masks for one checkpoint. `--max-batches` limits evaluation size.

[Results](Results-and-Evidence#english) contains the retained comparison.

## Italiano

### Metodi confrontati

Tutti i metodi ricevono gli stessi dati orari, finestre di 72 ore e osservazioni
nascoste artificialmente. L'errore viene misurato solo dove il valore originale
è noto ed è stato nascosto per l'esperimento.

| Metodo | Configurazione |
|---|---|
| Interpolazione | Lineare; circolare per la direzione del vento |
| BiLSTM legacy-style | Uno strato bidirezionale, 64 unità nascoste, input stazione/ausiliari, mascheramento con sentinella e MSE sull'intera finestra |
| BiLSTM fair | Caratteristiche e maschere comuni, loss sulle osservazioni nascoste |
| Giano | Adattamento ImputeFormer con residuo sull'interpolazione e regolarizzazione spettrale |

La baseline legacy-style adatta la ricetta originale per temperatura e velocità
del vento agli attuali dati orari. La BiLSTM fair usa caratteristiche e maschere comuni.

### Suddivisione e lacune

Il pannello delle stazioni allineate viene diviso cronologicamente 70/15/15 in
training, validazione e test; le finestre restano nella propria partizione. Il confronto
comune riportato usa la **validazione**, con cinque seed addestrati
indipendentemente (42–46), abbinati ai corrispondenti seed delle maschere.

I 13 casi sono:

| Maschera | Parametri |
|---|---|
| Punti casuali | 10%, 30%, 50% |
| Blocco consecutivo | 3, 6, 12, 24 ore |
| Blocco simultaneo su più stazioni | 6, 12 ore |
| Blocco terminale alla fine della finestra | 6, 12, 24 ore |
| Blocco empirico | Durata estratta dalle lacune reali del training, limitata al 95° percentile e alla finestra |

La normalizzazione usa le osservazioni visibili. Disponibilità dei dati ausiliari,
gruppi di stazioni e maschere di valutazione sono condivisi. Le lacune reali
non hanno un valore noto e non contribuiscono all'errore di ricostruzione.

### Metriche

MAE e RMSE sono espressi nelle unità fisiche. La direzione usa errori circolari.
Il riepilogo principale assegna lo stesso peso a casi e seed per ogni variabile.
Le analisi dettagliate abbinano gli errori per seed, stazione e finestra,
con intervalli bootstrap gerarchici.

La pioggia viene valutata anche tramite F1 degli eventi, bias del volume ed
errore sui picchi. L'[esperimento previsivo](Downstream-Utility#italiano)
risponde a un'altra domanda: se uno storico ricostruito aiuta un previsore fisso.

### Ripetere il benchmark comune

Dalla radice della repository, con dati e checkpoint della release disponibili:

```bash
uv run --locked giano-benchmark-imputeformer --config config.yaml --data-dir data/2-processed-v2 --checkpoint-dir checkpoints/corrected_v2_spectral/imputeformer --training-seeds 42 43 44 45 46 --split val --max-batches 200 --variables temperature precipitation humidity pressure wind_speed wind_direction --output artifacts/evaluation/my-validation/giano.json
uv run --locked giano-benchmark-bilstm --config config.yaml --data-dir data/2-processed-v2 --checkpoint-dir checkpoints/corrected_v2/bilstm --variants legacy_retrained fair --training-seeds 42 43 44 45 46 --split val --max-batches 200 --variables temperature precipitation humidity pressure wind_speed wind_direction --output artifacts/evaluation/my-validation/bilstm.json
```

`--training-seeds` abbina checkpoint indipendenti e maschere;
`--seeds` varia le maschere per un checkpoint. `--max-batches` limita la valutazione.

La pagina [Risultati](Results-and-Evidence#italiano) riporta il confronto.

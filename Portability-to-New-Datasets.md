# Other datasets · Altri dataset

[English](#english) · [Italiano](#italiano)

## English

Giano accepts hourly or regular sub-hourly CSV observations for its six weather
variables. Import the data, validate them, then use existing weights or train
a new model. The importer runs offline and leaves the source files unchanged.

### Prepare the files

Start from the [example configuration](https://github.com/itsminni/giano/blob/main/examples/datasets/import.yaml).
An observations CSV has one row per station and timestamp:

```csv
station_id,timestamp,air_temperature,relative_humidity
my_station_01,2024-01-01T00:00:00Z,5.0,70
my_station_01,2024-01-01T01:00:00Z,-9999,72
```

A station CSV supplies WGS84 coordinates:

```csv
station_id,latitude,longitude
my_station_01,46.1,9.1
```

Map the columns in `import.yaml`:

```yaml
adapter: csv
dataset_id: my-network
observations: observations.csv
stations: stations.csv
timezone: UTC
cadence_minutes: 60
variables:
  temperature:
    column: air_temperature
    unit: degC
    missing_values: [-9999]
  humidity:
    column: relative_humidity
    unit: '%'
    missing_values: [-9999]
```

Paths are relative to the YAML file. Optional `timestamp_column`,
`station_column` and `delimiter` customise the observations CSV.

### Units, time and missing values

| Variable | Accepted input units |
|---|---|
| Temperature | `degC`, `K`, `degF` |
| Precipitation | `mm`, `m` |
| Humidity | `%`, `fraction` |
| Pressure | `hPa`, `Pa` |
| Wind speed | `m s-1`, `km h-1`, `knots` |
| Wind direction | `degree`, `radian` |

Use ISO 8601 timestamps.

Cadence must divide 60 minutes and timestamps must lie on that grid. Duplicate
station/timestamps are rejected. Missing rows and declared sentinels become NaN.
Quality filtering uses the variable's `quality_column` and
`invalid_quality_values`; blank quality codes are excluded.

For rain, also declare `precipitation_kind: interval_total` and
`timestamp_position: start` or `end`. Each value must cover one sampling
interval. Every expected sample must be valid for an hourly total. Incomplete
hours remain missing. Convert rates or cumulative gauges before import.

Use clockwise direction from true north and the intended physical measurement.
Keep an external exclusion mask for “not applicable” values, such as direction
during calm wind. Inference otherwise treats NaN as a gap to fill.

### Import, reconstruct, train

Choose a destination that does not yet exist:

```bash
uv run --locked giano-dataset import --config examples/datasets/import.yaml --output-dir data/external/my-network/processed
uv run --locked giano-dataset validate --data-dir data/external/my-network/processed
```

Replace the example configuration with your own for real data. The checked-in
example has only four hours: enough to demonstrate import, not 72-hour inference
or training. Output contains `all/*_merged.nc` and `manifest.json`.

With released temperature weights:

```bash
uv run --locked giano-impute --data-dir data/external/my-network/processed --checkpoint-dir checkpoints/corrected_v2_spectral/imputeformer --seed 42 --variables temperature --fallback none --output-dir artifacts/imputed/my-network
```

To evaluate known observations with three mask seeds:

```bash
uv run --locked giano-benchmark-imputeformer --data-dir data/external/my-network/processed --checkpoint-dir checkpoints/corrected_v2_spectral/imputeformer/seed-42 --variables temperature --split val --seeds 42 43 44 --max-batches 200 --output artifacts/evaluation/my-network/benchmark.json
```

To train new weights:

```bash
uv run --locked giano-train-imputeformer --config config.yaml --data-dir data/external/my-network/processed --variables temperature humidity --checkpoint-dir checkpoints/my-network --seeds 42 43 44 --resume
```

Include only variables present in your data. This last command trains from
scratch. `--resume` continues that run.
Histories must be long enough for the chronological splits and windows.

The CSV adapter imports station observations. Memory use grows with the size of
the CSV and the aligned panel. Daily data, grids and additional physical variables
require an adapter to the [data contract](Data-Contract#english).

### External-network test

A test on three Swiss NOAA ISD-Lite stations used seed-42 weights without
retraining or auxiliary inputs. Across 13 validation cases and three mask seeds,
temperature MAE was 0.909 °C versus interpolation's 1.383 °C; wind-speed MAE
was 0.547 versus 0.605 m/s. Direction was essentially unchanged.

`tools/prepare_noaa_isd_lite.py` converts the
[NOAA files](https://www.ncei.noaa.gov/pub/data/noaa/isd-lite/) into CSV and an
import configuration. Use its `--help` for station, year and path options.

## Italiano

Giano accetta osservazioni CSV orarie o suborarie regolari per le sei variabili
meteo supportate. Importare i dati, validarli e poi usare pesi esistenti o
addestrare un nuovo modello.
### Preparare i file

Partire dalla [configurazione di esempio](https://github.com/itsminni/giano/blob/main/examples/datasets/import.yaml).
Il CSV delle osservazioni contiene una riga per stazione e timestamp:

```csv
station_id,timestamp,air_temperature,relative_humidity
my_station_01,2024-01-01T00:00:00Z,5.0,70
my_station_01,2024-01-01T01:00:00Z,-9999,72
```

Un CSV delle stazioni fornisce le coordinate WGS84:

```csv
station_id,latitude,longitude
my_station_01,46.1,9.1
```

Associare le colonne in `import.yaml`:

```yaml
adapter: csv
dataset_id: my-network
observations: observations.csv
stations: stations.csv
timezone: UTC
cadence_minutes: 60
variables:
  temperature:
    column: air_temperature
    unit: degC
    missing_values: [-9999]
  humidity:
    column: relative_humidity
    unit: '%'
    missing_values: [-9999]
```

I percorsi sono relativi al file YAML. Le opzioni `timestamp_column`,
`station_column` e `delimiter` personalizzano il CSV delle osservazioni.
Il CSV delle stazioni mantiene i nomi delle colonne mostrati.

### Unità, orari e valori mancanti

| Variabile | Unità in ingresso accettate |
|---|---|
| Temperatura | `degC`, `K`, `degF` |
| Precipitazione | `mm`, `m` |
| Umidità | `%`, `fraction` |
| Pressione | `hPa`, `Pa` |
| Velocità del vento | `m s-1`, `km h-1`, `knots` |
| Direzione del vento | `degree`, `radian` |

Usare timestamp ISO 8601.

La cadenza deve dividere 60 minuti e i timestamp devono rispettarne la griglia.
Le coppie stazione/timestamp duplicate vengono rifiutate. Righe mancanti e
sentinelle dichiarate diventano NaN. Il filtro di qualità usa `quality_column`
e `invalid_quality_values` della variabile. I codici vuoti vengono esclusi.

Per la pioggia, dichiarare anche `precipitation_kind: interval_total` e
`timestamp_position: start` oppure `end`. Ogni valore deve coprire un intervallo
di campionamento. Per ottenere un totale orario, tutti i campioni attesi devono
essere validi. Le ore incomplete restano mancanti. Convertire prima
dell'importazione tassi o contatori cumulativi.

Usare direzioni in senso orario dal nord geografico e la grandezza fisica corretta.
Conservare una maschera esterna per valori “non applicabili”, come
la direzione in calma di vento, altrimenti l'inferenza tratta NaN come una lacuna.

### Importare, ricostruire, addestrare

Scegliere una destinazione che non esiste ancora:

```bash
uv run --locked giano-dataset import --config examples/datasets/import.yaml --output-dir data/external/my-network/processed
uv run --locked giano-dataset validate --data-dir data/external/my-network/processed
```

Sostituire la configurazione di esempio con la propria per i dati reali.
L'esempio incluso dura solo quattro ore: dimostra l'importazione, ma non basta
per inferenza o training su 72 ore. L'output contiene `all/*_merged.nc` e
`manifest.json`.

Con i pesi della temperatura della release:

```bash
uv run --locked giano-impute --data-dir data/external/my-network/processed --checkpoint-dir checkpoints/corrected_v2_spectral/imputeformer --seed 42 --variables temperature --fallback none --output-dir artifacts/imputed/my-network
```

Per valutare osservazioni note con tre seed delle maschere:

```bash
uv run --locked giano-benchmark-imputeformer --data-dir data/external/my-network/processed --checkpoint-dir checkpoints/corrected_v2_spectral/imputeformer/seed-42 --variables temperature --split val --seeds 42 43 44 --max-batches 200 --output artifacts/evaluation/my-network/benchmark.json
```

Per addestrare nuovi pesi:

```bash
uv run --locked giano-train-imputeformer --config config.yaml --data-dir data/external/my-network/processed --variables temperature humidity --checkpoint-dir checkpoints/my-network --seeds 42 43 44 --resume
```

Includere solo variabili presenti nei dati. L'ultimo comando addestra da zero.
`--resume` riprende quel training.
Gli storici devono essere sufficienti per le partizioni cronologiche e le finestre.

L'adattatore CSV importa le osservazioni delle stazioni. La memoria occupata
cresce con il CSV e il pannello allineato. Dati giornalieri, griglie e nuove variabili
fisiche richiedono un adattatore al [formato dei dati](Data-Contract#italiano).

### Prova su una rete esterna

Una prova su tre stazioni svizzere NOAA ISD-Lite ha usato i pesi del seed 42,
senza riaddestramento né dati ausiliari. Su 13 casi di validazione e tre seed
delle maschere, il MAE della temperatura è stato 0.909 °C contro 1.383 °C
dell'interpolazione. Quello della velocità del vento 0.547 contro 0.605 m/s.
La direzione è rimasta sostanzialmente invariata.

`tools/prepare_noaa_isd_lite.py` converte i
[file NOAA](https://www.ncei.noaa.gov/pub/data/noaa/isd-lite/) in CSV e in una
configurazione di importazione. Consultare `--help` per stazioni, anno e percorsi.

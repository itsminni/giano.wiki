# Data format · Formato dei dati

[English](#english) · [Italiano](#italiano)

## English

### Processed files

Giano reads one NetCDF file per station and variable:

```text
data/2-processed-v2/<group>/<station>_<variable>_merged.nc
```

Each file contains an increasing, unique hourly `time` coordinate,
`value(time)` observations, and finite `station_latitude` and
`station_longitude` coordinates or attributes. Missing observations are NaN.
Optional fields include `quality(time)`, an aligned auxiliary series,
or `wind_u(time)` and `wind_v(time)` for derived wind.

| Variable | Stored unit |
|---|---|
| `temperature` | °C |
| `precipitation` | mm per hour |
| `humidity` | % |
| `pressure` | hPa |
| `wind_speed` | m/s |
| `wind_direction` | Degrees, clockwise from true north |

The loader pools storage groups and aligns stations on a common hourly axis.
That axis is split chronologically into 70% training, 15% validation and 15%
test. Folder names do not determine the model's split. Windows stay inside
their temporal partition.

### Hourly preprocessing

Invalid raw values and missing quality codes are removed before aggregation.
Temperature, humidity, pressure and wind speed use the mean of valid samples.
Wind direction uses a circular mean, an undefined resultant becomes missing.
Rain uses a sum. Invalid partial totals are not accepted and empty hours remain
missing, not zero.

For the original Meteotrentino data, quality codes 151 and 255 mark missing
values. `sample_count`, `valid_sample_count` and `valid_sample_fraction`
describe received samples. Physical ranges are checked before and after aggregation.

The release data are in `data/2-processed-v2/`. Their model coordinates come
from reanalysis-grid proxies. The website map uses a separate station
catalog.

### Auxiliary data and masks

ERA5-Land supplies auxiliary information where available. Missing auxiliary
data are represented by an availability mask.
The model normalises its inputs using visible observations in the window.
Missing values are then represented by neutral values together with explicit masks.

Wind direction uses circular interpolation and angular errors: 359° and 1°
are two degrees apart. These conventions also apply when averaging overlapping
reconstructions.

For another provider, use the [CSV importer](Portability-to-New-Datasets#english),
which converts units and timestamps to this contract. Validate an existing
processed directory with:

```bash
uv run --locked giano-dataset validate --data-dir data/2-processed-v2
```

## Italiano

### File elaborati

Giano legge un file NetCDF per stazione e variabile:

```text
data/2-processed-v2/<group>/<station>_<variable>_merged.nc
```

Ogni file contiene una coordinata oraria `time` crescente e senza duplicati,
le osservazioni `value(time)` e coordinate o attributi finiti
`station_latitude` e `station_longitude`. Le osservazioni mancanti sono NaN.
I campi opzionali comprendono `quality(time)`, una serie ausiliaria allineata,
oppure `wind_u(time)` e `wind_v(time)` per derivare il vento.

| Variabile | Unità memorizzata |
|---|---|
| `temperature` | °C |
| `precipitation` | mm per ora |
| `humidity` | % |
| `pressure` | hPa |
| `wind_speed` | m/s |
| `wind_direction` | Gradi, in senso orario dal nord geografico |

Il caricamento riunisce i gruppi di file e allinea le stazioni su un asse orario
comune, diviso cronologicamente in 70% training, 15% validazione e 15% test.
I nomi delle cartelle non determinano questa suddivisione. Le finestre restano
nella propria partizione temporale.

### Preparazione oraria

Valori grezzi non validi e codici di dato mancante vengono rimossi prima
dell'aggregazione. Temperatura, umidità, pressione e velocità del vento usano
la media dei campioni validi. La direzione usa la media circolare, una risultante
indefinita diventa mancante. La pioggia usa la somma. Totali parziali con campioni
invalidi non vengono accettati e le ore vuote restano mancanti, non diventano zero.

Nei dati Meteotrentino originali, i codici di qualità 151 e 255 indicano valori
mancanti. `sample_count`, `valid_sample_count` e `valid_sample_fraction`
descrivono i campioni ricevuti.
I limiti fisici vengono verificati prima e dopo l'aggregazione.

I dati della release si trovano in `data/2-processed-v2/`. Le coordinate usate
dal modello provengono dai punti della griglia di rianalisi. La mappa del sito
usa un catalogo separato.

### Dati ausiliari e maschere

ERA5-Land fornisce informazioni ausiliarie dove disponibili. La loro assenza
è indicata da una maschera di disponibilità.
Il modello normalizza gli input usando le osservazioni visibili nella finestra.
I valori mancanti vengono poi rappresentati da valori neutri e maschere esplicite.

La direzione del vento usa interpolazione circolare ed errori angolari:
359° e 1° distano due gradi. La stessa convenzione vale nella media delle
ricostruzioni sovrapposte.

Per un altro fornitore, usare l'[importatore CSV](Portability-to-New-Datasets#italiano),
che converte unità e orari in questo formato. Per validare una cartella elaborata:

```bash
uv run --locked giano-dataset validate --data-dir data/2-processed-v2
```

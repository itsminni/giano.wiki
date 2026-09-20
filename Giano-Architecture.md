# Model and code · Modello e codice

[English](#english) · [Italiano](#italiano)

## English

### From interpolation to reconstruction

Giano adapts [ImputeFormer](https://arxiv.org/abs/2312.01728) to weather-station
networks. It predicts a correction to temporal interpolation:

```text
prediction = interpolation + gated learned residual
```

The residual acts on missing runs of at least five hours. Shorter gaps keep
interpolation; visible observations remain unchanged. A `tanh` bound limits
the residual to 3 normalised units. Its output layer starts at zero, so an
untrained model initially behaves like interpolation.

The default architecture has 170,849 trainable parameters. Separate weights
cover the six variables.

### Inputs and attention

A sample contains 72 hourly steps and up to 24 stations. Its tensor has shape
`[batch, time, stations, features]`, with 12 features:

- Normalised observation, interpolation baseline and auxiliary value.
- Three availability flags for those signals.
- Sine/cosine encodings of hour of day and annual phase.
- Sine/cosine of the wind-direction baseline.

Coordinates are supplied separately. Fourier features of latitude and longitude
replace fixed station-ID embeddings, allowing the same architecture to accept
new station identifiers.

Two alternating attention blocks model time and space. Projected temporal
attention compresses each station's time axis through learned latent tokens.
Embedded spatial attention exchanges information among stations using their
coordinate representations. Padding masks exclude unused station slots.

The main adaptations to ImputeFormer are meteorological features, coordinate
embeddings, explicit availability masks, the interpolation residual and
variable-specific training. The [external-data guide](Portability-to-New-Datasets#english)
covers application to another network.

### Training objective

The objective combines MAE on artificially hidden observations, a penalty on
the corresponding residuals and a temporal spectral regulariser. Both penalty
weights are 0.001 in the release configuration.

The spectral term applies a Fourier transform along time for each station,
using visible observations and predictions in missing positions. It excludes
padded stations and does not use hidden targets. Wind direction is represented
through sine and cosine. This is a temporal prior, not the original paper's
two-dimensional low-rank objective.

### Code map

| Location | Responsibility |
|---|---|
| `src/giano/model/` | Giano network, training and ONNX export |
| `src/giano/baselines/` | BiLSTM variants and training |
| `src/giano/data_processing/` | Import, preprocessing and validation |
| `src/giano/spatiotemporal_dataset.py` | Panels, windows, features and masks |
| `src/giano/impute.py` | Natural-gap reconstruction and NetCDF output |
| `src/giano/prediction.py` | Shared physical decoding and output rules |
| `src/giano/downstream/` | NumPy Ridge forecaster |
| `src/giano/evaluation/` | Reconstruction and forecasting experiments |
| `notebooks/` | Data exploration and result visualisation |
| `tools/` | Data preparation, exports and release checks |
| `website/giano-weather-vision/` | React website |
| `tests/` | Tests grouped by component |

Python, PyTorch, NumPy, pandas and xarray handle the model and data.
The website uses React, TypeScript and TanStack Start. ONNX is an optional
neural-core export. Preprocessing and reconstruction still require their
surrounding pipeline.

## Italiano

### Dall'interpolazione alla ricostruzione

Giano adatta [ImputeFormer](https://arxiv.org/abs/2312.01728) alle reti di stazioni
meteo. Predice una correzione dell'interpolazione temporale:

```text
previsione = interpolazione + residuo appreso attivato dalla soglia
```

Il residuo interviene sulle lacune di almeno cinque ore consecutive. Le lacune
più brevi mantengono l'interpolazione. Le osservazioni visibili restano inalterate.
Una `tanh` limita il residuo a 3 unità normalizzate. Lo strato finale parte da
zero: prima del training, il modello si comporta come l'interpolazione.

L'architettura predefinita ha 170.849 parametri addestrabili. Pesi separati
coprono le sei variabili.

### Input e attenzione

Un campione comprende 72 passi orari e fino a 24 stazioni. Il tensore ha forma
`[batch, tempo, stazioni, caratteristiche]`, con 12 caratteristiche:

- Osservazione normalizzata, interpolazione e valore ausiliario.
- Tre indicatori di disponibilità dei segnali.
- Codifiche seno/coseno dell'ora e della fase annuale.
- Seno/coseno dell'interpolazione della direzione del vento.

Le coordinate sono fornite separatamente. Caratteristiche di Fourier di latitudine
e longitudine sostituiscono gli embedding legati a identificativi fissi,
permettendo alla stessa architettura di accettare nuove stazioni.

Due blocchi alternati di attenzione modellano tempo e spazio. L'attenzione
temporale proiettata comprime l'asse temporale di ogni stazione attraverso token
latenti appresi. L'attenzione spaziale scambia informazioni fra le stazioni usando
le rappresentazioni delle coordinate. Le maschere escludono gli slot di padding.

I principali adattamenti a ImputeFormer sono caratteristiche meteorologiche,
embedding delle coordinate, maschere esplicite, residuo sull'interpolazione e
training per variabile. La [guida ai dataset esterni](Portability-to-New-Datasets#italiano)
descrive l'applicazione a un'altra rete.

### Obiettivo del training

L'obiettivo combina il MAE sulle osservazioni nascoste artificialmente, una
penalità sui relativi residui e una regolarizzazione spettrale temporale.
Entrambe le penalità hanno peso 0.001 nella configurazione della release.

Il termine spettrale applica una trasformata di Fourier lungo il tempo per
ogni stazione, usando osservazioni visibili e previsioni nelle posizioni mancanti.
Esclude il padding e non usa i valori nascosti. La direzione del vento è
rappresentata tramite seno e coseno. È un vincolo temporale, non l'obiettivo
bidimensionale a basso rango dell'articolo originale.

### Struttura del codice

| Percorso | Responsabilità |
|---|---|
| `src/giano/model/` | Rete Giano, training ed esportazione ONNX |
| `src/giano/baselines/` | Varianti BiLSTM e training |
| `src/giano/data_processing/` | Importazione, preparazione e validazione |
| `src/giano/spatiotemporal_dataset.py` | Pannelli, finestre, caratteristiche e maschere |
| `src/giano/impute.py` | Ricostruzione delle lacune reali e output NetCDF |
| `src/giano/prediction.py` | Decodifica fisica e regole di output condivise |
| `src/giano/downstream/` | Modello previsivo Ridge in NumPy |
| `src/giano/evaluation/` | Esperimenti di ricostruzione e previsione |
| `notebooks/` | Esplorazione dei dati e visualizzazione dei risultati |
| `tools/` | Preparazione, esportazioni e verifiche della release |
| `website/giano-weather-vision/` | Sito React |
| `tests/` | Test suddivisi per componente |

Python, PyTorch, NumPy, pandas e xarray gestiscono modello e dati.
Il sito usa React, TypeScript e TanStack Start. ONNX è un'esportazione opzionale
della rete neurale. Preparazione dei dati e ricostruzione richiedono comunque
la pipeline circostante.

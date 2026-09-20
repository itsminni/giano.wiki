# Installation and quickstart · Installazione e primo utilizzo

[English](#english) · [Italiano](#italiano)

## English

### Install

From the repository root, with [uv](https://docs.astral.sh/uv/) installed:

```bash
uv sync --locked --python 3.11 --inexact
uv run --locked pytest -q
```

Python 3.11 is the reference environment. Training and evaluation support
Windows, macOS and Linux. For NVIDIA GPU training, install a
[CUDA-enabled PyTorch build](https://pytorch.org/get-started/locally/).

### Add data and weights

Extract the [dataset](https://drive.google.com/drive/folders/1DPsYf6dVRtCqxE3mDYAx4evTj0WASXK7?usp=sharing)
into `data/`, preserving its folders. Hourly release data belong in
`data/2-processed-v2/`. Download `giano-1.0.0-artifacts.zip` from the
[v1.0.0 release](https://github.com/itsminni/giano/releases/tag/v1.0.0) and extract
its `checkpoints/` and `artifacts/` folders into the repository root;
the [file layout](Release-and-Reproduction#english) lists the expected paths.

### Reconstruct a series

```bash
uv run --locked giano-impute --data-dir data/2-processed-v2 --variables temperature --checkpoint-dir checkpoints/corrected_v2_spectral/imputeformer --model-family imputeformer --seed 42 --fallback none --output-dir artifacts/imputed/my-temperature-run
```

Replace `temperature` with one or more of `precipitation`, `humidity`,
`pressure`, `wind_speed` and `wind_direction`. Use a new output directory
to preserve earlier runs.

The generated NetCDF files keep the original `value` and add:

| Field | Meaning |
|---|---|
| `imputed_value` | Observations with reconstructed gaps |
| `imputed_mask` | Positions filled by the run |
| `imputation_method` | 0: original/unfilled; 1: interpolation; 2: nonzero Giano correction; 3: fair BiLSTM |
| `window_prediction_count` | Number of windows supporting each estimate |

Overlapping estimates are averaged, circularly for wind direction.
`--fallback none` leaves gaps empty when no local window supports them.
The default fallback, `interpolation`, also tries full-history interpolation
on uncovered gaps. Reconstruction can use observations on both sides of a gap.

To use another method, select `--model-family bilstm_fair` with its checkpoint
directory, or `--model-family interpolation` without checkpoint or seed options.
Each run uses the selected method.

### Notebooks

```bash
uv sync --locked --group notebooks --inexact
uv run --locked --group notebooks jupyter lab
```

All four notebooks are in English:

| Notebook | Contents | Inputs |
|---|---|---|
| `01_data_analysis.ipynb` | Coverage, distributions and gaps | Hourly data |
| `02_reconstruction_diagnostics.ipynb` | Comparisons by variable and gap type | Benchmark results |
| `03_downstream_utility.ipynb` | Forecast errors after reconstruction | Downstream results |
| `04_reconstruction_example.ipynb` | Observations, mask and reconstruction | Hourly data and weights |

Notebook 04 selects a random validation window on each run and reports its
station and sample index.

### Other commands

Use `uv run --locked <command> --help` for options.

| Task | Command |
|---|---|
| Import or validate another dataset | `giano-dataset` |
| Train Giano / BiLSTM | `giano-train-imputeformer` / `giano-train-bilstm` |
| Benchmark Giano / BiLSTM | `giano-benchmark-imputeformer` / `giano-benchmark-bilstm` |
| Summarise scores / detailed errors | `giano-analyze-gapfill` / `giano-analyze-detailed` |
| Evaluate subsequent forecasts | `giano-evaluate-downstream` |
| Export a reconstruction example | `giano-export-reconstruction-example` |
| Export the neural core to ONNX | `giano-export-onnx` (with `--group onnx` on `uv run`) |

The `giano` command runs the full preprocessing, training, benchmark and
imputation pipeline. For reconstruction with existing weights, use `giano-impute`.

## Italiano

### Installazione

Dalla radice della repository, con [uv](https://docs.astral.sh/uv/) installato:

```bash
uv sync --locked --python 3.11 --inexact
uv run --locked pytest -q
```

Python 3.11 è l'ambiente di riferimento. Training e valutazione supportano
Windows, macOS e Linux. Per il training su GPU NVIDIA, installare una
[versione di PyTorch con CUDA](https://pytorch.org/get-started/locally/).

### Dati e pesi

Estrarre il [dataset](https://drive.google.com/drive/folders/1DPsYf6dVRtCqxE3mDYAx4evTj0WASXK7?usp=sharing)
in `data/`, mantenendone le cartelle. I dati orari della release vanno in
`data/2-processed-v2/`. Scaricare `giano-1.0.0-artifacts.zip` dalla
[release v1.0.0](https://github.com/itsminni/giano/releases/tag/v1.0.0) ed estrarre
le cartelle `checkpoints/` e `artifacts/` nella radice della repository;
la [struttura dei file](Release-and-Reproduction#italiano) riporta i percorsi
previsti.

### Ricostruzione di una serie

```bash
uv run --locked giano-impute --data-dir data/2-processed-v2 --variables temperature --checkpoint-dir checkpoints/corrected_v2_spectral/imputeformer --model-family imputeformer --seed 42 --fallback none --output-dir artifacts/imputed/my-temperature-run
```

Sostituire `temperature` con una o più variabili fra `precipitation`,
`humidity`, `pressure`, `wind_speed` e `wind_direction`. Scegliere una
nuova cartella di output per conservare le elaborazioni precedenti.

I file NetCDF generati mantengono `value` originale e aggiungono:

| Campo | Significato |
|---|---|
| `imputed_value` | Osservazioni con le lacune ricostruite |
| `imputed_mask` | Posizioni riempite durante l'elaborazione |
| `imputation_method` | 0: originale/non ricostruito; 1: interpolazione; 2: correzione Giano non nulla; 3: BiLSTM fair |
| `window_prediction_count` | Numero di finestre a supporto di ciascuna stima |

Le stime sovrapposte vengono mediate, con media circolare per la direzione del
vento. `--fallback none` lascia vuote le lacune senza una finestra locale
utilizzabile. Il fallback predefinito, `interpolation`, tenta anche
l'interpolazione sull'intero storico per le lacune non coperte. La ricostruzione
può usare osservazioni prima e dopo una lacuna.

Per usare un altro metodo, scegliere `--model-family bilstm_fair` con la relativa
cartella dei pesi, oppure `--model-family interpolation` senza opzioni per
checkpoint e seed. Ogni esecuzione usa il metodo scelto.

### Notebook

```bash
uv sync --locked --group notebooks --inexact
uv run --locked --group notebooks jupyter lab
```

Tutti e quattro i notebook sono in inglese:

| Notebook | Contenuto | Dati richiesti |
|---|---|---|
| `01_data_analysis.ipynb` | Copertura, distribuzioni e lacune | Dati orari |
| `02_reconstruction_diagnostics.ipynb` | Confronti per variabile e tipo di lacuna | Risultati del benchmark |
| `03_downstream_utility.ipynb` | Errori previsivi dopo la ricostruzione | Risultati downstream |
| `04_reconstruction_example.ipynb` | Osservazioni, maschera e ricostruzione | Dati orari e pesi |

Il notebook 04 sceglie una finestra casuale di validazione a ogni esecuzione e
ne riporta stazione e indice.

### Altri comandi

Usare `uv run --locked <comando> --help` per consultare le opzioni.

| Operazione | Comando |
|---|---|
| Importare o validare un altro dataset | `giano-dataset` |
| Addestrare Giano / BiLSTM | `giano-train-imputeformer` / `giano-train-bilstm` |
| Valutare Giano / BiLSTM | `giano-benchmark-imputeformer` / `giano-benchmark-bilstm` |
| Riassumere i risultati / analizzare gli errori | `giano-analyze-gapfill` / `giano-analyze-detailed` |
| Valutare le previsioni successive | `giano-evaluate-downstream` |
| Esportare un esempio di ricostruzione | `giano-export-reconstruction-example` |
| Esportare il modello neurale in ONNX | `giano-export-onnx` (con `--group onnx` su `uv run`) |

Il comando `giano` esegue l'intera pipeline di preparazione, training, benchmark
e ricostruzione. Per ricostruire con pesi già addestrati, usare `giano-impute`.

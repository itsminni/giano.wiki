# Files and reproduction · File e riproduzione

[English](#english) · [Italiano](#italiano)

## English

Download the [dataset from Google Drive](https://drive.google.com/drive/folders/1DPsYf6dVRtCqxE3mDYAx4evTj0WASXK7?usp=sharing)
and extract it into `data/`, preserving its subdirectories.
Download `giano-1.0.0-artifacts.zip` from the
[v1.0.0 release assets](https://github.com/itsminni/giano/releases/tag/v1.0.0).
Extract `checkpoints/` and `artifacts/` into the repository root, alongside
`data/`. This archive includes the trained weights, results and website exports;
it does not duplicate the source code or dataset.

| Contents | Path from repository root |
|---|---|
| Source observations and reanalysis | `data/1-raw/` |
| Hourly release data | `data/2-processed-v2/` |
| Giano weights | `checkpoints/corrected_v2_spectral/imputeformer/` |
| Both BiLSTM variants | `checkpoints/corrected_v2/bilstm/` |
| Training recipe and records | `artifacts/training/corrected_v2_spectral/` |
| Reconstruction evaluation | `artifacts/evaluation/corrected_v2_release/` |
| Forecast evaluation | `artifacts/evaluation/corrected_v2_downstream_v2/` |
| ONNX models | `artifacts/models/corrected_v2_website/` |
| Saved CPU demonstration | `artifacts/demo/corrected_v2_release/` |
| Station cards and examples | `artifacts/website/giano-stations/` |
| Complete website histories | `artifacts/website/giano-history/` |
| Research comparison export | `artifacts/website/corrected_v2_release/` |

`release.yaml` lists the artifact paths; `config.yaml` defines training
and evaluation settings.

To verify the installed artifacts and run the saved CPU examples:

```bash
uv run --locked python tools/prepare_release.py check
uv run --locked python tools/prepare_release.py demo
```

Add `--with-data --with-history` to `check` to include data and history hashes.

To repeat experiments, follow [training](Training-and-Checkpoints#english),
[reconstruction evaluation](Evaluation-Protocol#english) or
[forecast evaluation](Downstream-Utility#english).

## Italiano

Scaricare il [dataset da Google Drive](https://drive.google.com/drive/folders/1DPsYf6dVRtCqxE3mDYAx4evTj0WASXK7?usp=sharing)
ed estrarlo in `data/`, conservando le sottocartelle.
Scaricare `giano-1.0.0-artifacts.zip` dagli
[allegati della release v1.0.0](https://github.com/itsminni/giano/releases/tag/v1.0.0).
Estrarre `checkpoints/` e `artifacts/` nella radice della repository, accanto a
`data/`. L'archivio comprende pesi addestrati, risultati ed esportazioni per il
sito; non duplica codice e dataset.

| Contenuto | Percorso dalla radice della repository |
|---|---|
| Osservazioni sorgenti e rianalisi | `data/1-raw/` |
| Dati orari della release | `data/2-processed-v2/` |
| Pesi Giano | `checkpoints/corrected_v2_spectral/imputeformer/` |
| Entrambe le varianti BiLSTM | `checkpoints/corrected_v2/bilstm/` |
| Configurazione e registri del training | `artifacts/training/corrected_v2_spectral/` |
| Valutazione della ricostruzione | `artifacts/evaluation/corrected_v2_release/` |
| Valutazione previsiva | `artifacts/evaluation/corrected_v2_downstream_v2/` |
| Modelli ONNX | `artifacts/models/corrected_v2_website/` |
| Dimostrazione CPU salvata | `artifacts/demo/corrected_v2_release/` |
| Schede delle stazioni ed esempi | `artifacts/website/giano-stations/` |
| Storici completi per il sito | `artifacts/website/giano-history/` |
| Esportazione dei confronti | `artifacts/website/corrected_v2_release/` |

`release.yaml` elenca i percorsi degli artefatti; `config.yaml` definisce
le impostazioni di training e valutazione.

Per verificare gli artefatti installati ed eseguire gli esempi CPU salvati:

```bash
uv run --locked python tools/prepare_release.py check
uv run --locked python tools/prepare_release.py demo
```

Aggiungere `--with-data --with-history` a `check` per includere gli hash di dati e storici.

Per ripetere gli esperimenti, seguire le guide a [training](Training-and-Checkpoints#italiano),
[valutazione della ricostruzione](Evaluation-Protocol#italiano) e
[valutazione previsiva](Downstream-Utility#italiano).

# Glossary and sources · Glossario e fonti

[English](#english) · [Italiano](#italiano)

## English

### Terms used in the project

| Term | Meaning |
|---|---|
| Imputation / gap filling | Estimating missing observations in a series |
| Ground truth | Known observation hidden for an evaluation |
| Mask | Positions marked as visible or missing |
| Residual | Learned correction added to interpolation |
| Seed | Initial state of a random-number generator |
| MAE | Mean absolute error |
| RMSE | Root mean squared error; gives more weight to large errors |
| Circular error | Angular distance accounting for the 0°/360° wrap |
| Reanalysis | Historical weather estimate combining a physical model and observations |
| Downstream | A subsequent use of the data, here forecasting |
| Checkpoint | Saved model weights and training information |

### Research

- Nie, T., Qin, G., Ma, W., Mei, Y. and Sun, J. (2024).
  *ImputeFormer: Low Rankness-Induced Transformers for Generalizable
  Spatiotemporal Imputation*. KDD.
  [Paper](https://arxiv.org/abs/2312.01728) ·
  [DOI](https://doi.org/10.1145/3637528.3671751) ·
  [Authors' code](https://github.com/tongnie/ImputeFormer).
- Muñoz-Sabater, J. et al. (2021).
  *ERA5-Land: a state-of-the-art global reanalysis dataset for land applications*.
  Earth System Science Data, 13, 4349–4383.
  [Paper](https://doi.org/10.5194/essd-13-4349-2021).
- Hersbach, H. et al. (2020). *The ERA5 global reanalysis*.
  Quarterly Journal of the Royal Meteorological Society, 146, 1999–2049.
  [Paper](https://doi.org/10.1002/qj.3803).

ImputeFormer is the architectural starting point. The ERA5-Land paper describes
the auxiliary dataset used here. The ERA5 paper explains the underlying
reanalysis system.

### Data

- [Meteotrentino](https://www.meteotrentino.it/):
  station observations from Provincia autonoma di Trento.
- [ERA5-Land catalogue](https://cds.climate.copernicus.eu/datasets/reanalysis-era5-land?tab=overview):
  data description, access and citation.
- [NOAA ISD-Lite archive](https://www.ncei.noaa.gov/pub/data/noaa/isd-lite/),
  [format](https://www.ncei.noaa.gov/pub/data/noaa/isd-lite/isd-lite-format.txt)
  and [station catalogue](https://www.ncei.noaa.gov/pub/data/noaa/isd-history.csv):
  sources for the external-network pilot.

### WebValley

- [WebValley — FBK](https://webvalley.fbk.eu/) and
  [challenge descriptions](https://webvalley.fbk.eu/challenge/).
- [WebValley 2025 participants](https://webvalley.fbk.eu/participants/2025/).
- [Final presentation recording](https://www.youtube.com/live/A7KIoiKSjnU).
- [FBK Magazine: Challenges that make you grow](https://magazine.fbk.eu/en/news/challenges-that-make-you-grow/).

[Team and acknowledgements — website](https://itsminni.github.io/giano/?tab=storia) ·
[Source code](https://github.com/itsminni/giano).

## Italiano

### Termini usati nel progetto

| Termine | Significato |
|---|---|
| Imputazione / gap filling | Stima delle osservazioni mancanti in una serie |
| Ground truth | Osservazione nota nascosta per una valutazione |
| Maschera | Posizioni indicate come visibili o mancanti |
| Residuo | Correzione appresa aggiunta all'interpolazione |
| Seed | Stato iniziale di un generatore di numeri casuali |
| MAE | Errore assoluto medio |
| RMSE | Radice dell'errore quadratico medio; pesa maggiormente gli errori grandi |
| Errore circolare | Distanza angolare che considera il passaggio fra 0° e 360° |
| Rianalisi | Stima meteorologica storica che combina modello fisico e osservazioni |
| Downstream | Utilizzo successivo dei dati, qui la previsione |
| Checkpoint | Pesi del modello e informazioni di training salvati |

### Ricerca

- Nie, T., Qin, G., Ma, W., Mei, Y. e Sun, J. (2024).
  *ImputeFormer: Low Rankness-Induced Transformers for Generalizable
  Spatiotemporal Imputation*. KDD.
  [Articolo](https://arxiv.org/abs/2312.01728) ·
  [DOI](https://doi.org/10.1145/3637528.3671751) ·
  [Codice degli autori](https://github.com/tongnie/ImputeFormer).
- Muñoz-Sabater, J. et al. (2021).
  *ERA5-Land: a state-of-the-art global reanalysis dataset for land applications*.
  Earth System Science Data, 13, 4349–4383.
  [Articolo](https://doi.org/10.5194/essd-13-4349-2021).
- Hersbach, H. et al. (2020). *The ERA5 global reanalysis*.
  Quarterly Journal of the Royal Meteorological Society, 146, 1999–2049.
  [Articolo](https://doi.org/10.1002/qj.3803).

ImputeFormer è il punto di partenza dell'architettura. L'articolo ERA5-Land
descrive il dataset ausiliario usato nel progetto. Quello su ERA5 spiega
il sistema di rianalisi su cui si basa.

### Dati

- [Meteotrentino](https://www.meteotrentino.it/):
  osservazioni delle stazioni della Provincia autonoma di Trento.
- [Catalogo ERA5-Land](https://cds.climate.copernicus.eu/datasets/reanalysis-era5-land?tab=overview):
  descrizione, accesso e citazione dei dati.
- [Archivio NOAA ISD-Lite](https://www.ncei.noaa.gov/pub/data/noaa/isd-lite/),
  [formato](https://www.ncei.noaa.gov/pub/data/noaa/isd-lite/isd-lite-format.txt)
  e [catalogo delle stazioni](https://www.ncei.noaa.gov/pub/data/noaa/isd-history.csv):
  fonti per la prova sulla rete esterna.

### WebValley

- [WebValley — FBK](https://webvalley.fbk.eu/) e
  [descrizione delle sfide](https://webvalley.fbk.eu/challenge/).
- [Partecipanti WebValley 2025](https://webvalley.fbk.eu/participants/2025/).
- [Registrazione della presentazione finale](https://www.youtube.com/live/A7KIoiKSjnU).
- [FBK Magazine: Challenges that make you grow](https://magazine.fbk.eu/en/news/challenges-that-make-you-grow/).

[Team e ringraziamenti — sito](https://itsminni.github.io/giano/?tab=storia) ·
[Codice sorgente](https://github.com/itsminni/giano).

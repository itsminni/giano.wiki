# Giano

[English](#english) · [Italiano](#italiano) · [Code](https://github.com/itsminni/giano) · [Website](https://itsminni.github.io/giano/)

## English

Giano reconstructs missing weather observations using the surrounding history,
nearby stations and auxiliary data where available. It began at WebValley 2025
and now covers temperature, precipitation, humidity, pressure, wind speed and
wind direction.

The current model adapts ImputeFormer, combining temporal interpolation with
a learned correction for longer gaps. The repository includes training,
reconstruction, comparisons with BiLSTM and interpolation, and a forecast
experiment measuring the usefulness of the repaired histories.

### Get started

- [Install and reconstruct a series](Installation-and-Quickstart#english).
- [Train a model](Training-and-Checkpoints#english).
- [Use another dataset](Portability-to-New-Datasets#english).
- [Find data, weights and experiment outputs](Release-and-Reproduction#english).

### Understand the project

- [Model and repository structure](Giano-Architecture#english).
- [Data format and preprocessing](Data-Contract#english).
- [Evaluation protocol](Evaluation-Protocol#english) and [results](Results-and-Evidence#english).
- [Effect on subsequent forecasts](Downstream-Utility#english).
- [Project story and team — website](https://itsminni.github.io/giano/?tab=storia).
- [Website and station data](Website-Station-Page#english).
- [Glossary and references](Glossary-and-Sources#english).

## Italiano

Giano ricostruisce le osservazioni meteo mancanti usando lo storico circostante,
le stazioni vicine e i dati ausiliari disponibili. Nato a WebValley 2025, oggi
copre temperatura, precipitazione, umidità, pressione, velocità e direzione del vento.

Il modello attuale adatta ImputeFormer, combinando l'interpolazione temporale
con una correzione appresa per le lacune più lunghe. La repository comprende
training, ricostruzione, confronti con BiLSTM e interpolazione e un esperimento
previsivo che misura l'utilità degli storici ricostruiti.

### Per iniziare

- [Installazione e ricostruzione di una serie](Installation-and-Quickstart#italiano).
- [Addestramento del modello](Training-and-Checkpoints#italiano).
- [Utilizzo di altri dataset](Portability-to-New-Datasets#italiano).
- [Dati, pesi e risultati degli esperimenti](Release-and-Reproduction#italiano).

### Per approfondire

- [Modello e struttura del codice](Giano-Architecture#italiano).
- [Formato e preparazione dei dati](Data-Contract#italiano).
- [Protocollo di valutazione](Evaluation-Protocol#italiano) e [risultati](Results-and-Evidence#italiano).
- [Effetto sulle previsioni successive](Downstream-Utility#italiano).
- [Storia e team — sito](https://itsminni.github.io/giano/?tab=storia).
- [Sito e dati delle stazioni](Website-Station-Page#italiano).
- [Glossario e riferimenti](Glossary-and-Sources#italiano).

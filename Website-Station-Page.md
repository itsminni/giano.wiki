# Website · Sito

[English](#english) · [Italiano](#italiano)

## English

The website displays precomputed reconstructions, historical series and an
illustrative animation. Its code is in `website/giano-weather-vision/`.

### Station data

The map contains 208 catalog stations, histories cover 171 stations and
497 station/variable series. Each chart offers a reconstruction example
(a 72-hour window with an artificial gap) and the station's historical series.
Example errors are calculated on the hidden observations.

`bun run prepare:data` reads `artifacts/website/giano-history/` and generates
`src/generated/catalog.json` and `public/data/giano/`.
`tools/generate_giano_history.py` performs reconstruction;
`tools/prepare_giano_history.py` exports it for the site.

A series index links monthly summaries and annual chunks. Annual files contain:

| Field | Meaning |
|---|---|
| `time_start`, `step_seconds`, `length` | Start time, hourly step (3600 seconds), number of points |
| `observed` | Original measurements |
| `giano_estimates` | Reconstructed values |

The browser loads the selected years. Null means missing and zero is a valid
measurement. Observations and estimates have separate styling; timestamps retain
the source clock. Monthly summaries support navigation.

### Run locally and edit text

With Node.js 24 and Bun installed, from the repository root:

```bash
cd website/giano-weather-vision
bun install --frozen-lockfile
bun run prepare:data
bun run dev --host 127.0.0.1
```

Open `http://127.0.0.1:8080`.

- `src/content/it.ts` and `src/content/en.ts`: text in both languages.
- `src/components/giano/data.ts`: team, links and downstream summary.
- `src/components/giano/Guide.tsx`: usage commands.

Keep translation keys and placeholders such as `{n}`.

## Italiano

Il sito mostra ricostruzioni precalcolate, serie storiche e un'animazione
illustrativa. Il codice è in `website/giano-weather-vision/`.

### Dati delle stazioni

La mappa contiene 208 stazioni di catalogo; gli storici coprono 171 stazioni
e 497 serie stazione/variabile. Ogni grafico offre un esempio di ricostruzione
(una finestra di 72 ore con una lacuna artificiale) e la serie storica della stazione.
Gli errori dell'esempio sono calcolati sulle osservazioni nascoste.

`bun run prepare:data` legge `artifacts/website/giano-history/` e genera
`src/generated/catalog.json` e `public/data/giano/`.
`tools/generate_giano_history.py` esegue la ricostruzione;
`tools/prepare_giano_history.py` la esporta per il sito.

L'indice di una serie collega riepiloghi mensili e file annuali. I file annuali contengono:

| Campo | Significato |
|---|---|
| `time_start`, `step_seconds`, `length` | Ora iniziale, passo orario (3600 secondi), numero di punti |
| `observed` | Misure originali |
| `giano_estimates` | Valori ricostruiti |

Il browser carica gli anni selezionati. Null indica un dato mancante e zero è
una misura valida. Osservazioni e stime hanno stili distinti, i timestamp
mantengono l'orario della fonte. I riepiloghi mensili aiutano la navigazione.

### Avviare in locale e modificare i testi

Con Node.js 24 e Bun installati, dalla radice della repository:

```bash
cd website/giano-weather-vision
bun install --frozen-lockfile
bun run prepare:data
bun run dev --host 127.0.0.1
```

Aprire `http://127.0.0.1:8080`.

- `src/content/it.ts` e `src/content/en.ts`: testi nelle due lingue.
- `src/components/giano/data.ts`: team, link e riepilogo downstream.
- `src/components/giano/Guide.tsx`: comandi della guida.

Conservare chiavi di traduzione e segnaposto come `{n}`.

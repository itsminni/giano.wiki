# Training and checkpoints · Addestramento e checkpoint

[English](#english) · [Italiano](#italiano)

## English

The trained models cover six variables, five seeds (42–46) and three families:
Giano, fair BiLSTM and legacy-style BiLSTM. This guide covers training on a
new dataset or with a different configuration.

### Start a run

```bash
uv run --locked giano-train-imputeformer --config config.yaml --data-dir data/2-processed-v2 --variables temperature --seeds 42 43 44 45 46 --checkpoint-dir checkpoints/my-run/imputeformer --resume --progress-every 50
```

List the desired variables after `--variables`. Each seed produces an
independent model, allowing variation between runs to be measured.

For the two BiLSTM baselines:

```bash
uv run --locked giano-train-bilstm --config config.yaml --data-dir data/2-processed-v2 --variables temperature --variants fair legacy_retrained --seeds 42 43 44 45 46 --checkpoint-dir checkpoints/my-run/bilstm --resume
```

### Settings

`config.yaml` controls the model and training. The release recipe uses:

| Setting | Value |
|---|---|
| Window / stride | 72 / 12 hours |
| Stations per sample / batch size | Up to 24 / 8 |
| Training | Up to 12 full epochs, early-stopping patience 4 |
| Training batch cap | None |
| Validation batch cap | 100 |
| Learning rate | 0.001; legacy-style BiLSTM: 0.002 |
| Weight decay / gradient clip | 0.0001 / 1.0 |
| Giano spectral / residual weights | 0.001 / 0.001 |

Early stopping selects the best validation checkpoint. `--quick` runs
a small execution test.

### Interrupt and resume

Run the same command with `--resume` to continue from the last saved epoch.
An interrupted epoch is repeated. Compatible completed runs are checked and
skipped. Data, configuration and objective must match the saved run. Use a fresh
checkpoint directory when changing them. Resume is not fine-tuning on new data.

`--progress-every 50` reports progress every 50 batches.
The optional `python -m giano.training_campaign` launcher runs the families
sequentially.

### Checkpoint paths

With `--seeds`, Giano writes `seed-42/temperature.pt` under the chosen root.
BiLSTM adds its variant directory. Without `--seeds`, weights are written
directly under the family/variant root.

Released weights are under:

- `checkpoints/corrected_v2_spectral/imputeformer/`
- `checkpoints/corrected_v2/bilstm/fair/`
- `checkpoints/corrected_v2/bilstm/legacy_retrained/`

See [the model](Giano-Architecture#english) for the objective and
[the evaluation protocol](Evaluation-Protocol#english) for comparisons.

## Italiano

I modelli addestrati coprono sei variabili, cinque seed (42–46) e tre famiglie:
Giano, BiLSTM fair e BiLSTM legacy-style. Questa guida descrive il training
su un nuovo dataset o con una configurazione diversa.

### Avviare un training

```bash
uv run --locked giano-train-imputeformer --config config.yaml --data-dir data/2-processed-v2 --variables temperature --seeds 42 43 44 45 46 --checkpoint-dir checkpoints/my-run/imputeformer --resume --progress-every 50
```

Elencare le variabili desiderate dopo `--variables`. Ogni seed produce
un modello indipendente, permettendo di misurare la variabilità fra training.

Per le due baseline BiLSTM:

```bash
uv run --locked giano-train-bilstm --config config.yaml --data-dir data/2-processed-v2 --variables temperature --variants fair legacy_retrained --seeds 42 43 44 45 46 --checkpoint-dir checkpoints/my-run/bilstm --resume
```

### Configurazione

`config.yaml` definisce modello e training. La configurazione della release usa:

| Impostazione | Valore |
|---|---|
| Finestra / passo | 72 / 12 ore |
| Stazioni per campione / batch size | Fino a 24 / 8 |
| Training | Fino a 12 epoche complete, patience 4 per l'early stopping |
| Limite batch di training | Nessuno |
| Limite batch di validazione | 100 |
| Learning rate | 0.001; BiLSTM legacy-style: 0.002 |
| Weight decay / gradient clip | 0.0001 / 1.0 |
| Pesi spettrale / residuo di Giano | 0.001 / 0.001 |

L'early stopping seleziona il checkpoint migliore sulla validazione.
`--quick` esegue una prova con un budget ridotto.

### Interrompere e riprendere

Ripetere lo stesso comando con `--resume` per continuare dall'ultima epoca
salvata. L'epoca interrotta viene ripetuta. I training compatibili già completati
vengono verificati e saltati. Dati, configurazione e obiettivo devono corrispondere
al training salvato. Scegliere una nuova cartella quando cambiano. La ripresa
non è un fine-tuning su nuovi dati.

`--progress-every 50` mostra l'avanzamento ogni 50 batch.
Il launcher opzionale `python -m giano.training_campaign` esegue
le famiglie in sequenza.

### Percorsi dei checkpoint

Con `--seeds`, Giano scrive `seed-42/temperature.pt` nella cartella scelta.
BiLSTM aggiunge la cartella della variante. Senza `--seeds`, i pesi vengono
scritti direttamente nella cartella della famiglia/variante.

I pesi della release si trovano in:

- `checkpoints/corrected_v2_spectral/imputeformer/`
- `checkpoints/corrected_v2/bilstm/fair/`
- `checkpoints/corrected_v2/bilstm/legacy_retrained/`

Consultare [il modello](Giano-Architecture#italiano) per l'obiettivo e
[il protocollo di valutazione](Evaluation-Protocol#italiano) per i confronti.

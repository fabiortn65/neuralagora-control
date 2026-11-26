# RunPod: immagini e video

Il Capo usa **RunPod Serverless** con il worker ufficiale **worker-comfyui**: paghi solo i secondi in cui la GPU lavora, senza Pod da accendere e spegnere.

## Come si collega un workflow

1. Crea il workflow in ComfyUI (anche sul tuo PC).
2. Esportalo con **Workflow → Export (API)**.
3. Salvalo in `runpod/workflows/` con il nome `immagine.json` o `video.json`.
4. Nel nodo del prompt metti il testo `{{PROMPT}}`, e nel seed metti `"{{SEED}}"` (con le virgolette).

Il Capo sostituisce questi segnaposto prima di inviare il lavoro.

## Workflow incluso

`immagine.json` è un workflow SDXL di base. Funziona con l'immagine di worker-comfyui che contiene il checkpoint `sd_xl_base_1.0.safetensors`. Se usi un altro modello (es. Flux), sostituisci il workflow con quello esportato da te.

## Workflow FLUX.1 schnell

`immagine-flux-schnell.json` funziona con l'immagine `runpod/worker-comfyui:5.8.5-flux1-schnell`: 4 passaggi, veloce ed economico. Per usarlo al posto di SDXL rinominalo in `immagine.json` (o mettilo come `immagine.json` nella tua cartella privata).

## Video (endpoint pubblico Wan 2.2)

Per i video il Capo usa un **endpoint pubblico** di RunPod: nessun endpoint da creare, basta `RUNPOD_API_KEY`.
Si paga per video generato (Wan 2.2 T2V 720p: circa 0,30 $ per 5 secondi); i tentativi falliti non si pagano.

I link restituiti da RunPod scadono dopo 7 giorni: il Capo scarica ogni video nella cartella `output/`.

Durata, risoluzione e altri parametri si cambiano in `capo/rules.yaml`, categoria `video`, voce `parametri`.

Se preferisci un tuo workflow ComfyUI per i video, puoi tornare a `gestore: runpod` con `workflow: video`
e un secondo endpoint (`RUNPOD_VIDEO_ENDPOINT_ID`).

## Modificare e animare una foto

Il Capo usa due endpoint pubblici di RunPod con la stessa `RUNPOD_API_KEY`:

| Cosa scrivi | Endpoint | Costo indicativo |
|---|---|---|
| foto allegata + `@modifica …` | `qwen-image-edit-2511` | 0,02 $ a foto |
| foto allegata + `@anima …` | `wan-2-2-i2v-720` | 0,30 $ per 5 s |

- `@anima …` subito dopo una modifica anima la foto appena modificata.
- Immagini e video partono **solo con il comando** (`@immagine`, `@video`, `@modifica`, `@anima`):
  se ne parli e basta, il Capo risponde a testo e in fondo ricorda il comando da usare.
- Se RunPod non accetta la foto allegata, caricala su Google Drive, condividila come
  «Chiunque abbia il link» e incolla il link nel messaggio.
- Il Capo sceglie da solo il formato verticale od orizzontale guardando la foto.

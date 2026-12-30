# Il Viaggiatore 3D — Windows build runner

Questo repository contiene esclusivamente il workflow di build. Il codice del gioco rimane nel repository privato `pyddu/il-viaggiatore-3d-copilot` e non viene copiato qui.

## Stato e sicurezza

- Workflow avviabile tramite push su `main` oppure manualmente (`workflow_dispatch`).
- Runner GitHub-hosted Windows 2025.
- Godot Standard 4.7.2 e template Windows scaricati dalle release ufficiali e verificati con SHA-256.
- Accesso al repository privato tramite secret `PRIVATE_REPO_READ_TOKEN`, configurato come PAT fine-grained con sola lettura dei contenuti e accesso limitato al solo repository del gioco.
- Nessun token viene scritto nei log o salvato nel repository.
- Nessun artifact viene caricato: lo spazio di archiviazione dell'account è quasi esaurito. L'eseguibile generato resta temporaneamente sul runner e viene eliminato al termine del job.

## Configurazione richiesta una tantum

Nel repository privato del gioco, creare un PAT fine-grained con:
1. Repository access: **Only select repositories** → `il-viaggiatore-3d-copilot`.
2. Repository permissions: **Contents: Read-only**.
3. Nessun'altra autorizzazione.

Aggiungere il token come Actions repository secret chiamato `PRIVATE_REPO_READ_TOKEN` nel repository pubblico build runner. Non inserire mai il token in un file o in una chat.

## Avvio

Un push su `main` avvia automaticamente la verifica. In alternativa, aprire **Actions** → **Windows Godot 4.7.2 verification** → **Run workflow**. Il parametro `source_ref` indica il branch/tag/commit privato da verificare; il valore predefinito è `work/milestone-2-first-playable-loop`.

Il job esegue import headless, smoke test e export Windows x86_64. Un job verde attesta soltanto il superamento di questi controlli automatizzati: non dimostra ancora FPS, giocabilità completa o compatibilità con l'HP 255 G7.

## Limite deliberato

Non è configurato alcun upload di artifact, release o pubblicazione automatica. Prima di introdurli sarà necessario verificare lo spazio disponibile e che la modalità di consegna non possa generare costi.

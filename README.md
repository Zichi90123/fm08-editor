# FM08 Live Editor

Editor in tempo reale per Football Manager 2008 (versione 8.0.2), in stile FMRTE.
Backend in Python (lettura/scrittura memoria con `ctypes` + `numpy`), interfaccia in Electron.

## Download (per usarlo e basta)

1. Vai su **[Releases](https://github.com/Zichi90123/fm08-editor/releases/latest)** e scarica `FM08-Live-Editor-x.y.z.exe`.
2. Apri Football Manager 2008 (8.0.2) e carica la partita.
3. Fai doppio clic sull'exe scaricato. Non serve installare niente: Python ed Electron sono già inclusi.

Windows potrebbe mostrare "Windows ha protetto il PC" perché l'exe non è firmato: clicca
**Ulteriori informazioni → Esegui comunque**. Se il gioco è avviato come amministratore, avvia anche
l'editor come amministratore (tasto destro → Esegui come amministratore).

## Avvio dai sorgenti (sviluppatori)

### Requisiti

- Windows 10/11
- Python 3.9 o superiore (spunta "Add Python to PATH" durante l'installazione)
- Node.js 18 o superiore
- Football Manager 2008 aggiornato alla 8.0.2

### Avvio

1. Apri FM2008 e carica la partita.
2. Fai doppio clic su `avvia.bat`. La prima volta installa numpy ed Electron (ci vuole qualche minuto).
3. Nell'editor premi **Aggancia fm.exe**.

Se il gioco è avviato come amministratore, avvia anche `avvia.bat` come amministratore
(tasto destro → Esegui come amministratore), altrimenti Windows nega l'accesso alla memoria.

Se `python` non è il comando giusto sul tuo PC, imposta la variabile `FM08_PYTHON`
(es. `set FM08_PYTHON=py` prima di `npm start`).

### Creare l'exe

`build.bat` crea l'exe portatile in `app\dist\`. Per pubblicare una nuova versione su GitHub:
aggiorna `version` in `app/package.json`, poi `git tag v0.2.0 && git push origin v0.2.0`: il workflow
`.github/workflows/release.yml` compila l'exe e lo allega alla release.

## Cosa fa

- **Giocatori**: elenco di tutti i giocatori del database con filtri (nome, club, ruolo, CA minima,
  infortunati) e scheda modificabile:
  - **Attributi** (tecnici, mentali, fisici, portiere, nascosti, piedi)
  - **Generale**: CA/PA, condizione, morale, infortuni (pulsante *Guarisci*)
  - **Ruoli**: campo disegnato con le 13 posizioni + ruoli del database
  - **Contratto**: stipendio, inizio, scadenza, premi
- **Club**: elenco dei club, **informazioni** (reputazione, fondazione, stato, strutture, spettatori, colori), **finanze** (saldo, budget trasferimenti, budget ingaggi…) e **rosa**.
- **Tattica**: disegna una tattica salvata (posizioni e frecce), formazione consigliata dalla rosa
  e migliori giocatori da acquistare per ogni posto (filtri su prezzo richiesto, età, CA).
- **Impostazioni** (⚙): cambio della valuta mostrata dal gioco, strumenti avanzati.
- **Avanzate** (da attivare nelle impostazioni): scanner, ricerche in memoria, indirizzi salvati,
  visore esadecimale — servono per mappare nuove strutture.

Tutte le strutture trovate sono descritte in [MAPPA.md](MAPPA.md).

## Struttura

```
backend/
  memory.py    accesso al processo (OpenProcess, ReadProcessMemory, VirtualQueryEx…)
  people.py    persone (vtable), nomi, date
  player.py    attributi, CA/PA, ruoli, stato, infortuni, contratto, elenco giocatori
  clubs.py     club e finanze
  scanner.py   motore di scansione vettorizzato con numpy
  search.py    ricerche in memoria (stringhe, puntatori, valori, rapporti)
  analysis.py  analisi statistica (usata per trovare CA/PA)
  server.py    API HTTP su 127.0.0.1:47808 per la GUI
app/
  main.js      avvia il backend Python e apre la finestra
  preload.js   ponte sicuro tra finestra e backend
  renderer/    interfaccia: ui.js (giocatori, club), tools.js (strumenti avanzati), common.js
```

## Roadmap

1. ✅ Scanner e strumenti di ricerca in memoria
2. ✅ Strutture stabili tramite vtable (niente scansione a ogni avvio): persone, club, finanze
3. ✅ Schermate dedicate: giocatori (attributi, CA/PA, ruoli, contratto, morale, condizione, infortuni), club (finanze, rosa)
4. Prossimi passi possibili: blocco dei valori, età calcolata sulla data di gioco, valuta automatica

Fai sempre un backup del salvataggio prima di modificare.

# Mappa della memoria di FM2008 (8.0.2)

Appunti sulle strutture trovate. Gli indirizzi d'esempio cambiano a ogni avvio;
le **vtable** (indirizzi dentro fm.exe, 0x01xxxxxx) e gli **offset** no.

Esempio di riferimento: Alessandro Del Piero, partita del 25/11/2026.

## Date

4 byte: `u16 giorno dell'anno (0 = 1 gennaio)` + `u16 anno`.
Anno 1900 (`00 00 6C 07`) = data vuota.
Spesso precedute dalla vtable `0x0154E4C0` (oggetto data).

Esempio: `38 01 B6 07` = giorno 312 del 1974 = 9 novembre 1974.

## Persona (giocatore/staff)

Esempio: `0x1A368DB8`. Tante liste del gioco (rose, partite, notizie) puntano all'inizio.

| Offset | Tipo | Contenuto | Esempio |
|---|---|---|---|
| +0x00 | vtable | | `0x015AB12C` |
| +0x04 | vtable | | `0x015AB11C` |
| +0x08 | vtable | | `0x015AB0F4` |
| +0x0C | vtable | | `0x015AB0E8` |
| +0x10 | vtable | | `0x015AB0C0` |
| +0x14 | int32 | ? (uguale al +0x14 dell'oggetto cognome) | 8074 |
| +0x18 | int32 | ? (ID?) | 1199 |
| +0x24 | vtable | | `0x015AB0B4` |
| +0x28 | vtable | | `0x015AB664` |
| +0x2C | ptr | oggetto **nome** | `0x1855B300` |
| +0x30 | ptr | oggetto **cognome** | `0x18D535B0` |
| +0x34 | ptr | oggetto **nome comune** (0 = nessuno) | 0 |
| +0x44 | vtable | data | `0x0154E4C0` |
| +0x48 | data | **data di nascita** | 9/11/1974 |
| +0x50 | ptr | oggetto **nazione** (vtable `0x015AA73C`) | Italia `0x07B829E8` |
| +0x4C … +0xA0 | ptr / date | altro da capire | |

Gli attributi **non** sono nell'oggetto persona: stanno in un oggetto collegato
(da trovare con "Trova valori collegati a un oggetto").

### Oggetto completo (giocatore) e dimensione

La persona sopra è un sotto-oggetto. Gli oggetti completi sono consecutivi in memoria ogni **0x37C** byte
e iniziano **0xEC byte prima della persona** (esempio Del Piero: oggetto `0x1A368CCC`, persona `0x1A368DB8`).

| Offset dall'oggetto completo | Offset dalla persona | Contenuto |
|---|---|---|
| +0x00 | −0xEC | vtable `0x015AB414`, poi `0x015AB66C` (parte "giocatore") |
| +0xBC | −0x30 | vtable `0x015AADCC` |
| +0xCC | **−0x20** | **puntatore al blocco attributi** |
| +0xD8 | −0x14 | vtable `0x015AAFDC` |
| +0x14 | **−0xD8** | int16 **CA** (abilità attuale, 1-200) |
| +0x16 | **−0xD6** | int16 **PA** (abilità potenziale, 1-200; −1…−10 = a intervallo) |
| +0xEC | 0 | **persona** (vtable `0x015AB12C`, tabella sopra) |

CA e PA trovate con l'analisi statistica (scheda Persone → "Trova CA e PA") su 3000 giocatori:
la CA ha accordo 0,874 con la media degli attributi, la PA è ≥ CA nel 100% dei casi.
Del Piero: CA 164, PA 188.

Attenzione: un blocco letto a partire dalla persona sconfina nell'oggetto successivo.

## Blocco attributi

`attributi = *(persona − 0x20)`. Esempio Del Piero: `0x200CA8C8`.

Valori su scala **1-100**: il gioco mostra `(valore + 2) // 5` (83 → 17, 98 → 20). Per scrivere: valore × 5.
Trovato con la ricerca valori a 3 livelli: 36/36, conferma 94% su 300 persone.
Mappa verificata su Del Piero (36/36) e Buffon (33/33). **Scrittura verificata nel gioco**:
Finalizzazione e Marcatura di Del Piero modificate dall'editor compaiono nel profilo.
L'elenco completo, con i nomi in italiano, è in `backend/player.py`.

| Offset | Contenuto |
|---|---|
| +0x00 … +0x13 | vtable (`0x01547AA4`, `0x01547A94`, `0x01547A6C`, `0x01547A60`, `0x01547A38`) |
| +0x14 | int32 **ID giocatore** (8074 Del Piero, 11133 Buffon; uguale a persona +0x14) |
| +0x18 | int32 ? (828 Del Piero, 1234 Buffon) |
| +0x1C … +0x34 | **ruoli** 1-20 (+0x1C = portiere; gli altri da mappare) |
| +0x35 … +0x6B | **55 attributi** 1-100 |
| +0x6C | fine del blocco (0x70 byte); il blocco successivo inizia subito dopo |

Ordine degli attributi da +0x35 (è l'ordine interno di FM):
Cross, Dribbling, Finalizzazione, Colpo di testa, Tiri da lontano, Marcatura, Senza palla, Passaggi,
Rigori, Contrasti, Creatività, Bloccare tiri, Palle alte, Autorità in area, Comunicazione, Rinvii,
Rilanci, **sconosciuto (+0x46)**, Intuito, Decisioni, Uno contro uno, Posizione, Riflessi, Gioco di prima,
Tecnica, Piede sinistro, Piede destro, Fantasia, Calci d'angolo, Gioco di squadra, Impegno, Lanci lunghi,
Eccentricità, Uscite, Resp. di pugno, Accelerazione, Calci di punizione, Forza, Resistenza, Velocità,
Elevazione, Carisma, Scorrettezza*, Equilibrio, Coraggio, Costanza*, Aggressività, Agilità,
Partite importanti*, Predisposizione infortuni*, Versatilità*, Integrità fisica, Determinazione,
Freddezza, Concentrazione. (* = nascosto)

## Oggetto nome/cognome (0x30 byte)

Sono tutti consecutivi in memoria, uno ogni 0x30 byte. Un array di puntatori
(es. `0x1385EB50`) li elenca in ordine.

| Offset | Tipo | Contenuto | Esempio |
|---|---|---|---|
| +0x00 … +0x10 | vtable | 5 vtable | `0x0150FF24`, `0x0150FF14`, `0x0150FEEC`, `0x0150FEE0`, `0x0150FEB8` |
| +0x14 | int32 | ? | 8074 |
| +0x18 | int32 | ID univoco (consecutivo) | 68334 |
| +0x1C | ptr | costante | `0x0166A398` |
| +0x20 | ptr | costante | `0x0166A38C` |
| +0x24 | ptr | record nella lista dei nomi | `0x18BEEB04` |
| +0x28 | ptr | costante (database?) | `0x17AB7060` |
| +0x2C | int32 | | 1 |

## Record della lista dei nomi (0x14 byte)

| Offset | Tipo | Contenuto |
|---|---|---|
| +0x00 | u16, u16 | 1, 1 |
| +0x04 | u16, u16 | 9, 10 (variano) |
| +0x08 | ptr | stringa UTF-16 del nome |
| +0x0C | ptr | record successivo |
| +0x10 | ptr | record precedente (+0x0C) |

## Tabella hash dei nomi

Ogni voce: `u32 hash`, `ptr voce successiva`, `ptr record (sopra)`, `u32 0`, poi la stringa UTF-16.

## Allenatori umani (vtable `0x015AE024`)

Sono gli unici oggetti con questa vtable: uno per ogni utente (con due squadre allenate: 2 oggetti, a 0x3A4 byte).
Trovati partendo dalla stringa "Zichittella".

| Offset | Contenuto |
|---|---|
| +0x2C / +0x30 | nome / cognome (come la persona dei giocatori) |
| +0x70 | squadra (vtable `0x015A9E0C`) |
| +0xA0 | lista contratti → `[0]` contratto (vtable `0x012A7F74`), **club a +0x08** |

L'editor li usa per la sezione "Squadre allenate" della barra laterale.

## Nazione (vtable `0x015AA73C`)

Trovata confrontando italiani e brasiliani: tutti i 93.244 giocatori ce l'hanno.

| Offset | Contenuto | Esempio |
|---|---|---|
| +0x20 / +0x30 / +0x40 | rif. nome (record a +0x28, come i club) | "Italia" |
| +0xB0 | rif. sigla | "ITA" |
| +0xBC | rif. aggettivo | "italiano" |

## Club

Trovati con la vtable **`0x015996C4`** (12.813 club). Gli oggetti club sono consecutivi ogni **0x1F4** byte.
Esempio: Juventus `0x16FBD19C` (891 puntatori del gioco puntano qui).

| Offset | Tipo | Contenuto | Juventus |
|---|---|---|---|
| +0x00 … +0x10 | vtable | 5 vtable | `0x015996C4`, `0x015996B0`, `0x01599688`, `0x0159967C`, `0x01599654` |
| +0x14 | int32 | ID univoco | 1139 |
| +0x18 | int32 | indice | 753 |
| +0x20 | rif. nome | nome lungo: `vt 0x0166A398`, `vt 0x0166A38C`, **record** | → "Juventus" |
| +0x30 | rif. nome | nome corto (stessa forma) | |
| +0x40 | rif. nome | nome breve (stessa forma) | |
| +0xDC | ptr | database (`0x17AB7060`, uguale in tutti gli oggetti) | |

Nome del club = stringa a `*(*(club + 0x28) + 0x08)`.

### Informazioni di base del club

Trovate con statistiche su 12.813 club (correlazione con spettatori e reputazione). Juventus / Chelsea / Venezia.

| Offset | Tipo | Contenuto | Juve | Chelsea | Venezia |
|---|---|---|---|---|---|
| +0x50 / +0x54 | ptr / int32 | **colori sociali**: array di ARGB `0xFFRRGGBB` / quanti (3) | nero, bianco, rosso | bianco, blu, blu | verde, nero, arancio |
| +0x68 / +0x6C | ptr / int32 | **squadre** del club (vtable `0x015A9E0C`) / quante | 3 | 3 | 3 |
| +0xE0 | byte | **scuola calcio giovanile** 0/1 (verificato: Juve 1 → "+ Scuola calcio giovanile") | 1 | 1 | 0 |
| +0xE1 | byte | **strutture giovanili** 1-20 (255 = non impostato) (verificato: Juve 20 → "avanzatissime") | 20 | 15 | 9 |
| +0xE2 | u16 | **anno di fondazione** | 1897 | 1905 | 1907 |
| +0xE8 | byte | 1-20, quasi sempre 10, non correlato alla grandezza del club: ? | 15 | 18 | 14 |
| +0xEA | byte | **stato** 1 professionisti, 2 semi-pro, 3 dilettanti | 1 | 1 | 1 |
| +0xEB | byte | **strutture di allenamento** 1-20 (**scrittura verificata**: Juve 5 → "poco più che sufficienti") | 18 | 20 | 10 |
| +0xF0 | int32 | **abbonati** (0 per molti club) | 12.840 | 28.000 | 0 |
| +0xF4 | int32 | **media spettatori** | 30.469 | 42.300 | 2.755 |
| +0xF8 | int32 | **minimo spettatori** | 17.450 | 30.000 | 1.600 |
| +0xFC | int32 | **massimo spettatori** | 60.000 | 52.875 | 5.074 |

**Reputazione**: sta nell'oggetto squadra, `u16` a **squadra +0x70** (0-10000).
Milan 9700, Barcellona/Inter/Real 9500, Chelsea 9200, Juve 8500, Venezia 3650; riserve e giovanili = metà.
Il gioco la mostra a parole: Juve 8500 = "Continentale".

### Riferimenti a stringhe (12 byte)

`vt 0x0166A398`, `vt 0x0166A38C`, `ptr record lista nomi`. Il record `0x03EBC118` è la stringa vuota.
Attenzione: questi puntatori cambiano spesso e ingannano lo scanner (sembrano numeri da 60-120 milioni).

## Finanze

**I soldi in memoria sono in sterline (int32)**, e il gioco li mostra **moltiplicati per 1,45**
(cambio sterlina/euro di FM2008, anche se a schermo il simbolo resta "£"). Per questo nessuna ricerca
della cifra mostrata funziona: va cercata la cifra divisa per 1,45. Trovato con una ricerca a rapporto
(coppie "questo mese / mese scorso" con lo stesso fattore per 7 voci diverse).

Le cifre viste in sessioni diverse (Bilancio £233M, poi £38M, budget £120M, poi £15M) venivano da partite diverse.

### Valuta mostrata dal gioco

Il fattore non è fisso: dipende dalla valuta scelta in Opzioni → Preferenze (il simbolo resta "£").
- **`0x018FAE88`** u32 = indice della valuta scelta. Verificato cambiandola: dollaro 24, sterlina 0, euro 54
  (nel gioco ci sono tre voci "euro", tutte a 1,45).
- Tabella delle valute a **`0x01B227CC`**, una voce ogni **0x78** byte: +0x00 u32 (3 o 4), +0x04 double = cambio
  rispetto alla sterlina (sterlina 1, euro 1,45, dollaro 1,9), poi altri due double (cambio arrotondato, ?).

Cifra mostrata = valore in memoria × `tabella[indice].cambio`. L'editor lo legge da solo.

### Oggetto finanze del club

`finanze = *(club + 0x11C)`, vtable **`0x015994B4`**. Juventus: `0x056AAE90`.
Circa un club su tre ha l'oggetto finanze (i club minori no).

| Offset | Tipo | Contenuto | Juventus (×1,45) |
|---|---|---|---|
| +0x00 | vtable | `0x015994B4` | |
| +0x08 | ptr | il club (controllo) | `0x16FBD19C` |
| +0x04 | int32 | **saldo** (Bilancio) | 22.041.900 → £31.960.755 |
| +0x40 | int32 | **fondo campagna acquisti rimanente** | 10.349.058 → £15.006.134 |
| +0x44 | int32 | **fondo campagna acquisti stagione** | 10.344.827 → £14.999.999 |
| +0x48 | int32 | % entrate del mercato disponibile | 90 |
| +0x4C | int32 | ? | 17.000 |
| +0xB8 | int32 | **budget ingaggi** senza settore giovanile, **a settimana** | 814.253 → ×52×1,45 = £61.394.676/anno |
| +0xC0 | int32 | spesa attuale ingaggi, a settimana (ricalcolata dai contratti) | 657.578 → £49.581.381/anno |
| +0xFC | int32 | finanziamento settore giovanile, a settimana | 476 → £35.890/anno |

Il gioco mostra "Totale budget per gli ingaggi" = (+0xB8 + +0xFC) × 52 × 1,45.

**Scrittura verificata**: saldo +0x04 = 50.000.000 → Bilancio £72.500.002 nel gioco.

### Voci mensili (copia vista a `0x2F22722C`)

Una voce ogni 16 byte: `questo mese`, `mese scorso`, `stagione`, `stagione scorsa` (int32, sterline).
Ordine entrate: Incassi, Abbonamenti, Diritti TV, Merchandising, Giocatori ceduti, Premi, Investimenti,
Interessi, Sponsorizzazione, Incassi partita, Permessi, Raccolta fondi, Altro, Totale; poi le uscite
(Stipendio, Costi non legati al calcio, …). Subito prima: budget stagione, rimanente, saldo, due valori
legati agli ingaggi (814.729 e 657.578: budget ingaggi? da verificare). Non è ancora chiaro se questa
è la tabella originale o una copia: l'oggetto finanze ha valori collegati da +0x58 in poi.

## Ruoli (nel blocco attributi, valori 1-20)

Verificati con statistiche su 93.244 giocatori e sulle schermate Ruoli di Del Piero e Grygera.
In FM2008: 20 = Naturale, 15-17 = Bravo, ~11 = Si adatta a fatica, ~7 = Fuori ruolo.

| Offset | Ruolo | | Offset | Ruolo in campo |
|---|---|---|---|---|
| +0x1C | Portiere | | +0x28 | Difensore sinistro |
| +0x1D | Libero | | +0x29 | Difensore centrale |
| +0x1E | Difensore | | +0x2A | Difensore destro |
| +0x1F | Mediano | | +0x2B | Mediano centrale |
| +0x20 | Centrocampista | | +0x2C | Centrocampista sinistro |
| +0x21 | Trequartista | | +0x2D | Centrocampista centrale |
| +0x22 | Attaccante | | +0x2E | Centrocampista destro |
| +0x23 | Esterno a tutta fascia | | +0x2F | Trequartista sinistro |
| +0x24 | Libero di svariare | | +0x30 | Trequartista centrale |
| +0x25 | Lato destro | | +0x31 | Trequartista destro |
| +0x26 | Lato sinistro | | +0x32 | Punta |
| +0x27 | Lato centrale | | +0x33 | Esterno sinistro |
| | | | +0x34 | Esterno destro |

## Altri campi della parte giocatore (offset dalla persona)

| Offset | Tipo | Contenuto | Esempio |
|---|---|---|---|
| −0xE4 | u16 | **condizione** 0-10000 | Grygera 6250 → 63% |
| −0xE2 | u16 | **ritmo partita** 0-10000. **Verificato**: con condizione e ritmo a 10000 il gioco mostra 100% (solo condizione: 95%) | Del Piero 5900 |
| −0xD8 / −0xD6 | int16 | CA / PA | |
| −0xC8 | int32 | **valore** (sterline, ×1,45) | Ronaldinho 27.056.394 → £39,2M; Del Piero 5.379.966 |
| −0xC4 | int32 | **prezzo richiesto** dal club IA (sterline). −1 = club dell'utente (tutti e 85 i giocatori Juve), 0 = non calcolato (~metà dei giocatori) | Ronaldinho 100.000.000; Torres 85.729.592 |
| −0xD0 | u16 | **peso** (kg) | Del Piero 73 |
| −0xCE | u16 | **altezza** (cm) | Del Piero 173 |
| −0xEC + 0x18C | ptr | lista contratti → `[0]` = contratto | |

Nota: con la sola condizione a 10000 il gioco mostra 94-95%: per il 100% serve anche il ritmo partita (−0xE2).

## Lista contratti e prestiti

`lista = *(persona − 0xEC + 0x18C)`, numero di elementi a `persona − 0xEC + 0x190`.

| Elementi | Significato | Quanti (partita di prova) |
|---|---|---|
| 1 contratto | normale | 76.903 |
| contratto + oggetto **prestito** (vtable **`0x0154CF9C`**, club a **+0x08**) | in prestito: il contratto è col club proprietario, il prestito punta al club che lo usa | 4.205 |
| 2 contratti | **comproprietà** (stesso stipendio in entrambi) | 140 |

Il gioco mette il giocatore in prestito nella rosa di **entrambi** i club: prima squadra del club che lo
usa, e di solito riserve del club proprietario (Marchisio: Empoli + Juventus Ris.).

## Contratto (vtable `0x012A7F74`, 0x68 byte)

`contratto = *( *(persona − 0xEC + 0x18C) )`. Soldi in sterline.

| Offset | Tipo | Contenuto | Del Piero |
|---|---|---|---|
| +0x10 | int32 | **stipendio settimanale** (il gioco mostra ×52, arrotondato) | 66.843 → £3,5M/anno |
| +0x14 / +0x18 | vtable data + data | **inizio** | 15/10/2003 |
| +0x1C / +0x20 | vtable data + data | **scadenza** | 30/06/2008 |
| +0x48 | int32 | premio presenza | 6.684 → £6.750 |
| +0x4C | int32 | premio gol | 6.684 → £6.750 |
| +0x50 | int32 | premio porta inviolata? (Buffon 23.872) | |

## Morale e infortuni

| Dove | Tipo | Contenuto |
|---|---|---|
| persona −0xA4 | byte | **morale** 0-20: Basso 5-8, Ok 9-12, Buono 13-15, Molto buono 16-18 (23 giocatori). **Scrittura verificata**; il gioco lo ricalcola ogni giorno |
| persona −0xEC + 0x30 | ptr | **stato** del giocatore |
| stato +0x10 / +0x14 | ptr / int32 | lista infortuni / numero di infortuni |
| lista[i] (passo 4) | ptr | oggetto infortunio, vtable `0x0129ACC4` (puntato solo da qui) |
| infortunio +0x08 | ptr | tipo di infortunio (tabella del gioco) |
| infortunio +0x10 | u16 | durata stimata in giorni (Grygera 58, "circa 2 mesi"). **Non scende col tempo**: azzerarlo cambia solo l'etichetta da rossa ad arancione |
| infortunio +0x12 | u16 | durata totale in giorni |

La condizione mostrata è arrotondata per eccesso (6.149 → 62%) e ha un tetto (~95% in preseason
anche con 10.000 in memoria).

Comportamento verificato in gioco: azzerando i giorni di stop l'etichetta "Inf" passa da rossa ad arancione
(in recupero). Per gli infortunati il gioco ricalcola la condizione ogni giorno in base al recupero.

**Guarigione**: si porta a 0 il numero di infortuni (stato +0x14). Ogni oggetto infortunio è puntato
solo dalla lista del giocatore, quindi nessun'altra parte del gioco lo usa.

## Squadre (prima squadra, riserve, giovanili)

Oggetti con vtable **`0x015A9E0C`**, uno per squadra (Juventus: prima squadra, riserve, Primavera).
"Juventus Ris." e "Juventus Prim." non sono club a parte: sono testi composti dall'interfaccia.

| Offset | Tipo | Contenuto |
|---|---|---|
| +0x38 | ptr | club (vtable `0x015996C4`) |
| +0x41 | byte | 0 = prima squadra, 1 = altre |
| +0x43 | byte | limite d'età: 100 = nessuno (riserve), 20 = Primavera (Under 20) |
| +0xB0 | vtable | elenco giocatori (`0x015A9B58`) |
| +0xB4 | ptr | array di oggetti giocatore (persona − 0xEC) |
| +0xB8 | int32 | numero di giocatori |

Un giocatore può comparire in più rose (prima squadra e riserve, ma anche nazionali: anche loro sono
"squadre" di un "club"). Per la rosa si usa quella del club del contratto, la più importante se più d'una.
Il contratto punta al club a **+0x08**.

## Data del gioco

Data corrente in un punto fisso di fm.exe: vtable data `0x0154E4C0` a `0x019242EC`, giorno e anno a
**`0x019242F0`** (4/7/2007). **Verificata**: le età calcolate coincidono con quelle del gioco.

Valore e prezzo richiesto trovati con la correlazione con la CA su 93.244 giocatori (r ≈ 0,7).
Il prezzo richiesto ha mediana = 1,0 × valore, ma per i big può arrivare a 3-13 volte
(tetto osservato 147.750.000). Il prezzo è −1 per tutti i giocatori dei club guidati da un utente, anche quelli in prestito (vedi sotto, Allenatori umani). **Verificato**: l'offerta per Modrić al prezzo richiesto è stata accettata. Il gioco lo ricalcola nel tempo (Real Madrid 147.750.000 → 146.750.000).
**Attenzione: è solo il prezzo mostrato.** Scriverlo (anche bloccandolo ogni 0,1 s) non cambia le decisioni:
il Milan ha rifiutato €37,5M per Kaká con il campo bloccato a 25.877.785 (= valore). L'IA ricalcola il prezzo
quando valuta l'offerta; per rendere un giocatore acquistabile vanno cambiati i dati da cui dipende
(stato nella rosa, lista trasferimenti… da trovare).

## Tattiche (file .tac)

Lette dai file salvati in `Documenti\Sports Interactive\Football Manager 2008\tactics` (non dalla memoria:
lì ci sono le tattiche di tutte le squadre e le posizioni standard si ripetono centinaia di volte).
Formato decodificato confrontando due salvataggi che differivano solo per la freccia del mediano.
Il lettore è `backend/tactics.py`.

| Dove | Contenuto |
|---|---|
| +0x02 | `cat.` |
| +0x0A | nome: u32 lunghezza, UTF-16, u16 0; poi autore nello stesso formato |
| poi | 4 byte + 0x39 byte (portiere / impostazioni di squadra, da capire) |
| poi | **10 blocchi da 0x51 byte**, uno per giocatore di movimento |

Blocco giocatore:

| Offset | Contenuto |
|---|---|
| +0x1D | 12 coppie (x, y) senza palla, una per zona della palla (campo 0-120) |
| +0x35 | 12 coppie (x, y) con la palla, freccia compresa |
| +0x4D | u16 **posizione di partenza**, u16 **destinazione della freccia** (uguali = nessuna freccia) |

Posizione u16: byte basso = fila (0x04 difesa, 0x08 mediani, 0x10 centrocampo, 0x20 trequarti, 0x40 attacco)
+ 0x80 se colonna sinistra; byte alto = colonna (0x01 centro-sinistra, 0x02 centro, 0x04 centro-destra, 0x08 destra).
Verificato sulla tattica "Asimetricna 2": coincide con la schermata del gioco.

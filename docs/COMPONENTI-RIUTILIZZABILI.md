# Inventario dei componenti riutilizzabili — Mappa del Feudo

Analisi 2026-12-01, baseline [453d64e](https://github.com/halmob01/sito-feudo/commit/453d64ea596bc91ef2f55115ddcf926747fe6d5f). Destinatari: progettisti e agenti che realizzano altri giochi didattici. Non è un piano di refactoring approvato. Il runtime originale è un unico HTML; non esiste qui un motore gestionale esportabile già separato.

## Legenda

- **P**: portabile come concetto o funzione con poche dipendenze, dopo test e verifica dei diritti.
- **E**: estrarre con un confine API esplicito; dipendenze da stato/DOM/tema da separare.
- **D**: dati e design da adattare, non importare come regole universali.
- **X**: non riusare l'implementazione; conservare al massimo il requisito.
- Priorità A = prima di costruire un nuovo gestionale; B = arricchimento; C = soltanto se necessario. I numeri di riga si riferiscono alla baseline, non a main futuro.

## 1. Simulazione e ciclo ludico

| ID | Sorgente | Funzione e contratto attuale | Applicazioni | Esito / vincoli |
|---|---|---|---|---|
| F01 | [TURNS, CH, newState, beginTurn](../index.html#L239-L317) | 16 turni, 8 capitoli, 2 ordini rinnovati a turno; stato iniziale e risorse; progressione temporale | Campagne storiche, gestionali territoriali | E/A: separare calendario, risorse, ruolo, budget azioni; non ridurre a scene lineari |
| F02 | [EVENTS, O, eventFor, doChoice](../index.html#L391-L575) | Evento a tre alternative, etichette delle intenzioni; esito condizionato allo stato; delta, motivazione, crisi e regia | Dilemmi economici, rapporti di potere, migrazioni | E/A: dichiarare precondizioni e conseguenze; mantenere alternativa rischiosa e risposta allo stato. Le funzioni storiche sono D |
| F03 | [ORDERS, nextEv, advice](../index.html#L329-L369) | Catalogo dinamico, disponibilità condizionata, costi e benefici, categorie, preavvisi | Costruire, investire, negoziare, mantenere riserve | E/A: funzione di stato e catalogo dati; sblocchi e costo opportunità. Separare ordini da eventi; non fondere in una singola scelta |
| F04 | [applyD, snap, diffChips](../index.html#L289-L308) | Mutazioni con saturazione 0–100 e limiti strutturali; delta effettivi | Indicatori, feedback quantitativo, log | E/A: muta lo stato; separare calcolo/commit; limiti dichiarativi. Non chiamare 0–100 quantità fisiche |
| F05 | [tick](../index.html#L370-L390) | Semina/raccolto, consumo, rendite dei campi, costo dei fedeli, erosione sicurezza e favore, effetti su contadini | Pressioni endogene, pianificazione nel tempo | E/A: regole periodiche configurabili; conservazione contabile se quantità reali; evitare saturazione che nasconde deficit |
| F06 | [checkCrisis](../index.html#L309-L316) | Granaio/sicurezza/contadini/favore a zero: penalità, recupero minimo, crisi contate; partita prosegue | Fallimento non terminale, recupero, rischio | E/A: distinguere crisi ripetibili, soglie e recupero; test multipli azzeramenti e nessun vicolo cieco |
| F07 | [confirmOrder, endTurn, nextStep](../index.html#L1805-L1838) | Esecuzione ordini selezionati, budget, log, tick, quiz ogni due turni | Orchestrazione della partita | E/A: separare core puro, eventi visuali e renderer; ricalcolare validità dopo ogni ordine, non fidarsi della lista iniziale; test costi e salvataggi |
| F08 | [feudoScore, totalScore, ending](../index.html#L577-L595) | Punteggio gestione + quiz, premi strutturali e penalità crisi/undo, finali a soglia | Incentivi e profili finali | D/A: ribilanciare per altri obiettivi; non premiare automaticamente ricchezza/potere; gestione distinta da apprendimento; non trattare token client come prova |
| F09 | [CH e quiz](../index.html#L243-L280), [vQuiz e afterQuiz](../index.html#L1662-L1669) | Contesto storico breve, domanda di capitolo, feedback; alternanza con gioco | Verifica formativa incorporata | D/B: rivedere semantica, fonti e distrattori; distribuzione durante partita, non blocco di letture |

## 2. Interfaccia, mappa e feedback

| ID | Sorgente | Che cosa fa | Applicazioni | Esito / vincoli |
|---|---|---|---|---|
| F10 | [CSS e layout](../index.html#L1-L235), [renderHud, renderProgress](../index.html#L1521-L1544) | Mappa dominante, indicatori compatti, delta, progresso per capitoli/turni, responsività | Shell gestionale con pochi indicatori | E/A: separare tema e layout, mantenere contrasto e focus; misurare viewport reale |
| F11 | [vEvent, vResult, vMap, vTick](../index.html#L1599-L1662) | Evento con posta in gioco; esito; due ordini con anteprima aggregata, avviso e rischi; fine turno | Ciclo UX leggibile e ripetibile | D/A: mantenere ordine e separazione delle azioni. Anteprima degli ordini, non rivelazione automatica dell'esito futuro |
| F12 | [drawTargets, tileFor, FX_TILE](../index.html#L1419-L1438), [click canvas](../index.html#L1505-L1519), [togglePick](../index.html#L2104-L2109) | Hotspot da ordini disponibili, selezione condivisa mappa/lista | Mappa interattiva, luoghi di lavoro e costruzione | E/A: coordinate e regole generiche; alternativa DOM/tastiera e touch; non confondere animazione con azione |
| F13 | [drawVilla, drawCastle, drawChurch, drawField, drawHouse](../index.html#L1360-L1418) | Geometria canvas, livelli di sviluppo e miniature medievali | Asset e visualizzazione dello stato | E/B: trasformare in simboli neutri o adattare renderer; validare epoca e diritti, nessuna dipendenza dal punteggio |
| F14 | [walker, playAnim, stepEnt, update](../index.html#L1251-L1335), [frame](../index.html#L1505-L1511) | Movimento su percorso, ritardi, consegne, partenze, arrivi, particelle, danni illustrati | Trasporto, migrazioni, messi, sviluppo edilizio | E/B: separare regia da simulazione e dal clock; usare bottega Laika se possibile; pausa, stop, reduced motion e reload; non importare animazioni continue alla cieca |
| F15 | [Prologo, pS1…pS8](../index.html#L1880-L2058), [vTut](../index.html#L1564-L1592) | SVG narrativi e tutorial pratico con partita di prova | Onboarding, pillole di contesto animate | D/B: tutorial breve non valutato; conservare distinzione fra prova e salvataggio vero |

## 3. Infrastruttura

| ID | Sorgente | Che cosa fa | Applicazioni | Esito / vincoli |
|---|---|---|---|---|
| F16 | [save/load/wipe](../index.html#L1218-L1220), [hist, back](../index.html#L1776-L1785) | Snapshot locale, cronologia limitata, penalità ripensamento | Ripresa/annullamento | E/B: schema versionato e validazione/replay, salvataggi incompatibili preservati; non copiare il solo JSON.parse |
| F17 | [tr, AR, PAT](../index.html#L622-L665), [translateDOM, applyLang](../index.html#L1732-L1749) | Dizionario, pattern dinamici, lingua persistente, RTL e nuovo render | Localizzazione giochi | E/B: preferire chiavi e parametri, copertura testo, aria, canvas e fallback controllato; mai un riquadro di traduzioni a parte |
| F18 | [boardHTML, vEnd, vBoard](../index.html#L1676-L1731), [showWinner](../index.html#L1870-L1879) | Classifica, risultati, celebrazione | Motivazione e lavoro di classe | D/B: preservare UX e separazione quiz/gestione; pseudonimi e consenso; non confondere punteggio con voto |
| F19 | [makeToken/parseToken](../index.html#L598-L621), [unlock, makeSheetDb, initCaps](../index.html#L2097-L2210) | Token client con hash non crittografico, accesso docente lato client, invio a foglio remoto, compatibilità artifact | Requisiti di classifica e sessioni | X: non copiare hash/password, endpoint, account, integrazione remota o polling; usare backend con autorizzazione server, RLS, rate limit, minimizzazione dati; nessun invio per default |
| F20 | [index.html](../index.html#L1-L5) | Contatore remoto caricato al boot | Nessun requisito di gameplay | X: non trasferire tracking o URL esterni |

## 4. Percorso di adozione per Feudo II

1. **Contratto di parità ludica**: definire ruolo, almeno 8–12 turni per il prototipo (16 nel riferimento), evento, budget ordini, evoluzione periodica, crisi recuperabili, avvisi e obiettivo. Nessun nuovo motore narrativo sostitutivo. Il numero definitivo di turni e il target temporale dipendono da prova reale, non sono validati.
2. **Confrontare prima Laika**: `src/core/turns.js` copre già parte importante di F01–F07; evitare un terzo core. Usare catalogo di azioni/eventi dichiarativo; testare la differenza di ordine tra evento → ordini → tick e allocazione → esito → evento → mercato. Se serve un'estensione generica, farla nel kit con test. Non presumere che tutto sia drop-in.
3. **Prototipo verticale**: 3 turni, 2 ordini per turno, una scelta che rende necessario cambiare il piano, mappa con hotspot e alternativa lista, almeno una costruzione persistente; salvataggio. Verificare che un ciclo funzioni prima di aggiungere tutti i contenuti storici.
4. **Bilanciamento e adozione**: tre strategie contrastanti, nessuna dominante su tutto, una strategia adattiva praticabile, almeno una crisi con strategia rigida, almeno una scelta a rischio, ogni ordine utile in un contesto. Non premiare solo il tempo o il numero di click. Integrare verifica formativa, IT/AR e classifica separata; revisione indipendente, browser mobile e prova con studenti.

Riferimenti correlati: [Laika, kit](https://github.com/halmob01/laika/blob/main/docs/CREARE-UN-GIOCO.md), [Laika, regole ludiche](https://github.com/halmob01/laika/blob/main/docs/laika/GIOCHI.md), [Feudo II, importazione](https://github.com/halmob01/Sito-anno-mille/blob/main/docs/RIUSO.md).

## 5. Limiti e manutenzione

Ispezione statica del monolite e README; nessuna partita eseguita, nessuna misura dei tempi o prestazioni, nessuna verifica licenze o backend, nessuna modifica runtime. Le righe di riferimento sono indicative; i nomi delle funzioni sono il riferimento stabile. Non garantisce portabilità immediata. Aggiornare questo inventario quando si estrae un componente (API, versione, dipendenze, test, progetto che lo usa). Non alterare gli originali per un riuso non ancora approvato.

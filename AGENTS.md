# Istruzioni per gli agenti

## Riuso rapido: cosa c'è in questa repository

Gestionale storico originale: 16 turni, evento e due ordini per turno. Il runtime è monolitico.

**Da recuperare o valutare:** `index.html`: `ORDERS`, `EVENTS`, `tick`, `checkCrisis`, `nextEv`, `confirmOrder`, `feudoScore` (F01–F09): ciclo, eventi, costi, crisi, punteggio. `drawTargets`, `playAnim`, `walker` (F12–F15): hotspot e regia della mappa.

**Da non copiare / limiti:** Non copiare tutto l'HTML: stato/DOM/tema accoppiati. Non importare contatore, integrazione Google Sheets, token o autenticazione client (F19–F20). Per un seguito preservare le meccaniche, non solo il CSS.

**Inventario completo:** [docs/COMPONENTI-RIUTILIZZABILI.md](docs/COMPONENTI-RIUTILIZZABILI.md). Gli ID rimandano alle voci con percorsi, API, dipendenze, applicazioni e priorità. Leggere il sorgente e i test al commit scelto prima di importare; questo indice è autosufficiente e non richiede altri cataloghi.

## Controllo di riuso prima dell'implementazione

Prima di un nuovo gioco, di un cambio di motore o di una funzionalità riutilizzabile, leggere [l'inventario locale](docs/COMPONENTI-RIUTILIZZABILI.md). Consultare il sorgente e i test dei candidati, non solo il nome della repository o il README. Registrare in `docs/DECISIONE-RIUSO.md` o in un ADR equivalente: requisiti e ciclo utente, repo/percorso/commit dei candidati, comportamento da preservare, lacune, licenze, decisione motivata (riuso/adattamento/estensione/nuovo), prove e limiti. Non inserire riferimenti privati o dati riservati in documenti pubblici.

Per giochi gestionali, confrontare [Mappa del Feudo](https://github.com/halmob01/sito-feudo) come riferimento di game design e [il kit Laika](https://github.com/halmob01/laika/blob/main/docs/CREARE-UN-GIOCO.md) come candidato infrastrutturale. Un motore narrativo a scene non sostituisce un ciclo gestionale ricorrente. Per un seguito, verificare parità delle meccaniche e un prototipo verticale prima di estendere i contenuti. Test di correttezza, numero di percorsi o bot non sostituiscono il collaudo con utenti. Le regole locali e le decisioni approvate restano vincolanti; questo controllo non autorizza modifiche al gioco o al canone.

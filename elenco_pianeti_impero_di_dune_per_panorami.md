# Elenco dei Pianeti dell'Impero di Dune per le Scene di Superficie

Di seguito trovi tutti i **22 sistemi planetari** dell'Impero di Dune presenti nel database dell'applicazione, con il rispettivo identificativo (`id`), lo stato attuale dei file panoramici, il prefisso file atteso nella cartella `img/` e una breve scheda ambientale per guidare la generazione delle immagini equirettangolari (rapporto **2:1**, proiezione 360° × 180°).

| # | Pianeta | ID Sistema (`id`) | Prefisso File in `img/` | Stato Attuale | Bioma e Caratteristiche Visive per la Scena |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | **Arrakis (Dune)** | `arrakis` | `img/arrakis01.jpg` ... `04.jpg` | **Completato (4 scene)** | Deserto profondo color sabbia e ocra, grandi dune eoliche, bastioni rocciosi (Muro Scudo) e cielo luminoso carico di pulviscolo di spezia. |
| 2 | **Caladan** | `caladan` | `img/caladan01.jpg` ... | Da creare | Oceani vasti e burrascosi, scogliere verdi, foreste pluviali, risaie di pundi, cielo nuvoloso e piogge torrenziali. |
| 3 | **Giedi Primo** | `giedi_prime` | `img/giedi_prime01.jpg` ... | Da creare | Megalopoli industriali brutali, ciminiere, raffinerie, cielo plumbeo e inquinato con luce solare debole e livida. |
| 4 | **Kaitain** | `kaitain` | `img/kaitain01.jpg` ... | Da creare | Giardini imperiali monumentali, architetture sfarzose in marmo e oro, cielo limpido dal clima artificialmente perfetto. |
| 5 | **Salusa Secundus** | `salusa_secundus` | `img/salusa_secundus01.jpg` ... | Da creare | Landa desolata e radioattiva, rocce vetrose, tempeste di polvere tossica e cielo sulfureo minaccioso. |
| 6 | **Ix** | `ix` | `img/ix01.jpg` ... | Da creare | Superficie montuosa e temperata/fredda punteggiata da grandi pozzi d'accesso tecnologici, oppure vaste caverne sotterranee illuminate artificialmente. |
| 7 | **Richese** | `richese` | `img/richese01.jpg` ... | Da creare | Paesaggio temperato con complessi industriali di precisione, torri di trasmissione e grandi specchi orbitali visibili in cielo. |
| 8 | **Wallach IX** | `wallach_ix` | `img/wallach_ix01.jpg` ... | Da creare | Steppe temperate, colline austere e architetture monastiche della Scuola Madre Bene Gesserit sotto un cielo azzurro pallido. |
| 9 | **Tleilax** | `tleilax` | `img/tleilax01.jpg` ... | Da creare | Paesaggio avvolto da foschie perenni e nubi basse, strutture organiche/biotecnologiche cupe e vegetazione brumosa. |
| 10 | **Lankiveil** | `lankiveil` | `img/lankiveil01.jpg` ... | Da creare | Catene montuose innevate, fiordi ghiacciati, mari artici e cielo freddo boreale. |
| 11 | **Ginaz** | `ginaz` | `img/ginaz01.jpg` ... | Da creare | Arcipelago tropicale, isole lussureggianti circondate da acque turchesi e cristalline, spiagge bianche e cielo luminoso. |
| 12 | **Tupile** | `tupile` | `img/tupile01.jpg` ... | Da creare | Vallate nascoste e montuose illuminate dalla luce rossastra/aranciata di una nana rossa, rifugio segreto delle Casate. |
| 13 | **Bela Tegeuse** | `bela_tegeuse` | `img/bela_tegeuse01.jpg` ... | Da creare | Altopiani aridi ma abitabili, rovine e accampamenti storici della migrazione Zensunni sotto un sole bianco-giallo. |
| 14 | **Rossak** | `rossak` | `img/rossak01.jpg` ... | Da creare | Giungla fittissima ed esotica con flora bioluminescente/tossica, vapori umidi e chiome arboree imponenti. |
| 15 | **Harmonthep** | `harmonthep` | `img/harmonthep01.jpg` ... | Da creare | Pianeta roccioso e battuto dai venti limitrofo a Caladan, con steppe fredde e orizzonti brulli. |
| 16 | **Parmentier** | `parmentier` | `img/parmentier01.jpg` ... | Da creare | Vaste pianure agricole coltivate, silos di rifornimento della Gilda e cielo sereno luminoso. |
| 17 | **Poritrin** | `poritrin` | `img/poritrin01.jpg` ... | Da creare | Pianeta dal clima mite e rigoglioso, fiumi ampi, architetture antiche e cielo sereno. |
| 18 | **Ecaz** | `ecaz` | `img/ecaz01.jpg` ... | Da creare | Foreste scultoree monumentali dai colori vividi, alberi colossali scolpiti e luce dorata filtrata tra le fronde. |
| 19 | **Grumman** | `grumman` | `img/grumman01.jpg` ... | Da creare | Terreni rocciosi e fortificazioni bellicose della Casa Moritani sotto una luce solare aranciata. |
| 20 | **Buzzell** | `buzzell` | `img/buzzell01.jpg` ... | Da creare | Distesa oceanica quasi infinita con pochi scogli affioranti, onde lunghe e cielo terso azzurro intenso. |
| 21 | **Junction** | `junction` | `img/junction01.jpg` ... | Da creare | Immensi spazioporti, bacini di attracco orbitali e strutture metalliche della Gilda Spaziale sotto una stella bianco-azzurra. |
| 22 | **Vecchia Terra** | `sol` | `img/sol01.jpg` ... | Da creare | Rovine silenziose e radioattive della culla dell'umanità, deserti di cenere, mari ritirati e cielo velato. |

---

### Note tecniche per l'aggiunta delle nuove scene
- **Risoluzione consigliata**: Immagini equirettangolari in formato `.jpg` con rapporto **2:1** (es. `2048×1024` o `4096×2048`).
- **Configurazione nel codice**: Quando aggiungi i file nella cartella `img/` (ad esempio `img/caladan01.jpg`, `img/caladan02.jpg`), basterà registrarli nell'oggetto `PLANET_PANORAMAS` dentro `index.html` per abilitare automaticamente l'indicatore `SCENA X / N` e la navigazione ciclica.
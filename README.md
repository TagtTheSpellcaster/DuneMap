# Mappa Stellare dell'Impero di Dune — Gilda Spaziale

![Version](https://img.shields.io/badge/version-1.2.1-E29A3B?style=flat-square)
![License](https://img.shields.io/badge/license-GPL--3.0-blue?style=flat-square)
![Three.js](https://img.shields.io/badge/Three.js-r128-000000?style=flat-square)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-3.x-38BDF8?style=flat-square)
![Yale BSC](https://img.shields.io/badge/Catalog-Yale_Bright_Star_Catalogue-10B981?style=flat-square)
![Web Audio API](https://img.shields.io/badge/Audio-Web_Audio_API-64748B?style=flat-square)

Applicazione web interattiva in 3D che simula la plancia di navigazione di un incrociatore Heighliner della Gilda Spaziale nell'universo di **Dune** (Anno 10191 A.G.). La mappa rappresenta in scala astronomica tutti i principali sistemi planetari citati nel ciclo di Frank Herbert, la Vecchia Terra (Sistema Solare), le stelle di riferimento principali, oltre 135 astri reali del **Yale Bright Star Catalogue (HR / BSC)** e la struttura completa della **Via Lattea**.

[Puoi usarla qui](https://tagtthespellcaster.github.io/DuneMap/)

---

## Caratteristiche principali

- **Universo 3D in scala astronomica e galattica**: Coordinate equatoriali reali (Ascensione Retta, Declinazione e distanza in anni luce rispetto al Sistema Solare) con possibilità di alternare istantaneamente tra **Scala Logaritmica** (ottimizzata per l'esplorazione continua dai sistemi vicini fino a oltre 6.000 AL) e **Scala Lineare Reale**, oltre alla visualizzazione opzionale dell'intera **Via Lattea** a spirale barrata con evidenziazione volumetrica del settore attuale.
- **Database canonico di Dune e Bright Star Catalogue**:
  - **22 sistemi dell'Impero di Dune**: Arrakis (Canopus / HR 2326), Caladan (Delta Pavonis / HR 7665), Giedi Primo (36 Ophiuchi B / HR 6402), Kaitain (Alpha Piscium / HR 596), Salusa Secundus, Ix (Alkalurops / HR 5733), Richese (Epsilon Eridani / HR 1084), Wallach IX, Tleilax, Lankiveil (Eta Cassiopeiae / HR 219), Ginaz (70 Ophiuchi / HR 6752), Tupile, Bela Tegeuse, Rossak, Harmonthep, Parmentier (Beta Hydri / HR 98), Poritrin, Ecaz (Alpha Centauri B / HR 5460), Grumman, Buzzell (Alpha Mensae / HR 2261), Junction e Vecchia Terra (Sol).
  - **Stelle principali e Catalogo HR**: Sirio (HR 2491), Alpha Centauri (HR 5459), Procione (HR 2943), Altair (HR 7557), Vega (HR 7001), Arturo (HR 5340), Aldebaran (HR 1457), Polaris (HR 424), Betelgeuse (HR 2061), Rigel (HR 1713) e oltre 135 stelle luminose del catalogo Harvard Revised filtrabili per magnitudine apparente visuale ($V_{mag}$).
- **Meccanica orbitale completa e gerarchia satellitare**: Visualizzazione ravvicinata dei pianeti in orbita prograda attorno alla propria stella — inclusi tutti i pianeti interni coerenti con l'ordine orbitale dichiarato nella lore (ad esempio *Arrakis* 3° pianeta di Canopus, *Richese* 4° pianeta di Eridani, *Bela Tegeuse* 5° pianeta di Kuentsing, *Ix* 9° pianeta di Alkalurops e *Wallach IX* 9° pianeta di Laoujin) — e dei relativi satelliti naturali attorno al pianeta madre (*Krelln* e *Arvon* attorno ad *Arrakis*, la *Luna* attorno alla *Terra*).
- **Motore di piegatura Holtzman**: Simulazione del salto interstellare a ipervelocità con tunnel particellare, deformazione del campo visivo (FOV) e sintetizzatore acustico Web Audio API con durata calibrata logaritmicamente sulla distanza reale del salto (da 0,5 s a 7,0 s fino a 718 AL; da 7,0 s a 14,0 s oltre 718 AL fino ai confini del catalogo).
- **Zero dipendenze di build**: Interamente contenuta in `index.html` (accompagnato dal file audio ambientale `background.mp3`) pronta per essere eseguita in qualsiasi browser moderno o pubblicata direttamente tramite GitHub Pages.

---

## Installazione e avvio

1. Clona o scarica questo repository:
   ```bash
   git clone https://github.com/TagtTheSpellcaster/DuneMap.git
   ```
2. Apri il file `index.html` in un browser web moderno (Chrome, Firefox, Edge, Safari) oppure servilo tramite un web server statico mantenendo `background.mp3` nella stessa directory.

---

## Istruzioni d'uso

### 1. Esplorazione dello spazio 3D e scala galattica
- **Rotazione orbitale**: Tieni premuto il tasto sinistro del mouse (o trascina con un dito su schermi touch) e muovi il puntatore per ruotare la visuale attorno al sistema selezionato.
- **Zoom**: Usa la rotella del mouse, il gesto *pinch-to-zoom* su dispositivi touch oppure il cursore **Zoom** all'interno del quadrante **Bussola Galattica** in basso a sinistra. Quando il livello **Galassia** è attivo, lo zoom-out si estende fino a abbracciare l'intera Via Lattea.
- **Centra vista**: Premi il pulsante **Centra** nella barra superiore per riportare immediatamente la telecamera in orbita ravvicinata attorno al sistema in cui ti trovi.

### 2. Barra ottica superiore (Controlli e strati visivi)
- **Scala (`LOGARITMICA` / `LINEARE REALE`)**: Commuta la proiezione radiale delle distanze nello spazio 3D.
- **Settori**: Attiva o nasconde il reticolo polare equatoriale e le linee verticali di proiezione che indicano l'elevazione (Declinazione) di ciascuna stella rispetto al piano di riferimento.
- **Rotte**: Mostra o nasconde le rotte commerciali degli Heighliner della Gilda Spaziale (evidenziate in verde).
- **Catalogo HR**: Attiva o disattiva la nuvola delle stelle del *Yale Bright Star Catalogue*.
- **Galassia**: Interruttore (normalmente disattivato all'avvio) che mostra la Via Lattea orientata astronomicamente sull'equatore celeste, tracciata tramite le stelle dello *Yale Bright Star Catalogue* e popolata da bracci a spirale e bulbo centrale, evidenziando con un mirino volumetrico il settore in cui ti trovi.
- **Etichette**: Mostra o nasconde le etichette fluttuanti delle stelle principali. Le etichette riportano la distanza relativa dal sistema in cui ti trovi attualmente e vengono occultate automaticamente quando passano dietro il disco di una stella o di un pianeta in primo piano.
- **Pianeti**: Mostra o nasconde le etichette dei pianeti (`ORB.1`, `ORB.2`, ...) e dei satelliti (`SAT.1`, `SAT.2`, ...) quando sei in prossimità di un sistema stellare.
- **Ambience**: Interruttore (normalmente disattivato all'avvio) che avvia o mette in pausa la riproduzione continua della traccia sonora ambientale `background.mp3`.
- **Audio**: Attiva o disattiva gli effetti sonori sintetizzati dell'interfaccia e la risonanza dei motori Holtzman durante i salti.

### 3. Selezione della destinazione e Salto Holtzman
All'avvio la nave si trova in orbita attorno ad **Arrakis (Dune)**. Puoi selezionare una destinazione in quattro modi diversi:
1. **Menu a tendina Destinazione** nella plancia di destra (**Calcolatore Rotta Holtzman**), dove ogni sistema riporta la distanza in anni luce dalla tua posizione attuale.
2. **Ricerca rapida**: Digita il nome di un pianeta, una stella, una casata o un codice catalogo (es. `HR 2491`) e usa i filtri **TUTTI**, **DUNE**, **PRINCIPALI** o **BSC (HR)**, oltre allo slider **Limite Vmag BSC**.
3. **Selezione diretta nello spazio 3D**: Fai clic direttamente su una stella nella mappa 3D o sulla sua etichetta.
4. **Selezione tramite rotta**: Quando sei in prossimità del sistema attuale, passa il cursore su una delle rotte verdi collegate al sistema per visualizzarne gli estremi e fai clic sulla linea per impostare la destinazione opposta.

Una volta selezionata la meta:
- Il pannello **Vettore di Piegatura** mostra la distanza esatta del salto, la distanza dalla Vecchia Terra, la durata stimata della piegatura, i dati spettrali, le coordinate galattiche ed equatoriali e l'archivio planetario.
- Premi il pulsante **ESEGUI SALTO VERSO [DESTINAZIONE] — [DISTANZA] AL ([DURATA]s)** in fondo alla plancia per attivare la piegatura dello spazio Holtzman e raggiungere la nuova orbita. I dati del sistema raggiunto restano consultabili nella plancia finché non selezioni una nuova destinazione.

---

## Licenza

Questo progetto è distribuito sotto licenza **GNU General Public License v3.0 (GPL-3.0)**. Consulta il file `LICENSE` o il testo ufficiale GNU GPL v3.0 per maggiori dettagli.

Il rumore ambientale è la sonificazione dei dati del buco nero di Perseo, realizzato dalla Nasa e scaricato da Wikimedia Commons, quindi rielaborato (passabasso 200 Hz, trasposizione 1 ottava sotto, intorno ai 70 Hz).

---

Officina degli Enigmi
Copyright © 2026 by Alessandro Valli

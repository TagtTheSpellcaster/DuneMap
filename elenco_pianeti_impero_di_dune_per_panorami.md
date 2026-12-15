# Elenco dei Pianeti dell'Impero di Dune (22 Sistemi)

Per ciascuno dei **22 sistemi dell'Impero di Dune** presenti in `dune_star_map.html`, puoi creare uno o più panorami equirettangolari (`2:1`, ad es. `2048x1024` o `4096x2048`) nella sottocartella `img/` seguendo la convenzione `<id>01.jpg`, `<id>02.jpg`, ecc.

| # | Pianeta / Sistema | ID nel Codice (`id`) | Prefisso File in `img/` | Stato Attuale | Indicazioni Visive / Bioma Canonico |
|---|---|---|---|---|---|
| 1 | **Arrakis (Dune)** | `arrakis` | `img/arrakis01.jpg` ... `04.jpg` | **Completato (4 scene)** | Deserto profondo color sabbia e ocra, grandi dune eoliche, bastioni rocciosi (Muro Scudo) e cielo luminoso carico di pulviscolo di spezia. |
| 2 | **Caladan** | `caladan` | `img/caladan01.jpg` ... `06.jpg` | **Completato (6 scene)** | Oceani vasti e burrascosi, scogliere verdi, foreste pluviali, risaie di pundi, cielo nuvoloso e piogge torrenziali. |
| 3 | **Giedi Primo** | `giedi_prime` | `img/giedi01.jpg` ... `04.jpg` | **Completato (4 scene)** | Megalopoli industriali brutali, ciminiere, raffinerie, cielo plumbeo e inquinato con luce solare debole e livida. |
| 4 | **Kaitain** | `kaitain` | `img/kaitain01.jpg` | **Completato (4 scene)** | Capitale imperiale sfarzosa, architetture monumentali in marmo e oro, giardini curati, cielo limpido regolato dai satelliti climatici. |
| 5 | **Salusa Secundus** | `salusa_secundus` | `img/salusa_secundus01.jpg` | **Completato (3 scene)** | Landa desolata e radioattiva battuta da tempeste di sabbia e fulmini, rocce vetrificate, cielo ocra-ambrato ostile. |
| 6 | **Ix** | `ix` | `img/ix01.jpg` | **Completato (3 scene)** | Immense caverne tecnocratiche sotterranee illuminati da luci ciano/industriali oppure vette montuose innevate con ingressi monumentali. |
| 7 | **Richese** | `richese` | `img/richese01.jpg` | **Completato (4 scene)** | Pianeta temperato con complessi di ricerca tecnologica, cupole geodetiche e cielo attraversato dal riflesso degli specchi orbitali. |
| 8 | **Wallach IX** | `wallach_ix` | `img/wallach_ix01.jpg` | **Completato (4 scene)** | Altopiani ventosi, steppe temperate, monasteri e architetture austere della Scuola Madre Bene Gesserit sotto un cielo azzurro freddo. |
| 9 | **Tleilax** | `tleilax` | `img/tleilax01.jpg` | **Completato (3 scene)** | Città labirintiche avvolte nella nebbia perenne (Bandalong), strutture organiche-biotecnologiche e cielo grigio-violaceo ovattato. |
| 10 | **Lankiveil** | `lankiveil` | `img/lankiveil01.jpg` | **Completato (4 scene)** | Fiordi ghiacciati, catene montuose innevate, mari artici agitati e cielo boreale pallido. |
| 11 | **Ginaz** | `ginaz` | `img/ginaz01.jpg` | **Completato (3 scene)** | Arcipelago tropicale con isole lussureggianti, lagune turchesi, scogliere vulcaniche e padiglioni d'addestramento dei Maestri di Spada. |
| 12 | **Tupile** | `tupile` | `img/tupile01.jpg` | **Completato (3 scene)** | Valli alpine isolate e serene, residenze-santuario nascoste tra picchi nebbiosi illuminati dalla luce rossastra di una nana rossa. |
| 13 | **Bela Tegeuse** | `bela_tegeuse` | `img/bela_tegeuse01.jpg` | **Completato (3 scene)** | Pianure aride e altopiani rocciosi battuti dal vento con antichi accampamenti nomadi Zensunni e cielo giallo-dorato. |
| 14 | **Rossak** | `rossak` | `img/rossak01.jpg` | **Completato (3 scene)** | Giungla bioluminescente fitta e paludosa, flora esotica tossica, vapori verdastri e luce filtrata dalla volta arborea. |
| 15 | **Harmonthep** | `harmonthep` | `img/harmonthep01.jpg` | **Completato (3 scene)** | Pianeta roccioso e ventoso ai margini del sistema di Delta Pavonis, altipiani brulli e orizzonte ampio. |
| 16 | **Parmentier** | `parmentier` | `img/parmentier01.jpg` | **Completato (3 scene)** | Distese agricole fertili, campi coltivati a perdita d'occhio, canali d'irrigazione e cielo dorato di classe solare. |
| 17 | **Poritrin** | `poritrin` | `img/poritrin01.jpg` | **Completato (3 scene)** | Pianeta dal clima mite con colline dolci, antichi laboratori sperimentali e cielo luminoso bianco-giallo. |
| 18 | **Ecaz** | `ecaz` | `img/ecaz01.jpg` | Da creare | Foreste monumentali con alberi colossali dalle forme scultoree, radure luminose e cielo ambrato-arancio (luce di Alpha Centauri B). |
| 19 | **Grumman** | `grumman` | `img/grumman01.jpg` | Da creare | Fortezze militari su altopiani rocciosi, terre brulle e cieli ramati tipici di una stella di classe K. |
| 20 | **Buzzell** | `buzzell` | `img/buzzell01.jpg` | Da creare | Distesa oceanica quasi infinita con pochi scogli affioranti, mare profondissimo e orizzonte marino a 360° sotto un cielo azzurro intenso. |
| 21 | **Junction** | `junction` | `img/junction01.jpg` | Da creare | Spazioporto monumentale della Gilda Spaziale, piattaforme d'attracco, torri di controllo e cielo azzurro-bianco. |
| 22 | **Vecchia Terra (Sol)** | `sol` | `img/terra01.jpg` ... `04.jpg` | **Completato (4 scene)** | Paesaggio post-Jihad Butleriano: rovine silenziose ricoperte dalla vegetazione, oceani e cielo terrestre velato. |

---

### Come aggiungerli al codice
Quando crei nuove immagini per uno di questi pianeti (ad esempio `img/kaitain01.jpg`, `img/kaitain02.jpg`), ti basta comunicarmele e le registrerò subito nell'oggetto `PLANET_PANORAMAS` di `dune_star_map.html` così da attivare automaticamente l'indicatore `SCENA 1 / N` e la navigazione ciclica!

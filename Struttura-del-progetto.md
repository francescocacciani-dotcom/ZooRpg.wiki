# Struttura del progetto

## Albero dei package

Tutte le classi sono nel package `it.unicam.cs.mpgc.rpg130131` (richiesto dalla specifica).

```
it.unicam.cs.mpgc.rpg130131
├── Main                      avvia l'applicazione JavaFX
├── model
│   ├── animals/              Animale (astratta), Capibara, Cammello, Giraffa, Leone, Orso, Panda,
│   │                         RaritaEnum, StatoAnimale, RegistroSpecie
│   ├── zoo/                  Zoo, Recinto, StatisticheZoo, RisultatoCura, EsitoCura
│   ├── inventory/            Oggetto, Inventario, StrumentoCattura, Cibo, Medicina, Scorta
│   ├── map/                  Mappa2D, Cella, Posizione, Direzione, BiomaEnum,
│   │                         GeneratoreMappa, GeneratoreMappaARegioni
│   ├── capture/              EngineCattura, CalcolatoreProbabilita (+ Standard), RisultatoCattura,
│   │                         PoliticaRicompensa, RicompensaPerRarita
│   ├── catalog/              Catalogo, VoceAnimale
│   ├── player/               Giocatore
│   └── shop/                 Negozio, VoceNegozio, EsitoAcquisto
├── controller/               GameController, SpawnManager, GameFactory, ConfigurazioneGioco, EsitoTentativo
├── persistence/              CatalogReader, XMLCatalogReader, SaveRepository, XMLSaveRepository,
│                             StatoPartita, UtilitaXML, PersistenzaException
└── view/                     GameApp, GamePane, MappaView, PannelloCattura, InventarioView, ZooView,
                              NegozioView, LogView, ImmaginiAnimali, Messaggi, VistaAggiornabile
```

I test sono in `src/test/java/it/unicam/cs/mpgc/rpg130131/...` e rispecchiano la stessa struttura.

## Risorse e file di build

| File | Scopo |
|---|---|
| `build.gradle.kts`, `settings.gradle.kts`, `gradlew`, `gradlew.bat`, `gradle/wrapper/` | build con Gradle Wrapper (JDK 25, JavaFX, JUnit 5, JaCoCo) |
| `src/main/resources/catalog/animali.xml` | catalogo: animali, strumenti, cibi, medicine, negozio, kit iniziale |
| `src/main/resources/catalog/animali.xsd` | schema XSD del catalogo |
| `src/main/resources/save/partita.xsd` | schema XSD del salvataggio |
| `src/main/resources/img/animali/<specie>.png` | icone degli animali (facoltative: senza file si mostra l'iniziale) |

## Livelli e regole di dipendenza

```mermaid
flowchart LR
    view --> controller
    view --> model
    controller --> model
    controller --> persistence
    persistence --> model
```

| Livello | Responsabilità | Regola |
|---|---|---|
| `model` | regole e dati del gioco | non conosce JavaFX, XML, controller |
| `controller` | coordina una partita | usa il modello e le **interfacce** di `persistence` |
| `persistence` | catalogo e salvataggio in XML | dipende solo dal modello |
| `view` | interfaccia JavaFX | legge dal controller e gli inoltra le azioni, nessuna regola di gioco |

**Eccezione voluta:** `GameApp` (in `view`) è la *composition root*: è l'unico punto che sceglie le implementazioni concrete (`XMLCatalogReader`, `XMLSaveRepository`, `GeneratoreMappaARegioni`) e le passa a `GameFactory`.

## Flusso di un tentativo di cattura

```mermaid
sequenceDiagram
    participant V as GamePane (view)
    participant C as GameController
    participant E as EngineCattura
    participant Z as Zoo
    V->>C: tentaCattura(strumento, esca)
    C->>C: controlli (animale, oggetti, posto nello zoo)
    C->>E: tenta(animale, strumento, esca)
    E-->>C: RisultatoCattura
    C->>Z: accogli(animale)
    C-->>V: EsitoTentativo
    V->>V: Messaggi trasforma l'esito in testo e ridisegna i pannelli
```

1. La vista inoltra l'azione al controller.
2. Il controller verifica animale presente, strumento ed esca posseduti, posto nello zoo.
3. Consuma gli oggetti e chiede a `EngineCattura` di tirare il dado, con la probabilità di un `CalcolatoreProbabilita`.
4. Se riesce: rimuove l'animale dalla mappa, lo consegna allo zoo, assegna la ricompensa (`PoliticaRicompensa`) e fa comparire un altro animale (`SpawnManager`).
5. Restituisce un `EsitoTentativo` (dati, non testo): è `Messaggi` a trasformarlo in frase.

## Scostamenti dalla struttura iniziale

- La persistenza è in **XML**: `XMLSaveRepository` (interfaccia `SaveRepository`) salva l'intero stato della partita, non solo lo zoo.
- Aggiunti i package `model/catalog` (dati letti dal catalogo, separati dalla persistenza e dagli animali per evitare dipendenze circolari), `model/player` e `model/shop`.
- `Mappa2D` contiene solo il terreno: gli animali presenti sulla mappa li gestisce `SpawnManager`, per non creare una dipendenza circolare tra `model.map` e `model.animals`.

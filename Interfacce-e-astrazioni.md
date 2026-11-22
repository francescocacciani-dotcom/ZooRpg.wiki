# Interfacce e astrazioni

Le astrazioni sono i punti in cui il progetto si può estendere senza modificare il codice esistente. Per ognuna: il contratto, le implementazioni attuali, chi la usa.

| Astrazione | Contratto | Implementazioni | Usata da |
|---|---|---|---|
| `Animale` *(classe astratta)* | dati comuni di un animale; ogni specie fornisce `getSpecie`, `getBiomaNativo`, `getDifficoltaBase`, `getVerso` | `Capibara`, `Cammello`, `Giraffa`, `Leone`, `Orso`, `Panda` | `Zoo`, `Recinto`, `SpawnManager`, `EngineCattura`, vista |
| `Oggetto` | qualsiasi cosa nell'inventario (`nome()`) | `StrumentoCattura`, `Cibo`, `Medicina` | `Inventario`, `Negozio`, `Zoo.cura`, vista |
| `CalcolatoreProbabilita` | `double calcola(animale, strumento, esca)` | `CalcolatoreProbabilitaStandard` | `EngineCattura` |
| `PoliticaRicompensa` | `Map<Oggetto,Integer> perCattura(animale)` | `RicompensaPerRarita` | `GameController` |
| `GeneratoreMappa` | `Mappa2D genera(larghezza, altezza)` | `GeneratoreMappaARegioni` | `GameFactory` |
| `CatalogReader` | `Catalogo leggi()` | `XMLCatalogReader` | `GameFactory` |
| `SaveRepository` | `salva(StatoPartita)`, `carica()` | `XMLSaveRepository` | `GameController` |
| `VistaAggiornabile` | `aggiorna(GameController)` | `MappaView`, `PannelloCattura`, `InventarioView`, `ZooView`, `NegozioView` | `GamePane` |
| `RegistroSpecie.CreatoreAnimale` | costruisce un animale da id, nome, rarità, stato | riferimenti ai costruttori delle specie | `RegistroSpecie` |

## Perché queste astrazioni

- **`CalcolatoreProbabilita`, `PoliticaRicompensa`, `GeneratoreMappa`** sono *strategie*: il comportamento che può cambiare (formula, premi, terreno) è separato da chi lo usa. Cambiarlo significa scrivere una nuova classe, non modificare `EngineCattura`, `GameController` o `GameFactory`.
- **`CatalogReader` e `SaveRepository`** isolano il formato dei dati: controller e modello non sanno che si usa XML.
- **`Oggetto`** permette all'inventario, al negozio e alle cure di trattare in modo uniforme strumenti, cibi e medicine.
- **`Animale`** fattorizza ciò che è comune; le specie sono intercambiabili nel codice che usa solo `Animale` (principio di sostituzione).
- **`VistaAggiornabile`** rende ogni pannello grafico un componente con un unico metodo: aggiungerne uno non richiede di cambiare gli altri.

## Valori immutabili

Molte classi sono `record` immutabili (`Posizione`, `Cella`, `StrumentoCattura`, `Cibo`, `Medicina`, `Scorta`, `VoceNegozio`, `VoceAnimale`, `Catalogo`, `EsitoTentativo`, `RisultatoCattura`, `RisultatoCura`, `StatoPartita`, `StatisticheZoo`). Due valori uguali sono interscambiabili: per questo due Reti identiche si impilano nella stessa voce dell'inventario.

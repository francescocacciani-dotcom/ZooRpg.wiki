# Principi SOLID

Per ogni principio: dove è applicato nel codice e perché.

## Single Responsibility

Ogni classe ha un solo motivo per cambiare.

| Classe | Unica responsabilità | Cosa *non* fa |
|---|---|---|
| `EngineCattura` | tira il dado con la probabilità data | non calcola la probabilità, non tocca inventario né zoo |
| `CalcolatoreProbabilita` | calcola la probabilità | non tira il dado |
| `SpawnManager` | fa comparire gli animali e ricorda dove sono | non conosce la cattura |
| `GameController` | coordina il flusso di una partita | non contiene formule né testi |
| `Negozio` | applica le regole di acquisto | non conosce il controller né la grafica |
| `Zoo` | accoglienza, rilascio e cura degli animali | non gestisce i pagamenti |
| `Messaggi` | produce tutti i testi | non contiene regole |
| `Mappa2D` | descrive il terreno | non contiene gli animali (li tiene `SpawnManager`) |

## Open/Closed

Aperto all'estensione, chiuso alla modifica.

- **Nuova specie:** una classe, una riga in `RegistroSpecie`, voci nel catalogo. `SpawnManager`, `GameController` e la persistenza non cambiano.
- **Nuovi oggetti, prezzi, cure, kit iniziale:** solo dati XML (`animali.xml`).
- **Nuova formula, ricompensa, mappa, formato di salvataggio:** nuova implementazione dell'interfaccia corrispondente.
- **Nuovo bioma o rarità:** gli `switch` della vista non hanno `default`, quindi il compilatore segnala dove va aggiunto il caso.

## Liskov Substitution

Le specie rispettano il contratto di `Animale` (difficoltà in [0, 1], bioma nativo, ecc.) e sono intercambiabili ovunque si usi `Animale`. `RegistroSpecie` verifica a runtime che la specie creata coincida con il nome registrato. Tutte le implementazioni di `CalcolatoreProbabilita` devono restituire una probabilità in [0, 1]: `EngineCattura` lo controlla.

## Interface Segregation

Interfacce piccole, con uno o due metodi: `CalcolatoreProbabilita`, `PoliticaRicompensa`, `GeneratoreMappa`, `CatalogReader`, `SaveRepository`, `VistaAggiornabile`. Nessuna classe è costretta a implementare metodi che non usa.

## Dependency Inversion

`GameController` e `GameFactory` ricevono tutto dal costruttore e dipendono da interfacce (`SaveRepository`, `PoliticaRicompensa`, `CatalogReader`, `GeneratoreMappa`), non da classi concrete. Le implementazioni concrete si scelgono in un solo punto, `GameApp`. Anche la casualità è una dipendenza iniettata (`RandomGenerator`), così i test sono deterministici.

## Altre scelte di progetto

- **Pattern:** Strategy (probabilità, ricompensa, generazione della mappa), Factory (`GameFactory`), Registry (`RegistroSpecie`), Repository (`SaveRepository`), Composition root (`GameApp`).
- **Immutabilità:** valori come `record`; l'unico stato mutabile degli animali è la vita.
- **Stato derivato:** "in pericolo" non è memorizzato ma calcolato dalla vita, quindi non può diventare incoerente.
- **Fail-fast:** parametri validati nei costruttori; errori di lettura e scrittura dati segnalati con `PersistenzaException` (eccezione controllata, che i chiamanti sono obbligati a gestire).
- **Vista passiva:** nessuna regola di gioco nella vista.

## Limiti riconosciuti

- Il costruttore di `GameController` ha molti parametri: sarebbe un candidato a un oggetto parametri.
- `GameController` concentra diverse operazioni (cattura, rilascio, cure, acquisti, salvataggio); in un'evoluzione si potrebbe suddividere per area.
- Le regole di cura stanno in `Zoo`: se diventassero più articolate meriterebbero una classe dedicata.

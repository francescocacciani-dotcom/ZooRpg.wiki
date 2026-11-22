# Estendibilità

Il progetto è pensato per crescere senza riscrivere il codice esistente. Questa pagina spiega come aggiungere funzionalità e, come richiede la specifica, come affiancare **altre interfacce** (console, web, mobile) a quella desktop attuale.

## Aggiungere contenuti

| Voglio aggiungere… | Cosa fare |
|---|---|
| **Una specie** | creare la classe che estende `Animale` (come `Panda`), registrarla in `RegistroSpecie.predefinito()`, aggiungere le voci in `animali.xml`; facoltativo: `img/animali/<specie in minuscolo>.png` per l'icona |
| **Uno strumento, un cibo o una medicina** | solo `animali.xml`: definirlo e, se si vuole, aggiungerlo a `<negozio>` o a `<kit>` |
| **Cambiare prezzi, cure, bonus, kit iniziale** | solo `animali.xml` |
| **Un'altra formula di cattura** | implementare `CalcolatoreProbabilita` e passarla a `EngineCattura` in `GameFactory` |
| **Un'altra ricompensa** | implementare `PoliticaRicompensa` |
| **Un altro tipo di mappa** | implementare `GeneratoreMappa` e passarlo a `GameFactory` |
| **Un altro formato di salvataggio o di catalogo** | implementare `SaveRepository` o `CatalogReader` e sceglierlo in `GameApp` |
| **Un nuovo pannello grafico** | una classe che implementa `VistaAggiornabile` e una riga nell'elenco di `GamePane` |
| **Un nuovo bioma** | aggiungerlo a `BiomaEnum` (e allo schema `partita.xsd`): il compilatore indica dove assegnargli un colore |
| **Un nuovo tipo di oggetto** | una classe che implementa `Oggetto`; per usarla nelle cure estendere `Zoo.cura`, per il salvataggio aggiungere la voce corrispondente a `XMLSaveRepository` e allo schema |

### Esempio: aggiungere un "Tigre"

1. `Tigre extends Animale` con specie, bioma nativo, difficoltà e verso (una trentina di righe, come `Leone`).
2. `.registra("Tigre", Tigre::new)` in `RegistroSpecie.predefinito()`.
3. Una o due voci `<animale specie="Tigre" ...>` in `animali.xml`.

`SpawnManager`, `GameController`, la persistenza e la vista non cambiano.

## Aggiungere nuove interfacce (desktop, console, web, mobile)

L'architettura separa ciò che è logica di gioco da ciò che è presentazione.

**Cosa un nuovo front-end riusa senza modifiche:** tutto `model`, `controller` e `persistence`.

**Il punto di ingresso unico è `GameController`:**

| Azione | Metodo |
|---|---|
| iniziare, spostarsi | `inizia()`, `muovi(direzione)` |
| catturare | `tentaCattura(strumento, esca)`, `anteprimaProbabilita(strumento, esca)` |
| zoo | `rilascia(animale)`, `cura(animale, oggetto)` |
| negozio | `compra(articolo)`, `ampliaRecinto(recinto)` |
| salvataggio | `salva()`, `carica()` |
| stato da mostrare | `getMappa()`, `getGiocatore()`, `getZoo()`, `getNegozio()`, `getAvvistamenti()` |

**I risultati sono dati, non testo:** `EsitoTentativo`, `RisultatoCura`, `EsitoAcquisto`. Ogni interfaccia decide come presentarli (e in che lingua): oggi lo fa `Messaggi`.

**Cosa deve scrivere un nuovo front-end:**

1. Una propria *composition root* (come `GameApp`) che crea la `GameFactory` con le implementazioni volute e ottiene il `GameController`.
2. La **vista**: legge lo stato dal controller, mostra i dati e inoltra le azioni dell'utente.

| Interfaccia | Come si innesterebbe |
|---|---|
| **Console (CLI)** | un ciclo che legge comandi testuali, chiama il controller e stampa lo stato; riusa tutto il resto |
| **Web** | un livello di servizio (per esempio REST) che espone i metodi del controller e restituisce gli esiti in JSON; il browser fa da vista. Serve un `GameController` per ogni sessione di gioco |
| **Mobile** | un'app (per esempio JavaFX su mobile o Android nativo) che include model, controller e persistence come libreria e implementa la propria vista |
| **Persistenza diversa** (cloud, database) | una nuova implementazione di `SaveRepository`, senza toccare il resto |

Queste evoluzioni non sono implementate: la struttura è già predisposta, perché `model`, `controller` e `persistence` non dipendono da JavaFX.

## Cosa resta da fare per supportarle meglio

- Rendere il controller utilizzabile da più sessioni in parallelo (oggi rappresenta una sola partita).
- Estrarre un'interfaccia del controller, per poterne avere versioni locali e remote.
- Spostare in una libreria separata i testi di `Messaggi`, per la traduzione.

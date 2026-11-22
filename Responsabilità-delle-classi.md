# Responsabilità delle classi

Ogni classe ha un compito preciso. Le tabelle sono organizzate per package; le interfacce sono segnate con *(interfaccia)*, le classi astratte con *(astratta)*. Per il quadro d'insieme vedi [[Struttura del progetto|Struttura-del-progetto]].

## `model.animals`

| Classe | Responsabilità |
|---|---|
| `Animale` *(astratta)* | dati comuni di un esemplare: id univoco, nome, rarità, vita (0–100); identità basata sull'id; la condizione `IN_PERICOLO` è derivata dalla vita (< 50); `cura` e `impostaVita` sono le uniche modifiche ammesse |
| `Capibara`, `Cammello`, `Giraffa`, `Leone`, `Orso`, `Panda` | definiscono solo ciò che caratterizza la specie: nome, bioma nativo, difficoltà base, verso |
| `RaritaEnum` | rarità con fattore di cattura, moltiplicatore di valore e monete del rilascio |
| `StatoAnimale` | condizione dell'animale: `SELVATICO` o `IN_PERICOLO` |
| `RegistroSpecie` | associa il nome di una specie al modo di costruirne gli esemplari (`crea`, `ricostruisci`); verifica che il nome registrato coincida con la specie creata; permette di aggiungere specie senza modificare altro codice |

## `model.zoo`

| Classe | Responsabilità |
|---|---|
| `Zoo` | raccoglie i recinti; accoglie un animale nel primo recinto adatto, lo rilascia, lo cura con le regole su medicine e cibo (cibo solo sopra vita 80); fornisce le statistiche |
| `Recinto` | ospita animali di un solo bioma fino alla capienza; accetta, rimuove, si amplia |
| `StatisticheZoo` | istantanea immutabile dei numeri dello zoo (totali, per specie, per rarità, punteggio) |
| `RisultatoCura`, `EsitoCura` | esito di una cura: curato, già in salute, cibo non adatto, non curativo, non posseduto |

## `model.inventory`

| Classe | Responsabilità |
|---|---|
| `Oggetto` *(interfaccia)* | contratto comune di ciò che sta nell'inventario (un nome) |
| `Inventario` | conta gli oggetti posseduti: aggiunge, consuma, interroga, filtra per tipo |
| `StrumentoCattura` | oggetto con bonus alla cattura |
| `Cibo` | esca (bonus cattura) che può anche curare (punti vita); `NESSUNA_ESCA` rappresenta l'assenza di esca |
| `Medicina` | oggetto che restituisce punti vita |
| `Scorta` | una quantità di un oggetto (voce del kit iniziale) |

## `model.map`

| Classe | Responsabilità |
|---|---|
| `Mappa2D` | griglia rettangolare di celle (solo terreno): limiti, spostamenti, vicini, celle per bioma; immutabile |
| `Cella` | posizione e bioma di una cella |
| `Posizione` | coordinate (x, y) e posizione adiacente in una direzione |
| `Direzione` | le quattro direzioni di movimento |
| `BiomaEnum` | i tipi di ambiente, con nome visualizzato |
| `GeneratoreMappa` *(interfaccia)* | strategia per costruire il terreno |
| `GeneratoreMappaARegioni` | genera una mappa deterministica in quattro regioni (il bioma di una cella è quello del "seme" più vicino) |

## `model.capture`

| Classe | Responsabilità |
|---|---|
| `EngineCattura` | calcola la probabilità e tira il dado; non tocca inventario né zoo; il generatore casuale è iniettato |
| `CalcolatoreProbabilita` *(interfaccia)* | strategia per la probabilità di riuscita di un tentativo |
| `CalcolatoreProbabilitaStandard` | formula standard (difficoltà, rarità, stato, strumento, esca), limitata tra 10% e 95% |
| `RisultatoCattura` | esito di un tentativo: riuscito o no, con la probabilità usata |
| `PoliticaRicompensa` *(interfaccia)* | strategia che decide cosa si riceve catturando un animale |
| `RicompensaPerRarita` | 2 strumenti e 1 cibo, più potenti per le rarità maggiori |

## `model.catalog`, `model.player`, `model.shop`

| Classe | Responsabilità |
|---|---|
| `Catalogo` | tutti i dati letti dal catalogo: animali possibili, strumenti, cibi, medicine, articoli del negozio, kit iniziale |
| `VoceAnimale` | una possibile comparsa: specie, rarità, peso, nomi |
| `Giocatore` | nome, posizione, inventario e monete; pagamento con `spendi` |
| `Negozio` | vende gli articoli del catalogo e l'ampliamento dei recinti (prezzo = capienza × 10) in cambio di monete |
| `VoceNegozio` | un articolo in vendita con il suo prezzo |
| `EsitoAcquisto` | acquistato, monete insufficienti, non in vendita |

## `controller`

| Classe | Responsabilità |
|---|---|
| `GameController` | coordina una partita: movimento, cattura (con consumo degli oggetti e ricompensa), rilascio, cure, acquisti, salvataggio e caricamento; non contiene formule né testi |
| `SpawnManager` | fa comparire gli animali nel bioma nativo con scelta pesata dal catalogo e ricorda dove si trovano |
| `GameFactory` | assembla una nuova partita (mappa, giocatore con kit, zoo, negozio, motore) ricevendo le dipendenze dal costruttore |
| `ConfigurazioneGioco` | parametri di una nuova partita (dimensioni, popolazione, capienza, monete iniziali) |
| `EsitoTentativo` | risultato di un tentativo di cattura, come dato da mostrare |

## `persistence`

| Classe | Responsabilità |
|---|---|
| `CatalogReader` *(interfaccia)* | sorgente del catalogo di gioco |
| `XMLCatalogReader` | legge il catalogo da XML validato con XSD e risolve i riferimenti per nome (negozio, kit) |
| `SaveRepository` *(interfaccia)* | salvataggio e ripristino dello stato della partita, indipendente dal formato |
| `XMLSaveRepository` | salva e ricarica la partita in XML, con validazione XSD e scrittura sicura |
| `StatoPartita` | ciò che si salva: zoo e giocatore |
| `UtilitaXML` | operazioni XML comuni (parsing sicuro e validato, scrittura, navigazione dei nodi); visibile solo nel package |
| `PersistenzaException` | errore di lettura, scrittura o validazione dei dati |

## `view` e punto di ingresso

| Classe | Responsabilità |
|---|---|
| `Main` | punto di ingresso: avvia `GameApp` |
| `GameApp` | applicazione JavaFX e composition root: sceglie le implementazioni concrete |
| `GamePane` | schermata di gioco: dispone i pannelli, gestisce menu e tasti, inoltra le azioni al controller e ridisegna |
| `VistaAggiornabile` *(interfaccia)* | un componente che sa ridisegnarsi leggendo lo stato dal controller |
| `MappaView` | disegna mappa, animali e giocatore su un canvas |
| `PannelloCattura` | mostra l'animale nella cella, strumento ed esca, probabilità in anteprima |
| `InventarioView` | monete e oggetti posseduti |
| `ZooView` | statistiche, albero recinti → animali, comandi Rilascia e Cura |
| `NegozioView` | pagina del negozio: articoli e ampliamento dei recinti |
| `LogView` | registro dei messaggi di gioco |
| `ImmaginiAnimali` | carica e mette in cache le icone degli animali |
| `Messaggi` | produce tutti i testi mostrati al giocatore; non dipende da JavaFX |

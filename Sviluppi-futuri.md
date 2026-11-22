# Sviluppi futuri

## Limiti noti

- Gli animali non si muovono e non reagiscono: restano fermi finché non vengono catturati.
- La mappa è fissa e il gioco non ha una condizione di fine.
- Curare un animale non dà un vantaggio di gioco (le monete del rilascio dipendono solo dalla rarità).
- Se si finiscono strumenti e monete e lo zoo è vuoto, non si può più progredire.
- Un solo salvataggio e una sola partita per volta.
- Il costruttore di `GameController` ha molti parametri.

## Possibili evoluzioni

| Idea | Come si innesterebbe |
|---|---|
| Bonus di rilascio per animali in salute | modifica di `RaritaEnum.getMoneteRilascio` e `GameController.rilascia`, oppure una nuova `PoliticaRilascio` come strategia |
| Animali che si muovono o fuggono | un nuovo componente che aggiorna le posizioni dopo ogni azione, accanto a `SpawnManager` |
| Più mappe e livelli | nuove implementazioni di `GeneratoreMappa` e una mappa letta da XML |
| Eventi casuali (malattie, salvataggi urgenti) | nuovi esiti nel controller e nuove regole nel modello |
| Più slot di salvataggio | un `SaveRepository` parametrizzato dal nome dello slot |
| Altre interfacce (console, web, mobile) | vedi [[Estendibilità]] |
| Suoni, animazioni, traduzioni | solo nel livello `view` (testi già centralizzati in `Messaggi`) |
| Parametri raggruppati nel controller | un oggetto di configurazione per le dipendenze di `GameController` |

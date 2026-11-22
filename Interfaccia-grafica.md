# Interfaccia grafica

L'interfaccia è realizzata con **JavaFX** e vive interamente nel package `view`. È una **vista passiva**: legge lo stato dal `GameController`, gli inoltra le azioni dell'utente e non contiene regole di gioco.

## Schermata di gioco

| Zona | Componente | Contenuto |
|---|---|---|
| Centro | `MappaView` | mappa su `Canvas`: colori per bioma, un cerchio per animale (colore = rarità, bordo rosso = in pericolo, icona della specie), giocatore evidenziato con `@` |
| Destra, in alto | pulsante **Negozio** | apre la pagina del negozio |
| Destra | `PannelloCattura` | animale nella cella, scelta di strumento ed esca, probabilità di cattura in anteprima, pulsante Cattura |
| Destra | `InventarioView` | monete e oggetti (strumenti, cibi, medicine) |
| Destra | `ZooView` | statistiche, albero recinti → animali con la vita, pulsanti **Rilascia** e **Cura…** |
| Basso | `LogView` | registro dei messaggi di gioco |
| Menu | *Partita* | nuova partita, negozio, salva, carica, esci |

## La pagina del negozio

`NegozioView` è mostrata in una finestra modale (`Stage` con `WINDOW_MODAL`): elenco degli articoli con prezzo e pulsante **Compra**, elenco dei recinti con il costo dell'ampliamento e pulsante **Amplia recinto**, saldo delle monete e messaggio sull'ultimo esito. La vista non decide nulla: mostra i dati del `Negozio` e inoltra la scelta; l'esito viene dal controller.

## Come funziona il collegamento con il controller

1. Ogni pannello implementa `VistaAggiornabile` (`aggiorna(GameController)`).
2. `GamePane` tiene l'elenco dei pannelli. Dopo **ogni** azione (movimento, cattura, rilascio, cura, acquisto, caricamento) chiama `aggiorna` su tutti.
3. Le azioni dell'utente (pulsanti, tasti, menu) vengono inoltrate al controller; il risultato, un oggetto dati (`EsitoTentativo`, `RisultatoCura`, `EsitoAcquisto`), viene trasformato in testo da `Messaggi` e aggiunto al registro.
4. Dopo un caricamento il controller sostituisce zoo e giocatore: per questo la vista rilegge sempre lo stato dal controller e non tiene riferimenti propri.

## Scelte

- **Tutti i testi in `Messaggi`:** una sola classe, senza dipendenze da JavaFX, quindi testabile e traducibile.
- **Dialoghi di conferma:** rilasciare un animale chiede conferma e mostra le monete che si riceveranno; la cura usa un dialogo di scelta dell'oggetto.
- **Icone con alternativa:** `ImmaginiAnimali` carica i PNG da `img/animali/<specie>.png` e li tiene in cache; se il file manca, la mappa mostra l'iniziale della specie e il gioco funziona lo stesso.
- **Compilazione che guida:** gli `switch` su bioma e rarità in `MappaView` non hanno `default`: aggiungere un bioma o una rarità fa fallire la compilazione finché non si decide come disegnarli.
- **Avvio:** `Main` non estende `Application` e chiama `Application.launch(GameApp.class)`, il modo standard per avviare JavaFX da Gradle e dagli IDE.

## Test

La logica dei testi è testata (`MessaggiTest`); la parte grafica JavaFX è verificata a mano.

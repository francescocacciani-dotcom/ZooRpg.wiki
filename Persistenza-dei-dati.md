# Persistenza dei dati

I dati persistenti sono in **XML**, validati con schemi **XSD**, e si leggono con le API standard del JDK (`javax.xml`, DOM): nessuna libreria esterna.

## Organizzazione dei dati

| Dati | Dove | Quando |
|---|---|---|
| **Catalogo** (animali, strumenti, cibi, medicine, negozio, kit iniziale) | `src/main/resources/catalog/animali.xml` + `animali.xsd` | sola lettura, incluso nell'applicazione |
| **Partita** (zoo e giocatore) | `<cartella utente>/.zoorescue/partita.xml`, schema `save/partita.xsd` | scritto al salvataggio, letto al caricamento |

La mappa è fissa (generazione deterministica) e gli animali presenti sulla mappa non vengono salvati: si rigenerano. Si salva solo ciò che il giocatore ha costruito.

## Il catalogo

```xml
<catalogo>
    <animali>
        <animale specie="Leone" rarita="RARO" peso="4">
            <nomi><nome>Leo</nome><nome>Zuri</nome></nomi>
        </animale>
    </animali>
    <strumenti><strumento nome="Rete" bonus="0.10"/></strumenti>
    <cibi><cibo nome="Frutta" bonus="0.05" cura="3"/></cibi>
    <medicine><medicina nome="Antibiotico" cura="15"/></medicine>
    <negozio><articolo tipo="MEDICINA" nome="Antibiotico" prezzo="20"/></negozio>
    <kit><voce tipo="STRUMENTO" nome="Rete" quantita="3"/></kit>
</catalogo>
```

- `peso` è la frequenza relativa di comparsa.
- Negozio e kit si riferiscono agli oggetti **per tipo e nome**. `XMLCatalogReader` risolve il riferimento; se un oggetto non esiste, la lettura fallisce con un errore chiaro.
- Bilanciare il gioco (prezzi, cure, bonus, kit) significa modificare questo file, non il codice.

## Il salvataggio

```xml
<partita>
  <giocatore nome="Francesco" x="6" y="4" monete="20">
    <inventario>
      <strumento nome="Rete" bonus="0.1" quantita="3"/>
      <cibo nome="Frutta" bonus="0.05" cura="3" quantita="3"/>
    </inventario>
  </giocatore>
  <zoo nome="Il mio zoo">
    <recinto nome="Recinto Savana" bioma="SAVANA" capienza="4">
      <animale id="123e4567-e89b-12d3-a456-426614174000" specie="Leone"
               nome="Leo" rarita="RARO" vita="100"/>
    </recinto>
  </zoo>
</partita>
```

Gli oggetti dell'inventario si salvano come valori (nome e numeri), gli animali con il loro `id`: al caricamento `RegistroSpecie.ricostruisci` li ricrea con lo stesso id e la stessa vita.

## Come avviene la lettura

```
file XML → UtilitaXML.leggi (parsing + validazione XSD) → Document DOM
         → navigazione con figli()/figlio()/getAttribute() → oggetti del dominio
```

1. **Validazione:** il parser valida il documento contro l'XSD; un file non conforme (attributo mancante, rarità inesistente, bonus fuori da 0–1, vita fuori da 0–100) è rifiutato subito.
2. **Sicurezza:** `FEATURE_SECURE_PROCESSING` attivo e DOCTYPE vietato.
3. **Conversione:** gli attributi testuali diventano tipi Java (`valueOf`, `parseInt`, `parseDouble`); i costruttori di `record` e classi ricontrollano i valori.
4. **Coerenza:** dopo lo schema restano i controlli di dominio (un leone in un recinto di palude, una specie sconosciuta, una posizione fuori dalla mappa): sono rifiutati con `PersistenzaException`.

## Come avviene la scrittura

Il documento viene scritto prima su un file temporaneo (`partita.xml.tmp`) e poi spostato sopra quello vero: un'interruzione a metà non corrompe il salvataggio precedente.

## Gestione degli errori

Tutti i problemi (file illeggibile, non valido, incoerente) arrivano al chiamante come `PersistenzaException`; l'interfaccia mostra un avviso e lo stato di gioco resta invariato.

## Perché XML con DOM

Per catalogo e salvataggio, di dimensioni ridotte, DOM con validazione XSD è semplice e non richiede dipendenze. L'XSD documenta e protegge il formato.

## Cambiare formato

Controller e modello dipendono solo da `CatalogReader` e `SaveRepository`. Passare a JSON o a un database richiede una nuova implementazione dell'interfaccia e una riga di composizione in `GameApp`; il resto del codice non cambia.

# Funzionalità

Questa pagina descrive le funzionalità implementate e le regole di gioco. Prezzi, bonus, cure e kit iniziale sono **dati del catalogo XML** (`catalog/animali.xml`): si cambiano senza toccare il codice.

## Panoramica

| Area | Funzionalità |
|---|---|
| Esplorazione | mappa 12 × 8 divisa in quattro biomi, movimento in quattro direzioni |
| Animali | 6 specie, 4 rarità, comparsa casuale pesata nel bioma nativo, animali selvatici o in pericolo |
| Cattura | strumenti ed esche, probabilità calcolata e mostrata in anteprima, ricompensa a ogni cattura |
| Zoo | un recinto per bioma, accoglienza automatica, statistiche |
| Vita e cure | vita 0–100, "in pericolo" sotto 50, medicine e cibo per curare |
| Rilascio | gli animali dello zoo si rilasciano in cambio di monete (in base alla rarità) |
| Negozio | acquisto di strumenti, cibo, medicine e ampliamento dei recinti |
| Salvataggio | salvataggio e caricamento della partita in XML |
| Interfaccia | mappa disegnata su canvas, pannelli per cattura, inventario, zoo, negozio e registro messaggi |

## Mappa e animali

- La mappa è sempre la stessa (generazione deterministica): quattro regioni, savana in alto a sinistra, foresta in alto a destra, palude in basso a sinistra, deserto in basso a destra.
- Il gioco tiene sulla mappa 8 animali alla volta. Ogni animale compare in una cella libera del **bioma nativo** della sua specie; specie e rarità si scelgono in modo pesato dal catalogo. Quando un animale viene catturato ne compare un altro.
- Un animale compare **selvatico** (vita 100) oppure, con probabilità del 25%, **in pericolo** (vita casuale tra 10 e 49).

| Specie | Bioma | Difficoltà base |
|---|---|---|
| Capibara | palude | 0,2 |
| Cammello | deserto | 0,3 |
| Giraffa | savana | 0,5 |
| Panda | foresta | 0,5 |
| Orso | foresta | 0,6 |
| Leone | savana | 0,7 |

## Cattura

```
base         = (1 − difficoltà della specie) × fattore rarità × fattore stato
probabilità  = clamp( base + bonus strumento + bonus esca , 10% , 95% )
```

| Rarità | Fattore cattura | Moltiplicatore valore | Monete al rilascio |
|---|---|---|---|
| Comune | 1,00 | 1 | 10 |
| Raro | 0,75 | 3 | 30 |
| Epico | 0,50 | 7 | 70 |
| Leggendario | 0,25 | 15 | 150 |

Il fattore stato è 1,25 per gli animali in pericolo, 1,0 per gli altri.

- Strumento ed esca si consumano a ogni tentativo. Se il tentativo fallisce l'animale resta dov'è e si può riprovare.
- Se lo zoo non ha un recinto adatto con posto libero, il tentativo non viene effettuato e non si consuma nulla.
- La probabilità del tentativo è mostrata in anteprima mentre si scelgono strumento ed esca.
- **Ricompensa:** a ogni cattura riuscita si ricevono 2 strumenti e 1 cibo; più l'animale è raro, più sono potenti (oggetti del catalogo ordinati dal più debole al più forte e scelti in base alla rarità).

## Zoo, vita e cure

- Lo zoo ha un recinto per bioma, ciascuno da 4 posti (16 animali in tutto). Un recinto ospita solo animali del suo bioma.
- Ogni animale ha **vita massima 100**; con vita **sotto 50** è **in pericolo** (condizione derivata dalla vita).
- Le **medicine** curano sempre. Il **cibo** cura solo se la vita dell'animale è **sopra 80**. La vita non supera mai 100.
- Le statistiche dello zoo mostrano animali, capienza, specie presenti e un punteggio basato sulla rarità.

## Rilascio e monete

Rilasciare un animale lo toglie dallo zoo e dà monete in base alla sua rarità (tabella sopra). Con le monete si compra nel negozio; rilasciare libera anche posto per nuove catture.

## Negozio

Si parte con 20 monete, 3 Reti e 3 Frutta.

| Articolo | Effetto | Prezzo |
|---|---|---|
| Rete | +10% cattura | 10 |
| Trappola | +20% cattura | 35 |
| Tranquillante | +30% cattura | 80 |
| Frutta | +5% cattura, +3 vita | 5 |
| Carne | +10% cattura, +8 vita | 15 |
| Banchetto | +20% cattura, +15 vita | 40 |
| Antidolorifico | +5 vita | 8 |
| Antibiotico | +15 vita | 20 |
| Cicatrizzante | +30 vita | 45 |
| Siero | +60 vita | 90 |
| Ampliamento di un recinto | +2 posti | capienza attuale × 10 |

Il cibo ha un doppio uso: esca per la cattura e cura per gli animali già in buona salute. Gli oggetti migliori costano di più, quindi si "sbloccano" guadagnando monete.

## Salvataggio e caricamento

Dal menu *Partita* si salva e si ricarica la partita: zoo (recinti, capienze, animali con la loro vita) e giocatore (posizione, monete, inventario). Dettagli in [[Persistenza dei dati|Persistenza-dei-dati]].

## Comandi

| Azione | Comando |
|---|---|
| Muoversi | frecce oppure `W` `A` `S` `D` |
| Tentare la cattura | pulsante **Cattura** oppure barra spaziatrice |
| Rilasciare un animale | selezionarlo nell'albero dello zoo → **Rilascia** |
| Curare un animale | selezionarlo nell'albero dello zoo → **Cura…** |
| Aprire il negozio | pulsante **Negozio** oppure `Ctrl+B` |
| Nuova partita / Salva / Carica | menu **Partita** (`Ctrl+N` / `Ctrl+S` / `Ctrl+L`) |

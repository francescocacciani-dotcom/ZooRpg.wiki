# 🐾 Zoo Rescue RPG — Wiki

Documentazione del progetto d'esame di **Metodologie di Programmazione** (Università di Camerino, A.A. 2025/26).

- **Autore:** Francesco `<COGNOME>` — matricola 130131
- **Package radice:** `it.unicam.cs.mpgc.rpg130131`
- **Repository:** https://github.com/francescocacciani-dotcom/ZooRpg

## Il progetto in breve

Zoo Rescue RPG è un gioco di ruolo a mappe, con interfaccia JavaFX. Il giocatore si muove su una mappa divisa in quattro biomi (savana, foresta, palude, deserto), incontra animali selvatici o in pericolo e tenta di catturarli con strumenti ed esche. Gli animali catturati finiscono nello zoo: si possono **curare** (medicine e cibo) oppure **rilasciare** in cambio di **monete**, che si spendono nel **negozio** per comprare strumenti, cibo, medicine e nuovo spazio per i recinti.

## Architettura in una riga

Quattro livelli con dipendenze in una sola direzione: **model** (regole e dati, senza JavaFX né XML), **controller** (coordina la partita), **persistence** (catalogo e salvataggio in XML con validazione XSD), **view** (interfaccia JavaFX passiva). Il modello e il controller non conoscono la grafica: è questo che permette di affiancare in futuro altre interfacce (console, web, mobile). Vedi [[Estendibilità]].

## Indice della documentazione

| Pagina | Cosa contiene |
|---|---|
| [[Funzionalità]] | le funzionalità implementate e le regole di gioco |
| [[Struttura del progetto\|Struttura-del-progetto]] | package, risorse, build e regole di dipendenza |
| [[Responsabilità delle classi\|Responsabilità-delle-classi]] | ogni classe con la sua responsabilità, package per package |
| [[Interfacce e astrazioni\|Interfacce-e-astrazioni]] | interfacce e classi astratte, chi le implementa e chi le usa |
| [[Principi SOLID\|Principi-SOLID]] | come ogni principio è applicato, con esempi dal codice |
| [[Persistenza dei dati\|Persistenza-dei-dati]] | organizzazione dei dati, formati XML, validazione, salvataggio |
| [[Interfaccia grafica\|Interfaccia-grafica]] | pannelli JavaFX e collegamento con il controller |
| [[Estendibilità]] | come aggiungere funzionalità e nuove interfacce (desktop, web, mobile) |
| [[Uso di strumenti di AI\|Uso-di-strumenti-di-AI]] | dichiarazione dettagliata dell'uso dell'AI |
| [[Strumenti e metodologie\|Strumenti-e-metodologie]] | Git, Gradle, test e metodologie usate |
| [[Sviluppi futuri\|Sviluppi-futuri]] | limiti noti e possibili evoluzioni |

## Eseguire il progetto

Le istruzioni (due soli comandi: `./gradlew build` e `./gradlew run`) sono nel README del repository.

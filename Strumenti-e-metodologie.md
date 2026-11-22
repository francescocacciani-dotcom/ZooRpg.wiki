# Strumenti e metodologie

## Git e GitHub

- Repository pubblico su GitHub con cronologia di commit piccoli e descrittivi.
- Lavoro per **funzionalità**, con un ramo per ognuna: dominio degli animali, mappa, zoo, cattura, persistenza, controller, avvio della partita, interfaccia, ricompense, economia e negozio, poi unito su `main`. `<ADATTARE ALLA STORIA REALE DEL REPOSITORY>`
- Messaggi di commit all'imperativo, in inglese (per esempio *Add capture rewards, probability preview...*).
- La documentazione è nella **Wiki** del repository, come richiesto dalla specifica.

## Build: Gradle

- **Gradle Wrapper** (`./gradlew`): nessuna installazione richiesta, versione fissata nel repository.
- Script in **Kotlin DSL** (`build.gradle.kts`).
- Plugin: `application` (task `run`), `jacoco` (copertura), `org.openjfx.javafxplugin` (JavaFX).
- **Toolchain Java 25**; compilazione con `-Xlint:all` per vedere tutti gli avvisi.
- Due comandi bastano: `./gradlew build` (compila ed esegue i test) e `./gradlew run`.

## Test

- **JUnit 5** (Jupiter) con BOM, e **JaCoCo** per la copertura (`build/reports/jacoco/test/html/index.html`).
- **Unit test** su dominio, mappa, zoo, inventario, cattura, negozio, giocatore.
- **Test di integrazione**: partita completa assemblata da `GameFactory`, salvataggio e ricarica su file temporanei (`@TempDir`).
- **Casualità iniettata** (`RandomGenerator`) per test deterministici; calcolatori e politiche sostituibili con *lambda* nei test.
- I testi sono testati senza JavaFX (`MessaggiTest`); la grafica si verifica a mano.

## Dati

XML con schemi **XSD**, letti con DOM (`javax.xml`) e scritti in modo sicuro. Vedi [[Persistenza dei dati|Persistenza-dei-dati]].

## Funzionalità del linguaggio usate

`record` per i valori immutabili, `enum`, interfacce funzionali e lambda, `Stream` e `Optional`, generici, `switch` espressione e *pattern matching*, classi astratte e interfacce, eccezioni controllate per gli errori di dati.

## Convenzioni

Nomi del dominio in italiano, Javadoc sulle classi e sui metodi pubblici, parametri validati nei costruttori (`Objects.requireNonNull`, `IllegalArgumentException`), classi della vista dichiarate `final`.

## Ambiente

IntelliJ IDEA, JDK 25, JavaFX 25.

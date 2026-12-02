# CRM interno di Revolution Digital

[🇪🇸 Español](README.md) · [🇬🇧 English](README.en.md) · 🇮🇹 Italiano

Pannello interno privato che Revolution Digital S.A.C. ha costruito per **le proprie attività**: blog, ricerca di mercato, contenuti social e gestione dei progetti in un unico posto.

> **Progetto proprio dell'azienda, non un lavoro per un cliente.** È uno strumento interno. Non viene offerto come prodotto né come servizio.
> **Tutti gli screenshot usano dati fittizi** (nomi come «Cliente Demo Alfa»). Non compaiono dati reali di persone, clienti o della ricerca.
> **Il codice sorgente non è pubblico** e non è incluso in questo repository.

## Cosa fa

Ogni voce esiste nel pannello ed è coperta dal codice del CRM.

| Modulo | Cosa consente |
|---|---|
| **Blog** | Articoli con campi SEO, stati di revisione (da rivedere, bozza, approvato, pubblicato, scartato), rischio e revisione legale, lingue collegate e importazione ed esportazione in Markdown per il sito. |
| **Ricerca** | Riceve le risposte di un sondaggio del sito nel momento in cui vengono inviate, calcola lo screening, permette l'esportazione in CSV ed Excel ed elimina i dati personali scaduti. |
| **Progetti e attività** | Progetti con fasi, ruoli per progetto (responsabile, collaboratore, osservatore), vista «Il mio lavoro» con attività in ritardo e bloccate e indicatore di salute del progetto. |
| **Clienti** | Elenco clienti collegato ai progetti. |
| **Social media** | Calendario dei contenuti con stati di approvazione. |
| **Sicurezza e controllo** | Verifica in due passaggi obbligatoria con app di autenticazione, cinque ruoli, registro delle attività ed elenchi chiusi di valori nei moduli di ricerca. |

## Screenshot

Dati fittizi, pannello in modalità scura (interfaccia in spagnolo).

| | |
|---|---|
| ![Progetti](screenshots/01-proyectos.png) | ![Il mio lavoro](screenshots/02-mi-trabajo.png) |
| ![Articoli del blog](screenshots/03-articulos-blog.png) | ![Ricerca](screenshots/04-investigacion-respuestas.png) |
| ![Social media](screenshots/05-redes-calendario.png) | ![Clienti](screenshots/06-clientes.png) |

## Tecnologia

Laravel 13 e Filament 5 (PHP 8.3 o superiore). Fonte: `composer.json` del CRM.

## Cosa non è questo progetto

- Non è un sistema di fatturazione né un ERP e non ha integrazione con SUNAT.
- Non è un CRM commerciale con pipeline di opportunità.
- Non ha una demo pubblica con accesso: si mostra con screenshot.

## Stato

In uso interno presso Revolution Digital. Alcune funzioni (casella dei messaggi di contatto, ricezione della ricerca, sincronizzazione del blog) si attivano solo con chiavi configurate sul server e sono disattivate per impostazione predefinita.

---

© Revolution Digital S.A.C. Tutti i diritti riservati. Screenshot e testi non possono essere riutilizzati senza permesso.

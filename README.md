
# 💧 IdroControl Rete

### Telecontrollo degli impianti idrici e segnalazione guasti territoriali

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![PHP](https://img.shields.io/badge/PHP-777BB4?style=for-the-badge&logo=php&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)

## 📖 Descrizione del progetto

**IdroControl Rete** è un'applicazione web progettata per il Consorzio Acquedotto e Depurazione Pedemontano, responsabile della gestione dell'infrastruttura idrica di 18 comuni.

Il progetto ha l'obiettivo di centralizzare il monitoraggio degli impianti idrici, facilitare la segnalazione dei guasti territoriali e migliorare il coordinamento delle squadre di intervento.

Il portale è destinato ai tecnici comunali, agli operatori della sala di controllo e alle squadre reperibili sul territorio.

## 🎯 Obiettivi

- Monitorare lo stato degli impianti idrici.
- Visualizzare portata e pressione dei nodi della rete.
- Consultare le criticità presenti sul territorio.
- Segnalare perdite, guasti e cali di pressione.
- Gestire le segnalazioni attraverso una sala operativa riservata.
- Garantire un'interfaccia responsive e accessibile.

## 🛠️ Tecnologie utilizzate

| Tecnologia | Utilizzo |
|---|---|
| HTML5 | Struttura semantica delle pagine |
| CSS3 | Grafica, layout e responsive design |
| CSS Grid | Organizzazione dei contenuti |
| Flexbox | Disposizione degli elementi |
| PHP | Logica lato server |
| PDO | Connessione sicura al database |
| MySQL | Gestione e memorizzazione dei dati |
| Sessioni PHP | Autenticazione degli operatori |
| Cookie | Memorizzazione delle preferenze |

## 📂 Struttura prevista del progetto

    IdroControl-Rete/
    ├── index.php
    ├── impianti/
    │   ├── elenco.php
    │   └── dettaglio.php
    ├── territorio/
    │   └── segnala-guasto.php
    ├── sala-operativa/
    │   ├── dashboard.php
    │   ├── login.php
    │   └── logout.php
    ├── config/
    │   └── database.php
    ├── includes/
    │   ├── header.php
    │   └── footer.php
    ├── assets/
    │   ├── css/
    │   │   └── style.css
    │   └── img/
    ├── database/
    │   └── idrocontrol.sql
    └── README.md

## 🌐 Funzionalità e pagine

### Homepage — `index.php`

Bollettino generale della rete idrica contenente:

- Numero complessivo degli impianti.
- Pressione media della rete.
- Portata massima registrata.
- Pressione minima registrata.
- Bacheca delle criticità territoriali.
- Informazioni sul servizio idrico.
- Evidenziazione degli impianti a portata ridotta.

I dati vengono recuperati dinamicamente dal database attraverso query SQL.

### Registro impianti — `impianti/elenco.php`

Elenco degli impianti appartenenti alla rete idrica.

Funzionalità previste:

- Filtro per comune.
- Filtro per tipologia di impianto.
- Filtro per stato di esercizio.
- Ordinamento per portata.
- Ordinamento per pressione.
- Visualizzazione tramite card responsive.

I filtri vengono gestiti attraverso il metodo HTTP `GET`.

### Dettaglio impianto — `impianti/dettaglio.php?id=...`

Scheda tecnica del singolo nodo idrico contenente:

- Codice identificativo.
- Denominazione.
- Comune di appartenenza.
- Tipologia dell'impianto.
- Portata espressa in litri al secondo (l/s).
- Pressione espressa in bar.
- Stato di esercizio.
- Elenco delle segnalazioni ancora aperte.

### Segnalazione guasti — `territorio/segnala-guasto.php`

Modulo operativo per l'invio delle segnalazioni territoriali.

Il form permette di specificare:

- Impianto interessato.
- Nome del segnalante.
- Indirizzo del guasto.
- Tipologia del guasto.
- Livello di gravità.

L'invio avviene tramite metodo `POST`, con validazione dei dati, inserimento nel database e utilizzo del pattern **Post/Redirect/Get (PRG)** per evitare invii duplicati.

### Sala operativa — `sala-operativa/dashboard.php`

Area riservata agli operatori della sala di controllo.

Funzionalità previste:

- Autenticazione tramite username e password.
- Protezione delle pagine mediante sessioni PHP.
- Consultazione delle segnalazioni territoriali.
- Visualizzazione delle informazioni sugli impianti coinvolti.
- Supporto al coordinamento delle squadre di intervento.
- Conteggio delle segnalazioni attive e urgenti.
- Aggiornamento dello stato degli interventi come estensione opzionale.

## 🚰 Tipologie di impianto

| Tipologia | Descrizione |
|---|---|
| Pompaggio | Stazioni per la movimentazione dell'acqua |
| Serbatoio | Strutture di accumulo e distribuzione |
| Depuratore | Impianti per il trattamento delle acque |

## 🚦 Stati di esercizio

| Stato | Descrizione |
|---|---|
| 🟢 REGOLARE | Impianto funzionante normalmente |
| 🟠 PORTATA RIDOTTA | Impianto con capacità operativa ridotta |
| 🔴 MANUTENZIONE | Impianto sottoposto a manutenzione |

## ⚠️ Gestione delle segnalazioni

### Tipologie di guasto

- Perdita stradale
- Calo di pressione
- Acqua torbida
- Guasto valvola

### Livelli di gravità

| Livello | Priorità |
|---|---|
| 🟢 Lieve | Bassa |
| 🟠 Media | Intermedia |
| 🔴 Urgente | Alta |

### Stati di intervento

    RICEVUTA → SQUADRA INVIATA → RIPARATO

## 🗄️ Database

Il database MySQL è composto da tre tabelle principali.

### Tabella `nodi_idrici`

Contiene le informazioni tecniche e operative degli impianti.

| Campo | Tipo | Vincolo |
|---|---|---|
| id | INT | PRIMARY KEY |
| codice_nodo | VARCHAR | UNIQUE |
| denominazione | VARCHAR | |
| comune | VARCHAR | |
| tipologia | ENUM | pompaggio, serbatoio, depuratore |
| portata_ls | DECIMAL(6,2) | |
| pressione_bar | DECIMAL(4,2) | |
| stato_esercizio | ENUM | regolare, portata_ridotta, manutenzione |

### Tabella `segnalazioni_rete`

Contiene le segnalazioni dei guasti territoriali.

| Campo | Tipo | Vincolo |
|---|---|---|
| id | INT | PRIMARY KEY |
| nodo_id | INT | FOREIGN KEY |
| segnalante | VARCHAR | |
| indirizzo_guasto | VARCHAR | |
| tipo_guasto | ENUM | perdita_stradale, calo_pressione, acqua_torbida, guasto_valvola |
| gravita | ENUM | lieve, media, urgente |
| stato_intervento | ENUM | ricevuta, squadra_inviata, riparato |
| data_ora | DATETIME | |

### Tabella `operatori_sala`

Contiene gli account degli operatori autorizzati.

| Campo | Tipo | Vincolo |
|---|---|---|
| id | INT | PRIMARY KEY |
| username | VARCHAR | UNIQUE |
| password_hash | VARCHAR | |
| squadra_zona | VARCHAR | |

### Diagramma ER

```mermaid
erDiagram
    NODI_IDRICI ||--o{ SEGNALAZIONI_RETE : riceve

    NODI_IDRICI {
        int id PK
        varchar codice_nodo UK
        varchar denominazione
        varchar comune
        enum tipologia
        decimal portata_ls
        decimal pressione_bar
        enum stato_esercizio
    }

    SEGNALAZIONI_RETE {
        int id PK
        int nodo_id FK
        varchar segnalante
        varchar indirizzo_guasto
        enum tipo_guasto
        enum gravita
        enum stato_intervento
        datetime data_ora
    }

    OPERATORI_SALA {
        int id PK
        varchar username UK
        varchar password_hash
        varchar squadra_zona
    }
```

## 📊 Query SQL

Il progetto prevede l'utilizzo delle seguenti operazioni SQL:

| Operazione | Funzione |
|---|---|
| SELECT | Consultazione degli impianti |
| WHERE | Filtraggio dei risultati |
| ORDER BY | Ordinamento degli impianti |
| COUNT() | Conteggio degli impianti e delle segnalazioni |
| AVG() | Calcolo della pressione media |
| MAX() | Calcolo della portata massima |
| MIN() | Calcolo della pressione minima |
| JOIN | Collegamento tra impianti e segnalazioni |
| INSERT | Registrazione dei guasti |
| UPDATE | Aggiornamento opzionale degli interventi |

## 🎨 Grafica e responsive design

L'interfaccia riprende lo stile dei portali di pubblica utilità, privilegiando semplicità, leggibilità e accessibilità.

### CSS Grid

- Layout mediante `grid-template-areas`.
- Sidebar dedicata ai filtri comunali.
- Card responsive mediante `repeat(auto-fit, minmax(17.5rem, 1fr))`.
- Bacheca delle criticità con `grid-auto-flow: dense`.
- Impianti a portata ridotta evidenziati mediante `span 2`.

### Flexbox

- Organizzazione dei parametri idraulici.
- Navigazione.
- Disposizione dei pulsanti.
- Allineamento dei contenuti delle card.

### Posizionamento CSS

- Testata di navigazione sticky.
- Badge dello stato degli impianti con posizionamento absolute.

## ♿ Accessibilità e HTML semantico

Il progetto adotta elementi HTML5 semantici e accorgimenti orientati alle linee guida WCAG.

| Elemento | Utilizzo |
|---|---|
| `<header>` | Intestazione |
| `<nav>` | Menu di navigazione |
| `<main>` | Contenuto principale |
| `<aside>` | Filtri comunali |
| `<article>` | Card degli impianti |
| `<picture>` | Immagini responsive degli impianti |
| `<details>` | Guida alle competenze della rete idrica |
| `<summary>` | Intestazione delle informazioni espandibili |
| `<dl>` | Dati tecnici degli impianti |
| `<time>` | Data e ora degli avvisi |
| `<caption>` | Descrizione delle tabelle |
| `<th scope="col">` | Intestazioni di colonna |
| `<th scope="row">` | Intestazioni di riga |
| `<tfoot>` | Riepilogo delle segnalazioni |

La tabella della sala operativa utilizza inoltre `colspan` per visualizzare il totale delle segnalazioni attive e urgenti.

Particolare attenzione viene dedicata al contrasto cromatico, alla navigazione da tastiera e alla compatibilità con dispositivi mobili.

## 🔐 Sicurezza

Le misure di sicurezza previste comprendono:

- Connessione al database mediante PDO.
- Prepared statements contro SQL Injection.
- Validazione dei dati lato server.
- Whitelist per tipologie di guasto, gravità e ordinamenti.
- Protezione contro XSS mediante `htmlspecialchars()`.
- Password memorizzate mediante `password_hash()`.
- Verifica delle password mediante `password_verify()`.
- Autenticazione mediante `$_SESSION`.
- Rigenerazione dell'identificativo di sessione dopo il login.
- Controllo degli accessi alle pagine riservate.
- Distruzione della sessione durante il logout.
- Protezione CSRF dei form POST.

## 🍪 Gestione dei cookie

Il cookie `comune_selezionato` permette di memorizzare il comune preferito dall'utente.

Attraverso `$_COOKIE['comune_selezionato']`, il portale può applicare automaticamente il filtro comunale durante le visite successive.

## 🔄 Flusso di funzionamento

```mermaid
flowchart TD
    A[Accesso al portale] --> B[Consultazione rete idrica]
    A --> C[Segnalazione guasto]
    B --> D[Registro impianti]
    D --> E[Dettaglio impianto]
    C --> F[Validazione dati]
    F --> G[Inserimento nel database]
    G --> H[Redirect di conferma]
    I[Login operatore] --> J[Dashboard riservata]
    J --> K[Consultazione segnalazioni]
    K --> L[Coordinamento interventi]
    L -. Estensione opzionale .-> M[Aggiornamento stato]
```

## 🚀 Installazione prevista

### Prerequisiti

- XAMPP oppure un server Apache con PHP e MySQL
- PHP 8.0 o superiore, preferibilmente una versione supportata
- MySQL
- Browser web

### Procedura

1. Clonare o scaricare il repository.
2. Inserire la cartella del progetto nella directory `htdocs`.
3. Avviare Apache e MySQL.
4. Accedere a phpMyAdmin.
5. Creare un database denominato `idrocontrol`.
6. Importare il file `database/idrocontrol.sql`.
7. Configurare la connessione in `config/database.php`.
8. Accedere all'applicazione tramite:

       http://localhost/IdroControl-Rete/

## 📋 Checklist di sviluppo

- [ ] Creazione database MySQL
- [ ] Connessione PHP tramite PDO
- [ ] Realizzazione homepage
- [ ] Implementazione KPI idraulici
- [ ] Registro degli impianti
- [ ] Filtri GET e ordinamento
- [ ] Pagina di dettaglio
- [ ] Form di segnalazione guasti
- [ ] Validazione POST
- [ ] Implementazione PRG
- [ ] Sistema di autenticazione
- [ ] Dashboard sala operativa
- [ ] Gestione cookie
- [ ] Responsive design
- [ ] Verifica accessibilità
- [ ] Test di sicurezza
- [ ] Aggiornamento stato interventi (opzionale)

## 🔮 Possibili sviluppi futuri

- Mappa interattiva degli impianti.
- Grafici storici di pressione e portata.
- Integrazione con sensori IoT.
- Monitoraggio in tempo reale.
- Notifiche automatiche in caso di anomalie.
- Assegnazione delle squadre di intervento.
- Esportazione dei report in PDF e CSV.
- API REST per applicazioni esterne.

## 🎓 Finalità didattiche

Il progetto nasce come esercitazione scolastica finalizzata all'applicazione pratica delle tecnologie web, della programmazione PHP e della gestione dei database relazionali.

IdroControl Rete simula un caso aziendale realistico, vicino alle esigenze delle multiutility, dei servizi pubblici e delle software house operanti nella pubblica amministrazione.

## 👨‍💻 Autore

**Nicholas Sebastiani**

Progetto scolastico — Informatica e Telecomunicazioni  
Anno scolastico 2026/2027

---

*IdroControl Rete — Monitorare, segnalare, intervenire.*

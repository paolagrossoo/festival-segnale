## Sezione 1

1. Struttura e documentazione dei dati (dati/)
File JSON: Creazione di due sorgenti dati separate:
sedi.json: contiene le 3 sedi del festival (id, nome, indirizzo).
eventi.json: contiene i 6 appuntamenti (id, titolo, data, orario, categoria, descrizione, immagine, immagine_alt, sede_id).
Documentazione (dati/SCHEMA.md): Redazione della scheda tecnica che descrive le entità Evento e Sede, i tipi di campo, le chiavi primarie (id), la relazione uno-a-molti (Evento.sede_id → Sede.id), i volumi dei dati, il flusso di aggiornamento tramite repository e un diagramma relazionale finale in sintassi Mermaid.

2. Generazione dinamica del programma (programma.html)
Caricamento asincrono: Sostituzione delle card statiche HTML con uno script JavaScript che legge eventi.json e sedi.json tramite fetch.
Incrocio dei dati e resilienza: Collegamento automatico tra ogni evento e il nome della rispettiva sede tramite sede_id, con gestione del caso limite in cui l'ID non corrisponda (mostrando il fallback "Sede da definire" senza nascondere l'evento).
Gestione degli stati UI: Visualizzazione di messaggi accessibili (role="status" / role="alert") durante il caricamento, in assenza di eventi o in caso di errore nella lettura dei file.

3. Integrazione meteo in tempo reale (info.html e style.css)
Consumo API esterna: Aggiunta della sezione "Meteo a Torino adesso" collegata tramite fetch all'endpoint pubblico di Open-Meteo per mostrare temperatura, velocità del vento e orario di rilevazione.
Trasparenza e gestione errori: Inserimento della nota esplicativa (condizioni attuali e non previsioni per il festival), del credito con link alla fonte (Open-Meteo, CC BY 4.0) e di un blocco try/catch che isola eventuali errori di rete senza bloccare mappa e carosello.
Layout responsive: Rimozione del vincolo di larghezza massima su .meteo-card e impostazione di una griglia fluida affinché il riquadro occupi il 100% del contenitore e si adatti a desktop, tablet e smartphone.

## Sezione 2

1. Conversione dei File JSON e verifica in CSV: Trasformazione di eventi.json e sedi.json in dati/eventi.csv e dati/sedi.csv (codifica UTF-8, intestazioni nella prima riga, gestione delle virgole nei campi testuali, verifica dell'integrità degli ID e segnalazione della parentesi quadra [ mancante all'inizio del JSON incollato).

2. Aggiornamento dello script per leggere i dati pubblicati su Google Fogli convertendo gli URL da /pubhtml a /pub?...&output=csv, integrando la libreria Papa Parse da CDN e trattando tutti gli identificativi (id e sede_id) come stringhe ripulite da spazi superflui.

## Sezione 3#

1. Configurazione del database Supabase:
Creazione del progetto e modifica del nome nelle impostazioni generali (Project Settings > General).
Importazione dei dati CSV nelle tabelle sedi ed eventi con verifica dei tipi di dato (int8, float8, text) e impostazione di id come chiave primaria.
Creazione della chiave esterna (Foreign Key) tra eventi.sede_id e sedi.id.
Configurazione dell'accesso in sola lettura tramite regole di Row Level Security (SELECT pubblico) e comandi SQL (GRANT SELECT per i ruoli anon e authenticated).
Individuazione dell'URL del progetto e della publishable key in Project Settings > API Keys.

2. Aggiornamento del codice del sito:
programma.html: sostituzione di PapaParse con supabase-js da CDN per leggere eventi e sedi dal database, gestendo gli ID come valori numerici (int8).
info.html: generazione dinamica della galleria Swiper (avviata dopo il caricamento delle immagini) e delle schede delle sedi con luogo, nome nel festival (senza etichette aggiuntive), indirizzo, link alle indicazioni stradali ed elenco degli eventi ospitati.

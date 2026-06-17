# Hermes Servizi 

Sito vetrina multi-pagina realizzato in React per un'attività di servizi postali privati, pagamenti, telefonia, identità digitale e biglietteria viaggi.

## Descrizione

Il progetto presenta i servizi offerti dall'attività attraverso una homepage e diverse pagine di dettaglio dedicate a:

- Servizi di ufficio (stampe, fotocopie, scansioni)
- Telefonia e ricariche (attivazione SIM DIGI e Lyca Mobile)
- Spedizioni e logistica (spedizioni nazionali/internazionali, punto di ritiro merce)
- Pagamenti e servizi finanziari (PagoPA, bollettini, trasferimento denaro)
- Identità digitale (SPID, PEC, Firma Digitale)
- Viaggi e trasporti (biglietteria treni, pullman, traghetti)

Il sito è disponibile in tre lingue (italiano, inglese, spagnolo) tramite un sistema di internazionalizzazione basato su React Context, con un selettore di lingua accessibile da qualsiasi pagina.

## Tecnologie utilizzate

- React
- React Router (navigazione multi-pagina)
- React Context API (gestione stato lingua)
- CSS (stili dedicati per ogni componente/pagina)
- Vite (build tool)

## Struttura del progetto

```
src/
├── pages/              # Componenti di pagina (Home, Servizi, dettagli vari)
├── components/         # Componenti condivisi (es. LanguageSwitcher)
├── context/             # LanguageContext per la gestione multilingua
├── translations.js     # Testi e contenuti tradotti per ogni pagina
├── App.jsx             # Routing principale
└── main.jsx            # Entry point dell'applicazione
```

## Come avviare il progetto in locale

```bash
npm install
npm run dev
```

## Come creare la build di produzione

```bash
npm run build
```

# 🇩🇪 Deutsch Lernen — Web App

## Come usarla

### Opzione 1 — Apri direttamente nel browser
Apri `index.html` con qualsiasi browser moderno (Chrome, Firefox, Safari, Edge).
Tutte le funzioni funzionano offline, le parole personali vengono salvate automaticamente.

### Opzione 2 — Web App su server (consigliata)
Per installare l'app sul telefono o come app desktop:

1. Carica tutti i file su un server web (Netlify, GitHub Pages, Vercel, ecc.)
2. Visita l'URL dal tuo dispositivo
3. Su mobile: "Aggiungi alla schermata Home"
4. Su desktop Chrome: icona di installazione nella barra degli indirizzi

### Deploy gratuito con Netlify
1. Vai su https://app.netlify.com/drop
2. Trascina l'intera cartella `deutsch_app`
3. La tua app sarà online in secondi!

### Deploy gratuito con GitHub Pages
1. Carica i file in un repo GitHub
2. Settings → Pages → Deploy from branch → main
3. Online in pochi minuti

## Struttura file
```
deutsch_app/
├── index.html      ← App completa (tutto in un file)
├── manifest.json   ← Configurazione PWA
├── sw.js           ← Service Worker (offline)
├── icon-192.png    ← Icona app (da aggiungere)
├── icon-512.png    ← Icona app (da aggiungere)
└── README.md       ← Questo file
```

## Icone (opzionale)
Per completare la PWA aggiungi due icone PNG:
- `icon-192.png` (192×192 px)
- `icon-512.png` (512×512 px)
Puoi crearle su https://favicon.io o simili.

## Funzionalità
- 🃏 Flash Card con 3 modalità (DE→IT, IT→DE, digita)
- ✏️ Aggiungi le tue parole personali (salvate nel browser)
- 📖 Vocabolario con filtri per livello e categoria
- 📋 Tutti i casi (Nom, Acc, Dat, Gen) con tabelle complete
- ⚡ Verbi con coniugazioni complete
- 🕐 Tempi verbali spiegati da A1 a B1
- 📚 Grammatica (articoli, aggettivi, plurale, negazione, ordine)
- ✅ Tracciamento attività
- 💾 Esporta/importa parole personali in JSON
- 📱 Installabile come app (PWA)
- 🔌 Funziona offline

## Le parole personali
- Clicca "✏️ Le mie parole" nella sezione Flash Card
- Aggiungi articolo, parola tedesca, traduzione, esempio
- Seleziona "⭐ Le mie parole" o "App + Le mie parole" nel menu mazzo
- Esporta il tuo dizionario in JSON per farne il backup
- Importa un JSON per ripristinare le parole su un altro dispositivo

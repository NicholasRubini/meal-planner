# 🍽️ Meal Planner Pro - PWA

Pianifica i tuoi pasti settimanali con facilità. Progressive Web App installabile su mobile.

## ✨ Funzionalità

- 📅 **Planner settimanale** - Visualizza e gestisci i pasti della settimana
- 📖 **Ricettario** - Salva le tue ricette preferite con ingredienti e macro
- 🛒 **Lista spesa** - Genera automaticamente dalla settimana pianificata
- 📊 **Statistiche** - Monitora calorie e macronutrienti
- 💾 **Backup/Import** - Sincronizza tra dispositivi
- 📱 **PWA** - Installabile come app nativa, funziona offline
- 🌙 **Dark mode** - Tema chiaro/scuro

## 🚀 Deploy su GitHub Pages (5 minuti)

### Passo 1: Crea Repository

1. Vai su [github.com/new](https://github.com/new)
2. Nome repository: `meal-planner` (o quello che preferisci)
3. ✅ Seleziona "Public"
4. ✅ Seleziona "Add a README file"
5. Click **Create repository**

### Passo 2: Carica i File

1. Nella pagina del repository, click **Add file** → **Upload files**
2. Trascina tutti i file di questa cartella:
   - `index.html`
   - `manifest.json`
   - `sw.js`
   - `icon-192.png`
   - `icon-512.png`
3. Click **Commit changes**

### Passo 3: Attiva GitHub Pages

1. Vai in **Settings** (tab in alto)
2. Menu laterale → **Pages**
3. Source: seleziona **Deploy from a branch**
4. Branch: seleziona **main** e **/ (root)**
5. Click **Save**

### Passo 4: Attendi e Visita

⏳ Attendi 1-2 minuti, poi visita:

```
https://TUO-USERNAME.github.io/meal-planner/
```

## 📱 Installare come App

### iPhone/iPad (Safari)
1. Apri il link in Safari
2. Tap icona condivisione (quadrato con freccia)
3. Scorri e tap **"Aggiungi a Home"**
4. Conferma il nome e tap **Aggiungi**

### Android (Chrome)
1. Apri il link in Chrome
2. Tap menu ⋮ (tre puntini)
3. Tap **"Installa app"** o **"Aggiungi a schermata Home"**
4. Conferma

### Desktop (Chrome/Edge)
1. Apri il link
2. Click icona installa nella barra indirizzi (o menu → Installa)

## 🔄 Sincronizzazione tra Dispositivi

L'app usa localStorage (dati locali). Per sincronizzare:

1. **Esporta**: Impostazioni ⚙️ → Esporta → Salva il file JSON
2. **Trasferisci**: Invia il file via email/cloud al nuovo dispositivo
3. **Importa**: Impostazioni ⚙️ → Importa → Seleziona il file

## 📁 Struttura File

```
meal-planner/
├── index.html      # App principale
├── manifest.json   # Configurazione PWA
├── sw.js          # Service Worker (offline)
├── icon-192.png   # Icona piccola
├── icon-512.png   # Icona grande
└── README.md      # Questo file
```

## 🛠️ Personalizzazione

### Cambiare icona
Sostituisci `icon-192.png` e `icon-512.png` con le tue icone (mantieni le dimensioni).

### Cambiare colori
In `index.html`, modifica le variabili CSS in `:root`:
```css
--acc: #6366f1;  /* Colore principale */
--ok: #10b981;   /* Colore successo */
```

### Cambiare nome
Modifica in `manifest.json`:
```json
"name": "Il Tuo Nome App",
"short_name": "NomeApp"
```

## 📄 Licenza

Uso personale gratuito. Creato con ❤️

---

**Domande?** Apri una Issue su GitHub.

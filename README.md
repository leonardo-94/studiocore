<p align="center">
  <img src="autocore-ai-logo.svg" alt="AutoCore AI" width="320">
</p>

<h1 align="center">StudioCore</h1>

<p align="center">
  <strong>Agenda, clienti, incassi e spese in un'unica app per liberi professionisti.</strong><br>
  Si installa su telefono e tablet e funziona anche offline.<br>
  Realizzato da <strong>AutoCore AI</strong>
</p>

<p align="center">
  <img src="2-agenda.png" alt="Agenda" width="200">
  <img src="4-incassi.png" alt="Incassi" width="200">
  <img src="5-riepilogo.png" alt="Riepilogo" width="200">
  <img src="6-provvigioni-agenti.png" alt="Provvigioni agenti" width="200">
</p>

---

## Cos'è

StudioCore è una web app installabile (PWA) per chi lavora in proprio e gestisce appuntamenti: psicologi, personal trainer, fisioterapisti, estetiste, fotografi, consulenti, **agenti di commercio** e altri liberi professionisti.
Al primo avvio si sceglie la professione e l'app adatta termini ("pazienti", "allievi", "clienti"), servizi, prezzi e categorie di spesa.

## Funzioni

- **Agenda**: vista settimanale e giornaliera, appuntamenti ricorrenti, promemoria WhatsApp con messaggio già pronto
- **Rubrica**: ricerca, note, storico appuntamenti e importi da riscuotere per ogni persona
- **Incassi**: registrazione con un tocco (contanti, POS, bonifico, Satispay), crediti da riscuotere, totali per metodo di pagamento
- **Spese**: categorie e foto dello scontrino
- **Riepilogo**: quanto puoi spendere davvero, andamento degli ultimi 6 mesi, stima di tasse e contributi del regime forfettario, soglia degli 85.000 €
- **Provvigioni (profilo Agente di commercio)**: sezione separata dagli altri incassi, con mandanti, periodo, venduto × percentuale, trattenuta Enasarco e netto accreditato, provvigioni maturate e incassate e totali per mandante
- **Annulla** su ogni eliminazione, dati di esempio per le demo
- **Offline e installabile** su iPhone, iPad e Android

## Struttura del progetto

Tutti i file stanno nella cartella principale, senza sottocartelle: si caricano su GitHub trascinandoli in un'unica volta.

| File | A cosa serve |
|---|---|
| `index.html` | L'app completa (HTML, CSS e JavaScript) |
| `manifest.webmanifest` | Nome, colori e icone per l'installazione |
| `sw.js` | Service worker: installazione e uso offline |
| `icon-*.png`, `apple-touch-icon.png`, `favicon.svg` | Icone dell'app |
| `autocore-ai-logo.svg` | Logo AutoCore AI |
| `1-…6-*.png` | Schermate per questo README |

Non servono build, dipendenze o server: sono file statici.

---

## Pubblicare l'app con GitHub Pages (gratis)

Telefoni e tablet installano un'app web solo da un indirizzo **https**. GitHub Pages te lo fornisce gratis.

### 1. Crea la repository

**Dal sito (senza usare il terminale)**
1. Su GitHub clicca **New repository**, chiamala `studiocore` e lasciala **Public**. Con un account gratuito, GitHub Pages funziona solo sulle repository pubbliche.
2. Clicca **uploading an existing file**, trascina **tutto il contenuto** della cartella `studiocore`, cartelle comprese, e poi **Commit changes**.
   Il file `.nojekyll` è nascosto: se non viene caricato non è un problema, perché l'app funziona lo stesso.

**Dal terminale**
```bash
cd studiocore
git init
git add .
git commit -m "StudioCore: prima versione"
git branch -M main
git remote add origin https://github.com/TUO-UTENTE/studiocore.git
git push -u origin main
```

### 2. Attiva GitHub Pages

1. Nella repository vai su **Settings → Pages**.
2. In **Build and deployment → Source** scegli **Deploy from a branch**.
3. In **Branch** scegli **main** e la cartella **/ (root)**, poi clicca **Save**.
4. Dopo 1–2 minuti l'app è online su:
   **`https://TUO-UTENTE.github.io/studiocore/`**

### 3. Installa l'app su telefono e tablet

**iPhone / iPad (Safari)**: apri il link → **Condividi** → **Aggiungi alla schermata Home**.

**Android (Chrome)**: apri il link → menu **⋮** → **Installa app**.

L'icona StudioCore comparirà tra le app e l'app si aprirà a schermo intero.

---

## Usarla nelle demo con i clienti

1. Apri l'app e scegli la professione del cliente: vengono caricati dati di esempio realistici.
2. Dall'icona ⚙️ inserisci il nome della sua attività, che compare nei promemoria WhatsApp.
3. Da ⚙️ puoi anche **ricaricare i dati di esempio** o **svuotare tutto** tra una demo e l'altra.

## Aggiornare l'app

1. Modifica i file e caricali di nuovo sulla repository (o fai `git push`).
2. Se hai modificato `sw.js` o le icone, aumenta la versione in `sw.js`: `const CACHE = 'studiocore-v2';`
3. Gli utenti ricevono la nuova versione alla successiva apertura con internet.

## Provarla sul computer

Apri un terminale nella cartella ed esegui:
```bash
python3 -m http.server 8000
```
Poi vai su `http://localhost:8000`. Aprendo `index.html` con doppio clic l'app funziona, ma senza installazione né modalità offline.

## Limiti di questa versione (prototipo)

- I dati sono salvati **solo sul dispositivo** (localStorage). Non ci sono account né sincronizzazione.
- I promemoria WhatsApp vanno inviati a mano. Quelli automatici richiedono l'API WhatsApp Business o un servizio SMS.
- Il calcolo delle tasse è una **stima indicativa**. Coefficiente, imposta, contributi e quota Enasarco si modificano dalle impostazioni.

## Prossimi sviluppi

- [ ] Account e sincronizzazione dei dati (es. Supabase)
- [ ] Pacchetti di sedute prepagate
- [ ] Prenotazione online per i clienti
- [ ] Promemoria automatici
- [ ] Esportazione dei dati per il commercialista
- [ ] Abbonamenti con Stripe

---

<p align="center">
  © 2026 <strong>AutoCore AI</strong> – Automations · Bots · Control Systems<br>
  Tutti i diritti riservati. Vedi <a href="LICENSE">LICENSE</a>.
</p>

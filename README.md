# Guida di Installazione — Book of Dragons (NeoForge 1.21.1)

Benvenuto! Questa guida ti spiega **passo dopo passo** come installare il launcher, scaricare automaticamente tutte le mod del server e collegarti per giocare insieme — **anche se non hai mai usato Prism Launcher o installato un modpack in vita tua**.

> **Tempo richiesto:** circa 5–10 minuti la prima volta.
> Dopo questo setup iniziale, **non dovrai più scaricare nulla a mano**: ogni volta che apri il gioco, il launcher aggiornerà le mod e le configurazioni automaticamente!

---

## Prima di iniziare: cosa ti serve
- Un PC Windows (va bene anche macOS/Linux con gli stessi passaggi).
- Almeno **8 GB di RAM** (consigliati 16 GB o più).
- Il **nome utente** con cui vuoi giocare (mandalo all'admin del server per farti aggiungere alla whitelist, se attiva).
- Il **link di invito Tailscale** e l'**indirizzo IP del server** che ti manderà l'admin.

---

## Passo 1 — Scegli e installa il Launcher

Devi installare **solo uno** dei due programmi qui sotto, a seconda del tuo account:

### Opzione A — Hai Minecraft originale (account Microsoft)
1. Vai su [prismlauncher.org/download](https://prismlauncher.org/download/) e scarica **Prism Launcher** per il tuo sistema operativo.
2. Installalo e aprilo.
3. In alto a destra clicca su **Accounts → Manage Accounts → Add Microsoft** e accedi con il tuo account Microsoft.

### Opzione B — Non hai Minecraft originale (Non-Premium)
1. Vai sulla pagina delle release di [Diegiwg/PrismLauncher-Cracked](https://github.com/Diegiwg/PrismLauncher-Cracked/releases).
2. Scarica il file per il tuo sistema operativo (su Windows di solito `PrismLauncher-Windows-MSVC-Setup-*.exe` oppure la versione Portable `.zip`).
3. Installalo (o estrai lo `.zip`) e aprilo.
4. In alto a destra clicca su **Accounts → Manage Accounts → Add Offline**, scrivi il **tuo nickname** esatto (senza spazi) e conferma.

> Entrambe le versioni funzionano esattamente nello stesso modo per tutti i passaggi successivi!

---

## Passo 2 — Crea l'istanza di gioco

1. Nella finestra principale di Prism Launcher, clicca in alto a sinistra su **Add Instance**.
2. Scrivi un nome a piacere, ad esempio: `Book of Dragons`.
3. Nella sezione **Version** (al centro):
   - Seleziona **`1.21.1`**.
4. Nella sezione **Mod Loader** (in basso):
   - Spunta **NeoForge**.
   - Seleziona la versione esatta **`21.1.266`**.
5. Clicca **OK**.

---

## Passo 3 — Imposta Java 21 e la RAM

Minecraft `1.21.1` funziona **solo con Java 21** (non con Java 8, 17 o 25).

1. Seleziona l'istanza `Book of Dragons` e clicca a destra su **Edit** (oppure tasto destro → **Edit**).
2. Nel menu a sinistra clicca su **Settings**.
3. **Java:**
   - Spunta **Java installation**.
   - Clicca **Auto-detect** e scegli una riga che abbia versione **`21.x.x`**.
   - *Non hai Java 21?* Clicca il bottone **Download Java** dentro Prism (seleziona Java 21) oppure scaricalo da [adoptium.net](https://adoptium.net/temurin/releases/?version=21), poi ripeti **Auto-detect**.
4. **Memoria (RAM):**
   - Spunta **Memory**.
   - Se il tuo PC ha **16 GB o più di RAM:** imposta `Minimum memory allocation: 4096 MiB` e `Maximum memory allocation: 6144 MiB`.
   - Se il tuo PC ha **8 GB di RAM:** imposta `Minimum: 3072 MiB` e `Maximum: 4096 MiB`.

*(Non chiudere ancora la finestra Edit: passiamo subito al Passo 4.)*

---

## Passo 4 — Attiva l'aggiornamento automatico (Packwiz)

Questo è il passaggio magico che scarica e tiene aggiornate tutte le mod al posto tuo.

1. Scarica il file **`packwiz-installer-bootstrap.jar`** da questa pagina:
   [github.com/packwiz/packwiz-installer-bootstrap/releases/latest](https://github.com/packwiz/packwiz-installer-bootstrap/releases/latest)
2. In Prism Launcher, nella finestra **Edit** dell'istanza, clicca sul pulsante **Folder** (in basso a sinistra). Si aprirà la cartella dell'istanza.
3. Entra nella sottocartella **`minecraft`** (se non esiste, creala tu oppure avvia l'istanza una volta e richiudila).
4. Copia il file **`packwiz-installer-bootstrap.jar`** dentro quella cartella **`minecraft`**.
   - *Controllo veloce:* il percorso deve assomigliare a `.../instances/Book of Dragons/minecraft/packwiz-installer-bootstrap.jar`.
5. Torna nella finestra **Edit** di Prism Launcher → menu a sinistra **Settings** → scheda **Custom Commands**.
6. Spunta **Custom commands**.
7. Nel campo **Pre-launch command**, copia e incolla **esattamente** questa riga (tutta su una riga, virgolette incluse):

```text
"$INST_JAVA" -jar packwiz-installer-bootstrap.jar https://raw.githubusercontent.com/francescopietrapertosa-sketch/book-of-dragons-test-v1/main/pack.toml
```

8. Clicca **Close**.

> **Nota importante per il primo avvio (mod CurseForge):**
> Alcune mod su CurseForge non permettono il download completamente automatico. Se durante l'avvio si apre una finestrella di Packwiz con uno o più link:
> 1. Clicca ogni link indicato (si aprirà il browser e partirà il download nella tua cartella `Download`).
> 2. **Non spostare e non rinominare** i file scaricati: lasciali semplicemente nella cartella `Download`.
> 3. Torna alla finestrella e premi il pulsante per continuare/ricontrollare: Packwiz li prenderà da solo e li metterà al posto giusto!
>
> *(Una volta scaricate, non dovrai più rifarlo finché quelle specifiche mod non cambiano versione.)*

---

## Passo 5 — Connettiti alla rete privata con Tailscale

Il server non è aperto pubblicamente su Internet, ma è raggiungibile in modo sicuro solo dagli amici invitati tramite **Tailscale**.

1. Scarica e installa Tailscale da [tailscale.com/download](https://tailscale.com/download).
2. Apri Tailscale e crea un **account personale gratuito** (puoi accedere con Google, Microsoft, ecc. — non usare mai l'account dell'admin).
3. Clicca sul **link di invito (Node Sharing)** che ti ha mandato l'admin del server e accetta la condivisione.
4. Controlla l'icona di Tailscale vicino all'orologio (in basso a destra su Windows): deve risultare **Connected**.

---

## Passo 6 — Avvia il gioco ed entra nel server!

1. In Prism Launcher fai doppio clic sull'istanza **`Book of Dragons`** (oppure clicca **Launch**).
2. La prima volta ci metterà un paio di minuti per scaricare tutte le mod e preparare il gioco: è del tutto normale.
3. Quando si apre il menu principale di Minecraft:
   - Vai su **Multiplayer → Add Server**.
   - **Server Name:** `Book of Dragons`
   - **Server Address:** incolla l'indirizzo **`<IP_TAILSCALE>:25565`** che ti ha fornito l'admin (es. `100.x.y.z:25565`).
   - Clicca **Done**, poi doppio clic sul server per entrare!

### Come funzionano gli aggiornamenti futuri
Quando l'admin aggiunge, rimuove o aggiorna una mod, **tu non devi fare nulla di speciale**:
chiudi Minecraft e riaprilo normalmente da Prism Launcher. Packwiz scaricherà automaticamente solo le modifiche prima che il gioco parta.

---

## Problemi comuni e soluzioni rapide (FAQ)

- **Il gioco non si avvia / errore "Unsupported class file major version" o simile**
  → Controlla il **Passo 3**: devi usare **Java 21** (non Java 8, 17 o 25).
- **Pre-launch command fallisce / "Unable to access jarfile packwiz-installer-bootstrap.jar"**
  → Il file `packwiz-installer-bootstrap.jar` non è nel posto giusto. Apri **Edit → Folder → `minecraft`** e verifica che sia proprio dentro `minecraft/` con quel nome esatto (senza `(1)` o estensioni extra come `.jar.zip`).
- **"Failed to connect to the server" o "Connection timed out"**
  → Controlla che:
    1. **Tailscale** sia acceso (**Connected**) sul tuo PC.
    2. Tu abbia accettato il link di invito dell'admin.
    3. Il server dell'admin sia acceso in quel momento.
    4. L'indirizzo inserito finisca con `:25565`.
- **"You are not white-listed on this server!"**
  → Manda il tuo nickname **esatto** (maiuscole/minuscole incluse) all'admin per farti aggiungere alla whitelist.
- **Il gioco va a scatti / pochi FPS**
  → Nel pacchetto sono già inclusi **Sodium** e **Iris**. Se hai attivato gli shader e il PC fa fatica, premi il tasto **`K`** in gioco per disattivarli (o vai in *Options → Video Settings → Shader Packs*).
- **Non vedo la mia skin / voglio cambiarla**
  → Il server usa **SkinRestorer**: puoi usare il comando in chat `/skin set <nome_giocatore>` per impostare la skin che preferisci (anche se giochi con account non-premium).
- **Devo cambiare la RAM o installare qualcosa dentro `mods/`?**
  → **No!** Non aggiungere o cancellare mod a mano nella cartella `mods/`, perché Packwiz al lancio successivo riallinea tutto esattamente alla versione del server.

<div align="center">

<img src="assets/logo.png" alt="Book of Dragons Plus" width="180" />

# 🐉 Book of Dragons Plus — Guida Anti-Panico

![Minecraft](https://img.shields.io/badge/Minecraft-1.21.1-5b8c2a?style=for-the-badge&logo=minecraft&logoColor=white)
![NeoForge](https://img.shields.io/badge/NeoForge-21.1.266-d86f2d?style=for-the-badge)
![Packwiz](https://img.shields.io/badge/Aggiornamenti-Automatici-3b82f6?style=for-the-badge)

**Ehi, futuro domatore di draghi!** 🧭✨  
Questa guida ti accompagna **un clic alla volta** per entrare nel server, **anche se non hai mai toccato Prism Launcher in vita tua** o l'ultima mod che hai installato risale al 2014.

*⏱️ Tempo stimato: 5–10 minuti la prima volta (meno di preparare una pizza surgelata).*  
*Poi sarà tutto **automatico**: clicchi Play e via!*

</div>

---

## 🎒 Prima di partire: cosa ti serve nello zaino

| Oggetto | Dettagli |
| :--- | :--- |
| 💻 **Un PC** | Windows (va bene anche macOS/Linux con gli stessi passaggi) |
| 🧠 **RAM** | Almeno **8 GB** (meglio **16 GB+** per volare felici senza scatti) |
| 🔑 **Invito Tailscale + IP** | Te li manda direttamente l'admin su WhatsApp/Telegram |

---

## 🚀 Passo 1 — Scegli il tuo Launcher

Devi installarne **solo uno** (tranquillo, non serve la laurea):

<table>
<tr>
<td width="50%" valign="top">

### 🟢 Hai Minecraft originale (Microsoft)
1. Scarica **[Prism Launcher ufficiale](https://prismlauncher.org/download/)**.
2. Installalo e aprilo.
3. In alto a destra: **Account → Gestisci account → Aggiungi Microsoft** *(se in inglese: Accounts → Manage Accounts)*.
4. Accedi con il tuo account. Fatto! 🎉

</td>
<td width="50%" valign="top">

### 🟣 Non hai Minecraft originale (Non-Premium)
1. Scarica **[PrismLauncher-Cracked](https://github.com/Diegiwg/PrismLauncher-Cracked/releases)**  
   *(su Windows prendi il file `...Windows-MSVC-Setup-*.exe` o lo `.zip` portatile)*.
2. Installalo (o estrai lo `.zip`) e aprilo.
3. In alto a destra: **Account → Gestisci account → Aggiungi Offline** *(se in inglese: Accounts → Manage Accounts)*.
4. Scrivi il **tuo nickname esatto** (senza spazi). Fatto! 🎉

</td>
</tr>
</table>

> [!NOTE]
> Da qui in poi i passaggi sono **identici** per tutti! Non importa quale dei due hai scelto.

---

## 🧱 Passo 2 — Crea l'istanza di gioco

1. In alto a sinistra clicca **`Aggiungi istanza`**.
2. Dalle un nome epico, tipo **`Book of Dragons`**.
3. Al centro, sotto **Versione**, scegli **`1.21.1`**.
4. In basso, sotto **Mod Loader**:
   - Spunta **NeoForge**.
   - Seleziona la versione esatta **`21.1.266`**.
5. Clicca **`OK`**. *(Bravo, hai già fatto la parte noiosa!)*

---

## ☕ Passo 3 — Java 21 e un po' di RAM

1. Fai **tasto destro sull'istanza `Book of Dragons` → `Modifica...`** *(oppure `Ctrl+I`)*.
2. Nel menu a sinistra clicca **`Impostazioni`**.
3. Resta nella scheda **`Java`** (è già selezionata):
   - Spunta **`Installazione Java`**.
   - Clicca **`Rileva`** e scegli una voce che inizi con **`21.`**
   - *Non ce l'hai?* Clicca **`Apri Downloader Java`** lì sotto (scegli Java 21) oppure scaricalo da **[adoptium.net](https://adoptium.net/temurin/releases/?version=21)**, poi riprova **`Rileva`**.
4. Sotto **`Memoria`**:
   - Spunta **`Memoria`** e regola i numeri così:
     - 🖥️ **PC con 16 GB+ di RAM:** `Utilizzo Minimo Memoria` **`4096 MiB`** (`-Xms`) · `Utilizzo Massimo Memoria` **`6144 MiB`** (`-Xmx`)
     - 💻 **PC con 8 GB di RAM:** `Utilizzo Minimo Memoria` **`3072 MiB`** (`-Xms`) · `Utilizzo Massimo Memoria` **`4096 MiB`** (`-Xmx`)

> [!TIP]
> Minecraft `1.21.1` è schizzinoso: vuole **solo Java 21**. Con Java 8, 17 o 25 si offende e non parte!

---

## 🪄 Passo 4 — La magia degli aggiornamenti automatici (Packwiz)

Questo è il trucco che ti salva la vita: **d'ora in poi non dovrai mai più scaricare mod a mano**.

1. Scarica **`packwiz-installer-bootstrap.jar`** da **[questa pagina](https://github.com/packwiz/packwiz-installer-bootstrap/releases/latest)**.
2. Torna alla finestra principale di Prism Launcher, fai **tasto destro sull'istanza `Book of Dragons` → `Apri cartella`**.
3. Entra nella sottocartella **`minecraft`** *(se ancora non esiste, creala o lancia l'istanza una volta e richiudila)*.
4. Trascina **`packwiz-installer-bootstrap.jar`** dentro la cartella **`minecraft`**.
   - *Check veloce:* deve trovarsi in `.../instances/Book of Dragons/minecraft/packwiz-installer-bootstrap.jar`.
5. Torna su Prism → **tasto destro sull'istanza → `Modifica...`** → **`Impostazioni`** → scheda **`Comandi Personalizzati`**.
6. Spunta **`Sovrascrivi Impostazioni Globali`**.
7. Nel campo **`Comando di Pre-avvio`** *(il secondo campo, NON "Comando di pre-caricamento")*, copia e incolla **esattamente** questa riga (virgolette comprese, tutto su una riga sola):

```text
"$INST_JAVA" -jar packwiz-installer-bootstrap.jar https://raw.githubusercontent.com/francescopietrapertosa-sketch/book-of-dragons-plus/main/pack.toml
```

8. Clicca **`Chiudi`**. 👏

> [!IMPORTANT]
> **Se al primo avvio spunta una finestrella con dei link (mod CurseForge):**  
> Niente panico! Alcune mod non si lasciano scaricare in silenzio.
> 1. Clicca ogni link che ti mostra (partirà il download nel browser).
> 2. **Non spostare e non rinominare** quei file: lasciali nella cartella `Download`.
> 3. Torna alla finestrella e premi il tasto per continuare: Packwiz li raccatta da solo e li sistema al posto giusto!  
> *(Lo fai una volta sola e poi basta!)*

---

## 🌐 Passo 5 — Entra nella rete segreta (Tailscale)

Per sicurezza il server non è spalancato a tutto Internet, ma visibile solo al nostro gruppo tramite **Tailscale**:

1. Scarica e installa **[Tailscale](https://tailscale.com/download)**.
2. Aprilo e crea il **tuo account personale gratuito** (Google, Microsoft, ecc. — non serve quello dell'admin!).
3. Apri il **link di invito** che ti manda l'admin e accetta la condivisione.
4. Guarda l'icona di Tailscale vicino all'orologio di Windows: deve essere **`Connected`** ✅

---

## 🎮 Passo 6 — Decollo!

1. Su Prism Launcher fai doppio clic su **`Book of Dragons`** (oppure tasto destro → **`Avvia`**).
2. Al primo avvio ci metterà un paio di minuti per scaricare e ordinare tutte le mod: il momento perfetto per prendere da bere 🥤.
3. Dal menu principale di Minecraft:
   - **Multiplayer → Add Server**
   - **Server Name:** `Book of Dragons`
   - **Server Address:** l'indirizzo **`<IP_TAILSCALE>:25565`** che ti ha dato l'admin
   - Clicca **Done**… e poi **entra!** 🐉🔥

### ♻️ E quando aggiorniamo il modpack?
**Non devi fare assolutamente nulla.** Chiudi il gioco e riaprilo normalmente: Packwiz controlla se ci sono novità e aggiorna tutto da solo prima che si apra Minecraft. Zero sbatti!

---

## ⌨️ Mappatura Tasti (Tastiera Italiana)

> [!TIP]
> Il file `options.txt` viene distribuito con `preserve = true`: chi entra **per la prima volta** ha già tutti i tasti sistemati, mentre chi gioca già mantiene le proprie personalizzazioni. Inoltre **`Default Options`** (`config/defaultoptions/keybindings.txt`) applica automaticamente eventuali nuovi tasti predefiniti anche ai client già esistenti senza toccare le personalizzazioni personali. Usa questa tabella per consultare i tasti o riallinearti se vuoi!

- **Comandi base Survival (`WASD`, `Spazio`, `Shift`, `Ctrl`, `E`, `Q`, `F`, `1–9`, `Tab`, `Esc`):** invariati.
- **Tasti Creativa (`C` / `X`) ed effetti armature ProjectE rimosse:** scollegati (`Nessuno`).
- **Assistente vocale (Narratore `Ctrl+B`):** scorciatoia scollegata in modo permanente (`RebindNarrator` + `Default Options`), così **`Ctrl+B`** apre sempre e solo il *Nuovo Waypoint* di Xaero.
- **Regola rapida:** **`ALT`** = Zoom · **`CTRL + tasto`** = funzioni secondarie · **tasti periferici IT (`\`, `è`, `ò`, `à`, `ù`)** = menu ed estetica.

| Azione | Mod | Tasto | Note |
| :--- | :--- | :---: | :--- |
| **Zoom** | Just Zoom | **`ALT`** *(sinistro)* | Solo `ALT` |
| **Opzioni Zoom** | Just Zoom | **`\`** *(sotto Esc)* | Tasto periferico |
| **Menu Abilità Attive** | Relics | **`CTRL + R`** | Liberato da `ALT` |
| **Apri Zaino** | Sophisticated Backpacks | **`B`** | Principale |
| **Nuovo Waypoint** | Xaero's Minimap | **`CTRL + B`** | Combo secondaria |
| **Abilità Secondaria Drago** | Book of Dragons | **`C`** | In volo/combattimento |
| **Interazione Inventario Zaino** | Sophisticated Backpacks | **`CTRL + C`** | Combo secondaria |
| **Funzione Extra (Pietra Filosofale)** | ProjectE | **`CTRL + E`** | Combo secondaria |
| **Apri Chunk Loader** | Chunk Loaders | **`è`** | Tasto periferico |
| **Apri Curios / Accessori** | Curios | **`G`** | Principale |
| **Inventario Drago** | Book of Dragons | **`CTRL + G`** | Funziona anche in sella |
| **Cambia Modalità (Pietra Filosofale)** | ProjectE | **`CTRL + M`** | Combo secondaria |
| **Ispeziona Spada / Oggetto** | Punchy | **`ò`** / **`à`** | Tasti periferici |
| **Apri Accessori Aether** | The Aether | **`I`** | Liberato |
| **Apri Schermata Accessori** | Accessories / Artifacts | **`CTRL + H`** | Liberato da `H` (Fullbright) |
| **Mostra/Nascondi HUD Inventario** | Inventory HUD+ | **`ù`** | Tasto periferico |
| **Apri Crafting da Curios** | Crafting on a Stick | **`V`** | Principale |
| **Raccogli Villager** | Easy Villagers | **`CTRL + V`** | Combo secondaria |
| **Carica (Pietra Filosofale)** | ProjectE | **`CTRL + F`** | Combo secondaria |
| **Attiva Invisibilità** | The Aether | **`CTRL + I`** | Combo secondaria |
| **Target Lock Drago** | Book of Dragons | **`Z`** | Liberato dallo Zoom |
| **Ingrandisci Minimappa** | Xaero's Minimap | **`CTRL + Z`** | Combo secondaria |
| **Spara Proiettile (*Archangel's Smite*)** | ProjectE | **`R`** | Nessun conflitto con `dismount`/JEI |

---

## 🧭 Comandi Utili sul Server (Home, Teletrasporto e Clan)

Tutti questi comandi sono **lato server**: non devi installare nulla di extra!

| Categoria | Comando | Funzione |
| :--- | :--- | :--- |
| **Home & Spawn** | `/sethome [nome]` · `/home [nome]` · `/homes` · `/delhome [nome]` | Salva e raggiungi fino a **5 home personali** |
| **Home & Spawn** | `/spawn` · `/back` | Torna allo spawn del server o alla posizione precedente |
| **Coordinate** | `/tppos <x> <y> <z>` | Teletrasporto diretto alle coordinate indicate |
| **Richiesta TP** | `/tpa <giocatore>` · `/tpahere <giocatore>` | Chiedi di teletrasportarti da qualcuno (o farlo venire da te) |
| **Richiesta TP** | `/tpaccept` · `/tpdeny` · `/tpacancel` | Accetta, rifiuta o annulla una richiesta di teletrasporto |
| **Clan** | `/faction create <nome>` · `/faction color <colore>` | Crea il tuo clan e scegli il colore visibile in **chat, TAB e sopra la testa** |
| **Clan** | `/faction invite <giocatore>` · `/faction accept` | Invita giocatori o accetta un invito |
| **Clan** | `/faction ac <msg>` · `/faction info` · `/faction list` | Chat privata di clan, info ed elenco dei clan |

---

## 🩺 Pronto Soccorso Draghi (FAQ)

Clicca su una domanda per aprire la soluzione:

<details>
<summary><b>❌ Il gioco non parte / errore strano su Java</b></summary>
<br>
Torna al <b>Passo 3</b> e assicurati che sia selezionato <b>Java 21</b> (non 8, 17 o 25). Se non compare cliccando <b>Rileva</b>, premi <b>Apri Downloader Java</b> oppure scaricalo da <a href="https://adoptium.net/temurin/releases/?version=21">adoptium.net</a>.
</details>

<details>
<summary><b>🧩 Errore "Unable to access jarfile packwiz-installer-bootstrap.jar"</b></summary>
<br>
Il file non è nella cartella giusta o ha cambiato nome. Nella finestra principale di Prism fai <b>tasto destro sull'istanza → Apri cartella → <code>minecraft</code></b> e controlla che il file sia proprio lì dentro e si chiami esattamente <code>packwiz-installer-bootstrap.jar</code> (niente <code>(1)</code> o <code>.zip</code> in fondo!).
</details>

<details>
<summary><b>🔌 "Failed to connect" / "Connection timed out"</b></summary>
<br>
Controlla questi 4 classici:
<ol>
<li><b>Tailscale</b> è acceso e su <code>Connected</code>?</li>
<li>Hai accettato il link di invito dell'admin?</li>
<li>Il server dell'admin è effettivamente acceso in questo momento?</li>
<li>L'indirizzo finisce con <code>:25565</code>?</li>
</ol>
</details>

<details>
<summary><b>🐢 Il gioco va a scatti / pochi FPS</b></summary>
<br>
Nel pacchetto hai già <b>Sodium</b> e <b>Iris</b>. Se gli shader sono attivi e la tua scheda video chiede pietà, premi <b><code>K</code></b> in gioco per spegnerli al volo (oppure <i>Options → Video Settings → Shader Packs</i>).
</details>

<details>
<summary><b>🎭 Non vedo la mia skin / voglio cambiarla</b></summary>
<br>
C'è <b>SkinRestorer</b>! Ti basta scrivere in chat: <code>/skin set &lt;nome_giocatore&gt;</code> per indossare la skin che vuoi, anche con account non-premium.
</details>

<details>
<summary><b>🛠️ Posso aggiungere o togliere mod a mano nella cartella <code>mods/</code>?</b></summary>
<br>
<b>Meglio di no!</b> Packwiz riallinea automaticamente tutto al lancio successivo per tenere tutti uguali al server. Se vuoi proporre una mod nuova, scrivilo all'admin!
</details>

---

<div align="center">

*Buon viaggio tra i draghi!* 🐲🔥  
*Se ti blocchi a un passaggio qualsiasi, manda uno screenshot all'admin — ci si aiuta sempre!*

</div>

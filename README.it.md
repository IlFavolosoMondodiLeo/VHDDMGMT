[🇬🇧 English](README.md) | [🇮🇹 Italiano](README.it.md)

# VHDDMGMT

### Crea e gestisci unità virtuali in Windows

**Trasforma qualsiasi cartella in un'unità. Semplifica l'accesso ai tuoi file, organizza i tuoi progetti e rendi le tue directory più accessibili.**

VHDDMGMT è una leggera utility per Windows, sviluppata in Batch, progettata per creare, gestire e rimuovere unità virtuali utilizzando i comandi integrati in Windows.

Il programma mette a disposizione un'interfaccia intuitiva basata su menu per utilizzare il comando `SUBST`, rendendo la gestione delle unità virtuali accessibile senza dover ricordare la sintassi dei comandi.

<p align="center">
  <img src="https://ilfavolosomondodileo.wordpress.com/wp-content/uploads/2025/07/screenshot-2025-07-11-135713.png?w=1024" alt="Menu principale di VHDDMGMT" width="100%">
</p>

---

## Indice

- [Panoramica](#panoramica)
- [Come funziona](#come-funziona)
- [Funzionalità](#funzionalità)
- [Download](#download)
- [Requisiti di sistema](#requisiti-di-sistema)
- [Primi passi](#primi-passi)
- [Creazione di un'unità virtuale](#creazione-di-ununità-virtuale)
- [Gestione delle unità virtuali](#gestione-delle-unità-virtuali)
  - [Rimuovere un'unità virtuale](#rimuovere-ununità-virtuale)
  - [Elencare le unità virtuali esistenti](#elencare-le-unità-virtuali-esistenti)
  - [Rimuovere tutte le unità virtuali](#rimuovere-tutte-le-unità-virtuali)
  - [Gestire le voci di avvio automatico](#gestire-le-voci-di-avvio-automatico)
  - [Informazioni su VHDDMGMT](#informazioni-su-vhddmgmt)
  - [Uscire dall'applicazione](#uscire-dallapplicazione)
- [Comprendere le unità virtuali](#comprendere-le-unità-virtuali)
- [Applicazioni pratiche](#applicazioni-pratiche)
- [Utilizzare VHDDMGMT con DOSBox](#utilizzare-vhddmgmt-con-dosbox)
- [Note importanti e limitazioni](#note-importanti-e-limitazioni)
- [Risoluzione dei problemi](#risoluzione-dei-problemi)
- [Informazioni tecniche](#informazioni-tecniche)
- [Licenza](#licenza)
- [Crediti](#crediti)

---

## Panoramica

Un'unità virtuale è un metodo pratico per accedere a una cartella attraverso una lettera di unità.

Immagina, ad esempio, di lavorare frequentemente con una directory situata in:

```text
C:\Users\YourName\Documents\Projects\MyApplication
```

Invece di dover navigare attraverso numerose directory ogni volta, puoi assegnare a quella cartella una lettera di unità virtuale:

```text
P:\
```

Da quel momento potrai accedere direttamente alla cartella attraverso `P:`, utilizzando Esplora file, il Prompt dei comandi o le applicazioni compatibili.

L'unità virtuale si comporta come un'unità dal punto di vista dell'utente, mentre i file continuano a essere archiviati nella cartella originale.

VHDDMGMT automatizza questa procedura e mette a disposizione ulteriori funzionalità di gestione, tra cui la ricreazione automatica delle unità virtuali all'avvio di Windows.

## Come funziona

VHDDMGMT si basa sul comando Windows `SUBST`.

Questo comando associa una lettera di unità a un percorso di directory.

Ad esempio:

```bat
SUBST P: "C:\Users\YourName\Documents\Projects\MyApplication"
```

Windows renderà quindi accessibile la cartella specificata attraverso l'unità `P:`.

Per rimuovere l'unità virtuale:

```bat
SUBST P: /D
```

Per visualizzare le unità virtuali attualmente create attraverso `SUBST`:

```bat
SUBST
```

VHDDMGMT racchiude questi comandi in un'applicazione Batch dotata di un menu, consentendo di eseguire le operazioni senza dover digitare manualmente i comandi.

**Importante:** VHDDMGMT non crea un disco fisico, un file VHD, una partizione separata o spazio di archiviazione aggiuntivo. Crea un'associazione tra una lettera di unità e una cartella esistente. Lo spazio effettivo continua a trovarsi sull'unità fisica che contiene quella cartella.

---

## Funzionalità

| Funzionalità | Descrizione |
|---|---|
| Creazione di unità virtuali | Assegna una lettera di unità a una cartella. |
| Cartelle locali | Crea unità virtuali che puntano a cartelle presenti sul disco locale. |
| Cartelle di rete | Consente di specificare il percorso di una cartella di rete come destinazione. |
| Avvio automatico | Ricrea le unità virtuali selezionate all'avvio di Windows. |
| Rimozione delle unità virtuali | Rimuove un'unità virtuale esistente. |
| Elenco delle unità virtuali | Visualizza le associazioni rilevate attraverso `SUBST`. |
| Rimozione di tutte le unità virtuali | Rimuove le unità virtuali rilevate e le relative voci di avvio automatico. |
| Gestione delle voci di avvio | Apre la cartella Esecuzione automatica di Windows per gestire manualmente gli script. |
| Selezione della lettera di unità | Utilizza TAB per selezionare una lettera di unità disponibile. |
| Completamento automatico dei percorsi | Utilizza TAB per scorrere le cartelle locali corrispondenti al percorso inserito. |
| Applicazione autonoma | Non richiede una procedura di installazione tradizionale. |

---

## Download

<p align="center">
  <a href="https://github.com/IlFavolosoMondodiLeo/VHDDMGMT">
    <img src="https://img.shields.io/badge/GitHub-Scarica%20VHDDMGMT-181717?style=for-the-badge&logo=github" alt="Scarica VHDDMGMT da GitHub">
  </a>
</p>

**Repository del progetto:**  
https://github.com/IlFavolosoMondodiLeo/VHDDMGMT

Per scaricare il progetto:

1. Apri il repository GitHub.
2. Seleziona **Code**.
3. Scegli **Download ZIP**.
4. Estrai l'archivio scaricato.
5. Individua il file `VHDDMGMT.BAT`.

In alternativa, puoi clonare il repository:

```bash
git clone https://github.com/IlFavolosoMondodiLeo/VHDDMGMT.git
```

L'applicazione viene distribuita sotto forma di script Windows Batch.

### Informazioni sul pacchetto originale

| Proprietà | Valore |
|---|---|
| Applicazione | VHDDMGMT |
| Versione | 1.0 |
| Lingua | Inglese |
| File principale | `VHDDMGMT.BAT` |
| Archivio originale | `VHDDMGMT.zip` |
| Dimensione archivio originale | 2.297 byte |
| MD5 | `7df98be132dbbd641b073ce3ec3d9699` |

Il valore MD5 si riferisce all'archivio ZIP originale descritto nella documentazione del progetto.

---

## Requisiti di sistema

VHDDMGMT è progettato per Microsoft Windows.

| Requisito | Dettagli |
|---|---|
| Sistema operativo | Microsoft Windows |
| Interprete dei comandi | Prompt dei comandi di Windows (`cmd.exe`) |
| Dipendenza principale | `C:\Windows\System32\subst.exe` |
| Tipo di applicazione | Windows Batch |
| Installazione | Non richiesta |

L'applicazione utilizza comandi e utilità già inclusi in Windows.

Per il funzionamento di base non è necessario installare software di terze parti.

---

## Primi passi

### 1. Estrai l'applicazione

Estrai l'archivio scaricato in una directory a tua scelta.

Ad esempio:

```text
C:\VHDDMGMT\
```

### 2. Avvia l'applicazione

Fai doppio click sul file:

```text
VHDDMGMT.BAT
```

Verrà visualizzato il menu principale.

### 3. Naviga nel menu

VHDDMGMT mette a disposizione sette opzioni:

| Opzione | Funzione |
|---|---|
| `1` | Crea una nuova unità virtuale |
| `2` | Rimuove un'unità virtuale esistente |
| `3` | Visualizza le unità virtuali esistenti |
| `4` | Rimuove tutte le unità virtuali |
| `5` | Apre la cartella Esecuzione automatica di Windows |
| `6` | Visualizza le informazioni sull'applicazione |
| `7` | Esce dall'applicazione |

Inserisci il numero dell'opzione desiderata e premi `INVIO`.

### Utilizzo del tasto TAB

Il tasto `TAB` è particolarmente utile durante l'inserimento dei valori.

A seconda del campo di input corrente, consente di scorrere le opzioni disponibili oppure i percorsi delle cartelle corrispondenti.

Ad esempio, se esistono le seguenti directory:

```text
C:\TEMP
C:\TEST
```

Inserisci:

```text
C:\TE
```

Premi `TAB` per scorrere le directory corrispondenti.

Premi `INVIO` per confermare il valore selezionato.

Il tasto TAB può essere utilizzato anche per selezionare le lettere di unità disponibili e le opzioni di avvio automatico.

---

## Creazione di un'unità virtuale

<sup>Opzione del menu: 1</sup>

Questa funzione consente di associare una lettera di unità a una cartella locale o di rete.

### Passaggio 1 — Seleziona l'opzione di creazione

Dal menu principale, inserisci:

```text
1
```

### Passaggio 2 — Specifica la cartella di destinazione

VHDDMGMT ti chiederà di inserire il percorso della cartella.

Ad esempio:

```text
C:\TEST
```

Puoi anche specificare una cartella di rete:

```text
\\SERVER\SOFTWARE
```

L'applicazione può creare la directory specificata qualora non esista già. Per le destinazioni di rete, questo dipende dai permessi disponibili per l'utente corrente e dalla possibilità di accedere alla risorsa remota.

Utilizza il tasto TAB per completare automaticamente i percorsi delle cartelle locali.

<details>
<summary>Esempio: inserimento di una cartella locale</summary>

<p align="center">
  <img src="https://ilfavolosomondodileo.wordpress.com/wp-content/uploads/2025/07/screenshot-2025-07-11-151654.png?w=1024" alt="Esempio di creazione di un'unità virtuale con VHDDMGMT" width="100%">
</p>

L'esempio utilizza:

```text
FOLDER     C:\TEST
```

</details>

### Passaggio 3 — Scegli una lettera di unità

L'applicazione ti chiederà di specificare la lettera da assegnare all'unità virtuale.

Ad esempio:

```text
L
```

Utilizza `TAB` per scorrere le lettere di unità disponibili.

VHDDMGMT verifica quali lettere sono già utilizzate ed esclude quelle associate a unità esistenti e connessioni di rete.

Scegli la lettera desiderata e premi `INVIO`.

### Passaggio 4 — Configura l'avvio automatico

L'ultimo parametro determina se l'unità virtuale dovrà essere ricreata automaticamente all'avvio di Windows.

Puoi scegliere:

| Valore | Comportamento |
|---|---|
| `YES` | Ricrea automaticamente l'unità virtuale all'avvio di Windows. |
| `NO` | Crea l'unità virtuale esclusivamente per la sessione corrente. |

Utilizza `TAB` per alternare le opzioni disponibili.

### Passaggio 5 — Conferma l'operazione

Premi `INVIO` per confermare la configurazione.

VHDDMGMT creerà l'unità virtuale e la aprirà automaticamente in Esplora file.

<details>
<summary>Esempio: configurazione di un'unità virtuale</summary>

<p align="center">
  <img src="https://ilfavolosomondodileo.wordpress.com/wp-content/uploads/2025/07/screenshot-2025-07-11-151654.png?w=1024" alt="Configurazione della creazione di un'unità virtuale con VHDDMGMT" width="100%">
</p>

Esempio di configurazione:

```text
FOLDER     C:\TEST
DRIVE      L
STARTUP    YES
```

L'unità virtuale risultante sarà:

```text
L:\
```

e punterà a:

```text
C:\TEST
```

</details>

### Cosa succede quando selezioni YES?

Quando viene abilitato l'avvio automatico, VHDDMGMT crea un file Batch per la lettera di unità selezionata.

Ad esempio:

```text
VHDDMGMT - L.BAT
```

Il file viene collocato nella cartella Esecuzione automatica dell'utente corrente di Windows:

```text
%APPDATA%\Microsoft\Windows\Start Menu\Programs\Startup
```

Windows eseguirà questo script al successivo accesso dell'utente, ricreando l'unità virtuale se non è già presente.

Se selezioni `NO`, non verrà creato alcuno script di avvio automatico.

**La creazione di un'unità virtuale non sposta né copia i file.** L'unità virtuale fornisce semplicemente un metodo alternativo per accedere alla cartella originale.

---

## Gestione delle unità virtuali

VHDDMGMT include diverse funzioni per gestire le unità virtuali esistenti.

### Rimuovere un'unità virtuale

<sup>Opzione del menu: 2</sup>

Questa funzione rimuove un'unità virtuale creata in precedenza.

1. Seleziona l'opzione `2`.
2. Utilizza `TAB` per scegliere la lettera dell'unità.
3. Premi `INVIO` per confermare.

VHDDMGMT rimuoverà l'associazione dell'unità selezionata.

Se l'unità era stata configurata per l'avvio automatico, verrà eliminato anche il relativo file Batch dalla cartella Esecuzione automatica.

<p align="center">
  <img src="https://ilfavolosomondodileo.wordpress.com/wp-content/uploads/2025/07/screenshot-2025-07-11-164258.png?w=1024" alt="Rimozione di un'unità virtuale con VHDDMGMT" width="100%">
</p>

Al termine dell'operazione verrà visualizzato il messaggio:

```text
VIRTUAL HARD DISK DRIVE SUCCESSFULLY REMOVED
```

La rimozione di un'unità virtuale non elimina la cartella originale né il suo contenuto.

### Elencare le unità virtuali esistenti

<sup>Opzione del menu: 3</sup>

Questa funzione visualizza le unità virtuali rilevate attraverso il comando Windows `SUBST`.

Seleziona l'opzione:

```text
3
```

Ad esempio, se l'unità `L:` punta a `C:\TEST`, il risultato sarà simile al seguente:

```text
L:\: => C:\TEST
```

<p align="center">
  <img src="https://ilfavolosomondodileo.wordpress.com/wp-content/uploads/2025/07/screenshot-2025-07-11-164339.png?w=1024" alt="Elenco delle unità virtuali rilevate da VHDDMGMT" width="100%">
</p>

Se non vengono rilevate unità virtuali, l'applicazione visualizzerà:

```text
NO VIRTUAL HARD DISK DRIVE DETECTED
```

VHDDMGMT può gestire anche unità virtuali create da altre applicazioni, purché siano state create utilizzando `SUBST`.

### Rimuovere tutte le unità virtuali

<sup>Opzione del menu: 4</sup>

Questa funzione consente di rimuovere tutte le unità virtuali rilevate dall'applicazione con una singola operazione.

È particolarmente utile quando desideri eliminare più associazioni senza doverle rimuovere individualmente.

Seleziona l'opzione:

```text
4
```

VHDDMGMT provvederà a:

- Rimuovere le associazioni delle unità virtuali rilevate.
- Eliminare gli script di avvio automatico associati.
- Impedire che tali script ricreino le associazioni rimosse.

<p align="center">
  <img src="https://ilfavolosomondodileo.wordpress.com/wp-content/uploads/2025/07/screenshot-2025-07-30-100719.png?w=1024" alt="Rimozione di tutte le unità virtuali con VHDDMGMT" width="100%">
</p>

L'applicazione visualizzerà un messaggio per ogni voce di avvio automatico rimossa.

Al termine dell'operazione verrà visualizzato:

```text
ANY PREVIOUSLY CREATED VIRTUAL HARD DISK DRIVES HAVE BEEN DELETED
```

**Importante:** questa operazione è progettata per ripulire le unità virtuali rilevate dall'applicazione, non soltanto una singola associazione selezionata. Prima di utilizzarla, verifica le associazioni `SUBST` esistenti.

### Gestire le voci di avvio automatico

<sup>Opzione del menu: 5</sup>

VHDDMGMT consente di aprire la cartella Esecuzione automatica di Windows per gestire manualmente gli script di avvio delle unità virtuali.

Seleziona l'opzione:

```text
5
```

Verrà aperta la seguente cartella:

```text
%APPDATA%\Microsoft\Windows\Start Menu\Programs\Startup
```

Ogni unità virtuale configurata per essere ricreata automaticamente dispone di un proprio file Batch.

Ad esempio:

| Unità virtuale | File di avvio |
|---|---|
| `L:` | `VHDDMGMT - L.BAT` |
| `Z:` | `VHDDMGMT - Z.BAT` |

Per impedire che una specifica unità virtuale venga ricreata automaticamente, elimina il relativo file Batch dalla cartella Esecuzione automatica.

Questa operazione non rimuove un'unità virtuale attualmente attiva. Elimina soltanto la relativa configurazione di avvio automatico.

Se lo script di avvio viene eseguito manualmente quando l'unità virtuale esiste già, segnalerà che la lettera di unità è già in uso.

### Informazioni su VHDDMGMT

<sup>Opzione del menu: 6</sup>

Seleziona l'opzione:

```text
6
```

Questa funzione visualizza le informazioni sull'applicazione, tra cui il titolo, la versione, l'autore e il sito web.

<p align="center">
  <img src="https://ilfavolosomondodileo.wordpress.com/wp-content/uploads/2025/07/screenshot-2025-07-11-164433.png?w=1024" alt="Schermata informazioni su VHDDMGMT" width="100%">
</p>

### Uscire dall'applicazione

<sup>Opzione del menu: 7</sup>

Per chiudere VHDDMGMT, seleziona:

```text
7
```

Questo è il metodo consigliato per terminare l'applicazione.

VHDDMGMT crea directory temporanee durante l'esecuzione. La funzione di uscita esegue le operazioni di pulizia dell'applicazione e rimuove la maggior parte di queste directory temporanee.

Evita di chiudere direttamente la finestra del Prompt dei comandi oppure di terminare lo script utilizzando `CTRL+C` o `ALT+F4`.

---

## Comprendere le unità virtuali

È importante comprendere che cosa rappresenta realmente un'unità virtuale creata da VHDDMGMT.

Consideriamo il seguente esempio:

```text
Unità fisica: C:
Cartella:     C:\TEST
Unità virtuale: L:
```

La relazione è:

```text
L:\  ───────────────►  C:\TEST
```

L'unità virtuale rappresenta semplicemente un percorso alternativo per accedere alla stessa directory.

### Unità fisiche e unità virtuali

| Proprietà | Unità fisica | Unità virtuale VHDDMGMT |
|---|---|---|
| Dispositivo di archiviazione fisico | Sì | No |
| Capacità di archiviazione indipendente | Sì | No |
| Partizione propria | Possibile | No |
| File system indipendente | Sì | No |
| Lettera di unità | Sì | Sì |
| Accesso ai file | Diretto | Attraverso la cartella associata |
| Dati archiviati in modo indipendente | Sì | No |

L'unità virtuale eredita le informazioni sul volume mostrate da Windows dalla posizione di archiviazione sottostante.

Ad esempio, se `L:` punta a `C:\TEST`, lo spazio disponibile visualizzato per l'unità virtuale è collegato al volume fisico che contiene `C:\TEST`.

L'unità virtuale non riserva spazio di archiviazione aggiuntivo.

### SUBST e NET USE

Windows mette a disposizione diversi metodi per associare lettere di unità a determinate risorse.

Due comandi importanti sono:

- `SUBST`: associa una lettera di unità a un percorso di directory locale.
- `NET USE`: collega una lettera di unità a una risorsa di rete condivisa.

Sebbene entrambi possano rendere accessibile una posizione attraverso una lettera di unità, creano associazioni di tipo differente.

VHDDMGMT è basato principalmente su `SUBST`.

Un'unità creata attraverso `NET USE` non è dello stesso tipo di un'associazione `SUBST` e non può essere gestita come tale.

---

## Applicazioni pratiche

Le unità virtuali possono essere utili in diverse situazioni quotidiane.

### 1. Semplificare l'accesso alle cartelle annidate

Se lavori frequentemente con una directory nascosta all'interno di numerose sottocartelle, assegnarle una lettera di unità può semplificare notevolmente la navigazione.

Ad esempio:

```text
C:\Users\YourName\Documents\Development\Projects\MyApplication
```

può diventare:

```text
P:\
```

Questa soluzione è particolarmente comoda quando utilizzi applicazioni che richiedono un percorso breve e prevedibile.

### 2. Organizzare i progetti di sviluppo

Puoi assegnare una lettera di unità dedicata alla directory principale di un progetto software.

Ad esempio:

```text
P:\  →  C:\Development\MyProject
```

In questo modo avrai un percorso di accesso coerente per script, strumenti di sviluppo e operazioni da riga di comando.

### 3. Organizzare le destinazioni dei backup

Un'unità virtuale può fornire un percorso di destinazione più breve per software di backup o script.

Ad esempio:

```text
B:\  →  D:\Backups\Computer01
```

I file di backup continueranno comunque a essere archiviati nella directory originale.

### 4. Simulare un'unità CD/DVD

Puoi copiare il contenuto di un disco ottico all'interno di una cartella e associare quest'ultima alla lettera di unità `D:`.

Ad esempio:

```text
D:\  →  C:\VirtualDiscs\Game01
```

Windows renderà accessibile il contenuto della cartella attraverso l'unità `D:`.

Questa soluzione può essere utile con applicazioni che richiedono semplicemente l'accesso ai file attraverso una lettera di unità.

Tuttavia, un'unità `SUBST` non è una vera unità ottica e non emula l'hardware di un lettore CD/DVD né tutte le funzionalità dei supporti ottici. Alcune applicazioni potrebbero rilevare questa differenza.

### 5. Simulare un'unità floppy

Lo stesso concetto può essere applicato ai vecchi programmi progettati per utilizzare i floppy disk.

Associando una cartella alla lettera `A:` o `B:`, puoi rendere il suo contenuto accessibile attraverso una tradizionale lettera di unità floppy.

Ad esempio:

```text
A:\  →  C:\VirtualFloppy
```

Questa soluzione può essere utile con alcune applicazioni legacy e ambienti MS-DOS, anche se i programmi che richiedono hardware floppy reale o accesso a basso livello al disco necessitano di software di emulazione dedicato.

### 6. Lavorare con software e videogiochi legacy

Alcuni vecchi programmi e videogiochi richiedono che determinati file siano disponibili attraverso specifiche lettere di unità.

VHDDMGMT può aiutarti a ricreare questi percorsi senza dover riprodurre la struttura originale delle directory.

Questa funzionalità è particolarmente interessante quando si lavora con vecchie applicazioni e videogiochi MS-DOS.

---

## Utilizzare VHDDMGMT con DOSBox

VHDDMGMT crea unità virtuali visibili a Windows.

DOSBox, tuttavia, gestisce autonomamente le proprie associazioni di unità. Un'unità creata attraverso `SUBST` non viene automaticamente registrata come unità DOSBox.

Puoi consentire a DOSBox di accedere alla stessa cartella montando l'unità virtuale all'interno di DOSBox.

### Scenario di esempio

Supponiamo di aver creato la seguente unità virtuale utilizzando VHDDMGMT:

```text
A:\  →  C:\TEST
```

Avvia DOSBox e inserisci:

```text
MOUNT A A:\
```

DOSBox assocerà quindi la propria unità `A:` al percorso Windows `A:\`.

La relazione risultante sarà:

```text
DOSBox A:
    |
    v
Windows A:
    |
    v
C:\TEST
```

Ora potrai accedere ai file contenuti in `C:\TEST` direttamente da DOSBox.

### Visualizzare le unità montate

Inserisci:

```text
MOUNT
```

DOSBox visualizzerà le unità attualmente montate.

### Accedere all'unità virtuale

Inserisci:

```text
A:
```

Per visualizzarne il contenuto:

```text
DIR
```

In alternativa:

```text
DIR A:\
```

### Avviare un'applicazione

Se la cartella contiene un eseguibile chiamato `FIRE.EXE`, puoi avviarlo inserendo:

```text
FIRE.EXE
```

Questo metodo consente di utilizzare la stessa directory sia attraverso Windows sia attraverso DOSBox.

### Considerazioni importanti su DOSBox

DOSBox non rileva automaticamente le unità `SUBST` create da altre applicazioni Windows.

Devi montare esplicitamente l'unità desiderata all'interno di DOSBox.

Inoltre, se aggiungi file alla directory di destinazione dopo averla montata, la sessione DOSBox potrebbe non riflettere immediatamente il contenuto atteso in tutte le situazioni. Se i file non risultano visibili, chiudi e riavvia DOSBox ed esegui nuovamente il montaggio dell'unità.

---

## Note importanti e limitazioni

### Le unità virtuali non sono dischi fisici

VHDDMGMT non crea file VHD, VHDX, ISO o immagini disco.

Crea esclusivamente associazioni tra lettere di unità e cartelle.

### Nessuna capacità di archiviazione indipendente

Un'unità virtuale non dispone di una propria capacità di archiviazione. Utilizza lo spazio disponibile sul volume fisico che contiene la cartella di destinazione.

### La rimozione di un'unità virtuale non elimina i file

La rimozione di un'associazione elimina soltanto il collegamento tra la lettera di unità e la cartella.

La directory originale e il suo contenuto rimangono intatti.

### Le lettere di unità già utilizzate non possono essere riutilizzate

Una lettera di unità già assegnata a un disco fisico, a un dispositivo rimovibile o a un'associazione di rete non può essere selezionata come lettera disponibile.

### Le unità virtuali dipendono dalla sessione

Un'unità virtuale creata senza configurare l'avvio automatico sarà disponibile soltanto per la sessione corrente.

Per ricrearla dopo un nuovo accesso a Windows, abilita l'opzione di avvio automatico durante la creazione.

### Configurazione dell'avvio automatico

La ricreazione automatica viene implementata attraverso singoli file Batch collocati nella cartella Esecuzione automatica dell'utente corrente.

Questi script vengono eseguiti quando l'utente effettua l'accesso a Windows.

### Modifica delle unità virtuali

VHDDMGMT non include una funzione dedicata alla modifica di un'unità virtuale esistente.

Se desideri modificare la cartella di destinazione, la lettera di unità o il comportamento di avvio automatico:

1. Rimuovi l'unità virtuale esistente.
2. Creala nuovamente utilizzando le impostazioni desiderate.

### Cartelle di rete

VHDDMGMT accetta percorsi di cartelle di rete, ma l'accesso effettivo dipende dalla disponibilità della rete e dai permessi dell'utente corrente.

Le associazioni di unità di rete create attraverso `NET USE` sono differenti da quelle `SUBST` e non devono essere considerate intercambiabili.

### Chiusura dell'applicazione

Utilizza sempre l'opzione `7` del menu per uscire correttamente da VHDDMGMT.

---

## Risoluzione dei problemi

### La lettera di unità selezionata non è disponibile

**Possibile causa:** la lettera di unità è già assegnata a un altro dispositivo o a un'altra associazione.

**Soluzione:** seleziona un'altra lettera disponibile utilizzando `TAB`.

### L'unità virtuale non è visibile dopo il riavvio di Windows

**Possibile causa:** l'avvio automatico non è stato abilitato.

**Soluzione:** ricrea l'unità virtuale e seleziona:

```text
YES
```

quando ti viene chiesto se desideri ricrearla automaticamente all'avvio.

In alternativa, verifica che il relativo file Batch sia presente nella cartella Esecuzione automatica di Windows.

### L'unità virtuale non viene creata

**Possibili cause:**

- La lettera di unità selezionata è già utilizzata.
- La cartella di destinazione non è accessibile.
- La risorsa di rete non è disponibile.
- L'utente corrente non dispone dei permessi necessari.

**Soluzione:** verifica il percorso della cartella, la disponibilità della lettera di unità e i permessi di accesso.

### L'unità virtuale non è visibile in DOSBox

**Possibile causa:** DOSBox non riconosce automaticamente le associazioni Windows `SUBST`.

**Soluzione:** monta esplicitamente l'unità virtuale:

```text
MOUNT A A:\
```

Sostituisci `A:` con la lettera dell'unità che hai effettivamente creato.

### Non è possibile modificare l'unità virtuale

**Possibile causa:** VHDDMGMT non dispone di una funzione di modifica.

**Soluzione:** rimuovi l'associazione esistente e crea una nuova unità virtuale con la configurazione desiderata.

### Le directory temporanee rimangono dopo la chiusura dell'applicazione

**Possibile causa:** VHDDMGMT è stato terminato senza utilizzare la funzione di uscita integrata.

**Soluzione:** riavvia l'applicazione e utilizza l'opzione `7` per eseguire la normale procedura di pulizia.

---

## Informazioni tecniche

### Architettura dell'applicazione

VHDDMGMT è un'applicazione Windows Batch basata su utilità native di Windows eseguibili da riga di comando.

La sua dipendenza principale è:

```text
C:\Windows\System32\subst.exe
```

Durante l'esecuzione, l'applicazione utilizza alcune directory temporanee:

| Directory | Funzione |
|---|---|
| `COMMAND` | Contiene i file utilizzati per gestire le selezioni del menu. |
| `DRIVE` | Supporta la selezione delle lettere di unità disponibili. |
| `STARTUP` | Supporta la selezione delle opzioni di avvio automatico. |
| `TEMP` | Contiene temporaneamente gli script Batch di avvio prima della loro installazione. |
| `VHDD` | Tiene traccia delle unità virtuali gestite dall'applicazione. |

La maggior parte delle directory temporanee viene rimossa quando l'applicazione viene terminata utilizzando l'opzione `7`.

### Esempio di script di avvio

Quando viene abilitato l'avvio automatico per l'unità `L:`, VHDDMGMT genera un file Batch simile al seguente:

```bat
@ECHO OFF

TITLE VHDDMGMT L

COLOR 0A

CLS

SET DRIVE=L

IF NOT EXIST L: ( SUBST L: "C:\TEST" && GOTO EXIT ) ELSE GOTO ERROR

:ERROR

ECHO ERROR

ECHO.

ECHO DRIVE L ALREADY EXIST

PAUSE > NUL

:EXIT

EXIT
```

Questo script verifica se la lettera di unità è già presente prima di tentare di creare l'associazione.

Se la lettera è già in uso, lo script segnala un errore invece di tentare di sovrascriverla.

---

## Licenza

VHDDMGMT © 2025 di Leonardo Pumo è distribuito con licenza **Creative Commons Attribuzione - Non commerciale - Condividi allo stesso modo 4.0 Internazionale (CC BY-NC-SA 4.0)**.

È consentito condividere e adattare il materiale nel rispetto dei termini di questa licenza, a condizione di attribuire correttamente la paternità dell'opera, di non utilizzarla a fini commerciali e di distribuire le eventuali opere derivate con la stessa licenza.

Testo completo della licenza:

https://creativecommons.org/licenses/by-nc-sa/4.0/

---

## Crediti

**Autore:** Leonardo Pumo  
**Progetto:** Il Favoloso Mondo di Leo  
**Versione:** 1.0  
**Lingua:** Italiano

- [Repository GitHub](https://github.com/IlFavolosoMondodiLeo/VHDDMGMT)
- [Articolo e guida originali](https://ilfavolosomondodileo.wordpress.com/2025/08/02/come-creare-un-unita-virtuale-con-vhddmgmt/)

---

<p align="center">
  <strong>VHDDMGMT</strong><br>
  <em>Assegna una lettera di unità alle tue cartelle.</em>
</p>

# Ricerca programmi - Analisi del file system con PowerShell [![<- Indietro](https://img.shields.io/badge/Indietro-555555?style=forthebadge&logo=github&logoColor=white)](../ServiceDesk/IT_POWERSHELL.md)

## Descrizione

Questo script permette ai tecnici di cercare programmi, file e cartelle all'interno di un disco Windows selezionato.

Utilizza PowerShell attraverso il Prompt dei comandi (CMD) per eseguire una ricerca ricorsiva all'interno del disco scelto.

Lo script richiede all'utente di inserire:

- La lettera del disco in cui effettuare la ricerca.
- Il nome del programma o del file da cercare.
- Un nome parziale per individuare file e cartelle corrispondenti.

Può essere utile durante il troubleshooting di installazioni software, per individuare file eseguibili, identificare le cartelle delle applicazioni o cercare file di cui non si conosce il percorso.

## Script

```bat
@echo off

title Ricerca programma

powershell.exe -NoExit -NoProfile -ExecutionPolicy Bypass -Command "$disco = Read-Host 'Inserisci la lettera del disco (es. C, D, E)'; $disco = $disco.Trim().TrimEnd(':') + ':\'; if (-not (Test-Path $disco)) { Write-Host ('ERRORE: Il disco ' + $disco + ' non esiste') -ForegroundColor Red; return }; $nome = Read-Host 'Inserisci il nome del programma da cercare'; Write-Host ''; Write-Host ('Ricerca di *' + $nome + '* in ' + $disco + ' ...') -ForegroundColor Cyan; Write-Host ''; Get-ChildItem $disco -Recurse -ErrorAction SilentlyContinue | Where-Object { $_.Name -like ('*' + $nome + '*') } | Select-Object -ExpandProperty FullName"
```

## Spiegazione dei comandi

### 1. Avvio di PowerShell tramite CMD

```cmd
powershell.exe -NoExit -NoProfile -ExecutionPolicy Bypass -Command
```

Questo comando avvia Windows PowerShell direttamente dal Prompt dei comandi ed esegue le istruzioni specificate.

**Parametri:**

- `powershell.exe`: avvia Windows PowerShell.
- `-NoExit`: mantiene aperta la sessione PowerShell dopo il completamento del comando.
- `-NoProfile`: impedisce il caricamento dei profili PowerShell.
- `-ExecutionPolicy Bypass`: richiede di non applicare le restrizioni della Execution Policy al processo PowerShell corrente.
- `-Command`: esegue le istruzioni PowerShell specificate nella riga di comando.

**Scopo:**

Eseguire una ricerca tramite PowerShell utilizzando CMD, senza dover aprire manualmente una console PowerShell.

**Importante:**

Il parametro `-ExecutionPolicy Bypass` dovrebbe essere utilizzato esclusivamente quando consentito dalle policy di sicurezza aziendali.

Non permette di aggirare tutte le restrizioni di Windows, come AppLocker o Windows Defender Application Control (WDAC).

Per questo script, che esegue direttamente dei comandi senza caricare un file PowerShell, questo parametro generalmente non è necessario.

### 2. Read-Host - Selezione del disco

```powershell
$disco = Read-Host 'Inserisci la lettera del disco (es. C, D, E)'
```

`Read-Host` è un cmdlet PowerShell utilizzato per richiedere informazioni all'utente.

Il valore inserito viene memorizzato nella variabile `$disco`.

**Scopo:**

Permettere al tecnico di selezionare il disco sul quale effettuare la ricerca.

**Esempi:**

```text
C
D
E
```

### 3. Trim e TrimEnd - Formattazione del percorso

```powershell
$disco = $disco.Trim().TrimEnd(':') + ':\'
```

Questa istruzione formatta la lettera del disco inserita dall'utente, trasformandola in un percorso Windows.

**Metodi:**

- `Trim()`: rimuove eventuali spazi iniziali e finali.
- `TrimEnd(':')`: rimuove eventuali due punti presenti alla fine della stringa.
- `+ ':\'`: aggiunge i caratteri necessari per ottenere il percorso principale del disco.

**Esempio:**

Input dell'utente:

```text
C:
```

Risultato:

```text
C:\
```

**Scopo:**

Normalizzare il valore inserito dall'utente prima di avviare la ricerca.

### 4. Test-Path - Verifica dell'esistenza del disco

```powershell
if (-not (Test-Path $disco)) {
    Write-Host ('ERRORE: Il disco ' + $disco + ' non esiste') -ForegroundColor Red
    return
}
```

`Test-Path` verifica se il percorso specificato esiste.

**Componenti:**

- `Test-Path`: controlla l'esistenza di un percorso.
- `-not`: inverte il risultato della condizione.
- `if`: esegue le istruzioni quando la condizione è vera.
- `Write-Host`: visualizza un messaggio nella console.
- `-ForegroundColor Red`: visualizza il messaggio in rosso.
- `return`: interrompe l'esecuzione del comando corrente.

**Scopo:**

Impedire l'avvio della ricerca quando il disco selezionato non esiste oppure non è disponibile.

### 5. Read-Host - Nome del programma

```powershell
$nome = Read-Host 'Inserisci il nome del programma da cercare'
```

Questa istruzione richiede all'utente il nome del programma, del file o della cartella da cercare.

Il valore inserito viene memorizzato nella variabile `$nome`.

**Esempi:**

```text
chrome
```

```text
outlook
```

```text
acrobat
```

**Scopo:**

Permettere ai tecnici di cercare file e cartelle utilizzando un nome completo o parziale.

### 6. Write-Host - Stato della ricerca

```powershell
Write-Host ''
Write-Host ('Ricerca di *' + $nome + '* in ' + $disco + ' ...') -ForegroundColor Cyan
Write-Host ''
```

`Write-Host` visualizza informazioni direttamente nella console PowerShell.

**Componenti:**

- `Write-Host ''`: inserisce una riga vuota.
- `$nome`: contiene il termine da cercare.
- `$disco`: contiene il disco selezionato.
- `-ForegroundColor Cyan`: visualizza il messaggio in azzurro.

**Scopo:**

Informare il tecnico sulla ricerca attualmente in esecuzione.

### 7. Get-ChildItem - Ricerca ricorsiva nel file system

```powershell
Get-ChildItem $disco -Recurse -ErrorAction SilentlyContinue
```

`Get-ChildItem` recupera file e cartelle presenti in un percorso specificato.

**Parametri:**

- `Get-ChildItem`: recupera file e directory.
- `$disco`: specifica il disco selezionato.
- `-Recurse`: esegue la ricerca anche nelle sottocartelle.
- `-ErrorAction SilentlyContinue`: nasconde gli errori non terminanti e continua l'esecuzione.

**Scopo:**

Cercare file e cartelle all'interno del disco selezionato e delle relative sottodirectory accessibili.

**Importante:**

Alcune directory potrebbero non essere accessibili a causa delle autorizzazioni.

Poiché gli errori vengono nascosti, le cartelle non accessibili potrebbero essere ignorate senza mostrare alcun messaggio.

### 8. Where-Object - Filtraggio dei risultati

```powershell
Where-Object { $_.Name -like ('*' + $nome + '*') }
```

`Where-Object` filtra gli oggetti restituiti da `Get-ChildItem`.

**Componenti:**

- `Where-Object`: filtra gli oggetti in base a una condizione.
- `$_`: rappresenta l'oggetto corrente nella pipeline.
- `.Name`: recupera il nome del file o della cartella.
- `-like`: confronta i valori utilizzando caratteri jolly.
- `*`: rappresenta zero o più caratteri.

**Esempio:**

Termine cercato:

```text
chrome
```

Possibili risultati:

```text
chrome.exe
GoogleChrome
chrome_proxy.exe
```

**Scopo:**

Individuare file e cartelle il cui nome contiene il termine specificato dall'utente.

### 9. Select-Object - Visualizzazione dei percorsi completi

```powershell
Select-Object -ExpandProperty FullName
```

`Select-Object` permette di selezionare proprietà specifiche degli oggetti recuperati.

**Parametri:**

- `Select-Object`: seleziona le proprietà degli oggetti.
- `-ExpandProperty FullName`: restituisce il percorso completo di ogni file o cartella corrispondente.

**Esempio di output:**

```text
C:\Program Files\Google\Chrome\Application\chrome.exe
C:\Users\User\AppData\Local\Google\Chrome
```

**Scopo:**

Visualizzare il percorso completo di ogni file o directory individuata.

### 10. Comandi Batch aggiuntivi

| Comando | Descrizione |
|---------|-------------|
| `@echo off` | Nasconde la visualizzazione dei comandi durante l'esecuzione dello script. |
| `title` | Modifica il titolo della finestra del Prompt dei comandi. |

## Come funziona lo script?

Lo script esegue le seguenti operazioni:

1. Avvia lo script Batch attraverso CMD.
2. Avvia Windows PowerShell.
3. Richiede all'utente la lettera del disco.
4. Converte il valore inserito in un percorso Windows.
5. Verifica che il disco selezionato esista.
6. Richiede il nome del programma o del file da cercare.
7. Esegue una ricerca ricorsiva all'interno del disco.
8. Filtra file e cartelle in base al nome inserito.
9. Visualizza i percorsi completi dei risultati corrispondenti.
10. Mantiene aperta la sessione PowerShell dopo l'esecuzione.

## Come eseguire lo script

1. Copiare lo script in un editor di testo.
2. Salvare il file con il nome `Program-Search.bat`.
3. Fare doppio clic sul file per eseguirlo.
4. Inserire la lettera del disco da analizzare.
5. Inserire il nome del programma o del file.
6. Attendere il completamento della ricerca.
7. Analizzare i percorsi visualizzati nella console.

Per accedere ad alcune directory protette potrebbero essere necessari privilegi amministrativi.

## Casi di utilizzo comuni

- Individuazione dei file delle applicazioni installate.
- Ricerca di file eseguibili.
- Identificazione delle directory di installazione dei programmi.
- Ricerca di file mancanti.
- Troubleshooting di problemi relativi alle installazioni software.
- Individuazione dei componenti delle applicazioni.
- Ricerca di file residui dopo la disinstallazione di programmi.

## Note importanti

- Lo script non modifica o elimina file.
- Esegue esclusivamente operazioni di ricerca.
- La ricerca potrebbe richiedere diversi minuti in base alle dimensioni del disco.
- Alcune directory potrebbero non essere accessibili senza privilegi amministrativi.
- Le directory non accessibili potrebbero essere ignorate senza visualizzare errori.
- La ricerca include sia file sia cartelle.
- I file nascosti e di sistema non vengono inclusi esplicitamente nella ricerca.
- Lo script non analizza il contenuto dei file.
- Trovare un file con il nome di un programma non significa necessariamente che il programma sia installato.
- Lo script non utilizza l'indicizzazione di Windows Search.
- Un termine di ricerca vuoto potrebbe produrre un numero molto elevato di risultati.
- È consigliabile verificare il disco selezionato prima di eseguire la ricerca.

## Troubleshooting

### Nessun risultato trovato

Se lo script non restituisce risultati:

1. Verificare che sia stato selezionato il disco corretto.
2. Controllare che il nome inserito sia scritto correttamente.
3. Provare a cercare utilizzando un nome più breve o parziale.
4. Verificare che i file siano accessibili.
5. Considerare la possibilità che i file siano nascosti o presenti su un altro disco.

### Accesso negato

Alcune directory potrebbero richiedere privilegi elevati.

Lo script utilizza:

```powershell
-ErrorAction SilentlyContinue
```

Questo parametro nasconde i messaggi di errore non terminanti.

Di conseguenza, alcune directory non accessibili potrebbero essere ignorate senza alcuna notifica.

### Ricerca troppo lenta

Le ricerche ricorsive su dischi di grandi dimensioni possono richiedere molto tempo.

Per migliorare le prestazioni è possibile limitare la ricerca a directory specifiche.

**Esempio:**

```powershell
Get-ChildItem "C:\Program Files" -Recurse -ErrorAction SilentlyContinue
```

Questo comando esegue la ricerca esclusivamente nella directory Program Files e nelle relative sottocartelle.

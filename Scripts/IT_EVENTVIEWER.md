# Analisi dei log di Windows - Ultimi 50 eventi di sistema [![<- Indietro](https://img.shields.io/badge/Indietro-555555?style=forthebadge&logo=github&logoColor=white)](../ServiceDesk/IT_POWERSHELL.md)

## Descrizione

Questo script permette ai tecnici di recuperare e analizzare gli ultimi 50 eventi registrati nel registro eventi System di Windows.

Utilizza lo strumento integrato Windows Event Utility (`wevtutil`) per interrogare direttamente gli eventi di sistema attraverso il Prompt dei comandi (CMD), senza richiedere PowerShell.

Lo script può essere utile durante la risoluzione di problemi relativi a errori di Windows, arresti imprevisti, malfunzionamenti hardware, problemi dei driver e instabilità del sistema operativo.

A differenza degli script che filtrano specifici Event ID, questo script recupera gli ultimi 50 eventi di sistema indipendentemente dalla loro gravità o tipologia.

## Script

```bat
@echo off

title Controllo ultimi 50 log dell'event viewer

echo [1/1] Avvio controllo log

wevtutil qe System /c:50 /rd:true /f:text /l:en-US

echo.

pause
```

## Spiegazione dei comandi

### 1. Wevtutil - Windows Event Utility

```cmd
wevtutil qe System /c:50 /rd:true /f:text /l:en-US
```

`wevtutil` è uno strumento integrato in Windows utilizzato per gestire e interrogare i registri eventi del sistema operativo.

Permette ai tecnici di recuperare informazioni dai registri senza dover aprire Visualizzatore eventi o avviare PowerShell.

**Parametri:**

- `wevtutil`: avvia lo strumento Windows Event Utility.
- `qe`: abbreviazione di Query Events, permette di recuperare eventi da un registro specifico.
- `System`: specifica il registro eventi di sistema di Windows.
- `/c:50`: limita il risultato a un massimo di 50 eventi.
- `/rd:true`: recupera gli eventi in ordine cronologico inverso, partendo dai più recenti.
- `/f:text`: visualizza le informazioni degli eventi in formato testuale.
- `/l:en-US`: richiede le descrizioni degli eventi in inglese (Stati Uniti).

**Scopo:**

Recuperare rapidamente gli ultimi 50 eventi di sistema Windows direttamente da CMD, facilitando le operazioni di troubleshooting e analisi.

### 2. System - Registro eventi di sistema Windows

```cmd
System
```

Il registro eventi System contiene eventi generati dai componenti di Windows, dai servizi, dai driver e dai processi legati all'hardware.

**Esempi di eventi registrati:**

- Errori durante l'inizializzazione dei driver.
- Errori relativi ai componenti hardware.
- Arresti imprevisti del sistema.
- Malfunzionamenti dei servizi Windows.
- Eventi relativi alla gestione dell'alimentazione.
- Avvisi ed errori del sistema operativo.

**Scopo:**

Fornire una panoramica cronologica delle attività recenti del sistema, aiutando a individuare le possibili cause dei malfunzionamenti di Windows.

### 3. /c:50 - Numero di eventi

```cmd
/c:50
```

Questo parametro limita il numero di eventi recuperati a 50.

**Scopo:**

Evitare una quantità eccessiva di risultati e permettere ai tecnici di concentrarsi sulle attività più recenti del sistema.

Il valore può essere modificato in base alle esigenze di troubleshooting.

**Esempi:**

```cmd
wevtutil qe System /c:20 /rd:true /f:text
```

Recupera gli ultimi 20 eventi.

```cmd
wevtutil qe System /c:100 /rd:true /f:text
```

Recupera gli ultimi 100 eventi.

### 4. /rd:true - Ordine cronologico inverso

```cmd
/rd:true
```

Questo parametro specifica l'ordine in cui vengono recuperati gli eventi.

Quando viene impostato su `true`, gli eventi vengono restituiti partendo dai più recenti.

**Scopo:**

Permettere ai tecnici di esaminare immediatamente gli eventi più recenti senza dover cercare manualmente tra quelli precedenti.

### 5. /f:text - Formato di visualizzazione

```cmd
/f:text
```

Questo parametro specifica il formato dei risultati.

L'opzione `text` visualizza le informazioni degli eventi in un formato testuale leggibile.

**Scopo:**

Rendere le informazioni degli eventi più semplici da consultare direttamente dal Prompt dei comandi.

### 6. /l:en-US - Lingua degli eventi

```cmd
/l:en-US
```

Questo parametro richiede la visualizzazione delle descrizioni degli eventi in inglese (Stati Uniti).

**Scopo:**

Visualizzare i messaggi degli eventi in inglese quando sono disponibili le relative risorse linguistiche.

Questa funzionalità può essere utile quando si confrontano gli errori con documentazione tecnica disponibile in lingua inglese.

### 7. Comandi Batch aggiuntivi

| Comando | Descrizione |
|---------|-------------|
| `@echo off` | Nasconde la visualizzazione dei comandi durante l'esecuzione dello script. |
| `title` | Modifica il titolo della finestra del Prompt dei comandi. |
| `echo` | Visualizza messaggi nella console. |
| `echo.` | Inserisce una riga vuota. |
| `pause` | Mantiene aperta la finestra fino alla pressione di un tasto. |

## Come funziona lo script?

Lo script esegue le seguenti operazioni:

1. Avvia lo script Batch attraverso CMD.
2. Esegue Windows Event Utility.
3. Accede al registro eventi System di Windows.
4. Recupera un massimo di 50 eventi.
5. Ordina i risultati dal più recente al più vecchio.
6. Richiede le descrizioni degli eventi in inglese.
7. Visualizza i risultati in un formato testuale leggibile.
8. Mantiene aperta la finestra per consentire l'analisi.

## Come eseguire lo script

1. Copiare lo script in un editor di testo.
2. Salvare il file con il nome `Windows-Event-Log-Analysis.bat`.
3. Fare clic con il tasto destro sul file.
4. Selezionare **Esegui come amministratore**, se necessario.
5. Attendere il completamento della ricerca degli eventi.
6. Analizzare i risultati visualizzati nel terminale.

## Casi di utilizzo comuni

- Troubleshooting del sistema operativo Windows.
- Analisi di arresti imprevisti.
- Individuazione di errori relativi ai driver.
- Identificazione di malfunzionamenti dei servizi Windows.
- Diagnostica di problemi hardware.
- Analisi di avvisi ed errori recenti del sistema.
- Verifica iniziale di problemi di instabilità del sistema operativo.

## Note importanti

- Lo script non modifica le configurazioni di Windows.
- Recupera esclusivamente informazioni dai registri eventi.
- Non richiede PowerShell.
- Alcuni registri potrebbero richiedere privilegi amministrativi.
- Lo script recupera un massimo di 50 eventi.
- Gli eventi vengono visualizzati dal più recente al più vecchio.
- Lo script non applica filtri in base alla gravità degli eventi.
- Nei risultati possono comparire eventi informativi, avvisi ed errori.
- La disponibilità delle descrizioni in inglese dipende dalle risorse linguistiche installate.
- Gli eventi recuperati non identificano necessariamente la causa principale di un problema.

## Log di troubleshooting

Percorso del registro eventi Windows:

```text
Visualizzatore eventi > Registri di Windows > Sistema
```

Percorso predefinito del file contenente gli eventi System:

```text
C:\Windows\System32\winevt\Logs\System.evtx
```

Il registro eventi System può essere consultato anche manualmente attraverso Visualizzatore eventi.

Per aprire Visualizzatore eventi da CMD:

```cmd
eventvwr.msc
```

Gli eventi recuperati possono essere confrontati con altri registri Windows per analizzare gli errori di sistema e individuare possibili cause di instabilità del sistema operativo.

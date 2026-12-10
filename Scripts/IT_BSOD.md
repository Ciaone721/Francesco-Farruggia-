# Analisi dei log BSOD - Windows Event Viewer [![<- Indietro](https://img.shields.io/badge/Indietro-555555?style=forthebadge&logo=github&logoColor=white)](../ServiceDesk/IT_POWERSHELL.md)

## Descrizione

Questo script permette di individuare e analizzare gli eventi di sistema Windows associati a schermate blu (BSOD), arresti anomali e riavvii imprevisti.

Utilizza PowerShell attraverso il Prompt dei comandi (CMD) per interrogare il registro eventi di Windows e recuperare informazioni utili alla diagnosi.

Lo script ricerca gli ultimi 20 eventi corrispondenti agli ID:

- **41 - Kernel-Power**
- **1001 - BugCheck / Windows Error Reporting**
- **6008 - EventLog**

Questi eventi possono fornire informazioni utili per identificare possibili cause di instabilità del sistema operativo.

## Script

```bat
@echo off

title Controllo BSOD Log

echo [1/1] Ricerca eventi 41, 1001 e 6008...

echo.

powershell -NoProfile -Command "Get-WinEvent -FilterHashtable @{LogName='System'; Id=41,1001,6008} -MaxEvents 20 | Select-Object TimeCreated, Id, ProviderName, Message | Format-List"

pause
```

## Spiegazione dei comandi

### 1. Avvio di PowerShell tramite CMD

```cmd
powershell -NoProfile -Command
```

Questo comando permette di eseguire istruzioni PowerShell direttamente dal Prompt dei comandi di Windows.

**Parametri:**

- `powershell`: avvia Windows PowerShell.
- `-NoProfile`: impedisce il caricamento dei profili PowerShell dell'utente e del sistema.
- `-Command`: permette di eseguire un comando PowerShell specificato direttamente nella riga di comando.

**Scopo:**

Consentire l'esecuzione di comandi PowerShell attraverso CMD, senza dover aprire manualmente una sessione PowerShell interattiva.

Questo approccio può risultare utile negli ambienti aziendali in cui l'avvio della console PowerShell è limitato.

**Nota:**

L'utilizzo di CMD non garantisce l'aggiramento delle restrizioni aziendali.

Policy come AppLocker, Windows Defender Application Control (WDAC) o altre configurazioni di sicurezza possono impedire comunque l'esecuzione di PowerShell.

Il parametro `-NoProfile` non disabilita le policy di sicurezza.

### 2. Get-WinEvent - Ricerca degli eventi Windows

```powershell
Get-WinEvent -FilterHashtable @{LogName='System'; Id=41,1001,6008} -MaxEvents 20
```

`Get-WinEvent` è un cmdlet PowerShell utilizzato per interrogare i registri eventi di Windows.

Permette di recuperare informazioni relative a errori, avvisi ed eventi registrati dal sistema operativo.

**Parametri:**

- `Get-WinEvent`: recupera eventi dai registri Windows.
- `-FilterHashtable`: permette di applicare filtri specifici alla ricerca.
- `LogName='System'`: limita la ricerca al registro eventi di sistema.
- `Id=41,1001,6008`: seleziona gli eventi con gli ID specificati.
- `-MaxEvents 20`: limita il risultato agli ultimi 20 eventi corrispondenti ai filtri.

**Scopo:**

Individuare rapidamente eventi associati ad arresti anomali, riavvii inattesi e possibili schermate blu.

### 3. Event ID 41 - Kernel-Power

L'evento 41 viene registrato quando Windows rileva che il sistema è stato riavviato senza un precedente arresto regolare.

**Possibili cause:**

- Interruzione improvvisa dell'alimentazione.
- Spegnimento forzato del computer.
- Problemi hardware.
- Arresti anomali del sistema operativo.
- Riavvii successivi a schermate blu.

**Importante:**

L'evento 41 non identifica direttamente la causa del problema.

Indica solamente che Windows non è stato arrestato correttamente.

### 4. Event ID 1001 - BugCheck / Windows Error Reporting

L'evento 1001 può contenere informazioni relative a errori di sistema e segnalazioni generate da Windows.

Quando associato al provider BugCheck, può indicare che il computer è stato riavviato dopo una schermata blu.

**Informazioni potenzialmente disponibili:**

- Codice di errore BugCheck.
- Parametri associati all'errore.
- Percorso del file di dump.
- Informazioni relative al crash.

**Scopo:**

Recuperare informazioni tecniche utili per approfondire le cause di un BSOD.

**Nota:**

Non tutti gli eventi con ID 1001 indicano necessariamente un BSOD.

È necessario verificare anche il provider e il contenuto del messaggio.

### 5. Event ID 6008 - Arresto imprevisto

L'evento 6008 viene registrato quando Windows rileva che il precedente arresto del sistema è stato imprevisto.

**Possibili cause:**

- Spegnimenti improvvisi.
- Interruzioni di corrente.
- Blocchi del sistema operativo.
- Arresti forzati.
- Crash di Windows.

**Scopo:**

Individuare quando si è verificato un arresto anomalo del computer.

Questo evento può essere confrontato con altri eventi di sistema per ricostruire la sequenza temporale del problema.

### 6. Select-Object - Selezione delle informazioni

```powershell
Select-Object TimeCreated, Id, ProviderName, Message
```

`Select-Object` permette di selezionare le proprietà degli eventi da visualizzare.

**Proprietà:**

| Proprietà | Descrizione |
|-----------|-------------|
| `TimeCreated` | Data e ora di registrazione dell'evento. |
| `Id` | Identificativo numerico dell'evento. |
| `ProviderName` | Nome del componente che ha generato l'evento. |
| `Message` | Descrizione dettagliata dell'evento. |

**Scopo:**

Visualizzare solamente le informazioni più rilevanti per l'analisi degli arresti anomali.

### 7. Format-List - Formattazione dei risultati

```powershell
Format-List
```

`Format-List` visualizza le proprietà degli oggetti in formato elenco.

A differenza della visualizzazione tabellare, ogni proprietà viene mostrata su una riga separata.

**Scopo:**

Migliorare la leggibilità dei messaggi di errore, soprattutto quando contengono descrizioni particolarmente lunghe.

### 8. Comandi Batch aggiuntivi

| Comando | Descrizione |
|---------|-------------|
| `@echo off` | Nasconde la visualizzazione dei comandi durante l'esecuzione. |
| `title` | Modifica il titolo della finestra CMD. |
| `echo` | Visualizza messaggi nella console. |
| `echo.` | Inserisce una riga vuota. |
| `pause` | Mantiene aperta la finestra fino alla pressione di un tasto. |

## Come funziona lo script?

Il processo viene eseguito attraverso i seguenti passaggi:

1. Avvia lo script Batch tramite CMD.
2. Esegue PowerShell senza caricare i profili.
3. Interroga il registro eventi System di Windows.
4. Filtra gli eventi con ID 41, 1001 e 6008.
5. Recupera gli ultimi 20 eventi corrispondenti.
6. Seleziona data, ID, provider e messaggio.
7. Visualizza i risultati in formato elenco.
8. Mantiene aperta la finestra per consentire l'analisi.

## Come eseguire lo script

1. Copiare lo script in un editor di testo.
2. Salvare il file con il nome `BSOD-Log-Analysis.bat`.
3. Fare clic con il tasto destro sul file.
4. Selezionare **Esegui come amministratore**, se necessario.
5. Attendere il completamento della ricerca.
6. Analizzare gli eventi visualizzati nel terminale.

## Casi di utilizzo comuni

- Analisi di schermate blu (BSOD).
- Diagnosi di riavvii improvvisi.
- Individuazione di arresti anomali del sistema.
- Troubleshooting di problemi hardware o software.
- Ricostruzione temporale degli eventi precedenti a un crash.

## Note importanti

- Lo script non modifica le configurazioni di Windows.
- Vengono interrogati esclusivamente i registri eventi.
- Alcuni registri potrebbero richiedere privilegi amministrativi.
- Gli eventi individuati non identificano necessariamente la causa del problema.
- L'evento 41 può essere generato anche da un semplice spegnimento forzato.
- L'evento 1001 deve essere analizzato insieme al relativo provider.
- La ricerca è limitata agli ultimi 20 eventi corrispondenti.
- Lo script non analizza direttamente i file di dump della memoria.
- Eventuali restrizioni aziendali sull'esecuzione di PowerShell devono essere rispettate.

## Log di troubleshooting

Registro eventi analizzato:

```text
Windows Event Viewer > Windows Logs > System
```

Percorso predefinito dei file Minidump:

```text
C:\Windows\Minidump\
```

Percorso predefinito del dump completo o kernel:

```text
C:\Windows\MEMORY.DMP
```

I file di dump, quando disponibili, possono essere analizzati con strumenti come WinDbg per approfondire le cause di una schermata blu.

La presenza degli eventi 41, 1001 o 6008 non garantisce che sia stato generato un file di dump.

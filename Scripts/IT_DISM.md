# Riparazione del sistema Windows - DISM & SFC [![<- Indietro](https://img.shields.io/badge/Indietro-555555?style=forthebadge&logo=github&logoColor=white)](../ServiceDesk/IT_POWERSHELL.md)

## Descrizione

Questo script automatizza il processo di verifica e riparazione dei file di sistema Windows danneggiati utilizzando due strumenti integrati nel sistema operativo: DISM e SFC.

Può essere utile durante la risoluzione di problemi relativi a errori di Windows, file di sistema corrotti o instabilità del sistema operativo.

## Script

```bat
@echo off

title Riparazione Windows - DISM + SFC

echo ============================================
echo RIPARAZIONE WINDOWS
echo ============================================
echo.

echo [1/2] Avvio DISM RestoreHealth...

DISM /Online /Cleanup-Image /RestoreHealth

echo.

echo [2/2] Avvio System File Checker...

sfc /scannow

echo.
echo ============================================
echo Operazione completata.
echo ============================================

pause
```

## Spiegazione dei comandi

### 1. DISM - Riparazione dell'immagine Windows

```cmd
DISM /Online /Cleanup-Image /RestoreHealth
```

DISM (Deployment Image Servicing and Management) è uno strumento di Windows utilizzato per la manutenzione e la riparazione delle immagini del sistema operativo.

**Parametri:**

- `DISM`: avvia lo strumento Deployment Image Servicing and Management.
- `/Online`: indica di eseguire le operazioni sul sistema operativo attualmente in esecuzione.
- `/Cleanup-Image`: consente di effettuare operazioni di manutenzione sull'immagine Windows.
- `/RestoreHealth`: analizza l'archivio dei componenti Windows e tenta di riparare eventuali danneggiamenti.

**Scopo:**

Riparare eventuali danneggiamenti nell'archivio dei componenti Windows, che contiene i file utilizzati dal sistema operativo per la manutenzione e il ripristino dei componenti di sistema.

### 2. SFC - Controllo dei file di sistema

```cmd
sfc /scannow
```

SFC (System File Checker) è uno strumento integrato in Windows che verifica l'integrità dei file di sistema protetti e tenta di riparare quelli danneggiati o mancanti.

**Parametri:**

- `sfc`: avvia lo strumento System File Checker.
- `/scannow`: esegue una scansione completa dei file di sistema protetti e tenta di riparare quelli danneggiati.

**Scopo:**

Garantire l'integrità dei file di sistema protetti di Windows, sostituendo quelli danneggiati con copie valide, quando disponibili.

### 3. Comandi Batch aggiuntivi

| Comando | Descrizione |
|---------|-------------|
| `@echo off` | Nasconde la visualizzazione dei comandi durante l'esecuzione dello script. |
| `title` | Modifica il titolo della finestra del Prompt dei comandi. |
| `echo` | Visualizza messaggi nella console. |
| `echo.` | Inserisce una riga vuota. |
| `pause` | Mantiene aperta la finestra fino alla pressione di un tasto. |

## Perché eseguire DISM prima di SFC?

DISM ripara l'archivio dei componenti Windows, utilizzato da SFC come origine per sostituire eventuali file di sistema danneggiati.

Eseguire DISM prima di SFC permette di verificare e riparare l'archivio dei componenti prima di procedere con il controllo dei file di sistema.

Questo ordine aumenta le possibilità che SFC riesca a recuperare correttamente i file danneggiati.

## Come eseguire lo script

1. Copiare lo script in un editor di testo.
2. Salvare il file con il nome `Windows-Repair.bat`.
3. Fare clic con il tasto destro sul file.
4. Selezionare **Esegui come amministratore**.
5. Attendere il completamento delle operazioni DISM e SFC.
6. Verificare i risultati visualizzati nel terminale.

## Casi di utilizzo comuni

- Corruzione dei file di sistema Windows.
- Errori di Windows Update legati al danneggiamento dei componenti.
- Malfunzionamenti imprevisti dei componenti Windows.
- Instabilità del sistema operativo potenzialmente causata da file di sistema danneggiati.

## Note importanti

- Sono necessari i privilegi di amministratore.
- Il processo di riparazione potrebbe richiedere diversi minuti.
- DISM potrebbe richiedere una connessione Internet o un'origine alternativa per recuperare i file necessari.
- Potrebbe essere necessario riavviare Windows dopo le operazioni di riparazione.
- Lo script non garantisce la risoluzione di tutti i problemi di Windows.
- Il messaggio di completamento dello script non indica necessariamente che entrambe le operazioni siano state eseguite correttamente.

## Log di troubleshooting

Percorso del log DISM:

```text
C:\Windows\Logs\DISM\dism.log
```

Percorso del log SFC:

```text
C:\Windows\Logs\CBS\CBS.log
```

Questi file di log possono essere utilizzati per individuare eventuali errori nel caso in cui il processo di riparazione non venga completato correttamente.

# Hypervisor BSOD Troubleshooting - Attivazione e Disattivazione Hypervisor [![<- Indietro](https://img.shields.io/badge/Indietro-555555?style=forthebadge&logo=github&logoColor=white)](../ServiceDesk/IT_POWERSHELL.md)

## Descrizione

Questi script sono stati sviluppati in seguito a diversi casi di troubleshooting relativi a schermate blu (BSOD) associate all'Hypervisor di Windows.

Durante l'analisi di alcuni problemi di instabilità del sistema operativo, può essere utile verificare se l'Hypervisor sia coinvolto negli arresti anomali.

Gli script permettono di modificare la configurazione di avvio dell'Hypervisor attraverso lo strumento integrato Windows Boot Configuration Data Editor (`bcdedit`).

Sono disponibili due operazioni:

- **Attivazione Hypervisor:** configura Windows per avviare automaticamente l'Hypervisor.
- **Disattivazione Hypervisor:** impedisce l'avvio dell'Hypervisor durante il caricamento del sistema operativo.

Questi strumenti possono essere utilizzati durante attività di diagnostica per verificare se la configurazione dell'Hypervisor influisce sulla stabilità del sistema.

**Importante:** la disattivazione dell'Hypervisor non rappresenta una soluzione universale ai BSOD e può compromettere il funzionamento di funzionalità di virtualizzazione e sicurezza.

## Script

### 1. Attivazione Hypervisor

```bat
@echo off

title Attivazione Hypervisor

color 0A

echo ========================================
echo ATTIVAZIONE HYPERVISOR
echo ========================================
echo.

bcdedit /set hypervisorlaunchtype auto

echo.

echo Operazione completata.

echo RIAVVIARE IL PC per applicare la modifica.

echo.

pause
```

### 2. Disattivazione Hypervisor

```bat
@echo off

title Disattivazione Hypervisor

echo ========================================
echo DISATTIVAZIONE HYPERVISOR
echo ========================================
echo.

bcdedit /set hypervisorlaunchtype off

echo.

echo Operazione completata.

echo RIAVVIARE IL PC per applicare la modifica.

echo.

pause
```

## Spiegazione dei comandi

### 1. BCDEdit - Boot Configuration Data Editor

```cmd
bcdedit
```

`bcdedit` è uno strumento integrato in Windows utilizzato per visualizzare e modificare i dati di configurazione dell'avvio del sistema operativo.

Permette di gestire diversi parametri relativi al processo di avvio di Windows.

**Scopo:**

Modificare le impostazioni di avvio dell'Hypervisor senza dover accedere manualmente alle configurazioni avanzate di Windows.

**Importante:**

BCDEdit modifica parametri che possono influenzare l'avvio del sistema operativo.

È necessario eseguire i comandi con privilegi amministrativi e verificare attentamente le modifiche applicate.

### 2. Attivazione Hypervisor

```cmd
bcdedit /set hypervisorlaunchtype auto
```

Questo comando configura Windows per avviare automaticamente l'Hypervisor durante il processo di avvio del sistema operativo.

**Parametri:**

- `bcdedit`: avvia lo strumento Boot Configuration Data Editor.
- `/set`: permette di modificare un parametro della configurazione di avvio.
- `hypervisorlaunchtype`: specifica il comportamento di avvio dell'Hypervisor.
- `auto`: configura l'avvio automatico dell'Hypervisor.

**Scopo:**

Ripristinare l'avvio automatico dell'Hypervisor di Windows.

Questo comando può essere utile quando l'Hypervisor è stato precedentemente disattivato per effettuare test diagnostici.

**Nota:**

L'impostazione `auto` non installa automaticamente Hyper-V e non abilita tutte le funzionalità di virtualizzazione.

Il funzionamento dipende anche dalla configurazione del sistema operativo, dalle funzionalità Windows installate e dal supporto hardware.

### 3. Disattivazione Hypervisor

```cmd
bcdedit /set hypervisorlaunchtype off
```

Questo comando modifica la configurazione di avvio di Windows impedendo il caricamento dell'Hypervisor.

**Parametri:**

- `bcdedit`: avvia lo strumento Boot Configuration Data Editor.
- `/set`: modifica un parametro della configurazione di avvio.
- `hypervisorlaunchtype`: identifica l'impostazione relativa all'avvio dell'Hypervisor.
- `off`: disabilita l'avvio dell'Hypervisor.

**Scopo:**

Verificare se l'Hypervisor possa essere coinvolto in problemi di instabilità del sistema operativo.

La disattivazione può essere utilizzata come test diagnostico temporaneo durante l'analisi di BSOD potenzialmente associati alla virtualizzazione.

**Importante:**

La disattivazione dell'Hypervisor può influire sul funzionamento di:

- Hyper-V.
- Windows Sandbox.
- Windows Subsystem for Linux 2 (WSL2).
- Windows Subsystem for Android, dove presente.
- Virtual Machine Platform.
- Funzionalità di sicurezza basate sulla virtualizzazione (VBS).
- Alcune configurazioni di Credential Guard.
- Alcune configurazioni di Memory Integrity (HVCI).

Prima di applicare la modifica è necessario verificare quali funzionalità siano utilizzate dal computer.

## Perché modificare la configurazione dell'Hypervisor?

L'Hypervisor di Windows è un componente che permette l'esecuzione di ambienti virtualizzati e supporta alcune funzionalità di sicurezza del sistema operativo.

In determinate circostanze, problemi relativi a driver, firmware, hardware o componenti di virtualizzazione possono contribuire a causare instabilità del sistema.

Durante il troubleshooting di un BSOD, modificare temporaneamente la configurazione dell'Hypervisor può aiutare a determinare se il problema sia correlato al suo funzionamento.

**Esempio di scenario:**

1. Un computer presenta schermate blu ricorrenti.
2. L'analisi dei log indica un possibile coinvolgimento dell'Hypervisor.
3. Vengono raccolti gli Event ID e gli eventuali file di dump.
4. Si verifica la presenza di funzionalità che dipendono dall'Hypervisor.
5. Se autorizzato, viene temporaneamente disabilitato l'avvio dell'Hypervisor.
6. Il computer viene riavviato.
7. Si verifica se il problema si ripresenta.
8. Al termine del test viene ripristinata la configurazione originale.

**Nota:**

Se il problema non si presenta dopo la disattivazione, questo non dimostra automaticamente che l'Hypervisor sia la causa principale.

Sono necessarie ulteriori verifiche per identificare il componente responsabile.

## Verifica della configurazione Hypervisor

Per controllare la configurazione attuale è possibile utilizzare:

```cmd
bcdedit /enum {current}
```

Il comando visualizza le impostazioni di avvio relative al sistema operativo corrente.

Tra i parametri può essere presente:

```text
hypervisorlaunchtype    Auto
```

Oppure:

```text
hypervisorlaunchtype    Off
```

**Interpretazione:**

| Valore | Descrizione |
|--------|-------------|
| `Auto` | Windows è configurato per avviare automaticamente l'Hypervisor. |
| `Off` | Windows è configurato per non avviare l'Hypervisor. |

**Importante:**

Questo controllo verifica la configurazione di avvio, non necessariamente lo stato effettivo dell'Hypervisor in esecuzione.

## Comandi Batch aggiuntivi

| Comando | Descrizione |
|---------|-------------|
| `@echo off` | Nasconde la visualizzazione dei comandi durante l'esecuzione. |
| `title` | Modifica il titolo della finestra del Prompt dei comandi. |
| `color 0A` | Imposta il colore dello sfondo su nero e del testo su verde. |
| `echo` | Visualizza messaggi nella console. |
| `echo.` | Inserisce una riga vuota. |
| `pause` | Mantiene aperta la finestra fino alla pressione di un tasto. |

## Come funzionano gli script?

### Attivazione

Lo script esegue le seguenti operazioni:

1. Avvia il file Batch attraverso CMD.
2. Modifica il titolo della finestra.
3. Imposta il colore della console.
4. Esegue BCDEdit.
5. Configura `hypervisorlaunchtype` su `auto`.
6. Visualizza un messaggio di completamento.
7. Richiede il riavvio del computer.

### Disattivazione

Lo script esegue le seguenti operazioni:

1. Avvia il file Batch attraverso CMD.
2. Modifica il titolo della finestra.
3. Esegue BCDEdit.
4. Configura `hypervisorlaunchtype` su `off`.
5. Visualizza un messaggio di completamento.
6. Richiede il riavvio del computer.

## Come eseguire gli script

### Attivazione Hypervisor

1. Copiare lo script di attivazione in un editor di testo.
2. Salvare il file come `Hypervisor-Enable.bat`.
3. Fare clic con il tasto destro sul file.
4. Selezionare **Esegui come amministratore**.
5. Verificare che BCDEdit abbia completato correttamente l'operazione.
6. Riavviare Windows per applicare la modifica.

### Disattivazione Hypervisor

1. Copiare lo script di disattivazione in un editor di testo.
2. Salvare il file come `Hypervisor-Disable.bat`.
3. Verificare che la modifica sia autorizzata e compatibile con le funzionalità utilizzate.
4. Fare clic con il tasto destro sul file.
5. Selezionare **Esegui come amministratore**.
6. Verificare che BCDEdit abbia completato correttamente l'operazione.
7. Riavviare Windows per applicare la modifica.

## Casi di utilizzo comuni

- Troubleshooting di BSOD potenzialmente associati all'Hypervisor.
- Analisi di problemi relativi alla virtualizzazione.
- Diagnostica di incompatibilità tra driver e componenti di virtualizzazione.
- Verifica di problemi di stabilità del sistema operativo.
- Test diagnostici relativi a Hyper-V.
- Ripristino della configurazione originale dopo una disattivazione temporanea.

## Note importanti

- Sono necessari privilegi amministrativi.
- Le modifiche richiedono il riavvio del computer.
- La disattivazione può influire su funzionalità di sicurezza e virtualizzazione.
- È consigliabile registrare la configurazione originale prima di modificarla.
- Le modifiche devono essere autorizzate negli ambienti aziendali.
- La disattivazione non garantisce la risoluzione dei BSOD.
- Gli script non analizzano direttamente i file di dump.
- Gli script non identificano automaticamente la causa degli arresti anomali.
- I messaggi di completamento vengono visualizzati anche se BCDEdit restituisce un errore.
- È necessario verificare l'esito effettivo del comando prima di considerare la modifica riuscita.
- In presenza di BitLocker o Device Encryption, verificare preventivamente le procedure aziendali e la disponibilità della chiave di ripristino.

## Troubleshooting

### Accesso negato

Se il comando restituisce un errore relativo ai privilegi:

1. Chiudere la finestra CMD.
2. Aprire il Prompt dei comandi come amministratore.
3. Ripetere il comando.

BCDEdit richiede privilegi elevati per modificare la configurazione di avvio.

### La modifica non viene applicata

Se la configurazione non sembra essere cambiata:

1. Verificare che il comando sia stato eseguito correttamente.
2. Controllare l'output di BCDEdit.
3. Riavviare il computer.
4. Verificare nuovamente la configurazione di avvio.

Comando di verifica:

```cmd
bcdedit /enum {current}
```

### Il BSOD continua a verificarsi

Se il problema persiste dopo la modifica:

1. Verificare gli eventi di sistema.
2. Controllare eventuali codici BugCheck.
3. Analizzare i file Minidump disponibili.
4. Verificare driver e firmware.
5. Ripristinare la configurazione originale dell'Hypervisor.
6. Proseguire con ulteriori verifiche diagnostiche.

## Log di troubleshooting

Registro eventi Windows:

```text
Visualizzatore eventi > Registri di Windows > Sistema
```

Percorso predefinito dei file Minidump:

```text
C:\Windows\Minidump\
```

Percorso predefinito del file di dump della memoria:

```text
C:\Windows\MEMORY.DMP
```

I file di dump possono essere analizzati con strumenti come WinDbg per individuare possibili cause dei BSOD.

L'analisi dei dump è particolarmente importante per distinguere i problemi effettivamente associati all'Hypervisor da quelli causati da altri componenti del sistema.

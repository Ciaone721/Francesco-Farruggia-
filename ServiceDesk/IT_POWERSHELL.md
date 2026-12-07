# PowerShell & CMD Troubleshooting Toolkit

[![PowerShell](https://img.shields.io/badge/-PowerShell-5391FE?style=for-the-badge&logo=powershell&logoColor=white)](https://learn.microsoft.com/en-us/powershell/)
![CMD](https://img.shields.io/badge/-CMD-000000?style=for-the-badge&logo=windowsterminal&logoColor=white)
![Windows](https://img.shields.io/badge/-Windows-0078D4?style=for-the-badge&logo=windows&logoColor=white)

[![Italiano](https://img.shields.io/badge/Italiano-008C45?style=for-the-badge)](PowerShell-Troubleshooting_IT.md)
[![English]tyle=for-the-badge](PowerShell-Troubleshooting_EN.md)

## Panoramica

Benvenuto nel mio **PowerShell & CMD Troubleshooting Toolkit**!

Questo progetto raccoglie una serie di script per il troubleshooting di Windows, sviluppati durante la mia esperienza come **Service Desk Modern Workplace Specialist @ WeAreProject**.

L'obiettivo principale è semplificare le procedure di troubleshooting più comuni, automatizzare le attività diagnostiche ripetitive e migliorare l'efficienza durante l'analisi dei problemi relativi a Windows.

Diversi script sono stati sviluppati a seguito di casi reali affrontati nel Service Desk, tra cui arresti anomali del sistema, schermate blu (BSOD), danneggiamento dei componenti Windows e problemi relativi ai software.

Il progetto comprende sia **script PowerShell sia script Batch di Windows**, eseguibili attraverso il Prompt dei comandi (CMD).

Ogni strumento dispone di una documentazione tecnica che ne descrive il funzionamento, i comandi, i parametri e i possibili scenari di utilizzo.

## Obiettivi del progetto

Gli obiettivi principali di questo progetto sono:

- Automatizzare le operazioni ripetitive di troubleshooting nel Service Desk.
- Semplificare la diagnostica dei sistemi Windows.
- Ridurre il tempo necessario per analizzare i problemi più comuni.
- Fornire strumenti diagnostici accessibili tramite riga di comando.
- Documentare soluzioni pratiche sviluppate a partire da situazioni reali di assistenza tecnica.
- Approfondire le conoscenze tecniche relative all'amministrazione Windows, PowerShell e CMD.

## Strumenti disponibili

### 1. Riparazione del sistema Windows - DISM & SFC

**Categoria:** Riparazione del sistema Windows

Questo script automatizza l'esecuzione di due strumenti integrati in Windows: Deployment Image Servicing and Management (DISM) e System File Checker (SFC).

Può essere utile per analizzare e riparare eventuali danneggiamenti dell'archivio dei componenti Windows e dei file di sistema protetti.

**Funzionalità principali:**

- Riparazione dei danneggiamenti nell'archivio dei componenti Windows.
- Scansione dei file di sistema protetti.
- Tentativo di ripristino dei file di sistema danneggiati.
- Supporto al troubleshooting dei problemi di instabilità di Windows.

**Documentazione:**

https://img.shields.io/badge/Visualizza_Documentazione-008C45?style=for-the-badge&logo=github&logoColor=white](../Scripts/IT_DISM.md)

---

### 2. Analisi dei log BSOD

**Categoria:** Analisi dei registri eventi Windows

Questo script recupera gli eventi di sistema Windows associati a schermate blu (BSOD), arresti imprevisti e crash del sistema operativo.

Utilizza PowerShell attraverso CMD per individuare gli eventi più rilevanti.

**Funzionalità principali:**

- Ricerca degli Event ID 41, 1001 e 6008.
- Recupero degli ultimi 20 eventi corrispondenti.
- Visualizzazione di data, ora, provider e descrizione degli eventi.
- Supporto alla diagnostica iniziale dei BSOD.

**Documentazione:**

https://img.shields.io/badge/Visualizza_Documentazione-008C45?style=for-the-badge&logo=github&logoColor=white](../Scripts/IT_BSOD.md)

---

### 3. Analisi dei log di Windows Event Viewer

**Categoria:** Analisi dei registri eventi Windows

Questo script recupera gli ultimi 50 eventi dal registro System di Windows utilizzando lo strumento integrato Windows Event Utility (`wevtutil`).

A differenza dello script dedicato ai BSOD, non applica filtri su specifici Event ID.

**Funzionalità principali:**

- Recupero degli ultimi 50 eventi di sistema Windows.
- Visualizzazione degli eventi dal più recente al più vecchio.
- Utilizzo di CMD senza richiedere PowerShell.
- Supporto al troubleshooting di driver, servizi ed errori di sistema.

**Documentazione:**

https://img.shields.io/badge/Visualizza_Documentazione-008C45?style=for-the-badge&logo=github&logoColor=white](../Scripts/IT_EVENTVIEWER.md)

---

### 4. Ricerca di programmi e file

**Categoria:** Troubleshooting del file system

Questo script esegue una ricerca ricorsiva di programmi, file e cartelle all'interno di un disco Windows selezionato.

Utilizza PowerShell attraverso CMD e permette al tecnico di specificare sia il disco sia il termine da cercare.

**Funzionalità principali:**

- Selezione del disco da analizzare.
- Ricerca ricorsiva di file e cartelle.
- Supporto alla ricerca tramite nomi parziali.
- Visualizzazione dei percorsi completi dei risultati.
- Individuazione dei file delle applicazioni e delle directory di installazione.

**Documentazione:**

https://img.shields.io/badge/Visualizza_Documentazione-008C45?style=for-the-badge&logo=github&logoColor=white](../Scripts/IT_FILE.md)

---

### 5. Troubleshooting BSOD Hypervisor

**Categoria:** Windows Hypervisor e analisi BSOD

Questi script sono stati sviluppati a seguito di casi reali di Service Desk relativi a schermate blu potenzialmente associate all'Hypervisor di Windows.

Permettono di attivare o disattivare l'avvio dell'Hypervisor attraverso Windows Boot Configuration Data Editor (`bcdedit`).

**Funzionalità principali:**

- Attivazione dell'avvio dell'Hypervisor di Windows.
- Disattivazione dell'avvio dell'Hypervisor.
- Modifica della configurazione di avvio tramite BCDEdit.
- Supporto ai test diagnostici relativi a problemi di virtualizzazione.
- Possibilità di ripristinare la configurazione originale dell'Hypervisor.

**Documentazione:**

https://img.shields.io/badge/Visualizza_Documentazione-008C45?style=for-the-badge&logo=github&logoColor=white](../Scripts/IT_HYPERVISOR.md)

---

## Tecnologie utilizzate

### Linguaggi di scripting e strumenti

https://img.shields.io/badge/-PowerShell-5391FE?style=for-the-badge&logo=powershell&logoColor=white
https://img.shields.io/badge/-CMD-000000?style=for-the-badge&logo=windowsterminal&logoColor=white
https://img.shields.io/badge/-Windows-0078D4?style=for-the-badge&logo=windows&logoColor=white

### Strumenti Windows

- DISM (Deployment Image Servicing and Management)
- SFC (System File Checker)
- Windows Event Viewer
- WEVTUTIL (Windows Event Utility)
- BCDEdit (Boot Configuration Data Editor)
- PowerShell Get-WinEvent
- PowerShell Get-ChildItem

## Come utilizzare gli strumenti

1. Selezionare uno degli strumenti di troubleshooting disponibili.
2. Aprire la relativa documentazione tecnica attraverso il pulsante **Visualizza Documentazione**.
3. Leggere la descrizione dello script e la spiegazione dei comandi.
4. Verificare i requisiti e le note importanti.
5. Copiare lo script in un editor di testo.
6. Salvare il file con estensione `.bat`.
7. Eseguire lo script con i privilegi necessari.
8. Analizzare i risultati ottenuti.

## Note importanti

- Alcuni script richiedono privilegi amministrativi.
- Alcuni strumenti modificano le configurazioni di Windows o le impostazioni di avvio.
- Gli script devono essere eseguiti esclusivamente su sistemi per i quali si dispone dell'autorizzazione.
- È importante consultare la documentazione prima di eseguire qualsiasi script.
- I risultati diagnostici devono essere verificati prima di applicare eventuali interventi correttivi.
- Le modifiche alla configurazione dell'Hypervisor possono influire sulle funzionalità di virtualizzazione e sicurezza.
- Questi script sono strumenti di supporto al troubleshooting e non sostituiscono un'analisi completa delle cause dei problemi.

## Autore

**Francesco Farruggia**

Service Desk Modern Workplace Specialist @ WeAreProject

Appassionato di Cybersecurity, troubleshooting Windows, amministrazione dei sistemi e infrastrutture IT.

https://img.shields.io/badge/-LinkedIn-0072b1?style=for-the-badge&logo=linkedin&logoColor=white](https://www.linkedin.com/in/francesco-farruggia-a37b52372)

---

https://img.shields.io/badge/Torna_al_Profilo-555555?style=for-the-badge&logo=github&logoColor=white](../IT.md)

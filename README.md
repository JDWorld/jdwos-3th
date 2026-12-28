## 📦 JÐWØ®LÐ ØS — 3th-Party Repository (jdwos-3th)

Repository dedicato alle applicazioni, media center ed emulatori di terze parti adattati, isolati e pacchettizzati nel formato proprietario .jdw per JÐWØ®LÐ ØS.

### 🛡️ L'alternativa all'AUR è qui.

Benvenuto nel centro di distribuzione ufficiale dei pacchetti di **Terze Parti** del **JÐWØ®LÐ ØS**. 

## 🧠 Filosofia dell'Architettura

A differenza dei gestori tradizionali o della mole incontrollata di AUR, questo progetto NON punta a importare o duplicare l'intero parco software globale. L'intento è opposto: **il controllo selettivo e la sicurezza stagna**. 

## 🛡️ Perché usare i pacchetti 3th-Party invece di AUR o Flatpak?

* Zero Dipendenze da AUR: Tutti gli helper e i repository comunitari non verificati sono banditi per sicurezza.
* Auto-Aggiornanti dalle Release Ufficiali: I pacchetti .jdw contenuti qui fungono da wrapper intelligenti che interrogano direttamente i canali ufficiali degli sviluppatori (.pkg.tar.zst, .deb, .AppImage o binari puri), scaricando sempre l'ultima build disponibile senza bisogno di makepkg o montaggi FUSE.
* Isolamento "Windows-Style": Nessun file viene sparso nelle cartelle di sistema. Ogni software vive confinato nella propria directory dedicata sotto /usr/share/jdworldos/.
* Rimozione Chirurgica: Disinstallando un pacchetto con sudo jdwos remove <nome-pacchetto>, vengono eliminati sia il programma sia eventuali residui e configurazioni orfane.

Niente database pesanti, niente rallentamenti, niente compilazioni infinite e nessun repository di terze parti da aggiungere, nessun helper AUR da installare (la logica è integrata nel core). Tutto ciò che serve come dipendenza viene prelevato direttamente dai repository ufficiali stabili di Arch Linux.

## 🚀 Istruzioni di Installazione/Rimozione e Consultazione

Non è necessario scaricare manualmente i file da questa pagina. Usa il Package Manager Unificato (**[jdwos](https://github.com/JDWorld/jdwos-pm)**):

```bash
# Elenca tutti i Pacchetti .JDW disponibili sul cloud con data di aggiornamento
jdwos list-cloud

# Cerca per categoria o tag (es. emulator, audio, mail)
jdwos search emulator

# Controlla i dettagli e la fonte ufficiale del wrapper, ad esempio:
jdwos info jdwos-pmpp

# Installa o aggiorna all'ultima release disponibile, ad esempio:
sudo jdwos install jdwos-pmpp

# Rimozione Chirurgica del Wrapper selezionato
sudo jdwos remove jdwos-pmpp, ad esempio:
```

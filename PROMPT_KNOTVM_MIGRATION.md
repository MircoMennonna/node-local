# Prompt per Coding Agent: Migrazione Completa `node-local` -> `KnotVM` (.NET 8)

## Ruolo
Sei un coding agent senior C#/.NET.  
Devi ricreare **interamente** `node-local` (PowerShell) in C# con nome progetto **KnotVM**, mantenendo comportamento, filosofia e compatibilita operativa.

## Contesto e fonti (ordine di priorita)
Usa queste fonti in questo ordine quando c'e conflitto:
1. Codice runtime: `node-local.ps1`, `lib/**/*.ps1`
2. Template proxy: `templates/*.template`
3. Script lifecycle: `install.ps1`, `update.ps1`, `uninstall.ps1`
4. README e docs in `docs/`
5. README del nuovo progetto KnotVM (fornito dall'utente)

Regola: **code > docs**.

## Chiarimenti gia risolti
- `upgrade` e `downgrade` sono presenti come moduli (`lib/upgrade.ps1`, `lib/downgrade.ps1`) ma **non sono caricati ne instradati** in `node-local.ps1`.
- `debug` e citato nel README ma **non esiste comando runtime** nel router corrente.
- `docs/ANALISI_JUNCTION.md` e analisi esplorativa; l'implementazione attuale usa **proxy template-driven**, non junction/symlink.

## Obiettivo finale
Produrre KnotVM come **drop-in replacement funzionale** di node-local:
- Zero privilegi admin
- Configurazione basata su filesystem
- Isolamento installazioni per cartella
- Proxy generati da template
- Auto-sync dei comandi globali
- Supporto PowerShell/CMD/Git Bash

## Vincoli non negoziabili
- Windows-first (10/11, Server 2016+), .NET 8.0
- Messaggi CLI in **italiano**
- Nessun database/registry obbligatorio per lo stato core
- Nessun symlink/junction come meccanismo principale
- Stato persistito su file (`settings.txt`, `mode.txt`, cache zip)
- Path base compatibile: `%APPDATA%\\node-local`

## Architettura target (allineata a KnotVM)
```text
KnotVM/
├── src/
│   ├── KnotVM.CLI/
│   ├── KnotVM.Core/
│   └── KnotVM.Infrastructure/
├── templates/
└── tests/
```

Stack:
- .NET 8
- System.CommandLine
- Spectre.Console
- Microsoft.Extensions.DependencyInjection
- xUnit + Moq + FluentAssertions

## Contratto filesystem da mantenere
```text
%APPDATA%\node-local\
├── bin\                 # exe cli + proxy cmd/bash + shim exe
├── versions\            # una cartella per installazione/alias
├── cache\               # zip node scaricati
├── settings.txt         # nome installazione attiva
├── mode.txt             # isolated | override
└── bin\templates\       # template proxy
```

## Matrice comandi obbligatoria (parity runtime)
Implementa in `knotvm` almeno:
- `install <version> [--alias <name>] [--latest] [--latest-lts]`
- `list`
- `list-remote [--lts] [--all] [--limit <n>]`
- `use <installation>`
- `remove <installation>`
- `rename --from <old> --to <new>`
- `run "<comando completo>" --with-version <installation>`
- `sync [--force]`
- `cache --list | --clear | --clean`
- `version` / `--version`
- `help` / `--help`
- Modalita: `isolated` e `override` (supporta anche compat alias legacy stile `-OverrideNodejs`, `-SetLocalNodejs`)

Nota parity:
- Non rendere obbligatori `upgrade`, `downgrade`, `debug` nel primo rilascio parity, ma prepara estendibilita.

## Mappatura comportamento PowerShell -> C#

### 1) Configuration
Replica `ConfigurationClass`:
- `AppDataPath`, `VersionsPath`, `BinPath`, `CachePath`
- `SettingsFile`, `ModeFile`, `TemplatesPath`, `ScriptPath`, `LockFilePath`
- singleton service via DI

### 2) Installations domain
Replica `InstallationClass`/`Installations`:
- Scansione `versions/*` con validazione presenza `node.exe`
- Versione reale ottenuta eseguendo `node.exe --version`
- Installazione corrente letta da `settings.txt` (trim + gestione BOM)
- Alias = nome cartella
- Validazione nomi con caratteri invalidi Windows

### 3) Remote versions
Replica logica `getAllRemote()`:
- Endpoint `https://nodejs.org/dist/index.json`
- Merge tra remote, installazioni locali e cache zip
- Flag calcolati: `downloaded`, `cache`, `use`, `lts`, `current`
- `--lts`, `--limit`, `--all`

### 4) Download + Security + Cache
Replica `Network` + `security.ps1` + `cache.ps1`:
- URL zip: `https://nodejs.org/dist/v{version}/node-v{version}-win-{arch}.zip`
- Arch: `x64` o `x86`
- Cache lookup prima del download
- Verifica SHA256 via `SHASUMS256.txt`
- Verifica integrita zip prima dell'estrazione
- Salvataggio in cache dopo download riuscito
- Comando cache list/clear con flusso utente equivalente

### 5) Install flow
Replica `Install-NodeVersion`:
- prepare (validazione + collision detection)
- temp dir
- cache hit o download
- extract
- copy installazione
- cleanup
- messaggi stato step-by-step

### 6) Use / Version switch
Replica `Switch-NodeVersion`:
- verifica installazione esistente
- write `settings.txt` UTF-8 no BOM
- `sync --force` automatico dopo switch

### 7) Remove
Replica `Remove-NodeVersion`:
- conferma utente
- se installazione corrente: rimuovi `settings.txt` e pulisci proxy
- rimozione robusta directory (gestione percorsi lunghi)

### 8) Rename
Replica `Invoke-RenameAlias`:
- `--from`/`--to` obbligatori
- no rename se uguale
- no collisione
- se rinomini installazione attiva: aggiorna `settings.txt` e sync

### 9) Run temporaneo
Replica `Invoke-TemporaryCommand`:
- risoluzione comando in ordine:
  - `<versionPath>\<cmd>.exe`
  - `<versionPath>\<cmd>.cmd`
  - `<versionPath>\node_modules\.bin\<cmd>.cmd`
  - `<versionPath>\node_modules\.bin\<cmd>`
- override temporaneo PATH e NODE_PATH
- restore env finale
- propagazione exit code

### 10) Modes
Replica `isolated`/`override`:
- persistenza in `mode.txt` (default `isolated`)
- rigenerazione proxy completa (`sync --force`) al cambio modalita
- naming proxy:
  - isolated: `nlocal-*`
  - override: nomi standard (`node`, `npm`, `npx`, ecc.)

## Sistema proxy (critico)

### Template
Usa i template esistenti senza riscriverli:
- `generic-proxy.cmd.template`
- `package-manager.cmd.template`
- `generic-proxy.bash.template`
- `package-manager.bash.template`
- `node-shim.cs.template`

### Regole di generazione
- Proxy CMD: encoding ASCII
- Proxy Bash: UTF-8 no BOM + line ending LF
- Bash proxy generati solo se `bash` e disponibile nel PATH
- Conversione path Windows -> Git Bash (`C:\...` -> `/c/...`)

### Tipi proxy
- Core command proxy (node/npm/npx + altri command root)
- Package manager proxy (`npm`, `yarn`, `yarnpkg`, `pnpm`, `ni`, `nun`, `nup`, `bun`)
- Node shim `.exe` per precedenza su `node.cmd`

### Sync semantics
- `sync` senza force:
  - rimuove proxy dinamici command
  - mantiene manager
  - rigenera solo command proxy
- `sync --force`:
  - rimuove command + manager
  - rigenera tutto
- Pulizia finale:
  - se esiste `node.exe` proxy, elimina `node.cmd`
  - in isolated, se esiste `nlocal-node.exe`, elimina `nlocal-node.cmd`

### Post-command auto-sync package manager
Replica comportamento template package manager:
- se comando PM termina con successo
- e operazione globale (`-g`, `--global`, `global`)
- allora invoca `knotvm sync`

## CLI design in C#
Implementa con `System.CommandLine`:
- parser robusto opzioni/argomenti
- handler async
- mapping 1:1 dei flag principali esistenti
- output UX con `Spectre.Console`

## Eccezioni e gestione errori
Definisci gerarchia custom analoga:
- `KnotException` base
- `InstallationException`
- `AliasException`
- `NetworkException`

Ogni errore utente deve avere:
- messaggio chiaro in italiano
- hint operativo quando utile

## Script lifecycle (obbligatori)
Crea/aggiorna script PowerShell per deployment locale:
- `install.ps1`
- `update.ps1`
- `uninstall.ps1`

Comportamento atteso:
- install: copia binary + templates in `%APPDATA%\node-local\bin`, inizializza struttura, aggiorna PATH utente
- update: aggiorna binary/templates mantenendo installazioni
- uninstall: rimuove PATH entry e cartella `%APPDATA%\node-local`

## Testing richiesto

### Unit test minimi
- Configuration path resolution
- Installation discovery e current selection
- Alias validation
- Remote parsing e filtri `lts/limit/all`
- Cache lookup/save/clear
- Checksum validation
- Proxy generation (CMD + Bash)
- Mode switch behavior

### Integration/E2E minimi
1. `install` versione -> cartella creata
2. `use` -> `settings.txt` aggiornato + proxy rigenerati
3. `sync`/`sync --force` -> semantica corretta
4. `rename` installazione attiva -> settings + proxy coerenti
5. `remove` installazione attiva -> cleanup stato
6. `run` con alias/versione -> exit code propagato
7. `cache --list/--clear` funzionanti

## Piano esecuzione consigliato
1. Stabilizza Core model + Configuration + Interfaces
2. Implementa Infrastructure (filesystem/network/cache/security)
3. Implementa ProxyManager completo (CMD/Bash/Shim)
4. Implementa Version/Installation services
5. Implementa CLI commands parity
6. Implementa script install/update/uninstall
7. Copertura test + hardening edge cases

## Definition of Done
Considera la migrazione completata solo se:
- tutti i comandi parity sopra funzionano
- proxy CMD/Bash e shim exe sono generati correttamente
- mode isolated/override funziona end-to-end
- download+checksum+cache funzionano
- messaggi utente sono in italiano
- test unit/integration passano
- `dotnet build`, `dotnet test`, `dotnet run --project src/KnotVM.CLI` ok

## Deliverable finale richiesto
Quando hai finito, produci:
1. Codice completo nei progetti `CLI/Core/Infrastructure`
2. Test automatici
3. Script lifecycle
4. Documento `docs/CSHARP_MIGRATION.md` con:
   - mapping modulo-per-modulo PS -> C#
   - gap residui
   - decisioni architetturali prese

Obiettivo: KnotVM deve comportarsi come node-local attuale, con architettura C# solida e manutenibile.

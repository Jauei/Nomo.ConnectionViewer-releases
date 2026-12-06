<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/nomo-wordmark-light.png">
    <img src="assets/nomo-wordmark-dark.png" alt="NOMO Connection Viewer" width="340">
  </picture>
</p>

<h3 align="center">Desktopový správce databází (PostgreSQL, Oracle, Redis) + zabezpečený MCP server pro AI agenty</h3>

<p align="center">
  <a href="https://github.com/Jauei/Nomo.ConnectionViewer-releases/releases/latest/download/NomoConnectionViewer-win-Setup.exe"><strong>⬇ Stáhnout pro Windows (Setup.exe)</strong></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/Jauei/Nomo.ConnectionViewer-releases/releases/latest/download/NomoConnectionViewer-win-Portable.zip">Windows Portable (.zip)</a>
  &nbsp;·&nbsp;
  <a href="https://github.com/Jauei/Nomo.ConnectionViewer-releases/releases/latest/download/NomoConnectionViewer.AppImage">Linux (.AppImage)</a>
  &nbsp;·&nbsp;
  <a href="https://github.com/Jauei/Nomo.ConnectionViewer-releases/releases">Všechny verze</a>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="screenshots/06-dark.png">
    <img src="screenshots/02-query-results.png" alt="NOMO Connection Viewer – SQL editor a výsledky" width="100%">
  </picture>
</p>

---

## Stažení a instalace

| Platforma | Balíček | Instalace | Automatické aktualizace |
|---|---|---|---|
| **Windows (x64)** | [`NomoConnectionViewer-win-Setup.exe`](https://github.com/Jauei/Nomo.ConnectionViewer-releases/releases/latest/download/NomoConnectionViewer-win-Setup.exe) | Spusť `.exe` (nevyžaduje admin práva, instaluje se do `%LOCALAPPDATA%\NomoConnectionViewer\`). Obsahuje GUI `nomo-gui.exe` i CLI/MCP `nomo.exe`. | Ano (Velopack delta patche + banner v aplikaci) |
| **Windows Portable** | [`NomoConnectionViewer-win-Portable.zip`](https://github.com/Jauei/Nomo.ConnectionViewer-releases/releases/latest/download/NomoConnectionViewer-win-Portable.zip) | Rozbal kamkoliv a spusť `nomo-gui.exe`. | Ruční stažení |
| **Linux (x64)** | [`NomoConnectionViewer.AppImage`](https://github.com/Jauei/Nomo.ConnectionViewer-releases/releases/latest/download/NomoConnectionViewer.AppImage) | `chmod +x NomoConnectionViewer.AppImage && ./NomoConnectionViewer.AppImage` | Ano (Velopack) |

> Aplikace se automaticky přizpůsobuje **světlému i tmavému režimu** operačního systému.

---

## Co NOMO umí

### Práce s databázemi (GUI + CLI)
- **PostgreSQL, Oracle a Redis** v jednom nástroji – Oracle používá managed ODP.NET (není potřeba instalovat Oracle Instant Client).
- **SQL editor** se zvýrazněním syntaxe, spuštěním příkazu pod kurzorem (`Ctrl+Enter`) i celého skriptu (`F5`), podporou Oracle PL/SQL bloků (`/`), `DBMS_OUTPUT` a zobrazením chyb kompilace z `ALL_ERRORS`.
- **Bezpečné transakce**: výchozí režim *Auto-commit* nebo ruční transakce s odznakem `TX`, `Commit` / `Rollback`, savepointem pro každý příkaz na PostgreSQL (`ON_ERROR_ROLLBACK`), detekcí implicitního commitu DDL na Oracle a ochranou produkčních připojení (`PROD`).
- **EXPLAIN & Analyze** (`Ctrl+E` / `Ctrl+Shift+E`): zobrazení plánu vykonání (PostgreSQL včetně `ANALYZE, BUFFERS` vždy vráceného rollbackem; Oracle `DBMS_XPLAN.DISPLAY`).
- **Hledání v datech** (`Ctrl+Shift+F`): fulltextové i číselné vyhledávání napříč tabulkami schématu (PostgreSQL, Oracle) i hodnotami klíčů (Redis) s přímým proklikem na nalezený záznam.
- **Export výsledků**: CSV (RFC 4180), typově věrný JSON a SQL `INSERT` (pro vybrané i všechny řádky).
- **Prohlížeč Redis klíčů**: přepínání databází (`db0`–`db15`), neblokující `SCAN` s filtrem, prohlížení a úprava hodnot (string + formátování JSON, hash, list, set, zset, stream) a správa TTL.
- **SSH tunely**: vestavěné tunelování přes jump/bastion hosta (heslo nebo OpenSSH/PEM privátní klíč + volitelný SHA-256 fingerprint pinning) transparentně pro PostgreSQL, Oracle i Redis.
- **Šifrovaný export a import připojení** (`.nomo`, AES-256-GCM + PBKDF2-SHA256) chráněný ověřením účtu OS před exportem hesel, plus import z MCP `servers.json`.

### Zabezpečený MCP server pro AI agenty
- **Samostatný proces (`nomo mcp`)** – sdílí konfiguraci i hesla s GUI a funguje i při zavřeném GUI.
- **5 úrovní přístupu pro každé připojení**: `hidden` (výchozí) → `metadata` → `read` → `write` (zkušební běh s rollbackem, pokud agent nepožádá o commit) → `full`.
- **Tři vrstvy ochrany**: SQL/Redis klasifikátor (včetně kontroly Oracle `PRAGMA AUTONOMOUS_TRANSACTION`), databázová read-only transakce a volitelný samostatný DB účet pro agenty s kontrolou reálných oprávnění.
- **Fronta schvalování v GUI** (`Ctrl+Shift+A`): u vybraných připojení čeká každý měnící příkaz od agenta na schválení nebo zamítnutí člověkem v reálném čase (včetně CLI `nomo approvals`).
- **Maskování citlivých sloupců**: glob vzory (`*password*`, `email`, `iban`, `users.ssn`, PII presety) a režimy `Full` / `Partial` / `Hash` v dotazech i při hledání v datech.
- **Sdílená historie** s nastavitelnou retencí – vidíš vše, co spustili agenti, GUI i CLI.

### Aktualizace bez starostí
- **Automatické aktualizace aplikace (Velopack)**: při startu aplikace sama zkontroluje novou verzi, nabídne stažení malého delta balíčku v horním banneru a před restartem ohlídá rozpracované ruční transakce.
- **Aktualizace databázových driverů jedním klikem**: aktualizace `Npgsql`, `Oracle.ManagedDataAccess.Core` a `StackExchange.Redis` přímo z NuGetu v izolovaném `AssemblyLoadContext` okamžitě bez restartu aplikace (včetně rollbacku na výchozí verzi).

---

## Ukázky rozhraní

### SQL editor, strom objektů a tmavý režim
![Tmavý režim a SQL editor](screenshots/06-dark.png)

### EXPLAIN plán vykonání a hledání v datech
| EXPLAIN / Analyze | Hledání v datech (PG / Oracle / Redis) |
|---|---|
| ![EXPLAIN plán](screenshots/11-explain-plan.png) | ![Hledání v datech](screenshots/12-data-search.png) |

### Prohlížeč Redis klíčů
![Redis browser](screenshots/10-redis-browser.png)

### Nastavení přístupu pro AI agenty, maskování sloupců a fronta schvalování
| Přístup MCP & maskování citlivých sloupců | Fronta schvalování v GUI |
|---|---|
| ![MCP přístup a maskování](screenshots/11-connection-agents.png) | ![Fronta schvalování](screenshots/14-approvals-queue.png) |

### Aktualizace aplikace a databázových driverů
![Updates & Drivers](screenshots/13-updates-drivers.png)

---

## Napojení MCP serveru (Claude Code, Codex, MCP hub)

Po instalaci na Windows najdeš CLI a MCP server v:

```text
%LOCALAPPDATA%\NomoConnectionViewer\current\nomo.exe
```

Registrace do `servers.json` / konfigurace agenta:

```json
{
  "mcpServers": {
    "nomo": {
      "command": "C:\\Users\\<tvoje-jmeno>\\AppData\\Local\\NomoConnectionViewer\\current\\nomo.exe",
      "args": ["mcp"]
    }
  }
}
```

Užitečné CLI příkazy:

```powershell
nomo connections list
nomo connections import $HOME\.mcp\servers.json --dry-run
nomo approvals list
nomo drivers check
nomo paths
```

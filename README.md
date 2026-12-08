# Claude Deck

**Vzdálené ovládání Claude Code z telefonu, tabletu i prohlížeče.** Claude Code sessions běží na tvém Macu (experimentálně i na Windows) a Claude Deck ti je zpřístupní odkudkoli: zakládáš je, píšeš Claudovi, schvaluješ nástroje, díváš se na změny v kódu a dostáváš notifikace, když na tebe něco čeká.

Tohle repozitář obsahuje **instalační balíčky** a návod. Stažení: [Releases](https://github.com/oonnddrraass/claude-deck-releases/releases).

> **Stav: beta.** Na Macu je Deck v každodenním provozu. **Windows je experimentální** – instalace i provoz zatím nebyly ověřené na skutečném počítači; zpětnou vazbu uvítáme v [Issues](https://github.com/oonnddrraass/claude-deck-releases/issues).

## Obsah

- [Co Claude Deck umí](#co-claude-deck-umí)
- [Jak to funguje](#jak-to-funguje)
- [Co potřebuješ](#co-potřebuješ)
- [Instalace na Mac](#instalace-na-mac)
- [Instalace na Windows (beta)](#instalace-na-windows-beta)
- [Přístup z telefonu přes Tailscale](#přístup-z-telefonu-přes-tailscale)
- [Spárování zařízení](#spárování-zařízení)
- [Aktualizace](#aktualizace)
- [Bezpečnost a soukromí](#bezpečnost-a-soukromí)
- [Kde jsou data](#kde-jsou-data)
- [Odinstalace](#odinstalace)
- [Řešení problémů](#řešení-problémů)

## Co Claude Deck umí

- **Sessions odkudkoli** – zakládej Claude Code sessions ve svých projektech, piš Claudovi, posílej mu fotky, soubory a videa, vracej se ke starším konverzacím. Každá session může běžet ve vlastním git worktree, takže jich může pracovat víc najednou.
- **Schvalování** – dotazy na povolení nástrojů, otázky a plány schvaluješ jedním klepnutím; push do gitu vždy potvrzuješ ty.
- **Notifikace** – push notifikace na iPhone, iPad i do prohlížeče, když Claude skončí nebo na tebe čeká. Stejně tak tečka a zvuk v otevřené aplikaci.
- **Kód pod kontrolou** – záložky Změny (diff), Soubory, Terminál a Náhled běžícího dev serveru; stav pull requestů a CI, komentáře z review, automatická oprava padajícího CI.
- **Organizace** – skupiny, barvy, podřízené sessions, fulltextové hledání v konverzacích, šablony, plánované a opakované úkoly.
- **Claude Code nastavení** – MCP servery (přihlášení, vypnutí), pravidla povolení, CLAUDE.md a paměť, hooky, výběr modelu.
- **Limity** – spotřeba tokenů a 5hodinové okno předplatného.
- **Velká obrazovka** – na počítači sloupce a panely vedle sebe, klávesové zkratky, ⌘K paleta.
- **iOS simulátor** (Mac) – náhled simulátoru s ovládáním přímo v session, která s ním pracuje.

Podrobný manuál je přímo v aplikaci v záložce **Info**.

## Jak to funguje

```
 iPhone / iPad / prohlížeč                    tvůj Mac (nebo PC)
 ┌──────────────────────┐   Tailscale    ┌──────────────────────────────────────┐
 │  Claude Deck (PWA)   │ ─────────────▶ │  tailscale serve  →  127.0.0.1:4317   │
 └──────────────────────┘   (HTTPS,      │  Claude Deck server                    │
                            jen tvůj     │   └─ Claude Agent SDK → Claude Code    │
                            tailnet)     │        (tvoje předplatné Claude)       │
                                         └──────────────────────────────────────┘
```

- Na počítači běží **Claude Deck server** jako služba na pozadí (na Macu launchd, na Windows naplánovaná úloha). Spouští sessions přes **Claude Agent SDK** – stejný Claude Code, jaký máš v terminálu, se stejnými nastaveními, MCP servery a CLAUDE.md.
- Claude pracuje přes tvoje **předplatné Claude** (Pro nebo Max) a přihlášení Claude Code, **nikdy přes API klíč**. Deck případné API klíče v prostředí schválně ignoruje, takže se nic neplatí navíc.
- Server naslouchá **jen na `127.0.0.1`**. Z telefonu se k němu dostaneš přes **Tailscale** (soukromá síť mezi tvými zařízeními), nikdy z veřejného internetu.
- Aplikace je **PWA** – webová aplikace, kterou si na iPhonu přidáš na plochu. Nic se neinstaluje z App Store.
- Každé zařízení se jednou **spáruje** šestimístným kódem, který jde vytvořit jen přímo na počítači.

## Co potřebuješ

| | |
|---|---|
| **Počítač** | macOS (Apple Silicon i Intel), nebo Windows 10/11 x64 (beta) |
| **Node.js 22+** | Mac: [nodejs.org](https://nodejs.org) nebo `brew install node`; Windows: `winget install OpenJS.NodeJS.LTS` (verze **x64**) |
| **Claude Code** | nainstalovaný a **přihlášený k předplatnému** – jednou spusť `claude` a přihlas se |
| **Tailscale** | na počítači i na telefonu, stejný účet – [tailscale.com](https://tailscale.com/download) |
| **Git** | pro práci s repozitáři (Windows: `winget install Git.Git`) |

Volitelné nástroje (bez nich Deck běží, jen daná funkce chybí):

| Nástroj | K čemu |
|---|---|
| `tmux` (Mac: `brew install tmux`) | záložka **Terminál** na Macu |
| `ffmpeg` (`brew install ffmpeg`, `winget install Gyan.FFmpeg`) | klíčové snímky z přiložených videí |
| `gh` / `glab` / `az` (přihlášené) | stav PR / MR, CI a komentáře (GitHub / GitLab / Azure DevOps) |
| Xcode | iOS simulátor (jen Mac) |

## Instalace na Mac

V Terminálu:

```sh
curl -fsSL https://github.com/oonnddrraass/claude-deck-releases/releases/latest/download/install.sh | sh
```

Skript:

1. ověří macOS a Node.js 22+,
2. stáhne poslední verzi pro tvůj Mac a ověří její kontrolní součet (`SHA256SUMS`),
3. nainstaluje ji do `~/Library/Application Support/Claude Deck/app`,
4. spustí Claude Deck jako službu (spouští se sám po přihlášení a po pádu se restartuje),
5. vypíše **párovací kód**.

Konkrétní verze: `curl -fsSL …/install.sh | sh -s -- 1.0.0-beta.2`. Opakované spuštění instalaci opraví nebo aktualizuje.

Pak otevři v prohlížeči na Macu `http://127.0.0.1:4317`, zadej kód a pokračuj [přístupem z telefonu](#přístup-z-telefonu-přes-tailscale).

Deck drží Mac vzhůru, dokud nějaká session pracuje. Se zavřeným víkem na baterii ale Mac usne.

## Instalace na Windows (beta)

V PowerShellu (**bez** administrátora):

```powershell
irm https://github.com/oonnddrraass/claude-deck-releases/releases/latest/download/install.ps1 | iex
```

Skript ověří Node.js 22+ (x64), stáhne poslední verzi pro Windows, ověří kontrolní součet, nainstaluje ji do `%LOCALAPPDATA%\Claude Deck\app`, zaregistruje naplánovanou úlohu **„Claude Deck“** (spouští se po přihlášení, běží skrytě) a vypíše párovací kód.

- Konkrétní verze: `& ([scriptblock]::Create((irm …/install.ps1))) -Version 1.0.0-beta.2`
- Na Windows na ARM (např. Parallels na Macu s Apple Silicon) nainstaluj **x64** Node.js – balíček je jen pro x64 a běží v emulaci.
- Volitelně PowerShell 7 (`winget install Microsoft.PowerShell`) – Terminál ho pak použije místo Windows PowerShellu 5.1.

Pak otevři `http://127.0.0.1:4317`, zadej kód a pokračuj přístupem z telefonu (níže, stejné jako na Macu).

## Přístup z telefonu přes Tailscale

Jednou v [Tailscale admin konzoli](https://login.tailscale.com/admin/dns) → **DNS** zapni **MagicDNS** a **HTTPS Certificates**. Pak na počítači:

```sh
tailscale serve --bg --https=443  http://127.0.0.1:4317   # Claude Deck
tailscale serve --bg --https=8443 http://127.0.0.1:4318   # záložka Náhled (volitelné)
```

Adresu Decku zjistíš přes `tailscale serve status` – vypadá jako `https://<jméno-počítače>.<tailnet>.ts.net`. Pravidla přežijí restart.

**Na iPhonu / iPadu:**

1. Otevři adresu v Safari.
2. **Sdílet → Přidat na plochu** a aplikaci otevři z plochy (jen tak chodí push notifikace).
3. Spáruj ji kódem (viz níže) a povol notifikace.

**Doporučeno – zámek na tvoji identitu.** Do `config.json` v datové složce (viz [Kde jsou data](#kde-jsou-data)) zapiš svůj Tailscale login:

```json
{ "tailscaleLogin": "tvuj-login@example.com" }
```

Login zjistíš z `tailscale status --json` (pole `LoginName`). Pak Deck pustí jen požadavky od tebe a přes `tailscale serve` – i na samotném počítači ho otevírej přes adresu `https://….ts.net`. Po změně `config.json` Deck restartuj.

> **Nikdy nepoužívej `tailscale funnel`.** Claude Deck má terminál a přístup k souborům – nesmí být na veřejném internetu.

## Spárování zařízení

Každé zařízení (telefon, tablet, další prohlížeč) se páruje šestimístným kódem, který platí 5 minut. Kód vytvoříš **jen na počítači**:

```sh
# Mac
node "$HOME/Library/Application Support/Claude Deck/app/current/server/dist/pair.js"
```

```powershell
# Windows
node "$env:LOCALAPPDATA\Claude Deck\app\current\server\dist\pair.js"
```

Aplikace přidaná na plochu iPhonu má vlastní úložiště – kód zadej až v ní, ne v Safari. Po 5 chybných kódech za sebou se párování na 15 minut zablokuje. Spárovaná zařízení spravuješ v **Nastavení › Zařízení**.

## Aktualizace

Deck se o nových verzích dozví sám (při startu a pak každých 6 hodin) a ukáže je v **Nastavení › O aplikaci** i jako novinku. **Aktualizovat** novou verzi stáhne, ověří kontrolní součet a nainstaluje, jakmile žádná session nepracuje. Před aktualizací zálohuje databázi; když se nová verze nespustí, vrátí se sama na předchozí.

Instalaci jde kdykoli opravit nebo aktualizovat i opětovným spuštěním instalačního příkazu.

## Bezpečnost a soukromí

- **Žádný cloud Claude Decku.** Všechno běží na tvém počítači; data neopouštějí tvoje zařízení kromě komunikace Claude Code s Anthropic (stejně jako v terminálu) a push notifikací, které jdou šifrovaně přes push služby Apple / Google / Mozilla.
- **Jen tvoje síť.** Server naslouchá na `127.0.0.1`; zvenku jen přes Tailscale. S `tailscaleLogin` jen pro tvoji identitu.
- **Párování jen lokálně.** Párovací kód vznikne jen na počítači; zařízení dostane vlastní token, který jde v Nastavení kdykoli odebrat.
- **Push do gitu schvaluješ ty** – Claude v Decku nepushne bez tvého potvrzení.
- **Ověřené balíčky.** Instalátor i aktualizace kontrolují SHA-256 balíčku proti `SHA256SUMS` z releasu.
- Claude má na počítači stejná oprávnění jako v terminálu – řiď je pravidly povolení Claude Code (v Decku **Nastavení › Povolená pravidla** a ⋯ session › **Pravidla projektu**).

## Kde jsou data

| | Mac | Windows |
|---|---|---|
| Data (databáze, nastavení, přílohy) | `~/Library/Application Support/Claude Deck/` | `%LOCALAPPDATA%\Claude Deck\` |
| Aplikace | `…/Claude Deck/app/current` | `%LOCALAPPDATA%\Claude Deck\app\current` |
| Nastavení serveru | `…/Claude Deck/config.json` | `%LOCALAPPDATA%\Claude Deck\config.json` |
| Log | `~/Library/Logs/Claude Deck/server.log` | `%LOCALAPPDATA%\Claude Deck\Logs\server.log` |

Konverzace samotné ukládá Claude Code jako obvykle do `~/.claude/projects/`. Velikost a úklid příloh: **Nastavení › Mac** (na Windows **Počítač**) **› Data Claude Decku**.

Nejdůležitější klíče `config.json` (po změně Deck restartuj):

| Klíč | Výchozí | Význam |
|---|---|---|
| `port` | `4317` | port serveru (vždy jen `127.0.0.1`) |
| `roots` | `["~/Projects"]` | složky, ve kterých jde zakládat sessions a procházet soubory |
| `tailscaleLogin` | `null` | tvůj Tailscale login – zámek přístupu na tvoji identitu |
| `idleMinutes` | `30` | po jak dlouhé nečinnosti se proces session uspí (konverzace zůstává) |
| `attachmentMaxMb` | `500` | největší velikost jedné přílohy |

## Odinstalace

Odebere službu, data a nastavení zůstanou:

```sh
# Mac
"$HOME/Library/Application Support/Claude Deck/app/current/scripts/service/uninstall.sh"
```

```powershell
# Windows
powershell -ExecutionPolicy Bypass -File "$env:LOCALAPPDATA\Claude Deck\app\current\scripts\service-windows\uninstall.ps1"
```

Úplné odstranění včetně dat: smaž pak složku dat z tabulky výše (Mac i `~/Library/Logs/Claude Deck`) a pravidla `tailscale serve --https=443 off` a `tailscale serve --https=8443 off`.

## Řešení problémů

| Příznak | Co zkusit |
|---|---|
| Aplikace hlásí „Mac je nedostupný“ | Počítač neusnul? Běží Tailscale na obou zařízeních? `tailscale serve status` ukazuje pravidlo pro 443? Podívej se do logu. |
| Sessions hlásí chybu přihlášení | V terminálu spusť `claude` a přihlas se znovu k předplatnému. |
| Všechny požadavky končí 401 | `tailscaleLogin` neodpovídá tvému loginu, nebo Deck otevíráš mimo `https://….ts.net`. |
| „Příliš mnoho chybných pokusů“ při párování | Počkej 15 minut a vytvoř nový kód. |
| Notifikace nechodí | Na iPhonu jen v aplikaci z plochy; zkontroluj **Nastavení › Upozornění** a pošli zkušební notifikaci. |
| Terminál nejde otevřít (Mac) | Chybí `tmux`: `brew install tmux`. |
| Náhled se z telefonu nenačte | Chybí `tailscale serve --bg --https=8443 http://127.0.0.1:4318`. |
| Aktualizace selhala | **Nastavení › O aplikaci** napíše důvod; instalaci opraví nové spuštění instalačního příkazu. |
| Tailscale nefunguje s firemní VPN | VPN, která posílá veškerý provoz přes sebe, odřízne Tailscale – je potřeba pro něj výjimka ve VPN. |

Něco nefunguje? Založ [Issue](https://github.com/oonnddrraass/claude-deck-releases/issues) s verzí (Nastavení › O aplikaci), systémem a koncem logu.

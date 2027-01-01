<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/ipquay-lockup-dark-bg.svg">
    <source media="(prefers-color-scheme: light)" srcset="assets/ipquay-lockup-light-bg.svg">
    <img alt="IPquay" src="assets/ipquay-lockup-light-bg.png" width="248">
  </picture>
</p>

<p align="center"><a href="README.md">English</a> · <a href="README.ru.md">Русский</a> · <a href="README.zh-CN.md">简体中文</a> · <a href="README.es.md">Español</a> · <a href="README.pt-BR.md">Português (Brasil)</a> · <a href="README.de.md">Deutsch</a> · <a href="README.fr.md">Français</a> · <a href="README.ja.md">日本語</a> · <a href="README.ko.md">한국어</a> · <a href="README.tr.md">Türkçe</a> · <a href="README.uk.md">Українська</a></p>

# ipq — Eine dedizierte IP für KI-Entwicklungstools

**[Claude Code](docs/claude-code.md) · [Codex CLI](docs/codex-cli.md) · [Cursor](docs/cursor.md) · [Antigravity](docs/antigravity.md)**

Starte Codex mit einer dedizierten IP. Browser, Videoanrufe und andere Apps nutzen weiter deine normale Verbindung. Mit `ipq` wählst du unter macOS, Linux und Windows, welche Tools den HTTPS-Proxy verwenden.

**[24 Stunden kostenlos mit polnischer IP · Ohne Kreditkarte](https://ipquay.com/de/plans?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=readme_de_trial)**<br>
[5,99 USD für 30 Tage](https://ipquay.com/de/plans?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=readme_de_pricing) · [Einrichtung](https://ipquay.com/de/for-ai-tools?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=readme_de_setup) · [Fehlerbehebung](docs/troubleshooting.md)

## Schnellstart: `ipq`-CLI

### 1. Installieren

**macOS / Linux:**

```bash
curl -fsSL https://ipquay.com/install.sh | bash
```

**Windows (PowerShell):**

```powershell
irm https://ipquay.com/install.ps1 | iex
```

### 2. Anmelden und Testphase oder Tarif aktivieren

```bash
ipq login
```

Wenn du schon einen Tarif hast, überspringe diesen Schritt. Unter macOS und Linux startet der folgende Befehl den Test mit polnischer IP, sofern verfügbar. Unter Windows aktivierst du ihn nach dem Koppeln im Browser.

```bash
ipq trial --activate
```

Prüfe das Land deines Tarifs und die erkannten Programme.

```bash
ipq account
ipq targets
```

### 3. Gateway-Verbindung prüfen

Ersetze `PL` durch das Land deines Tarifs (`PL`, `DE` oder `FR`):

```bash
ipq cli --country PL --check-gateway --json
```

Ein Ergebnis „reachable“ bestätigt nur die Verbindung zum Gateway. Es zeigt nicht deine Ausgangs-IP an.

### 4. Ein Tool über `ipq` starten

Führe `ipq targets` aus, um zu sehen, welche Tools deine installierte Version unterstützt. Beende eine Desktop-App vollständig, bevor du sie neu startest. Die Kurzanleitungen im Verzeichnis `docs/` sind auf Englisch.

| Tool und Anleitung | Startbefehl |
| --- | --- |
| [Claude Code](docs/claude-code.md) | `ipq cli --country PL claude-cli` |
| [Codex CLI](docs/codex-cli.md) | `ipq cli --country PL codex-cli` |
| [Cursor](docs/cursor.md) | `ipq app --country PL cursor-desktop` |
| [Antigravity CLI](docs/antigravity.md) | `ipq cli --country PL antigravity-cli` |
| [Antigravity Desktop](docs/antigravity.md) | `ipq app --country PL antigravity-desktop` |
| [OpenCode CLI](docs/opencode.md) | `ipq cli --country PL opencode-cli` |
| [Grok CLI](docs/grok-cli.md) | `ipq cli --country PL grok-cli` |

Der Proxy gilt für die ausgewählte App. Die Anmeldung im Browser nutzt dessen eigene Verbindung. Du brauchst ein eigenes Konto beim KI-Anbieter.

## Wie `ipq` den Datenverkehr isoliert

- **macOS (Apple Silicon, macOS 15+):** nutzt die System-Sandbox für unterstützte CLI-Starts.
- **Linux:** nutzt Netzwerk-Namespaces über `bubblewrap` für unterstützte CLI-Starts.
- **Windows und Editoren:** nutzt die Proxy-Einstellungen der Anwendung. Unter Windows erhalten Programme Proxy-Einstellungen, ohne dass eine Firewall-Regel des Betriebssystems direkte Verbindungen blockiert. Cursor erhält beim Start Regeln zur Proxy-Auswahl; lass das `ipq`-Terminal während der Editor-Sitzung geöffnet.

> > **Anmeldung im Browser:** Wenn ein CLI-Tool oder Editor eine OAuth-Anmeldeseite im Systembrowser öffnet, übernimmt der Browser diese Anfrage. Aktiviere die IPquay-Chrome-Erweiterung im selben Land (`PL`, `DE` oder `FR`) und prüfe den Status deiner Ausgangs-IP, von DNS und WebRTC unter [ipquay.com/de/ip-check](https://ipquay.com/de/ip-check?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=readme_de_body).

## Was IPquay umfasst (ein Konto)

- **`ipq`-CLI-Router (macOS, Linux, Windows):** Proxy-Routing pro Tool für:
  - **CLI-Tools:** Claude Code, Codex CLI, Antigravity CLI, OpenCode CLI, Grok CLI, Mistral Vibe, Amazon Q CLI.
  - **Editoren und Apps:** Cursor, Windsurf, Zed, Claude, Codex, Antigravity, OpenCode, Grok Bot, DeepSeek Harness, Amazon Q.
- **Dedizierte europäische IP:** Polen (`PL`), Deutschland (`DE`) oder Frankreich (`FR`). Im Full Plan ist die Ausgangs-IP persönlich und wird während der Tariflaufzeit nur von dir genutzt. Scheitert die Zuweisung, ist keine Verbindung möglich. Ein Länderwechsel oder das Auslaufen des Tarifs kann die Adresse ändern.
- **Chrome-Erweiterung (Manifest V3):** Funktioniert in Google Chrome, Brave, Microsoft Edge und Arc. Unterstützt die Modi *Ganzer Browser* und *Ausgewählte Websites*, die Anpassung von Browsersprache und Zeitzone, Schutz vor WebRTC-/DNS-Leaks und einen Kill Switch, der die Verbindung bei einem Fehler trennt.
- **Preise:** Berechtigte Nutzer können eine 24-Stunden-Testphase in Polen ohne Zahlungskarte aktivieren, je nach Verfügbarkeit. Die Registrierung allein startet die Testphase nicht. Der Full Plan kostet **$5.99 für 30 Tage** als Einmalzahlung (kein Abonnement, keine automatische Verlängerung).

<p align="center">
  <a href="https://ipquay.com/de/for-ai-tools?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=repository&amp;utm_content=readme_de_preview"><img alt="IPquay-Vorschau" src="assets/ipquay-showcase-preview-en.gif" width="640"></a>
</p>

## Offizielle Anleitungen und Links

- [Einrichtung](https://ipquay.com/de/for-ai-tools?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=readme_de_guide)
- [Fehlerbehebung](docs/troubleshooting.md)
- [Proxy-Einrichtung für Claude Code](https://ipquay.com/articles/claude-code-proxy-setup/?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=readme_de_guide)
- [Proxy-Einrichtung für Codex CLI](https://ipquay.com/articles/codex-cli-proxy-setup/?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=readme_de_guide)
- [Proxy-Einrichtung für Cursor](https://ipquay.com/articles/cursor-proxy-setup/?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=readme_de_guide)
- [Proxy für CLI-Tools](https://ipquay.com/de/articles/proxy-for-cli-tools/?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=readme_de_guide)
- [Anleitung zum Chrome-Proxy für ausgewählte Websites](https://ipquay.com/de/articles/chrome-proxy-selected-sites/?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=readme_de_guide)
- [Kostenlose Tests auf IP-, DNS- und WebRTC-Leaks](https://ipquay.com/de/ip-check?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=readme_de_guide)
- Produktreferenz für Assistenten: https://ipquay.com/llms.txt
- Support: support@ipquay.com

Dieses Repository enthält **nur Dokumentation**. Es enthält nicht den Quellcode von `ipq`.

## Haftungsausschluss

IPquay ist ein unabhängiges Netzwerk-Routing-Tool und steht in keiner Verbindung zu Anthropic, OpenAI, Cursor, Google, xAI oder einem anderen genannten Drittanbieterdienst und wird von diesen weder unterstützt noch gesponsert. Nutze IPquay stets im Einklang mit geltendem Recht und den Nutzungsbedingungen (Terms of Service) des jeweiligen Dienstes.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/ipquay-lockup-dark-bg.svg">
    <source media="(prefers-color-scheme: light)" srcset="assets/ipquay-lockup-light-bg.svg">
    <img alt="IPquay" src="assets/ipquay-lockup-light-bg.png" width="420">
  </picture>
</p>

<p align="center"><a href="README.md">English</a> · <a href="README.ru.md">Русский</a> · <a href="README.zh-CN.md">简体中文</a> · <a href="README.es.md">Español</a> · <a href="README.pt-BR.md">Português (Brasil)</a> · <a href="README.de.md">Deutsch</a> · <a href="README.fr.md">Français</a> · <a href="README.ja.md">日本語</a> · <a href="README.ko.md">한국어</a> · <a href="README.tr.md">Türkçe</a> · <a href="README.uk.md">Українська</a></p>

# IPquay — Chrome-Erweiterung + ipq-CLI-Tool: dedizierte IP für Claude Code, Codex CLI, Cursor und Antigravity

[Produkt & Einrichtung für KI-Tools](https://ipquay.com/de/for-ai-tools?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=readme_de_nav) · [Chrome Web Store](https://chromewebstore.google.com/detail/ipquay/jnkhekabjllfmokkhaomaobpfngfiakn) · [Preise](https://ipquay.com/de/plans?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=readme_de_nav)

**IPquay** sind zwei Produkte in einem Konto: eine **Browser-Erweiterung für Chrome/Chromium** und das **`ipq`-Tool für CLI und Desktop-Apps**. Zusammen bilden sie einen Proxy mit dedizierter IP für Chrome und das Terminal. Leite ganz Chrome oder nur ausgewählte Websites über die Erweiterung und einzelne CLI-Tools oder Desktop-Apps mit `ipq`, ohne ein systemweites VPN einzuschalten. Alles andere auf deinem Computer bleibt auf deiner normalen Verbindung.

Dieses Repository enthält **nur Dokumentation**. Es enthält nicht den Quellcode von `ipq`.

IPquay ist ein HTTPS-**Netzwerk-Proxy** mit dedizierter IP. Deine CLI-Tools und Desktop-Editoren behalten ihre offiziellen API-Endpunkte und die OAuth-Anmeldung. IPquay stellt keine Modell-API, kein OAuth-Relay und kein API-Gateway von Drittanbietern bereit.

<p align="center">
  <a href="https://ipquay.com/de/?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=repository&amp;utm_content=readme_de_preview"><img alt="IPquay-Vorschau" src="assets/ipquay-showcase-preview-en.gif" width="640"></a>
</p>

## Was IPquay umfasst (ein Konto)

- **Dedizierte europäische IP:** Polen (`PL`), Deutschland (`DE`) oder Frankreich (`FR`). Im Full Plan ist die Ausgangs-IP persönlich und wird während der Tariflaufzeit nur von dir genutzt. Scheitert die Zuweisung, ist keine Verbindung möglich. Ein Länderwechsel oder das Auslaufen des Tarifs kann die Adresse ändern.
- **Chrome-Erweiterung (Manifest V3):** Funktioniert in Google Chrome, Brave, Microsoft Edge und Arc. Unterstützt die Modi *Ganzer Browser* und *Ausgewählte Websites*, die Anpassung von Browsersprache und Zeitzone, Schutz vor WebRTC-/DNS-Leaks und einen Kill Switch, der die Verbindung bei einem Fehler trennt.
- **`ipq`-CLI-Router (macOS, Linux, Windows):** Proxy-Routing pro Tool für:
  - **CLI-Tools:** Claude Code, Codex CLI, Antigravity CLI, OpenCode CLI, Grok CLI, Mistral Vibe, Amazon Q CLI.
  - **Editoren und Apps:** Cursor, Windsurf, Zed, Claude, Codex, Antigravity, OpenCode, Grok Bot, DeepSeek Harness, Amazon Q.
- **Preise:** Berechtigte Nutzer können eine 24-Stunden-Testphase in Polen ohne Zahlungskarte aktivieren, je nach Verfügbarkeit. Die Registrierung allein startet die Testphase nicht. Der Full Plan kostet **$5.99 für 30 Tage** als Einmalzahlung (kein Abonnement, keine automatische Verlängerung). Krypto-Zahlung wird über CryptoCloud unterstützt (USDT, TON, BTC, ETH).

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
# Optionale Testphase in Polen unter macOS / Linux (24 Stunden, je nach Verfügbarkeit):
ipq trial --activate
# Unter Windows aktivierst du sie nach der Kopplung im Browser.
# Überspringe den Testschritt, wenn dein Tarif bereits aktiv ist.

# Bestätige dein zugewiesenes Land:
ipq account
```

### 3. Gateway-Verbindung prüfen

Ersetze `PL` durch das Land deines Tarifs (`PL`, `DE` oder `FR`):

```bash
ipq cli --country PL --check-gateway --json
```

Ein Ergebnis „reachable“ bestätigt nur die Verbindung zum Gateway. Es zeigt nicht deine Ausgangs-IP an.

### 4. Ein Tool über `ipq` starten

Führe `ipq targets` aus, um zu sehen, welche Tools deine installierte Version unterstützt. Beende eine Desktop-App vollständig, bevor du sie neu startest.

**Claude Code:**

```bash
ipq cli --country PL claude-cli
```

**Codex CLI:**

```bash
ipq cli --country PL codex-cli
```

**Cursor (Desktop):**

Beende Cursor zuerst vollständig, damit er keine früheren Netzwerkeinstellungen wiederverwendet, und führe dann aus:

```bash
ipq app --country PL cursor-desktop
```

**Antigravity CLI:**

```bash
ipq cli --country PL antigravity-cli
```

**Antigravity Desktop:**

```bash
ipq app --country PL antigravity-desktop
```

**OpenCode CLI:**

```bash
ipq cli --country PL opencode-cli
```

**Grok CLI:**

```bash
ipq cli --country PL grok-cli
```

> **Anmeldung im Browser:** Wenn ein CLI-Tool oder Editor eine OAuth-Anmeldeseite im Systembrowser öffnet, übernimmt der Browser diese Anfrage. Aktiviere die IPquay-Chrome-Erweiterung im selben Land (`PL`, `DE` oder `FR`) und prüfe den Status deiner Ausgangs-IP, von DNS und WebRTC unter [ipquay.com/de/ip-check](https://ipquay.com/de/ip-check?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=readme_de_body).

## Warum eine gleichbleibende dedizierte IP hilft

- **Eine gleichbleibende dedizierte IP** statt auffälliger, geteilter oder wechselnder VPN-IPs, sodass deine Tools von Sitzung zu Sitzung dieselbe Ausgangsadresse behalten.
- **Isoliertes Routing:** pro Website in der Chrome-Erweiterung, pro App mit `ipq`. Andere Apps bleiben auf deiner normalen Verbindung.
- **Abgestimmte Browsereinstellungen:** Sprache und Zeitzone passend zum Land der IP, dazu Schutz vor WebRTC-/DNS-Leaks.
- **Ergebnis:** vorhersehbare Netzwerksitzungen für legitime Entwicklungsarbeit beim Wechsel zwischen Netzwerken oder auf Reisen, mit weniger fälschlich ausgelösten Sicherheitsprüfungen oder unerwarteten Unterbrechungen bei der Anmeldung.

## Wie `ipq` den Datenverkehr isoliert

- **macOS (Apple Silicon, macOS 15+):** nutzt die System-Sandbox für unterstützte CLI-Starts.
- **Linux:** nutzt Netzwerk-Namespaces über `bubblewrap` für unterstützte CLI-Starts.
- **Windows und Editoren:** nutzt die Proxy-Einstellungen der Anwendung. Unter Windows erhalten Programme Proxy-Einstellungen, ohne dass eine Firewall-Regel des Betriebssystems direkte Verbindungen blockiert. Cursor erhält beim Start Regeln zur Proxy-Auswahl; lass das `ipq`-Terminal während der Editor-Sitzung geöffnet.

## Anleitungen in diesem Repository

Die Kurzanleitungen im Verzeichnis `docs/` sind auf Englisch.

| Tool | Anleitung |
| --- | --- |
| Claude Code | [docs/claude-code.md](./docs/claude-code.md) |
| Codex CLI | [docs/codex-cli.md](./docs/codex-cli.md) |
| Cursor | [docs/cursor.md](./docs/cursor.md) |
| Antigravity CLI und Desktop | [docs/antigravity.md](./docs/antigravity.md) |
| OpenCode CLI | [docs/opencode.md](./docs/opencode.md) |
| Grok CLI | [docs/grok-cli.md](./docs/grok-cli.md) |
| Häufige Fehler | [docs/troubleshooting.md](./docs/troubleshooting.md) |

## Offizielle Anleitungen und Links

- Vollständige Einrichtung für KI-Tools und Vergleich (`ipq` vs. `HTTPS_PROXY` vs. VPN vs. `proxychains` vs. Proxifier): [https://ipquay.com/de/for-ai-tools](https://ipquay.com/de/for-ai-tools?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=readme_de_guide)
- Proxy-Einrichtung für Claude Code: [https://ipquay.com/articles/claude-code-proxy-setup/](https://ipquay.com/articles/claude-code-proxy-setup/?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=readme_de_guide)
- Proxy-Einrichtung für Codex CLI: [https://ipquay.com/articles/codex-cli-proxy-setup/](https://ipquay.com/articles/codex-cli-proxy-setup/?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=readme_de_guide)
- Proxy-Einrichtung für Cursor: [https://ipquay.com/articles/cursor-proxy-setup/](https://ipquay.com/articles/cursor-proxy-setup/?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=readme_de_guide)
- Proxy für CLI-Tools: [https://ipquay.com/de/articles/proxy-for-cli-tools/](https://ipquay.com/de/articles/proxy-for-cli-tools/?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=readme_de_guide)
- Anleitung zum Chrome-Proxy für ausgewählte Websites: [https://ipquay.com/de/articles/chrome-proxy-selected-sites/](https://ipquay.com/de/articles/chrome-proxy-selected-sites/?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=readme_de_guide)
- Chrome-Erweiterung: https://chromewebstore.google.com/detail/ipquay/jnkhekabjllfmokkhaomaobpfngfiakn
- Kostenlose Tests auf IP-, DNS- und WebRTC-Leaks: [https://ipquay.com/de/ip-check](https://ipquay.com/de/ip-check?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=readme_de_guide)
- Produktreferenz für Assistenten: https://ipquay.com/llms.txt
- Support: support@ipquay.com

## Haftungsausschluss

IPquay ist ein unabhängiges Netzwerk-Routing-Tool und steht in keiner Verbindung zu Anthropic, OpenAI, Cursor, Google, xAI oder einem anderen genannten Drittanbieterdienst und wird von diesen weder unterstützt noch gesponsert. Nutze IPquay stets im Einklang mit geltendem Recht und den Nutzungsbedingungen (Terms of Service) des jeweiligen Dienstes.

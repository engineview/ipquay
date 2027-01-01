<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/ipquay-lockup-dark-bg.svg">
    <source media="(prefers-color-scheme: light)" srcset="assets/ipquay-lockup-light-bg.svg">
    <img alt="IPquay" src="assets/ipquay-lockup-light-bg.png" width="248">
  </picture>
</p>

<p align="center"><a href="README.md">English</a> · <a href="README.ru.md">Русский</a> · <a href="README.zh-CN.md">简体中文</a> · <a href="README.es.md">Español</a> · <a href="README.pt-BR.md">Português (Brasil)</a> · <a href="README.de.md">Deutsch</a> · <a href="README.fr.md">Français</a> · <a href="README.ja.md">日本語</a> · <a href="README.ko.md">한국어</a> · <a href="README.tr.md">Türkçe</a> · <a href="README.uk.md">Українська</a></p>

# ipq — Виділена IP-адреса для інструментів програмування з ШІ

**[Claude Code](docs/claude-code.md) · [Codex CLI](docs/codex-cli.md) · [Cursor](docs/cursor.md) · [Antigravity](docs/antigravity.md)**

Запустіть Codex через виділену IP-адресу. Браузер, відеодзвінки та інші програми й далі використовуватимуть звичайне з’єднання. За допомогою `ipq` ви обираєте, які інструменти працюють через HTTPS-проксі в macOS, Linux і Windows.

**[24 години безкоштовно з польською IP-адресою · Без картки](https://ipquay.com/uk/plans?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=readme_uk_trial)**<br>
[5,99 USD за 30 днів](https://ipquay.com/uk/plans?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=readme_uk_pricing) · [Налаштування](https://ipquay.com/uk/for-ai-tools?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=readme_uk_setup) · [Усунення проблем](docs/troubleshooting.md)

## Швидкий старт: CLI `ipq`

### 1. Встановлення

**macOS / Linux:**

```bash
curl -fsSL https://ipquay.com/install.sh | bash
```

**Windows (PowerShell):**

```powershell
irm https://ipquay.com/install.ps1 | iex
```

### 2. Вхід і активація пробного періоду або тарифу

```bash
ipq login
```

Якщо у вас уже є тариф, пропустіть цей крок. У macOS і Linux команда нижче активує пробний доступ із польською IP-адресою за наявності вільних місць. У Windows активуйте його в браузері після прив’язки пристрою.

```bash
ipq trial --activate
```

Перевірте країну облікового запису та знайдені програми.

```bash
ipq account
ipq targets
```

### 3. Перевірка з’єднання зі шлюзом

Замініть `PL` на країну вашого тарифу (`PL`, `DE` або `FR`):

```bash
ipq cli --country PL --check-gateway --json
```

Результат reachable підтверджує лише з’єднання зі шлюзом. Він не показує ваш вихідний IP.

### 4. Запуск інструмента через `ipq`

Виконайте `ipq targets`, щоб побачити, які інструменти підтримує ваша встановлена версія. Перед повторним запуском повністю закрийте десктопну програму. Короткі інструкції в каталозі `docs/` написані англійською.

| Інструмент та інструкція | Команда запуску |
| --- | --- |
| [Claude Code](docs/claude-code.md) | `ipq cli --country PL claude-cli` |
| [Codex CLI](docs/codex-cli.md) | `ipq cli --country PL codex-cli` |
| [Cursor](docs/cursor.md) | `ipq app --country PL cursor-desktop` |
| [Antigravity CLI](docs/antigravity.md) | `ipq cli --country PL antigravity-cli` |
| [Antigravity Desktop](docs/antigravity.md) | `ipq app --country PL antigravity-desktop` |
| [OpenCode CLI](docs/opencode.md) | `ipq cli --country PL opencode-cli` |
| [Grok CLI](docs/grok-cli.md) | `ipq cli --country PL grok-cli` |

Проксі діє для вибраної програми. Браузер використовує власне з’єднання для входу. Вам потрібен власний обліковий запис у постачальника ШІ.

## Як `ipq` ізолює трафік

- **macOS (Apple Silicon, macOS 15+):** для підтримуваних запусків CLI використовує системну пісочницю.
- **Linux:** для підтримуваних запусків CLI використовує мережеві простори імен через `bubblewrap`.
- **Windows і редактори:** використовує проксі-налаштування програми. У Windows програми отримують налаштування проксі без правила брандмауера ОС, яке блокувало б прямі з’єднання. Cursor отримує правила вибору проксі під час запуску; тримайте термінал із `ipq` відкритим протягом сесії редактора.

> > **Вхід через браузер:** коли CLI-інструмент або редактор відкриває сторінку входу OAuth у системному браузері, цей запит обробляє браузер. Увімкніть розширення Chrome від IPquay у тій самій країні (`PL`, `DE` або `FR`) і перевірте стан вихідного IP, DNS і WebRTC на [ipquay.com/uk/ip-check](https://ipquay.com/uk/ip-check?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=readme_uk_body).

## Що входить до IPquay (один акаунт)

- **CLI-маршрутизатор `ipq` (macOS, Linux, Windows):** проксі-маршрутизація для окремих інструментів:
  - **CLI-інструменти:** Claude Code, Codex CLI, Antigravity CLI, OpenCode CLI, Grok CLI, Mistral Vibe, Amazon Q CLI.
  - **Редактори та програми:** Cursor, Windsurf, Zed, Claude, Codex, Antigravity, OpenCode, Grok Bot, DeepSeek Harness, Amazon Q.
- **Виділений європейський IP:** Польща (`PL`), Німеччина (`DE`) або Франція (`FR`). На тарифі Full Plan вихідний IP персональний і використовується лише вами протягом дії тарифу. Якщо адресу не вдалося виділити, підключення недоступне. Зміна країни або перерва в оплаті тарифу може змінити адресу.
- **Розширення Chrome (Manifest V3):** працює в Google Chrome, Brave, Microsoft Edge та Arc. Підтримує режими *Весь браузер* і *Обрані сайти*, узгодження мови та часового поясу браузера, захист від витоків WebRTC/DNS і Kill Switch, який розриває з’єднання в разі збою.
- **Тариф:** користувачі, які відповідають умовам, можуть активувати 24-годинний пробний період у Польщі без платіжної картки, за наявності місць. Сама лише реєстрація не запускає пробний період. Full Plan коштує **$5.99 за 30 днів** як одноразовий платіж (без підписки та автопродовження).

<p align="center">
  <a href="https://ipquay.com/uk/for-ai-tools?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=repository&amp;utm_content=readme_uk_preview"><img alt="Прев’ю IPquay" src="assets/ipquay-showcase-preview-en.gif" width="640"></a>
</p>

## Офіційні посібники та посилання

- [Налаштування](https://ipquay.com/uk/for-ai-tools?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=readme_uk_guide)
- [Усунення проблем](docs/troubleshooting.md)
- [Налаштування проксі для Claude Code](https://ipquay.com/articles/claude-code-proxy-setup/?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=readme_uk_guide)
- [Налаштування проксі для Codex CLI](https://ipquay.com/articles/codex-cli-proxy-setup/?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=readme_uk_guide)
- [Налаштування проксі для Cursor](https://ipquay.com/articles/cursor-proxy-setup/?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=readme_uk_guide)
- [Проксі для CLI-інструментів](https://ipquay.com/uk/articles/proxy-for-cli-tools/?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=readme_uk_guide)
- [Посібник із проксі Chrome для обраних сайтів](https://ipquay.com/uk/articles/chrome-proxy-selected-sites/?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=readme_uk_guide)
- [Безкоштовні тести витоків IP, DNS і WebRTC](https://ipquay.com/uk/ip-check?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=readme_uk_guide)
- Довідка про продукт для асистентів: https://ipquay.com/llms.txt
- Підтримка: support@ipquay.com

Цей репозиторій містить **лише документацію**. Вихідного коду `ipq` тут немає.

## Відмова від відповідальності

IPquay — незалежна утиліта мережевої маршрутизації, не пов’язана з Anthropic, OpenAI, Cursor, Google, xAI чи будь-яким іншим згаданим стороннім сервісом, не схвалена і не спонсорована ними. Завжди використовуйте IPquay відповідно до чинного законодавства та умов використання (Terms of Service) кожного сервісу.

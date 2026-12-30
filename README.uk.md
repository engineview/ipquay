<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/ipquay-lockup-dark-bg.svg">
    <source media="(prefers-color-scheme: light)" srcset="assets/ipquay-lockup-light-bg.svg">
    <img alt="IPquay" src="assets/ipquay-lockup-light-bg.png" width="420">
  </picture>
</p>

<p align="center"><a href="README.md">English</a> · <a href="README.ru.md">Русский</a> · <a href="README.zh-CN.md">简体中文</a> · <a href="README.es.md">Español</a> · <a href="README.pt-BR.md">Português (Brasil)</a> · <a href="README.de.md">Deutsch</a> · <a href="README.fr.md">Français</a> · <a href="README.ja.md">日本語</a> · <a href="README.ko.md">한국어</a> · <a href="README.tr.md">Türkçe</a> · <a href="README.uk.md">Українська</a></p>

# IPquay — розширення Chrome + CLI-інструмент ipq: виділений IP для Claude Code, Codex CLI, Cursor та Antigravity

[Продукт і налаштування для ШІ-інструментів](https://ipquay.com/uk/for-ai-tools?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=readme_uk_nav) · [Chrome Web Store](https://chromewebstore.google.com/detail/ipquay/jnkhekabjllfmokkhaomaobpfngfiakn) · [Тариф](https://ipquay.com/uk/plans?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=readme_uk_nav)

**IPquay** — це два продукти в одному акаунті: **розширення браузера для Chrome/Chromium** та **інструмент `ipq` для CLI і десктопних програм**. Разом вони утворюють проксі з виділеним IP для Chrome і термінала. Через розширення можна спрямувати весь Chrome або лише обрані сайти, а через `ipq` — окремі CLI-інструменти чи десктопні програми, без увімкнення системного VPN на весь комп’ютер. Усе інше на вашому комп’ютері залишається на звичайному з’єднанні.

Цей репозиторій містить **лише документацію**. Вихідного коду `ipq` тут немає.

IPquay — це HTTPS **мережевий проксі** з виділеним IP. Ваші CLI-інструменти та десктопні редактори зберігають свої офіційні кінцеві точки API та вхід через OAuth. IPquay не надає API моделей, OAuth-ретранслятора чи стороннього API-шлюзу.

<p align="center">
  <a href="https://ipquay.com/uk/?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=repository&amp;utm_content=readme_uk_preview"><img alt="Прев’ю IPquay" src="assets/ipquay-showcase-preview-en.gif" width="640"></a>
</p>

## Що входить до IPquay (один акаунт)

- **Виділений європейський IP:** Польща (`PL`), Німеччина (`DE`) або Франція (`FR`). На тарифі Full Plan вихідний IP персональний і використовується лише вами протягом дії тарифу. Якщо адресу не вдалося виділити, підключення недоступне. Зміна країни або перерва в оплаті тарифу може змінити адресу.
- **Розширення Chrome (Manifest V3):** працює в Google Chrome, Brave, Microsoft Edge та Arc. Підтримує режими *Весь браузер* і *Обрані сайти*, узгодження мови та часового поясу браузера, захист від витоків WebRTC/DNS і Kill Switch, який розриває з’єднання в разі збою.
- **CLI-маршрутизатор `ipq` (macOS, Linux, Windows):** проксі-маршрутизація для окремих інструментів:
  - **CLI-інструменти:** Claude Code, Codex CLI, Antigravity CLI, OpenCode CLI, Grok CLI, Mistral Vibe, Amazon Q CLI.
  - **Редактори та програми:** Cursor, Windsurf, Zed, Claude, Codex, Antigravity, OpenCode, Grok Bot, DeepSeek Harness, Amazon Q.
- **Тариф:** користувачі, які відповідають умовам, можуть активувати 24-годинний пробний період у Польщі без платіжної картки, за наявності місць. Сама лише реєстрація не запускає пробний період. Full Plan коштує **$5.99 за 30 днів** як одноразовий платіж (без підписки та автопродовження). Підтримується оплата криптовалютою через CryptoCloud (USDT, TON, BTC, ETH).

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
# Необов’язковий пробний період у Польщі на macOS / Linux (24 години, за наявності місць):
ipq trial --activate
# У Windows активуйте в браузері після прив’язки пристрою.
# Пропустіть крок пробного періоду, якщо ваш тариф уже активний.

# Перевірте призначену вам країну:
ipq account
```

### 3. Перевірка з’єднання зі шлюзом

Замініть `PL` на країну вашого тарифу (`PL`, `DE` або `FR`):

```bash
ipq cli --country PL --check-gateway --json
```

Результат reachable підтверджує лише з’єднання зі шлюзом. Він не показує ваш вихідний IP.

### 4. Запуск інструмента через `ipq`

Виконайте `ipq targets`, щоб побачити, які інструменти підтримує ваша встановлена версія. Перед повторним запуском повністю закрийте десктопну програму.

**Claude Code:**

```bash
ipq cli --country PL claude-cli
```

**Codex CLI:**

```bash
ipq cli --country PL codex-cli
```

**Cursor (десктоп):**

Спочатку повністю закрийте Cursor, щоб він не використав попередні мережеві налаштування, а потім виконайте:

```bash
ipq app --country PL cursor-desktop
```

**Antigravity CLI:**

```bash
ipq cli --country PL antigravity-cli
```

**Antigravity (десктоп):**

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

> **Вхід через браузер:** коли CLI-інструмент або редактор відкриває сторінку входу OAuth у системному браузері, цей запит обробляє браузер. Увімкніть розширення Chrome від IPquay у тій самій країні (`PL`, `DE` або `FR`) і перевірте стан вихідного IP, DNS і WebRTC на [ipquay.com/uk/ip-check](https://ipquay.com/uk/ip-check?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=readme_uk_body).

## Чому допомагає стабільний виділений IP

- **Один стабільний виділений IP** замість шумних, спільних або змінних VPN-адрес, тож ваші інструменти виходять у мережу з однієї й тієї самої адреси від сесії до сесії.
- **Ізольована маршрутизація:** за сайтами в розширенні Chrome, за програмами через `ipq`. Інші програми залишаються на звичайному з’єднанні.
- **Узгоджені налаштування браузера:** мова й часовий пояс відповідають країні IP, а також є захист від витоків WebRTC/DNS.
- **Результат:** передбачувані мережеві сесії для легітимної розробки під час зміни мереж або в подорожах, менше хибних спрацювань перевірок безпеки та неочікуваних переривань входу.

## Як `ipq` ізолює трафік

- **macOS (Apple Silicon, macOS 15+):** для підтримуваних запусків CLI використовує системну пісочницю.
- **Linux:** для підтримуваних запусків CLI використовує мережеві простори імен через `bubblewrap`.
- **Windows і редактори:** використовує проксі-налаштування програми. У Windows програми отримують налаштування проксі без правила брандмауера ОС, яке блокувало б прямі з’єднання. Cursor отримує правила вибору проксі під час запуску; тримайте термінал із `ipq` відкритим протягом сесії редактора.

## Посібники в цьому репозиторії

Короткі інструкції в каталозі `docs/` написані англійською.

| Інструмент | Посібник |
| --- | --- |
| Claude Code | [docs/claude-code.md](./docs/claude-code.md) |
| Codex CLI | [docs/codex-cli.md](./docs/codex-cli.md) |
| Cursor | [docs/cursor.md](./docs/cursor.md) |
| Antigravity CLI і десктоп | [docs/antigravity.md](./docs/antigravity.md) |
| OpenCode CLI | [docs/opencode.md](./docs/opencode.md) |
| Grok CLI | [docs/grok-cli.md](./docs/grok-cli.md) |
| Поширені помилки | [docs/troubleshooting.md](./docs/troubleshooting.md) |

## Офіційні посібники та посилання

- Повне налаштування для ШІ-інструментів і порівняння (`ipq` vs `HTTPS_PROXY` vs VPN vs `proxychains` vs Proxifier): [https://ipquay.com/uk/for-ai-tools](https://ipquay.com/uk/for-ai-tools?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=readme_uk_guide)
- Налаштування проксі для Claude Code: [https://ipquay.com/articles/claude-code-proxy-setup/](https://ipquay.com/articles/claude-code-proxy-setup/?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=readme_uk_guide)
- Налаштування проксі для Codex CLI: [https://ipquay.com/articles/codex-cli-proxy-setup/](https://ipquay.com/articles/codex-cli-proxy-setup/?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=readme_uk_guide)
- Налаштування проксі для Cursor: [https://ipquay.com/articles/cursor-proxy-setup/](https://ipquay.com/articles/cursor-proxy-setup/?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=readme_uk_guide)
- Проксі для CLI-інструментів: [https://ipquay.com/uk/articles/proxy-for-cli-tools/](https://ipquay.com/uk/articles/proxy-for-cli-tools/?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=readme_uk_guide)
- Посібник із проксі Chrome для обраних сайтів: [https://ipquay.com/uk/articles/chrome-proxy-selected-sites/](https://ipquay.com/uk/articles/chrome-proxy-selected-sites/?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=readme_uk_guide)
- Розширення Chrome: https://chromewebstore.google.com/detail/ipquay/jnkhekabjllfmokkhaomaobpfngfiakn
- Безкоштовні тести витоків IP, DNS і WebRTC: [https://ipquay.com/uk/ip-check](https://ipquay.com/uk/ip-check?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=readme_uk_guide)
- Довідка про продукт для асистентів: https://ipquay.com/llms.txt
- Підтримка: support@ipquay.com

## Відмова від відповідальності

IPquay — незалежна утиліта мережевої маршрутизації, не пов’язана з Anthropic, OpenAI, Cursor, Google, xAI чи будь-яким іншим згаданим стороннім сервісом, не схвалена і не спонсорована ними. Завжди використовуйте IPquay відповідно до чинного законодавства та умов використання (Terms of Service) кожного сервісу.

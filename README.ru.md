<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/ipquay-lockup-dark-bg.svg">
    <source media="(prefers-color-scheme: light)" srcset="assets/ipquay-lockup-light-bg.svg">
    <img alt="IPquay" src="assets/ipquay-lockup-light-bg.png" width="420">
  </picture>
</p>

<p align="center"><a href="README.md">English</a> · <a href="README.ru.md">Русский</a> · <a href="README.zh-CN.md">简体中文</a> · <a href="README.es.md">Español</a> · <a href="README.pt-BR.md">Português (Brasil)</a> · <a href="README.de.md">Deutsch</a> · <a href="README.fr.md">Français</a> · <a href="README.ja.md">日本語</a> · <a href="README.ko.md">한국어</a> · <a href="README.tr.md">Türkçe</a> · <a href="README.uk.md">Українська</a></p>

# IPquay — расширение Chrome + CLI-инструмент ipq: выделенный IP для Claude Code, Codex CLI, Cursor и Antigravity

[Настройка для ИИ-инструментов](https://ipquay.com/ru/for-ai-tools?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=readme_ru_nav) · [Chrome Web Store](https://chromewebstore.google.com/detail/ipquay/jnkhekabjllfmokkhaomaobpfngfiakn) · [Тарифы](https://ipquay.com/ru/plans?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=readme_ru_nav)

**IPquay** — это два продукта на одном аккаунте: **расширение для Chrome/Chromium** и **CLI/десктоп-инструмент `ipq`**. Вместе они дают прокси с выделенным европейским IP для Chrome и терминала. Через расширение можно пустить весь Chrome или только выбранные сайты, а через `ipq` — отдельные консольные утилиты и редакторы без системного VPN на весь компьютер. Банки, карты, звонки и остальные программы остаются на обычном подключении.

В этом репозитории только **документация**. Исходный код `ipq` здесь не публикуется.

IPquay — это **сетевой HTTPS-прокси** с выделенным IP. Консольные утилиты и редакторы сохраняют свои официальные API и обычный вход через OAuth. IPquay не предоставляет доступ к моделям, OAuth-релей или сторонний API-шлюз.

<p align="center">
  <a href="https://ipquay.com/?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=repository&amp;utm_content=readme_ru_preview"><img alt="Превью IPquay" src="assets/ipquay-showcase-preview.gif" width="640"></a>
</p>

## Что входит в один аккаунт

- **Выделенный IP в Европе:** Польша (`PL`), Германия (`DE`) или Франция (`FR`). На Full Plan адрес персональный и используется только вами в течение срока тарифа. Если выдать адрес не удалось, подключение недоступно. При смене страны или перерыве в продлении IP может измениться.
- **Расширение Chrome (Manifest V3):** работает в Google Chrome, Brave, Microsoft Edge и Arc. Два режима (*Весь браузер* и *Выбранные сайты*), совпадение языка и часового пояса со страной узла, защита от утечек WebRTC и DNS, Kill Switch.
- **CLI-роутер `ipq` (macOS, Linux, Windows):** маршрутизация отдельных приложений:
  - **CLI-утилиты:** Claude Code, Codex CLI, Antigravity CLI, OpenCode CLI, Grok CLI, Mistral Vibe, Amazon Q CLI.
  - **Редакторы и приложения:** Cursor, Windsurf, Zed, Claude, Codex, Antigravity, OpenCode, Grok Bot, DeepSeek Harness, Amazon Q.
- **Тарифы:** при наличии мест можно активировать 24 часа бесплатно в Польше без привязки карты. Одна регистрация сама по себе пробный период не запускает. Full Plan стоит **$5.99 за 30 дней** разовым платежом без автопродления. Поддерживается криптооплата через CryptoCloud: USDT, TON, BTC, ETH.

## Быстрый старт с `ipq`

### 1. Установка

**macOS / Linux:**

```bash
curl -fsSL https://ipquay.com/install.sh | bash
```

**Windows (PowerShell):**

```powershell
irm https://ipquay.com/install.ps1 | iex
```

### 2. Вход и активация

```bash
ipq login
# Пробный польский IP на macOS / Linux (24 часа, при наличии мест):
ipq trial --activate
# На Windows активируйте доступ в браузере после привязки.
# Если тариф уже действует, этот шаг можно пропустить.

# Проверьте доступную страну:
ipq account
```

### 3. Проверка шлюза до запуска ИИ-инструмента

Замените `PL` на страну вашего тарифа (`PL`, `DE` или `FR`):

```bash
ipq cli --country PL --check-gateway --json
```

Статус reachable подтверждает только связь со шлюзом. Команда не показывает выходной IP.

### 4. Запуск инструментов через `ipq`

Команда `ipq targets` покажет, какие программы поддерживает ваша версия. Перед повторным запуском полностью закройте десктопное приложение.

**Claude Code:**

```bash
ipq cli --country PL claude-cli
```

**Codex CLI:**

```bash
ipq cli --country PL codex-cli
```

**Cursor (десктопный редактор):**

Сначала полностью закройте Cursor, чтобы он не сохранил старые сетевые настройки, затем выполните:

```bash
ipq app --country PL cursor-desktop
```

**Antigravity CLI:**

```bash
ipq cli --country PL antigravity-cli
```

**Antigravity (десктопное приложение):**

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

> **Вход через браузер:** если CLI или редактор открывает страницу авторизации в системном браузере, этот запрос идёт через браузер. Включите расширение IPquay в той же стране и проверьте выходной IP, DNS и WebRTC на [ipquay.com/ru/ip-check](https://ipquay.com/ru/ip-check?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=readme_ru_body).

## Зачем нужен постоянный выделенный IP

- **Один постоянный выделенный IP** вместо шумных общих или часто меняющихся VPN-адресов — инструменты выходят в сеть с одного и того же адреса от сессии к сессии.
- **Изолированная маршрутизация:** по сайтам в расширении Chrome, по приложениям через `ipq`. Остальные программы остаются на обычном подключении.
- **Согласованные настройки браузера:** язык и часовой пояс соответствуют стране IP, есть защита от утечек WebRTC и DNS.
- **Результат:** предсказуемые сетевые сессии для легитимной разработки при смене сетей или в поездках и меньше ложных срабатываний проверок безопасности и неожиданных повторных запросов входа.

## Как `ipq` изолирует трафик

- **macOS (Apple Silicon, macOS 15+):** для поддерживаемых CLI используется системная песочница.
- **Linux:** для поддерживаемых CLI используются сетевые пространства имён через `bubblewrap`.
- **Windows и редакторы:** используются прокси-настройки приложения. В Windows программы получают настройки прокси без правила файрвола ОС, которое блокировало бы прямые соединения. Cursor получает правила выбора прокси при запуске; терминал с `ipq` лучше не закрывать на время сессии редактора.

## Руководства в этом репозитории

Краткие инструкции в каталоге `docs/` написаны на английском.

| Инструмент | Файл |
| --- | --- |
| Claude Code | [docs/claude-code.md](./docs/claude-code.md) |
| Codex CLI | [docs/codex-cli.md](./docs/codex-cli.md) |
| Cursor | [docs/cursor.md](./docs/cursor.md) |
| Antigravity CLI и десктоп | [docs/antigravity.md](./docs/antigravity.md) |
| OpenCode CLI | [docs/opencode.md](./docs/opencode.md) |
| Grok CLI | [docs/grok-cli.md](./docs/grok-cli.md) |
| Частые ошибки | [docs/troubleshooting.md](./docs/troubleshooting.md) |

## Официальные руководства и ссылки

- Страница для ИИ-инструментов: [https://ipquay.com/ru/for-ai-tools](https://ipquay.com/ru/for-ai-tools?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=readme_ru_guide)
- Главная (RU): [https://ipquay.com/ru/](https://ipquay.com/ru/?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=readme_ru_guide)
- Расширение Chrome: https://chromewebstore.google.com/detail/ipquay/jnkhekabjllfmokkhaomaobpfngfiakn
- Проверка IP, DNS и WebRTC: [https://ipquay.com/ru/ip-check](https://ipquay.com/ru/ip-check?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=readme_ru_guide)
- Поддержка: support@ipquay.com

## Отказ от аффилиации

IPquay — независимый инструмент сетевой маршрутизации, не аффилированный с Anthropic, OpenAI, Cursor, Google, xAI и другими упомянутыми сторонними сервисами и не одобренный ими. Всегда используйте IPquay в соответствии с применимым законодательством и условиями использования (Terms of Service) каждого сервиса.

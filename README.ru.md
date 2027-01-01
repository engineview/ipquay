<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/ipquay-lockup-dark-bg.svg">
    <source media="(prefers-color-scheme: light)" srcset="assets/ipquay-lockup-light-bg.svg">
    <img alt="IPquay" src="assets/ipquay-lockup-light-bg.png" width="248">
  </picture>
</p>

<p align="center"><a href="README.md">English</a> · <a href="README.ru.md">Русский</a> · <a href="README.zh-CN.md">简体中文</a> · <a href="README.es.md">Español</a> · <a href="README.pt-BR.md">Português (Brasil)</a> · <a href="README.de.md">Deutsch</a> · <a href="README.fr.md">Français</a> · <a href="README.ja.md">日本語</a> · <a href="README.ko.md">한국어</a> · <a href="README.tr.md">Türkçe</a> · <a href="README.uk.md">Українська</a></p>

# ipq — Выделенный IP для инструментов разработки с ИИ

**[Claude Code](docs/claude-code.md) · [Codex CLI](docs/codex-cli.md) · [Cursor](docs/cursor.md) · [Antigravity](docs/antigravity.md)**

Запустите Codex через выделенный IP, а браузер и видеозвонки оставьте на обычном подключении. В `ipq` вы выбираете, какие программы пойдут через HTTPS-прокси. Системный VPN не нужен. Поддерживаются macOS, Linux и Windows.

**[24 часа бесплатно с IP Польши · Без карты](https://ipquay.com/ru/plans?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=readme_ru_trial)**<br>
[$5.99 за 30 дней](https://ipquay.com/ru/plans?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=readme_ru_pricing) · [Инструкция](https://ipquay.com/ru/for-ai-tools?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=readme_ru_setup) · [Решение проблем](docs/troubleshooting.md)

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

### 2. Привяжите компьютер к аккаунту

```bash
ipq login
```

Если у вас уже есть тариф, пропустите этот шаг. На macOS и Linux команда ниже активирует пробный доступ с польским IP при наличии мест. На Windows активируйте его в браузере после привязки устройства.

```bash
ipq trial --activate
```

Проверьте страну в аккаунте и список программ, которые нашёл `ipq`.

```bash
ipq account
ipq targets
```

### 3. Проверка шлюза до запуска ИИ-инструмента

Замените `PL` на страну вашего тарифа (`PL`, `DE` или `FR`).

```bash
ipq cli --country PL --check-gateway --json
```

Статус reachable подтверждает только связь со шлюзом. Команда не показывает выходной IP.

### 4. Запуск инструментов через `ipq`

Выберите одну команду. Вместо `PL` укажите страну из `ipq account`. Если запускаете редактор, сначала полностью закройте его. Оставьте терминал открытым на время работы. Краткие инструкции в каталоге `docs/` написаны на английском.

| Инструмент и инструкция | Команда запуска |
| --- | --- |
| [Claude Code](docs/claude-code.md) | `ipq cli --country PL claude-cli` |
| [Codex CLI](docs/codex-cli.md) | `ipq cli --country PL codex-cli` |
| [Cursor](docs/cursor.md) | `ipq app --country PL cursor-desktop` |
| [Antigravity CLI](docs/antigravity.md) | `ipq cli --country PL antigravity-cli` |
| [Antigravity Desktop](docs/antigravity.md) | `ipq app --country PL antigravity-desktop` |
| [OpenCode CLI](docs/opencode.md) | `ipq cli --country PL opencode-cli` |
| [Grok CLI](docs/grok-cli.md) | `ipq cli --country PL grok-cli` |

Прокси действует для выбранного приложения. Страницы входа открываются через подключение браузера. Для работы с моделью нужен собственный аккаунт у её поставщика.

## Как `ipq` изолирует трафик

- **macOS (Apple Silicon, macOS 15+):** для поддерживаемых CLI используется системная песочница.
- **Linux:** для поддерживаемых CLI используются сетевые пространства имён через `bubblewrap`.
- **Windows и редакторы:** используются прокси-настройки приложения. В Windows программы получают настройки прокси без правила файрвола ОС, которое блокировало бы прямые соединения. Cursor получает правила выбора прокси при запуске; терминал с `ipq` лучше не закрывать на время сессии редактора.

> Если при входе открывается страница OAuth, она использует подключение браузера. Чтобы войти через ту же страну, настройте [расширение IPquay для Chrome](https://chromewebstore.google.com/detail/ipquay/jnkhekabjllfmokkhaomaobpfngfiakn) и [проверьте IP браузера](https://ipquay.com/ru/ip-check?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=readme_ru_body).

## Что входит в один аккаунт

- **Утилита `ipq`** для запуска приложений через прокси.
  - **CLI-утилиты:** Claude Code, Codex CLI, Antigravity CLI, OpenCode CLI, Grok CLI, Mistral Vibe, Amazon Q CLI.
  - **Редакторы и приложения:** Cursor, Windsurf, Zed, Claude, Codex, Antigravity, OpenCode, Grok Bot, DeepSeek Harness, Amazon Q.
- **Один выделенный IP** в Польше (`PL`), Германии (`DE`) или Франции (`FR`) на тарифе Full Plan. Адрес сохраняется на срок действия тарифа. При смене страны или перерыве в продлении он может измениться.
- **Дополнительное расширение** для Chrome, Brave, Edge и Arc позволяет направлять через прокси весь браузер или только выбранные сайты.
- **Пробный период и оплата** · При наличии мест можно активировать польский IP на 24 часа бесплатно. Регистрация сама по себе не запускает пробный период. Тариф Full Plan стоит **5,99 доллара за 30 дней** без автопродления.

<p align="center">
  <a href="https://ipquay.com/ru/for-ai-tools?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=repository&amp;utm_content=readme_ru_preview"><img alt="Превью IPquay" src="assets/ipquay-showcase-preview.gif" width="640"></a>
</p>

## Материалы и поддержка

- [Инструкция](https://ipquay.com/ru/for-ai-tools?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=readme_ru_guide)
- [Решение проблем](docs/troubleshooting.md)
- [Claude Code](https://ipquay.com/ru/articles/claude-code-proxy-setup/?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=readme_ru_articles) · [Codex CLI](https://ipquay.com/ru/articles/codex-cli-proxy-setup/?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=readme_ru_articles) · [Cursor](https://ipquay.com/ru/articles/cursor-proxy-setup/?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=readme_ru_articles) · [Antigravity](https://ipquay.com/ru/articles/antigravity-opencode-grok-cli-proxy/?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=readme_ru_articles)
- [Главная (RU)](https://ipquay.com/ru/?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=readme_ru_guide)
- [Проверка IP, DNS и WebRTC](https://ipquay.com/ru/ip-check?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=readme_ru_guide)
- Поддержка: support@ipquay.com

В этом репозитории только **документация**. Исходный код `ipq` здесь не публикуется.

## Отказ от аффилиации

IPquay — независимый инструмент сетевой маршрутизации, не аффилированный с Anthropic, OpenAI, Cursor, Google, xAI и другими упомянутыми сторонними сервисами и не одобренный ими. Всегда используйте IPquay в соответствии с применимым законодательством и условиями использования (Terms of Service) каждого сервиса.

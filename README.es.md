<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/ipquay-lockup-dark-bg.svg">
    <source media="(prefers-color-scheme: light)" srcset="assets/ipquay-lockup-light-bg.svg">
    <img alt="IPquay" src="assets/ipquay-lockup-light-bg.png" width="248">
  </picture>
</p>

<p align="center"><a href="README.md">English</a> · <a href="README.ru.md">Русский</a> · <a href="README.zh-CN.md">简体中文</a> · <a href="README.es.md">Español</a> · <a href="README.pt-BR.md">Português (Brasil)</a> · <a href="README.de.md">Deutsch</a> · <a href="README.fr.md">Français</a> · <a href="README.ja.md">日本語</a> · <a href="README.ko.md">한국어</a> · <a href="README.tr.md">Türkçe</a> · <a href="README.uk.md">Українська</a></p>

# ipq — Una IP dedicada para herramientas de programación con IA

**[Claude Code](docs/claude-code.md) · [Codex CLI](docs/codex-cli.md) · [Cursor](docs/cursor.md) · [Antigravity](docs/antigravity.md)**

Ejecuta Codex con una IP dedicada mientras el navegador, las videollamadas y las demás aplicaciones siguen usando tu conexión habitual. Con `ipq` eliges qué herramientas usan el proxy HTTPS en macOS, Linux y Windows.

**[24 horas gratis con IP de Polonia · Sin tarjeta](https://ipquay.com/es/plans?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=readme_es_trial)**<br>
[5,99 USD por 30 días](https://ipquay.com/es/plans?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=readme_es_pricing) · [Configuración](https://ipquay.com/es/for-ai-tools?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=readme_es_setup) · [Solución de problemas](docs/troubleshooting.md)

## Inicio rápido: CLI `ipq`

### 1. Instalar

**macOS / Linux:**

```bash
curl -fsSL https://ipquay.com/install.sh | bash
```

**Windows (PowerShell):**

```powershell
irm https://ipquay.com/install.ps1 | iex
```

### 2. Iniciar sesión y activar la prueba o el plan

```bash
ipq login
```

Si ya tienes un plan, omite este paso. En macOS y Linux, el siguiente comando activa la prueba con IP de Polonia si hay disponibilidad. En Windows, actívala en el navegador tras vincular el dispositivo.

```bash
ipq trial --activate
```

Comprueba el país de tu cuenta y las herramientas detectadas.

```bash
ipq account
ipq targets
```

### 3. Comprobar la conexión con la puerta de enlace

Sustituye `PL` por el país de tu plan (`PL`, `DE` o `FR`):

```bash
ipq cli --country PL --check-gateway --json
```

Un resultado reachable solo confirma la conexión con la puerta de enlace. No muestra tu IP de salida.

### 4. Iniciar una herramienta a través de `ipq`

Ejecuta `ipq targets` para ver qué herramientas admite tu versión instalada. Cierra por completo una aplicación de escritorio antes de volver a abrirla. Las guías breves del directorio `docs/` están en inglés.

| Herramienta y guía | Comando de inicio |
| --- | --- |
| [Claude Code](docs/claude-code.md) | `ipq cli --country PL claude-cli` |
| [Codex CLI](docs/codex-cli.md) | `ipq cli --country PL codex-cli` |
| [Cursor](docs/cursor.md) | `ipq app --country PL cursor-desktop` |
| [Antigravity CLI](docs/antigravity.md) | `ipq cli --country PL antigravity-cli` |
| [Antigravity Desktop](docs/antigravity.md) | `ipq app --country PL antigravity-desktop` |
| [OpenCode CLI](docs/opencode.md) | `ipq cli --country PL opencode-cli` |
| [Grok CLI](docs/grok-cli.md) | `ipq cli --country PL grok-cli` |

El proxy se aplica a la aplicación elegida. El navegador usa su propia conexión para iniciar sesión. Necesitas tu propia cuenta con el proveedor de IA.

## Cómo aísla el tráfico `ipq`

- **macOS (Apple Silicon, macOS 15+):** usa el entorno aislado (sandbox) del sistema para los inicios de CLI compatibles.
- **Linux:** usa espacios de nombres de red mediante `bubblewrap` para los inicios de CLI compatibles.
- **Windows y editores:** usa la configuración de proxy de la aplicación. En Windows, los programas reciben la configuración de proxy sin una regla del firewall del sistema operativo que bloquee las conexiones directas. Cursor recibe las reglas de selección de proxy al iniciarse; mantén abierta la terminal de `ipq` durante la sesión del editor.

> > **Inicio de sesión en el navegador:** Cuando una herramienta CLI o un editor abre una página de inicio de sesión OAuth en el navegador del sistema, es el navegador quien gestiona esa solicitud. Activa la extensión de Chrome de IPquay en el mismo país (`PL`, `DE` o `FR`) y comprueba el estado de tu IP de salida, DNS y WebRTC en [ipquay.com/es/ip-check](https://ipquay.com/es/ip-check?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=readme_es_body).

## Qué incluye IPquay (una cuenta)

- **Enrutador CLI `ipq` (macOS, Linux, Windows):** Enrutamiento por proxy para cada herramienta:
  - **Herramientas CLI:** Claude Code, Codex CLI, Antigravity CLI, OpenCode CLI, Grok CLI, Mistral Vibe, Amazon Q CLI.
  - **Editores y aplicaciones:** Cursor, Windsurf, Zed, Claude, Codex, Antigravity, OpenCode, Grok Bot, DeepSeek Harness, Amazon Q.
- **IP europea dedicada:** Polonia (`PL`), Alemania (`DE`) o Francia (`FR`). En el plan Full, la IP de salida es personal y solo la usas tú durante el periodo del plan. Si falla la asignación, la conexión no está disponible. Cambiar de país o dejar que el plan caduque puede cambiar la dirección.
- **Extensión de Chrome (Manifest V3):** Funciona en Google Chrome, Brave, Microsoft Edge y Arc. Admite los modos *Todo el navegador* y *Sitios seleccionados*, la adaptación del idioma y la zona horaria del navegador, protección contra fugas de WebRTC/DNS y un Kill Switch que corta la conexión si falla el proxy.
- **Precios:** Los usuarios que cumplan los requisitos pueden activar una prueba de 24 horas en Polonia sin tarjeta de pago, según disponibilidad. El registro por sí solo no inicia la prueba. El plan Full cuesta **$5.99 por 30 días** en un único pago (sin suscripción ni renovación automática).

<p align="center">
  <a href="https://ipquay.com/es/for-ai-tools?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=repository&amp;utm_content=readme_es_preview"><img alt="Vista previa de IPquay" src="assets/ipquay-showcase-preview-en.gif" width="640"></a>
</p>

## Guías oficiales y enlaces

- [Configuración](https://ipquay.com/es/for-ai-tools?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=readme_es_guide)
- [Solución de problemas](docs/troubleshooting.md)
- [Configuración de proxy para Claude Code](https://ipquay.com/articles/claude-code-proxy-setup/?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=readme_es_guide)
- [Configuración de proxy para Codex CLI](https://ipquay.com/articles/codex-cli-proxy-setup/?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=readme_es_guide)
- [Configuración de proxy para Cursor](https://ipquay.com/articles/cursor-proxy-setup/?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=readme_es_guide)
- [Proxy para herramientas CLI](https://ipquay.com/es/articles/proxy-for-cli-tools/?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=readme_es_guide)
- [Guía del proxy de Chrome para sitios seleccionados](https://ipquay.com/es/articles/chrome-proxy-selected-sites/?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=readme_es_guide)
- [Pruebas gratuitas de fugas de IP, DNS y WebRTC](https://ipquay.com/es/ip-check?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=readme_es_guide)
- Referencia del producto para asistentes: https://ipquay.com/llms.txt
- Soporte: support@ipquay.com

Este repositorio contiene **solo documentación**. No incluye el código fuente de `ipq`.

## Aviso legal

IPquay es una utilidad independiente de enrutamiento de red y no está afiliada, respaldada ni patrocinada por Anthropic, OpenAI, Cursor, Google, xAI ni ningún otro servicio de terceros mencionado. Usa siempre IPquay de acuerdo con la legislación aplicable y las condiciones de uso (Terms of Service) de cada servicio.

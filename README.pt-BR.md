<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/ipquay-lockup-dark-bg.svg">
    <source media="(prefers-color-scheme: light)" srcset="assets/ipquay-lockup-light-bg.svg">
    <img alt="IPquay" src="assets/ipquay-lockup-light-bg.png" width="420">
  </picture>
</p>

<p align="center"><a href="README.md">English</a> · <a href="README.ru.md">Русский</a> · <a href="README.zh-CN.md">简体中文</a> · <a href="README.es.md">Español</a> · <a href="README.pt-BR.md">Português (Brasil)</a> · <a href="README.de.md">Deutsch</a> · <a href="README.fr.md">Français</a> · <a href="README.ja.md">日本語</a> · <a href="README.ko.md">한국어</a> · <a href="README.tr.md">Türkçe</a> · <a href="README.uk.md">Українська</a></p>

# IPquay — extensão do Chrome + ferramenta CLI ipq: IP dedicado para Claude Code, Codex CLI, Cursor e Antigravity

[Produto e configuração para ferramentas de IA](https://ipquay.com/pt-br/for-ai-tools?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=readme_pt_br_nav) · [Chrome Web Store](https://chromewebstore.google.com/detail/ipquay/jnkhekabjllfmokkhaomaobpfngfiakn) · [Preços](https://ipquay.com/pt-br/plans?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=readme_pt_br_nav)

**IPquay** são dois produtos em uma única conta: uma **extensão de navegador para Chrome/Chromium** e a **ferramenta `ipq` para CLI e aplicativos de desktop**. Juntos, eles formam um proxy com IP dedicado para o Chrome e o terminal. Roteie todo o Chrome ou apenas sites selecionados pela extensão, e roteie ferramentas CLI ou aplicativos de desktop específicos com o `ipq`, sem ativar uma VPN para todo o sistema. Todo o resto no seu computador continua na sua conexão normal.

Este repositório contém **apenas documentação**. Ele não inclui o código-fonte do `ipq`.

O IPquay é um **proxy de rede** HTTPS com IP dedicado. Suas ferramentas CLI e editores de desktop mantêm seus endpoints de API oficiais e o login via OAuth. O IPquay não fornece API de modelos, retransmissão OAuth nem gateway de API de terceiros.

<p align="center">
  <a href="https://ipquay.com/pt-br/?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=repository&amp;utm_content=readme_pt_br_preview"><img alt="Prévia do IPquay" src="assets/ipquay-showcase-preview-en.gif" width="640"></a>
</p>

## O que o IPquay inclui (uma conta)

- **IP europeu dedicado:** Polônia (`PL`), Alemanha (`DE`) ou França (`FR`). No plano Full, o IP de saída é pessoal e usado apenas por você durante o período do plano. Se a atribuição falhar, a conexão fica indisponível. Mudar de país ou deixar o plano vencer pode alterar o endereço.
- **Extensão do Chrome (Manifest V3):** Funciona no Google Chrome, Brave, Microsoft Edge e Arc. Oferece os modos *Navegador inteiro* e *Sites selecionados*, correspondência de idioma e fuso horário do navegador, proteção contra vazamentos de WebRTC/DNS e um Kill Switch que corta a conexão se o proxy falhar.
- **Roteador CLI `ipq` (macOS, Linux, Windows):** Roteamento por proxy para cada ferramenta:
  - **Ferramentas CLI:** Claude Code, Codex CLI, Antigravity CLI, OpenCode CLI, Grok CLI, Mistral Vibe, Amazon Q CLI.
  - **Editores e aplicativos:** Cursor, Windsurf, Zed, Claude, Codex, Antigravity, OpenCode, Grok Bot, DeepSeek Harness, Amazon Q.
- **Preços:** Usuários elegíveis podem ativar um teste de 24 horas na Polônia sem cartão de pagamento, conforme a disponibilidade. O cadastro, por si só, não inicia o teste. O plano Full custa **$5.99 por 30 dias** em pagamento único (sem assinatura nem renovação automática). O pagamento com criptomoedas é aceito via CryptoCloud (USDT, TON, BTC, ETH).

## Início rápido: CLI `ipq`

### 1. Instalar

**macOS / Linux:**

```bash
curl -fsSL https://ipquay.com/install.sh | bash
```

**Windows (PowerShell):**

```powershell
irm https://ipquay.com/install.ps1 | iex
```

### 2. Fazer login e ativar o teste ou o plano

```bash
ipq login
# Teste opcional na Polônia no macOS / Linux (24 horas, conforme a disponibilidade):
ipq trial --activate
# No Windows, ative no navegador após vincular o dispositivo.
# Pule a etapa do teste se o seu plano já estiver ativo.

# Confirme o país atribuído:
ipq account
```

### 3. Verificar a conexão com o gateway

Troque `PL` pelo país do seu plano (`PL`, `DE` ou `FR`):

```bash
ipq cli --country PL --check-gateway --json
```

Um resultado reachable confirma apenas a conexão com o gateway. Ele não mostra o seu IP de saída.

### 4. Iniciar uma ferramenta pelo `ipq`

Execute `ipq targets` para ver quais ferramentas a sua versão instalada suporta. Feche completamente um aplicativo de desktop antes de abri-lo novamente.

**Claude Code:**

```bash
ipq cli --country PL claude-cli
```

**Codex CLI:**

```bash
ipq cli --country PL codex-cli
```

**Cursor (desktop):**

Primeiro feche o Cursor completamente para que ele não reutilize as configurações de rede anteriores e, depois, execute:

```bash
ipq app --country PL cursor-desktop
```

**Antigravity CLI:**

```bash
ipq cli --country PL antigravity-cli
```

**Antigravity desktop:**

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

> **Login pelo navegador:** Quando uma ferramenta CLI ou um editor abre uma página de login OAuth no navegador do sistema, é o navegador que trata essa solicitação. Ative a extensão do Chrome do IPquay no mesmo país (`PL`, `DE` ou `FR`) e verifique o status do seu IP de saída, DNS e WebRTC em [ipquay.com/pt-br/ip-check](https://ipquay.com/pt-br/ip-check?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=readme_pt_br_body).

## Por que um IP dedicado e consistente ajuda

- **Um único IP dedicado e consistente** em vez de IPs de VPN ruidosos, compartilhados ou rotativos, para que suas ferramentas mantenham o mesmo endereço de saída de uma sessão para outra.
- **Roteamento isolado:** por site na extensão do Chrome e por aplicativo com o `ipq`. Os outros aplicativos continuam na sua conexão normal.
- **Configurações do navegador alinhadas:** idioma e fuso horário correspondentes ao país do IP, além de proteção contra vazamentos de WebRTC/DNS.
- **Resultado:** sessões de rede previsíveis para trabalho de desenvolvimento legítimo ao trocar de rede ou em viagens, com menos verificações de segurança com falsos positivos ou interrupções inesperadas de login.

## Como o `ipq` isola o tráfego

- **macOS (Apple Silicon, macOS 15+):** usa o sandbox do sistema para as inicializações de CLI compatíveis.
- **Linux:** usa namespaces de rede via `bubblewrap` para as inicializações de CLI compatíveis.
- **Windows e editores:** usa as configurações de proxy do aplicativo. No Windows, os programas recebem as configurações de proxy sem uma regra do firewall do sistema operacional que bloqueie conexões diretas. O Cursor recebe as regras de seleção de proxy ao ser iniciado; mantenha o terminal do `ipq` aberto durante a sessão do editor.

## Guias neste repositório

Os guias rápidos do diretório `docs/` estão em inglês.

| Ferramenta | Guia |
| --- | --- |
| Claude Code | [docs/claude-code.md](./docs/claude-code.md) |
| Codex CLI | [docs/codex-cli.md](./docs/codex-cli.md) |
| Cursor | [docs/cursor.md](./docs/cursor.md) |
| Antigravity CLI e desktop | [docs/antigravity.md](./docs/antigravity.md) |
| OpenCode CLI | [docs/opencode.md](./docs/opencode.md) |
| Grok CLI | [docs/grok-cli.md](./docs/grok-cli.md) |
| Erros comuns | [docs/troubleshooting.md](./docs/troubleshooting.md) |

## Guias oficiais e links

- Configuração completa para ferramentas de IA e comparação (`ipq` vs `HTTPS_PROXY` vs VPN vs `proxychains` vs Proxifier): [https://ipquay.com/pt-br/for-ai-tools](https://ipquay.com/pt-br/for-ai-tools?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=readme_pt_br_guide)
- Configuração de proxy para o Claude Code: [https://ipquay.com/articles/claude-code-proxy-setup/](https://ipquay.com/articles/claude-code-proxy-setup/?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=readme_pt_br_guide)
- Configuração de proxy para o Codex CLI: [https://ipquay.com/articles/codex-cli-proxy-setup/](https://ipquay.com/articles/codex-cli-proxy-setup/?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=readme_pt_br_guide)
- Configuração de proxy para o Cursor: [https://ipquay.com/articles/cursor-proxy-setup/](https://ipquay.com/articles/cursor-proxy-setup/?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=readme_pt_br_guide)
- Proxy para ferramentas CLI: [https://ipquay.com/pt-br/articles/proxy-for-cli-tools/](https://ipquay.com/pt-br/articles/proxy-for-cli-tools/?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=readme_pt_br_guide)
- Guia do proxy do Chrome para sites selecionados: [https://ipquay.com/pt-br/articles/chrome-proxy-selected-sites/](https://ipquay.com/pt-br/articles/chrome-proxy-selected-sites/?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=readme_pt_br_guide)
- Extensão do Chrome: https://chromewebstore.google.com/detail/ipquay/jnkhekabjllfmokkhaomaobpfngfiakn
- Testes gratuitos de vazamento de IP, DNS e WebRTC: [https://ipquay.com/pt-br/ip-check](https://ipquay.com/pt-br/ip-check?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=readme_pt_br_guide)
- Referência do produto para assistentes: https://ipquay.com/llms.txt
- Suporte: support@ipquay.com

## Aviso legal

O IPquay é um utilitário independente de roteamento de rede e não é afiliado, endossado nem patrocinado pela Anthropic, OpenAI, Cursor, Google, xAI ou qualquer outro serviço de terceiros mencionado. Use sempre o IPquay de acordo com a legislação aplicável e os termos de serviço (Terms of Service) de cada serviço.

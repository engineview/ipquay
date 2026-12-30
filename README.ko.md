<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/ipquay-lockup-dark-bg.svg">
    <source media="(prefers-color-scheme: light)" srcset="assets/ipquay-lockup-light-bg.svg">
    <img alt="IPquay" src="assets/ipquay-lockup-light-bg.png" width="420">
  </picture>
</p>

<p align="center"><a href="README.md">English</a> · <a href="README.ru.md">Русский</a> · <a href="README.zh-CN.md">简体中文</a> · <a href="README.es.md">Español</a> · <a href="README.pt-BR.md">Português (Brasil)</a> · <a href="README.de.md">Deutsch</a> · <a href="README.fr.md">Français</a> · <a href="README.ja.md">日本語</a> · <a href="README.ko.md">한국어</a> · <a href="README.tr.md">Türkçe</a> · <a href="README.uk.md">Українська</a></p>

# IPquay — Chrome 확장 프로그램 + ipq CLI 도구: Claude Code, Codex CLI, Cursor, Antigravity를 위한 전용 IP

[제품 및 AI 도구 설정](https://ipquay.com/ko/for-ai-tools?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=readme_ko_nav) · [Chrome 웹 스토어](https://chromewebstore.google.com/detail/ipquay/jnkhekabjllfmokkhaomaobpfngfiakn) · [요금제](https://ipquay.com/ko/plans?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=readme_ko_nav)

**IPquay**는 하나의 계정으로 사용하는 두 가지 제품입니다. **Chrome/Chromium 브라우저 확장 프로그램**과 **CLI 및 데스크톱 앱용 `ipq` 도구**입니다. 두 제품은 함께 Chrome과 터미널을 위한 전용 IP 프록시가 됩니다. 확장 프로그램으로는 Chrome 전체 또는 선택한 사이트만 프록시로 연결하고, `ipq`로는 개별 CLI 도구나 데스크톱 앱을 라우팅할 수 있으며, 시스템 전체에 VPN을 켤 필요가 없습니다. 컴퓨터의 나머지 트래픽은 평소 연결을 그대로 사용합니다.

이 저장소에는 **문서만** 있습니다. `ipq`의 소스 코드는 포함되어 있지 않습니다.

IPquay는 전용 IP를 제공하는 HTTPS **네트워크 프록시**입니다. CLI 도구와 데스크톱 편집기는 공식 API 엔드포인트와 OAuth 로그인을 그대로 사용합니다. IPquay는 모델 API, OAuth 릴레이 또는 서드파티 API 게이트웨이를 제공하지 않습니다.

<p align="center">
  <a href="https://ipquay.com/ko/?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=repository&amp;utm_content=readme_ko_preview"><img alt="IPquay 미리보기" src="assets/ipquay-showcase-preview-en.gif" width="640"></a>
</p>

## IPquay 구성(계정 하나)

- **유럽 전용 IP:** 폴란드(`PL`), 독일(`DE`) 또는 프랑스(`FR`). Full Plan에서는 출구 IP가 개인 전용이며 요금제 기간 동안 본인만 사용합니다. 할당에 실패하면 연결할 수 없습니다. 국가를 변경하거나 요금제가 만료되면 주소가 바뀔 수 있습니다.
- **Chrome 확장 프로그램(Manifest V3):** Google Chrome, Brave, Microsoft Edge, Arc에서 작동합니다. *브라우저 전체* 및 *선택한 사이트* 모드, 브라우저 언어와 시간대 일치, WebRTC/DNS 유출 보호, 장애 시 연결을 차단하는 Kill Switch를 지원합니다.
- **`ipq` CLI 라우터(macOS, Linux, Windows):** 도구별 프록시 라우팅을 지원합니다.
  - **CLI 도구:** Claude Code, Codex CLI, Antigravity CLI, OpenCode CLI, Grok CLI, Mistral Vibe, Amazon Q CLI.
  - **편집기 및 앱:** Cursor, Windsurf, Zed, Claude, Codex, Antigravity, OpenCode, Grok Bot, DeepSeek Harness, Amazon Q.
- **요금:** 대상 사용자는 결제 카드 없이 폴란드에서 24시간 체험을 활성화할 수 있습니다(제공 가능 여부에 따라 다름). 가입만으로는 체험이 시작되지 않습니다. Full Plan은 **30일 $5.99**이며 일회성 결제입니다(구독이나 자동 갱신 없음). CryptoCloud를 통한 암호화폐 결제를 지원합니다(USDT, TON, BTC, ETH).

## 빠른 시작: `ipq` CLI

### 1. 설치

**macOS / Linux:**

```bash
curl -fsSL https://ipquay.com/install.sh | bash
```

**Windows(PowerShell):**

```powershell
irm https://ipquay.com/install.ps1 | iex
```

### 2. 로그인하고 체험 또는 요금제 활성화

```bash
ipq login
# macOS / Linux에서 선택 사항인 폴란드 체험(24시간, 제공 가능 여부에 따라 다름):
ipq trial --activate
# Windows에서는 기기 연결 후 브라우저에서 활성화하세요.
# 요금제가 이미 활성화되어 있다면 체험 단계는 건너뛰세요.

# 할당된 국가를 확인하세요:
ipq account
```

### 3. 게이트웨이 연결 확인

`PL`를 요금제의 국가(`PL`, `DE` 또는 `FR`)로 바꾸세요.

```bash
ipq cli --country PL --check-gateway --json
```

reachable 결과는 게이트웨이 연결만 확인합니다. 출구 IP는 표시하지 않습니다.

### 4. `ipq`로 도구 실행

`ipq targets`를 실행하면 설치된 버전이 지원하는 도구를 확인할 수 있습니다. 데스크톱 앱을 다시 실행하기 전에 완전히 종료하세요.

**Claude Code:**

```bash
ipq cli --country PL claude-cli
```

**Codex CLI:**

```bash
ipq cli --country PL codex-cli
```

**Cursor(데스크톱):**

이전 네트워크 설정을 다시 사용하지 않도록 먼저 Cursor를 완전히 종료한 다음 실행하세요.

```bash
ipq app --country PL cursor-desktop
```

**Antigravity CLI:**

```bash
ipq cli --country PL antigravity-cli
```

**Antigravity 데스크톱:**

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

> **브라우저 로그인:** CLI 도구나 편집기가 시스템 브라우저에서 OAuth 로그인 페이지를 열면 해당 요청은 브라우저가 처리합니다. IPquay Chrome 확장 프로그램에서 같은 국가(`PL`, `DE` 또는 `FR`)를 켜고 [ipquay.com/ko/ip-check](https://ipquay.com/ko/ip-check?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=readme_ko_body)에서 출구 IP, DNS, WebRTC 상태를 확인하세요.

## 일관된 전용 IP가 도움이 되는 이유

- 불안정하거나 공유되거나 자주 바뀌는 VPN IP 대신 **하나의 일관된 전용 IP**를 사용하므로, 도구가 세션마다 같은 출구 주소를 유지합니다.
- **격리된 라우팅:** Chrome 확장 프로그램에서는 사이트별로, `ipq`에서는 앱별로 설정합니다. 다른 앱은 평소 연결을 그대로 사용합니다.
- **일치하는 브라우저 설정:** 언어와 시간대가 IP 국가에 맞춰지며, WebRTC/DNS 유출 보호도 제공됩니다.
- **결과:** 네트워크를 바꾸거나 이동 중일 때 합법적인 개발 작업을 위한 예측 가능한 네트워크 세션을 제공하고, 오탐으로 인한 보안 확인이나 예기치 않은 로그인 중단을 줄입니다.

## `ipq`가 트래픽을 격리하는 방식

- **macOS(Apple Silicon, macOS 15+):** 지원되는 CLI 실행에 시스템 샌드박스를 사용합니다.
- **Linux:** 지원되는 CLI 실행에 `bubblewrap`를 통한 네트워크 네임스페이스를 사용합니다.
- **Windows 및 편집기:** 애플리케이션 프록시 설정을 사용합니다. Windows에서는 직접 연결을 차단하는 OS 방화벽 규칙 없이 프로그램에 프록시 설정이 전달됩니다. Cursor는 실행 시 프록시 선택 규칙을 받습니다. 편집기 세션 동안 `ipq` 터미널을 열어 두세요.

## 이 저장소의 가이드

`docs/` 디렉터리의 간단한 가이드는 영어로 작성되어 있습니다.

| 도구 | 가이드 |
| --- | --- |
| Claude Code | [docs/claude-code.md](./docs/claude-code.md) |
| Codex CLI | [docs/codex-cli.md](./docs/codex-cli.md) |
| Cursor | [docs/cursor.md](./docs/cursor.md) |
| Antigravity CLI 및 데스크톱 | [docs/antigravity.md](./docs/antigravity.md) |
| OpenCode CLI | [docs/opencode.md](./docs/opencode.md) |
| Grok CLI | [docs/grok-cli.md](./docs/grok-cli.md) |
| 일반적인 오류 | [docs/troubleshooting.md](./docs/troubleshooting.md) |

## 공식 가이드 및 링크

- AI 도구 전체 설정 및 비교(`ipq` vs `HTTPS_PROXY` vs VPN vs `proxychains` vs Proxifier): [https://ipquay.com/ko/for-ai-tools](https://ipquay.com/ko/for-ai-tools?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=readme_ko_guide)
- Claude Code 프록시 설정: [https://ipquay.com/articles/claude-code-proxy-setup/](https://ipquay.com/articles/claude-code-proxy-setup/?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=readme_ko_guide)
- Codex CLI 프록시 설정: [https://ipquay.com/articles/codex-cli-proxy-setup/](https://ipquay.com/articles/codex-cli-proxy-setup/?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=readme_ko_guide)
- Cursor 프록시 설정: [https://ipquay.com/articles/cursor-proxy-setup/](https://ipquay.com/articles/cursor-proxy-setup/?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=readme_ko_guide)
- CLI 도구용 프록시: [https://ipquay.com/ko/articles/proxy-for-cli-tools/](https://ipquay.com/ko/articles/proxy-for-cli-tools/?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=readme_ko_guide)
- Chrome 선택한 사이트 프록시 가이드: [https://ipquay.com/ko/articles/chrome-proxy-selected-sites/](https://ipquay.com/ko/articles/chrome-proxy-selected-sites/?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=readme_ko_guide)
- Chrome 확장 프로그램: https://chromewebstore.google.com/detail/ipquay/jnkhekabjllfmokkhaomaobpfngfiakn
- 무료 IP, DNS, WebRTC 유출 테스트: [https://ipquay.com/ko/ip-check](https://ipquay.com/ko/ip-check?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=readme_ko_guide)
- 어시스턴트용 제품 참고 자료: https://ipquay.com/llms.txt
- 지원: support@ipquay.com

## 면책 조항

IPquay는 독립적인 네트워크 라우팅 유틸리티이며, Anthropic, OpenAI, Cursor, Google, xAI 또는 언급된 기타 제3자 서비스와 제휴 관계가 없고 이들의 보증이나 후원을 받지 않습니다. 항상 관련 법률과 각 서비스의 이용약관(Terms of Service)에 따라 IPquay를 사용하세요.

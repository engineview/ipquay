<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/ipquay-lockup-dark-bg.svg">
    <source media="(prefers-color-scheme: light)" srcset="assets/ipquay-lockup-light-bg.svg">
    <img alt="IPquay" src="assets/ipquay-lockup-light-bg.png" width="420">
  </picture>
</p>

<p align="center"><a href="README.md">English</a> · <a href="README.ru.md">Русский</a> · <a href="README.zh-CN.md">简体中文</a> · <a href="README.es.md">Español</a> · <a href="README.pt-BR.md">Português (Brasil)</a> · <a href="README.de.md">Deutsch</a> · <a href="README.fr.md">Français</a> · <a href="README.ja.md">日本語</a> · <a href="README.ko.md">한국어</a> · <a href="README.tr.md">Türkçe</a> · <a href="README.uk.md">Українська</a></p>

# IPquay — Chrome 拡張機能 + ipq CLI ツール：Claude Code、Codex CLI、Cursor、Antigravity 向け専用IP

[製品と AI ツールの設定](https://ipquay.com/ja/for-ai-tools?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=readme_ja_nav) · [Chrome ウェブストア](https://chromewebstore.google.com/detail/ipquay/jnkhekabjllfmokkhaomaobpfngfiakn) · [料金](https://ipquay.com/ja/plans?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=readme_ja_nav)

**IPquay** は、1 つのアカウントで使える 2 つの製品です。**Chrome/Chromium ブラウザ拡張機能**と、**CLI およびデスクトップアプリ向けの `ipq` ツール**です。これらを合わせて、Chrome とターミナルのための専用IPプロキシになります。拡張機能では Chrome 全体または指定したサイトだけをプロキシ経由にし、`ipq` では個々の CLI ツールやデスクトップアプリをルーティングできます。システム全体の VPN を有効にする必要はありません。コンピューター上のそれ以外の通信は通常の接続のままです。

このリポジトリには**ドキュメントのみ**が含まれています。`ipq` のソースコードは含まれていません。

IPquay は専用IPを備えた HTTPS **ネットワークプロキシ**です。CLI ツールやデスクトップエディタは、公式の API エンドポイントと OAuth サインインをそのまま使用します。IPquay はモデル API、OAuth リレー、サードパーティの API ゲートウェイを提供しません。

<p align="center">
  <a href="https://ipquay.com/ja/?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=repository&amp;utm_content=readme_ja_preview"><img alt="IPquay のプレビュー" src="assets/ipquay-showcase-preview-en.gif" width="640"></a>
</p>

## IPquay に含まれるもの（1 アカウント）

- **ヨーロッパの専用IP：** ポーランド（`PL`）、ドイツ（`DE`）、フランス（`FR`）。Full Plan では、出口 IP は個人専用で、プラン期間中はあなただけが使用します。割り当てに失敗すると接続できません。国を変更したり、プランが失効したりすると、アドレスが変わる場合があります。
- **Chrome 拡張機能（Manifest V3）：** Google Chrome、Brave、Microsoft Edge、Arc で動作します。*ブラウザ全体*モードと*指定サイト*モード、ブラウザの言語とタイムゾーンの一致、WebRTC/DNS リーク保護、障害時に接続を遮断する Kill Switch に対応しています。
- **`ipq` CLI ルーター（macOS、Linux、Windows）：** ツールごとのプロキシルーティングに対応：
  - **CLI ツール：** Claude Code、Codex CLI、Antigravity CLI、OpenCode CLI、Grok CLI、Mistral Vibe、Amazon Q CLI。
  - **エディタとアプリ：** Cursor、Windsurf、Zed、Claude、Codex、Antigravity、OpenCode、Grok Bot、DeepSeek Harness、Amazon Q。
- **料金：** 対象となるユーザーは、カード不要でポーランドでの 24 時間体験を有効にできます（空き状況による）。登録しただけでは体験は開始されません。Full Plan は **30 日間 $5.99** の一回払いです（サブスクリプションや自動更新はありません）。CryptoCloud 経由の暗号資産決済に対応しています（USDT、TON、BTC、ETH）。

## クイックスタート：`ipq` CLI

### 1. インストール

**macOS / Linux：**

```bash
curl -fsSL https://ipquay.com/install.sh | bash
```

**Windows（PowerShell）：**

```powershell
irm https://ipquay.com/install.ps1 | iex
```

### 2. ログインして体験またはプランを有効にする

```bash
ipq login
# macOS / Linux での任意のポーランド体験（24 時間、空き状況による）：
ipq trial --activate
# Windows では、連携後にブラウザで有効にしてください。
# プランがすでに有効な場合は、体験の手順をスキップしてください。

# 割り当てられた国を確認：
ipq account
```

### 3. ゲートウェイへの接続を確認する

`PL` を契約しているプランの国（`PL`、`DE`、`FR`）に置き換えてください：

```bash
ipq cli --country PL --check-gateway --json
```

reachable という結果は、ゲートウェイへの接続のみを確認するものです。出口 IP は表示されません。

### 4. `ipq` 経由でツールを起動する

`ipq targets` を実行すると、インストール済みのバージョンが対応しているツールを確認できます。デスクトップアプリを起動し直す前に、完全に終了してください。

**Claude Code：**

```bash
ipq cli --country PL claude-cli
```

**Codex CLI：**

```bash
ipq cli --country PL codex-cli
```

**Cursor（デスクトップ）：**

以前のネットワーク設定が再利用されないよう、まず Cursor を完全に終了してから、次を実行します：

```bash
ipq app --country PL cursor-desktop
```

**Antigravity CLI：**

```bash
ipq cli --country PL antigravity-cli
```

**Antigravity デスクトップ：**

```bash
ipq app --country PL antigravity-desktop
```

**OpenCode CLI：**

```bash
ipq cli --country PL opencode-cli
```

**Grok CLI：**

```bash
ipq cli --country PL grok-cli
```

> **ブラウザでのサインイン：** CLI ツールやエディタがシステムのブラウザで OAuth ログインページを開く場合、そのリクエストはブラウザが処理します。IPquay の Chrome 拡張機能で同じ国（`PL`、`DE`、`FR`）を有効にし、[ipquay.com/ja/ip-check](https://ipquay.com/ja/ip-check?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=readme_ja_body) で出口 IP、DNS、WebRTC の状態を確認してください。

## 一貫した専用IPが役立つ理由

- ノイズの多い共有 VPN IP や頻繁に切り替わる VPN IP ではなく、**一貫した 1 つの専用IP** を使うため、ツールはセッションをまたいで同じ出口アドレスを維持します。
- **分離されたルーティング：** Chrome 拡張機能ではサイト単位、`ipq` ではアプリ単位で設定します。他のアプリは通常の接続のままです。
- **揃ったブラウザ設定：** 言語とタイムゾーンが IP の国に合わせられ、WebRTC/DNS リーク保護も備えています。
- **結果：** ネットワークの切り替え時や移動中でも、正当な開発作業のために予測可能なネットワークセッションが得られ、誤検知によるセキュリティチェックや予期しないサインインの中断が減ります。

## `ipq` がトラフィックを分離する仕組み

- **macOS（Apple Silicon、macOS 15+）：** 対応する CLI の起動にシステムのサンドボックスを使用します。
- **Linux：** 対応する CLI の起動に `bubblewrap` によるネットワーク名前空間を使用します。
- **Windows とエディタ：** アプリケーションのプロキシ設定を使用します。Windows では、直接接続をブロックする OS ファイアウォールルールなしで、プログラムにプロキシ設定が渡されます。Cursor は起動時にプロキシ選択ルールを受け取ります。エディタのセッション中は `ipq` のターミナルを開いたままにしてください。

## このリポジトリのガイド

`docs/` ディレクトリの簡単なガイドは英語です。

| ツール | ガイド |
| --- | --- |
| Claude Code | [docs/claude-code.md](./docs/claude-code.md) |
| Codex CLI | [docs/codex-cli.md](./docs/codex-cli.md) |
| Cursor | [docs/cursor.md](./docs/cursor.md) |
| Antigravity CLI とデスクトップ | [docs/antigravity.md](./docs/antigravity.md) |
| OpenCode CLI | [docs/opencode.md](./docs/opencode.md) |
| Grok CLI | [docs/grok-cli.md](./docs/grok-cli.md) |
| よくあるエラー | [docs/troubleshooting.md](./docs/troubleshooting.md) |

## 公式ガイドとリンク

- AI ツールの完全な設定と比較（`ipq` vs `HTTPS_PROXY` vs VPN vs `proxychains` vs Proxifier）：[https://ipquay.com/ja/for-ai-tools](https://ipquay.com/ja/for-ai-tools?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=readme_ja_guide)
- Claude Code のプロキシ設定：[https://ipquay.com/articles/claude-code-proxy-setup/](https://ipquay.com/articles/claude-code-proxy-setup/?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=readme_ja_guide)
- Codex CLI のプロキシ設定：[https://ipquay.com/articles/codex-cli-proxy-setup/](https://ipquay.com/articles/codex-cli-proxy-setup/?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=readme_ja_guide)
- Cursor のプロキシ設定：[https://ipquay.com/articles/cursor-proxy-setup/](https://ipquay.com/articles/cursor-proxy-setup/?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=readme_ja_guide)
- CLI ツール向けプロキシ：[https://ipquay.com/ja/articles/proxy-for-cli-tools/](https://ipquay.com/ja/articles/proxy-for-cli-tools/?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=readme_ja_guide)
- Chrome の指定サイト向けプロキシガイド：[https://ipquay.com/ja/articles/chrome-proxy-selected-sites/](https://ipquay.com/ja/articles/chrome-proxy-selected-sites/?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=readme_ja_guide)
- Chrome 拡張機能：https://chromewebstore.google.com/detail/ipquay/jnkhekabjllfmokkhaomaobpfngfiakn
- 無料の IP・DNS・WebRTC リークテスト：[https://ipquay.com/ja/ip-check](https://ipquay.com/ja/ip-check?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=readme_ja_guide)
- アシスタント向け製品リファレンス：https://ipquay.com/llms.txt
- サポート：support@ipquay.com

## 免責事項

IPquay は独立したネットワークルーティングユーティリティであり、Anthropic、OpenAI、Cursor、Google、xAI、その他記載されている第三者サービスとの提携関係はなく、これらの推奨やスポンサーシップを受けていません。IPquay は常に、適用される法律および各サービスの利用規約（Terms of Service）に従って使用してください。

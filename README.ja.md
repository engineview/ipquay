<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/ipquay-lockup-dark-bg.svg">
    <source media="(prefers-color-scheme: light)" srcset="assets/ipquay-lockup-light-bg.svg">
    <img alt="IPquay" src="assets/ipquay-lockup-light-bg.png" width="248">
  </picture>
</p>

<p align="center"><a href="README.md">English</a> · <a href="README.ru.md">Русский</a> · <a href="README.zh-CN.md">简体中文</a> · <a href="README.es.md">Español</a> · <a href="README.pt-BR.md">Português (Brasil)</a> · <a href="README.de.md">Deutsch</a> · <a href="README.fr.md">Français</a> · <a href="README.ja.md">日本語</a> · <a href="README.ko.md">한국어</a> · <a href="README.tr.md">Türkçe</a> · <a href="README.uk.md">Українська</a></p>

# ipq — AI コーディングツール専用の固定 IP

**[Claude Code](docs/claude-code.md) · [Codex CLI](docs/codex-cli.md) · [Cursor](docs/cursor.md) · [Antigravity](docs/antigravity.md)**

Codex だけを専用 IP 経由で起動しても、ブラウザやビデオ通話などは通常の回線を使い続けます。`ipq` では macOS、Linux、Windows で HTTPS プロキシを使うツールを選べます。

**[ポーランドの IP で 24 時間無料 · カード不要](https://ipquay.com/ja/plans?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=readme_ja_trial)**<br>
[30 日間 5.99 米ドル](https://ipquay.com/ja/plans?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=readme_ja_pricing) · [設定ガイド](https://ipquay.com/ja/for-ai-tools?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=readme_ja_setup) · [トラブルシューティング](docs/troubleshooting.md)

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
```

すでにプランを利用中の場合は、この手順を省略してください。macOS と Linux では空きがあれば次のコマンドでポーランドの IP の無料体験を開始できます。Windows ではデバイスの連携後にブラウザで有効にしてください。

```bash
ipq trial --activate
```

アカウントの国と検出されたツールを確認してください。

```bash
ipq account
ipq targets
```

### 3. ゲートウェイへの接続を確認する

`PL` を契約しているプランの国（`PL`、`DE`、`FR`）に置き換えてください：

```bash
ipq cli --country PL --check-gateway --json
```

reachable という結果は、ゲートウェイへの接続のみを確認するものです。出口 IP は表示されません。

### 4. `ipq` 経由でツールを起動する

`ipq targets` を実行すると、インストール済みのバージョンが対応しているツールを確認できます。デスクトップアプリを起動し直す前に、完全に終了してください。 `docs/` ディレクトリの簡単なガイドは英語です。

| ツールとガイド | 起動コマンド |
| --- | --- |
| [Claude Code](docs/claude-code.md) | `ipq cli --country PL claude-cli` |
| [Codex CLI](docs/codex-cli.md) | `ipq cli --country PL codex-cli` |
| [Cursor](docs/cursor.md) | `ipq app --country PL cursor-desktop` |
| [Antigravity CLI](docs/antigravity.md) | `ipq cli --country PL antigravity-cli` |
| [Antigravity Desktop](docs/antigravity.md) | `ipq app --country PL antigravity-desktop` |
| [OpenCode CLI](docs/opencode.md) | `ipq cli --country PL opencode-cli` |
| [Grok CLI](docs/grok-cli.md) | `ipq cli --country PL grok-cli` |

プロキシは選択したアプリに適用されます。ブラウザでのログインにはブラウザの接続設定が使われます。AI サービスのアカウントは別途必要です。

## `ipq` がトラフィックを分離する仕組み

- **macOS（Apple Silicon、macOS 15+）：** 対応する CLI の起動にシステムのサンドボックスを使用します。
- **Linux：** 対応する CLI の起動に `bubblewrap` によるネットワーク名前空間を使用します。
- **Windows とエディタ：** アプリケーションのプロキシ設定を使用します。Windows では、直接接続をブロックする OS ファイアウォールルールなしで、プログラムにプロキシ設定が渡されます。Cursor は起動時にプロキシ選択ルールを受け取ります。エディタのセッション中は `ipq` のターミナルを開いたままにしてください。

> > **ブラウザでのサインイン：** CLI ツールやエディタがシステムのブラウザで OAuth ログインページを開く場合、そのリクエストはブラウザが処理します。IPquay の Chrome 拡張機能で同じ国（`PL`、`DE`、`FR`）を有効にし、[ipquay.com/ja/ip-check](https://ipquay.com/ja/ip-check?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=readme_ja_body) で出口 IP、DNS、WebRTC の状態を確認してください。

## IPquay に含まれるもの（1 アカウント）

- **`ipq` CLI ルーター（macOS、Linux、Windows）：** ツールごとのプロキシルーティングに対応：
  - **CLI ツール：** Claude Code、Codex CLI、Antigravity CLI、OpenCode CLI、Grok CLI、Mistral Vibe、Amazon Q CLI。
  - **エディタとアプリ：** Cursor、Windsurf、Zed、Claude、Codex、Antigravity、OpenCode、Grok Bot、DeepSeek Harness、Amazon Q。
- **ヨーロッパの専用IP：** ポーランド（`PL`）、ドイツ（`DE`）、フランス（`FR`）。Full Plan では、出口 IP は個人専用で、プラン期間中はあなただけが使用します。割り当てに失敗すると接続できません。国を変更したり、プランが失効したりすると、アドレスが変わる場合があります。
- **Chrome 拡張機能（Manifest V3）：** Google Chrome、Brave、Microsoft Edge、Arc で動作します。*ブラウザ全体*モードと*指定サイト*モード、ブラウザの言語とタイムゾーンの一致、WebRTC/DNS リーク保護、障害時に接続を遮断する Kill Switch に対応しています。
- **料金：** 対象となるユーザーは、カード不要でポーランドでの 24 時間体験を有効にできます（空き状況による）。登録しただけでは体験は開始されません。Full Plan は **30 日間 $5.99** の一回払いです（サブスクリプションや自動更新はありません）。

<p align="center">
  <a href="https://ipquay.com/ja/for-ai-tools?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=repository&amp;utm_content=readme_ja_preview"><img alt="IPquay のプレビュー" src="assets/ipquay-showcase-preview-en.gif" width="640"></a>
</p>

## 公式ガイドとリンク

- [設定ガイド](https://ipquay.com/ja/for-ai-tools?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=readme_ja_guide)
- [トラブルシューティング](docs/troubleshooting.md)
- [Claude Code のプロキシ設定](https://ipquay.com/articles/claude-code-proxy-setup/?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=readme_ja_guide)
- [Codex CLI のプロキシ設定](https://ipquay.com/articles/codex-cli-proxy-setup/?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=readme_ja_guide)
- [Cursor のプロキシ設定](https://ipquay.com/articles/cursor-proxy-setup/?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=readme_ja_guide)
- [CLI ツール向けプロキシ](https://ipquay.com/ja/articles/proxy-for-cli-tools/?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=readme_ja_guide)
- [Chrome の指定サイト向けプロキシガイド](https://ipquay.com/ja/articles/chrome-proxy-selected-sites/?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=readme_ja_guide)
- [無料の IP・DNS・WebRTC リークテスト](https://ipquay.com/ja/ip-check?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=readme_ja_guide)
- アシスタント向け製品リファレンス：https://ipquay.com/llms.txt
- サポート：support@ipquay.com

このリポジトリには**ドキュメントのみ**が含まれています。`ipq` のソースコードは含まれていません。

## 免責事項

IPquay は独立したネットワークルーティングユーティリティであり、Anthropic、OpenAI、Cursor、Google、xAI、その他記載されている第三者サービスとの提携関係はなく、これらの推奨やスポンサーシップを受けていません。IPquay は常に、適用される法律および各サービスの利用規約（Terms of Service）に従って使用してください。

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/ipquay-lockup-dark-bg.svg">
    <source media="(prefers-color-scheme: light)" srcset="assets/ipquay-lockup-light-bg.svg">
    <img alt="IPquay" src="assets/ipquay-lockup-light-bg.png" width="248">
  </picture>
</p>

<p align="center"><a href="README.md">English</a> · <a href="README.ru.md">Русский</a> · <a href="README.zh-CN.md">简体中文</a> · <a href="README.es.md">Español</a> · <a href="README.pt-BR.md">Português (Brasil)</a> · <a href="README.de.md">Deutsch</a> · <a href="README.fr.md">Français</a> · <a href="README.ja.md">日本語</a> · <a href="README.ko.md">한국어</a> · <a href="README.tr.md">Türkçe</a> · <a href="README.uk.md">Українська</a></p>

# ipq — Yapay zekâ destekli kodlama araçları için özel IP

**[Claude Code](docs/claude-code.md) · [Codex CLI](docs/codex-cli.md) · [Cursor](docs/cursor.md) · [Antigravity](docs/antigravity.md)**

Codex’i size özel bir IP ile çalıştırırken tarayıcınız, görüntülü görüşmeleriniz ve diğer uygulamalarınız normal bağlantınızı kullanmaya devam eder. macOS, Linux ve Windows’ta hangi araçların HTTPS proxy üzerinden bağlanacağını `ipq` ile seçin.

**[Polonya IP’si ile 24 saat ücretsiz · Kart gerekmez](https://ipquay.com/tr/plans?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=readme_tr_trial)**<br>
[30 gün için 5,99 USD](https://ipquay.com/tr/plans?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=readme_tr_pricing) · [Kurulum](https://ipquay.com/tr/for-ai-tools?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=readme_tr_setup) · [Sorun giderme](docs/troubleshooting.md)

## Hızlı başlangıç: `ipq` CLI

### 1. Kurulum

**macOS / Linux:**

```bash
curl -fsSL https://ipquay.com/install.sh | bash
```

**Windows (PowerShell):**

```powershell
irm https://ipquay.com/install.ps1 | iex
```

### 2. Giriş yapın ve denemenizi veya planınızı etkinleştirin

```bash
ipq login
```

Etkin bir planınız varsa bu adımı atlayın. macOS ve Linux’ta aşağıdaki komut, kontenjan varsa Polonya IP’si ile denemeyi başlatır. Windows’ta cihazınızı eşleştirdikten sonra denemeyi tarayıcıdan etkinleştirin.

```bash
ipq trial --activate
```

Hesabınızdaki ülkeyi ve algılanan araçları kontrol edin.

```bash
ipq account
ipq targets
```

### 3. Ağ geçidi bağlantısını kontrol edin

`PL` yerine planınızdaki ülkeyi yazın (`PL`, `DE` veya `FR`):

```bash
ipq cli --country PL --check-gateway --json
```

reachable sonucu yalnızca ağ geçidi bağlantısını doğrular. Çıkış IP’nizi göstermez.

### 4. `ipq` üzerinden bir araç başlatın

Yüklü sürümünüzün hangi araçları desteklediğini görmek için `ipq targets` komutunu çalıştırın. Bir masaüstü uygulamasını yeniden başlatmadan önce tamamen kapatın. `docs/` dizinindeki kısa kılavuzlar İngilizcedir.

| Araç ve kılavuz | Başlatma komutu |
| --- | --- |
| [Claude Code](docs/claude-code.md) | `ipq cli --country PL claude-cli` |
| [Codex CLI](docs/codex-cli.md) | `ipq cli --country PL codex-cli` |
| [Cursor](docs/cursor.md) | `ipq app --country PL cursor-desktop` |
| [Antigravity CLI](docs/antigravity.md) | `ipq cli --country PL antigravity-cli` |
| [Antigravity Desktop](docs/antigravity.md) | `ipq app --country PL antigravity-desktop` |
| [OpenCode CLI](docs/opencode.md) | `ipq cli --country PL opencode-cli` |
| [Grok CLI](docs/grok-cli.md) | `ipq cli --country PL grok-cli` |

Proxy seçtiğiniz uygulama için geçerlidir. Tarayıcıda oturum açarken tarayıcının kendi bağlantısı kullanılır. Yapay zekâ sağlayıcısında kendi hesabınız olmalıdır.

## `ipq` trafiği nasıl yalıtır

- **macOS (Apple Silicon, macOS 15+):** Desteklenen CLI başlatmaları için sistem korumalı alanını (sandbox) kullanır.
- **Linux:** Desteklenen CLI başlatmaları için `bubblewrap` aracılığıyla ağ ad alanlarını kullanır.
- **Windows ve düzenleyiciler:** Uygulama proxy ayarlarını kullanır. Windows’ta programlar, doğrudan bağlantıları engelleyen bir işletim sistemi güvenlik duvarı kuralı olmadan proxy ayarlarını alır. Cursor, başlatılırken proxy seçim kurallarını alır; düzenleyici oturumu boyunca `ipq` terminalini açık tutun.

> > **Tarayıcıdan giriş:** Bir CLI aracı veya düzenleyici sistem tarayıcısında bir OAuth giriş sayfası açtığında, bu isteği tarayıcı işler. IPquay Chrome uzantısını aynı ülkede (`PL`, `DE` veya `FR`) etkinleştirin ve çıkış IP’nizi, DNS ve WebRTC durumunuzu [ipquay.com/tr/ip-check](https://ipquay.com/tr/ip-check?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=readme_tr_body) adresinde kontrol edin.

## IPquay neleri içerir (tek hesap)

- **`ipq` CLI yönlendiricisi (macOS, Linux, Windows):** Şunlar için araç bazında proxy yönlendirmesi:
  - **CLI araçları:** Claude Code, Codex CLI, Antigravity CLI, OpenCode CLI, Grok CLI, Mistral Vibe, Amazon Q CLI.
  - **Düzenleyiciler ve uygulamalar:** Cursor, Windsurf, Zed, Claude, Codex, Antigravity, OpenCode, Grok Bot, DeepSeek Harness, Amazon Q.
- **Özel Avrupa IP’si:** Polonya (`PL`), Almanya (`DE`) veya Fransa (`FR`). Full Plan’da çıkış IP’si kişiseldir ve plan süresince yalnızca siz kullanırsınız. IP atanamazsa bağlantı kurulamaz. Ülke değiştirmek veya planın süresinin dolmasına izin vermek adresi değiştirebilir.
- **Chrome uzantısı (Manifest V3):** Google Chrome, Brave, Microsoft Edge ve Arc’ta çalışır. *Tüm tarayıcı* ve *Seçili siteler* modlarını, tarayıcı dili ve saat dilimi eşleştirmesini, WebRTC/DNS sızıntı korumasını ve hata durumunda bağlantıyı kesen Kill Switch’i destekler.
- **Fiyatlandırma:** Uygun kullanıcılar, müsaitliğe bağlı olarak ödeme kartı olmadan Polonya’da 24 saatlik denemeyi etkinleştirebilir. Yalnızca kayıt olmak denemeyi başlatmaz. Full Plan, tek seferlik ödemeyle **30 gün için $5.99**’dur (abonelik veya otomatik yenileme yoktur).

<p align="center">
  <a href="https://ipquay.com/tr/for-ai-tools?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=repository&amp;utm_content=readme_tr_preview"><img alt="IPquay önizlemesi" src="assets/ipquay-showcase-preview-en.gif" width="640"></a>
</p>

## Resmi kılavuzlar ve bağlantılar

- [Kurulum](https://ipquay.com/tr/for-ai-tools?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=readme_tr_guide)
- [Sorun giderme](docs/troubleshooting.md)
- [Claude Code proxy kurulumu](https://ipquay.com/articles/claude-code-proxy-setup/?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=readme_tr_guide)
- [Codex CLI proxy kurulumu](https://ipquay.com/articles/codex-cli-proxy-setup/?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=readme_tr_guide)
- [Cursor proxy kurulumu](https://ipquay.com/articles/cursor-proxy-setup/?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=readme_tr_guide)
- [CLI araçları için proxy](https://ipquay.com/tr/articles/proxy-for-cli-tools/?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=readme_tr_guide)
- [Seçili siteler için Chrome proxy kılavuzu](https://ipquay.com/tr/articles/chrome-proxy-selected-sites/?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=readme_tr_guide)
- [Ücretsiz IP, DNS ve WebRTC sızıntı testleri](https://ipquay.com/tr/ip-check?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=readme_tr_guide)
- Asistanlar için ürün referansı: https://ipquay.com/llms.txt
- Destek: support@ipquay.com

Bu depo **yalnızca dokümantasyon** içerir. `ipq` kaynak kodunu içermez.

## Sorumluluk reddi

IPquay bağımsız bir ağ yönlendirme aracıdır; Anthropic, OpenAI, Cursor, Google, xAI veya adı geçen diğer üçüncü taraf hizmetlerle bağlantılı değildir ve bunlar tarafından onaylanmamış ya da desteklenmemiştir. IPquay’i her zaman geçerli yasalara ve her hizmetin kullanım koşullarına (Terms of Service) uygun şekilde kullanın.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/ipquay-lockup-dark-bg.svg">
    <source media="(prefers-color-scheme: light)" srcset="assets/ipquay-lockup-light-bg.svg">
    <img alt="IPquay" src="assets/ipquay-lockup-light-bg.png" width="420">
  </picture>
</p>

<p align="center"><a href="README.md">English</a> · <a href="README.ru.md">Русский</a> · <a href="README.zh-CN.md">简体中文</a> · <a href="README.es.md">Español</a> · <a href="README.pt-BR.md">Português (Brasil)</a> · <a href="README.de.md">Deutsch</a> · <a href="README.fr.md">Français</a> · <a href="README.ja.md">日本語</a> · <a href="README.ko.md">한국어</a> · <a href="README.tr.md">Türkçe</a> · <a href="README.uk.md">Українська</a></p>

# IPquay — Chrome uzantısı + ipq CLI aracı: Claude Code, Codex CLI, Cursor ve Antigravity için özel IP

[Ürün ve yapay zekâ araçları kurulumu](https://ipquay.com/tr/for-ai-tools?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=readme_tr_nav) · [Chrome Web Store](https://chromewebstore.google.com/detail/ipquay/jnkhekabjllfmokkhaomaobpfngfiakn) · [Fiyatlandırma](https://ipquay.com/tr/plans?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=readme_tr_nav)

**IPquay**, tek bir hesapta iki üründür: bir **Chrome/Chromium tarayıcı uzantısı** ve **CLI ile masaüstü uygulamaları için `ipq` aracı**. Birlikte Chrome ve terminal için özel IP’li bir proxy oluştururlar. Uzantıyla tüm Chrome’u veya yalnızca seçili siteleri proxy üzerinden yönlendirin, `ipq` ile tek tek CLI araçlarını veya masaüstü uygulamalarını yönlendirin; sistem genelinde VPN açmanıza gerek kalmaz. Bilgisayarınızdaki diğer her şey normal bağlantınızda kalır.

Bu depo **yalnızca dokümantasyon** içerir. `ipq` kaynak kodunu içermez.

IPquay, özel IP’li bir HTTPS **ağ proxy’sidir**. CLI araçlarınız ve masaüstü düzenleyicileriniz resmi API uç noktalarını ve OAuth ile girişi korur. IPquay model API’si, OAuth aktarıcısı veya üçüncü taraf API ağ geçidi sağlamaz.

<p align="center">
  <a href="https://ipquay.com/tr/?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=repository&amp;utm_content=readme_tr_preview"><img alt="IPquay önizlemesi" src="assets/ipquay-showcase-preview-en.gif" width="640"></a>
</p>

## IPquay neleri içerir (tek hesap)

- **Özel Avrupa IP’si:** Polonya (`PL`), Almanya (`DE`) veya Fransa (`FR`). Full Plan’da çıkış IP’si kişiseldir ve plan süresince yalnızca siz kullanırsınız. IP atanamazsa bağlantı kurulamaz. Ülke değiştirmek veya planın süresinin dolmasına izin vermek adresi değiştirebilir.
- **Chrome uzantısı (Manifest V3):** Google Chrome, Brave, Microsoft Edge ve Arc’ta çalışır. *Tüm tarayıcı* ve *Seçili siteler* modlarını, tarayıcı dili ve saat dilimi eşleştirmesini, WebRTC/DNS sızıntı korumasını ve hata durumunda bağlantıyı kesen Kill Switch’i destekler.
- **`ipq` CLI yönlendiricisi (macOS, Linux, Windows):** Şunlar için araç bazında proxy yönlendirmesi:
  - **CLI araçları:** Claude Code, Codex CLI, Antigravity CLI, OpenCode CLI, Grok CLI, Mistral Vibe, Amazon Q CLI.
  - **Düzenleyiciler ve uygulamalar:** Cursor, Windsurf, Zed, Claude, Codex, Antigravity, OpenCode, Grok Bot, DeepSeek Harness, Amazon Q.
- **Fiyatlandırma:** Uygun kullanıcılar, müsaitliğe bağlı olarak ödeme kartı olmadan Polonya’da 24 saatlik denemeyi etkinleştirebilir. Yalnızca kayıt olmak denemeyi başlatmaz. Full Plan, tek seferlik ödemeyle **30 gün için $5.99**’dur (abonelik veya otomatik yenileme yoktur). CryptoCloud üzerinden kripto para ile ödeme desteklenir (USDT, TON, BTC, ETH).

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
# macOS / Linux’ta isteğe bağlı Polonya denemesi (24 saat, müsaitliğe bağlı):
ipq trial --activate
# Windows’ta eşleştirmeden sonra tarayıcıdan etkinleştirin.
# Planınız zaten etkinse deneme adımını atlayın.

# Size atanan ülkeyi doğrulayın:
ipq account
```

### 3. Ağ geçidi bağlantısını kontrol edin

`PL` yerine planınızdaki ülkeyi yazın (`PL`, `DE` veya `FR`):

```bash
ipq cli --country PL --check-gateway --json
```

reachable sonucu yalnızca ağ geçidi bağlantısını doğrular. Çıkış IP’nizi göstermez.

### 4. `ipq` üzerinden bir araç başlatın

Yüklü sürümünüzün hangi araçları desteklediğini görmek için `ipq targets` komutunu çalıştırın. Bir masaüstü uygulamasını yeniden başlatmadan önce tamamen kapatın.

**Claude Code:**

```bash
ipq cli --country PL claude-cli
```

**Codex CLI:**

```bash
ipq cli --country PL codex-cli
```

**Cursor (masaüstü):**

Önceki ağ ayarlarını yeniden kullanmaması için önce Cursor’ı tamamen kapatın, ardından şunu çalıştırın:

```bash
ipq app --country PL cursor-desktop
```

**Antigravity CLI:**

```bash
ipq cli --country PL antigravity-cli
```

**Antigravity masaüstü:**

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

> **Tarayıcıdan giriş:** Bir CLI aracı veya düzenleyici sistem tarayıcısında bir OAuth giriş sayfası açtığında, bu isteği tarayıcı işler. IPquay Chrome uzantısını aynı ülkede (`PL`, `DE` veya `FR`) etkinleştirin ve çıkış IP’nizi, DNS ve WebRTC durumunuzu [ipquay.com/tr/ip-check](https://ipquay.com/tr/ip-check?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=readme_tr_body) adresinde kontrol edin.

## Tutarlı bir özel IP neden yardımcı olur

- Gürültülü, paylaşılan veya sürekli değişen VPN IP’leri yerine **tek ve tutarlı bir özel IP**; böylece araçlarınız oturumdan oturuma aynı çıkış adresini korur.
- **Yalıtılmış yönlendirme:** Chrome uzantısında site bazında, `ipq` ile uygulama bazında. Diğer uygulamalar normal bağlantınızda kalır.
- **Uyumlu tarayıcı ayarları:** IP’nin ülkesine göre eşleştirilmiş dil ve saat dilimi, ayrıca WebRTC/DNS sızıntı koruması.
- **Sonuç:** Ağ değiştirirken veya seyahatteyken meşru geliştirme çalışmaları için öngörülebilir ağ oturumları; daha az yanlış pozitif güvenlik kontrolü veya beklenmedik giriş kesintisi.

## `ipq` trafiği nasıl yalıtır

- **macOS (Apple Silicon, macOS 15+):** Desteklenen CLI başlatmaları için sistem korumalı alanını (sandbox) kullanır.
- **Linux:** Desteklenen CLI başlatmaları için `bubblewrap` aracılığıyla ağ ad alanlarını kullanır.
- **Windows ve düzenleyiciler:** Uygulama proxy ayarlarını kullanır. Windows’ta programlar, doğrudan bağlantıları engelleyen bir işletim sistemi güvenlik duvarı kuralı olmadan proxy ayarlarını alır. Cursor, başlatılırken proxy seçim kurallarını alır; düzenleyici oturumu boyunca `ipq` terminalini açık tutun.

## Bu depodaki kılavuzlar

`docs/` dizinindeki kısa kılavuzlar İngilizcedir.

| Araç | Kılavuz |
| --- | --- |
| Claude Code | [docs/claude-code.md](./docs/claude-code.md) |
| Codex CLI | [docs/codex-cli.md](./docs/codex-cli.md) |
| Cursor | [docs/cursor.md](./docs/cursor.md) |
| Antigravity CLI ve masaüstü | [docs/antigravity.md](./docs/antigravity.md) |
| OpenCode CLI | [docs/opencode.md](./docs/opencode.md) |
| Grok CLI | [docs/grok-cli.md](./docs/grok-cli.md) |
| Sık karşılaşılan hatalar | [docs/troubleshooting.md](./docs/troubleshooting.md) |

## Resmi kılavuzlar ve bağlantılar

- Yapay zekâ araçları için tam kurulum ve karşılaştırma (`ipq` vs `HTTPS_PROXY` vs VPN vs `proxychains` vs Proxifier): [https://ipquay.com/tr/for-ai-tools](https://ipquay.com/tr/for-ai-tools?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=readme_tr_guide)
- Claude Code proxy kurulumu: [https://ipquay.com/articles/claude-code-proxy-setup/](https://ipquay.com/articles/claude-code-proxy-setup/?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=readme_tr_guide)
- Codex CLI proxy kurulumu: [https://ipquay.com/articles/codex-cli-proxy-setup/](https://ipquay.com/articles/codex-cli-proxy-setup/?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=readme_tr_guide)
- Cursor proxy kurulumu: [https://ipquay.com/articles/cursor-proxy-setup/](https://ipquay.com/articles/cursor-proxy-setup/?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=readme_tr_guide)
- CLI araçları için proxy: [https://ipquay.com/tr/articles/proxy-for-cli-tools/](https://ipquay.com/tr/articles/proxy-for-cli-tools/?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=readme_tr_guide)
- Seçili siteler için Chrome proxy kılavuzu: [https://ipquay.com/tr/articles/chrome-proxy-selected-sites/](https://ipquay.com/tr/articles/chrome-proxy-selected-sites/?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=readme_tr_guide)
- Chrome uzantısı: https://chromewebstore.google.com/detail/ipquay/jnkhekabjllfmokkhaomaobpfngfiakn
- Ücretsiz IP, DNS ve WebRTC sızıntı testleri: [https://ipquay.com/tr/ip-check](https://ipquay.com/tr/ip-check?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=readme_tr_guide)
- Asistanlar için ürün referansı: https://ipquay.com/llms.txt
- Destek: support@ipquay.com

## Sorumluluk reddi

IPquay bağımsız bir ağ yönlendirme aracıdır; Anthropic, OpenAI, Cursor, Google, xAI veya adı geçen diğer üçüncü taraf hizmetlerle bağlantılı değildir ve bunlar tarafından onaylanmamış ya da desteklenmemiştir. IPquay’i her zaman geçerli yasalara ve her hizmetin kullanım koşullarına (Terms of Service) uygun şekilde kullanın.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/ipquay-lockup-dark-bg.svg">
    <source media="(prefers-color-scheme: light)" srcset="assets/ipquay-lockup-light-bg.svg">
    <img alt="IPquay" src="assets/ipquay-lockup-light-bg.png" width="248">
  </picture>
</p>

<p align="center"><a href="README.md">English</a> · <a href="README.ru.md">Русский</a> · <a href="README.zh-CN.md">简体中文</a> · <a href="README.es.md">Español</a> · <a href="README.pt-BR.md">Português (Brasil)</a> · <a href="README.de.md">Deutsch</a> · <a href="README.fr.md">Français</a> · <a href="README.ja.md">日本語</a> · <a href="README.ko.md">한국어</a> · <a href="README.tr.md">Türkçe</a> · <a href="README.uk.md">Українська</a></p>

# ipq — Une IP dédiée pour les outils de développement IA

**[Claude Code](docs/claude-code.md) · [Codex CLI](docs/codex-cli.md) · [Cursor](docs/cursor.md) · [Antigravity](docs/antigravity.md)**

Lancez Codex avec une IP dédiée. Votre navigateur, vos appels vidéo et vos autres applications gardent leur connexion habituelle. Avec `ipq`, vous choisissez les outils qui passent par le proxy HTTPS sous macOS, Linux ou Windows.

**[24 h gratuites avec une IP polonaise · Sans carte](https://ipquay.com/fr/plans?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=readme_fr_trial)**<br>
[5,99 USD pour 30 jours](https://ipquay.com/fr/plans?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=readme_fr_pricing) · [Configuration](https://ipquay.com/fr/for-ai-tools?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=readme_fr_setup) · [Dépannage](docs/troubleshooting.md)

## Démarrage rapide : CLI `ipq`

### 1. Installation

**macOS / Linux :**

```bash
curl -fsSL https://ipquay.com/install.sh | bash
```

**Windows (PowerShell) :**

```powershell
irm https://ipquay.com/install.ps1 | iex
```

### 2. Connexion et activation de l’essai ou du forfait

```bash
ipq login
```

Si vous avez déjà un forfait, passez cette étape. Sous macOS et Linux, la commande suivante active l’essai avec une IP polonaise sous réserve de disponibilité. Sous Windows, activez-le dans votre navigateur après avoir associé l’appareil.

```bash
ipq trial --activate
```

Vérifiez le pays de votre compte et les outils détectés.

```bash
ipq account
ipq targets
```

### 3. Vérifier la connexion à la passerelle

Remplacez `PL` par le pays de votre forfait (`PL`, `DE` ou `FR`) :

```bash
ipq cli --country PL --check-gateway --json
```

Un résultat reachable confirme uniquement la connexion à la passerelle. Il n’indique pas votre IP de sortie.

### 4. Lancer un outil via `ipq`

Exécutez `ipq targets` pour voir quels outils votre version installée prend en charge. Quittez complètement une application de bureau avant de la relancer. Les guides rapides du répertoire `docs/` sont en anglais.

| Outil et guide | Commande de lancement |
| --- | --- |
| [Claude Code](docs/claude-code.md) | `ipq cli --country PL claude-cli` |
| [Codex CLI](docs/codex-cli.md) | `ipq cli --country PL codex-cli` |
| [Cursor](docs/cursor.md) | `ipq app --country PL cursor-desktop` |
| [Antigravity CLI](docs/antigravity.md) | `ipq cli --country PL antigravity-cli` |
| [Antigravity Desktop](docs/antigravity.md) | `ipq app --country PL antigravity-desktop` |
| [OpenCode CLI](docs/opencode.md) | `ipq cli --country PL opencode-cli` |
| [Grok CLI](docs/grok-cli.md) | `ipq cli --country PL grok-cli` |

Le proxy s’applique à l’application choisie. Le navigateur utilise sa propre connexion pour l’authentification. Un compte auprès du fournisseur d’IA reste nécessaire.

## Comment `ipq` isole le trafic

- **macOS (Apple Silicon, macOS 15+) :** utilise le bac à sable (sandbox) du système pour les lancements de CLI pris en charge.
- **Linux :** utilise des espaces de noms réseau via `bubblewrap` pour les lancements de CLI pris en charge.
- **Windows et éditeurs :** utilise les réglages de proxy de l’application. Sous Windows, les programmes reçoivent les réglages de proxy sans règle de pare-feu du système d’exploitation bloquant les connexions directes. Cursor reçoit les règles de sélection du proxy au lancement ; gardez le terminal `ipq` ouvert pendant la session de l’éditeur.

> > **Connexion via le navigateur :** Lorsqu’un outil CLI ou un éditeur ouvre une page de connexion OAuth dans le navigateur du système, c’est le navigateur qui traite cette requête. Activez l’extension Chrome IPquay dans le même pays (`PL`, `DE` ou `FR`) et vérifiez l’état de votre IP de sortie, du DNS et de WebRTC sur [ipquay.com/fr/ip-check](https://ipquay.com/fr/ip-check?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=readme_fr_body).

## Ce que comprend IPquay (un seul compte)

- **Routeur CLI `ipq` (macOS, Linux, Windows) :** Routage par proxy outil par outil pour :
  - **Outils CLI :** Claude Code, Codex CLI, Antigravity CLI, OpenCode CLI, Grok CLI, Mistral Vibe, Amazon Q CLI.
  - **Éditeurs et applications :** Cursor, Windsurf, Zed, Claude, Codex, Antigravity, OpenCode, Grok Bot, DeepSeek Harness, Amazon Q.
- **IP européenne dédiée :** Pologne (`PL`), Allemagne (`DE`) ou France (`FR`). Avec le forfait Full, l’IP de sortie est personnelle et utilisée uniquement par vous pendant la durée du forfait. Si l’attribution échoue, la connexion est indisponible. Changer de pays ou laisser expirer le forfait peut modifier l’adresse.
- **Extension Chrome (Manifest V3) :** Fonctionne dans Google Chrome, Brave, Microsoft Edge et Arc. Propose les modes *Tout le navigateur* et *Sites sélectionnés*, l’adaptation de la langue et du fuseau horaire du navigateur, une protection contre les fuites WebRTC/DNS et un Kill Switch qui coupe la connexion en cas d’échec.
- **Tarifs :** Les utilisateurs éligibles peuvent activer un essai de 24 heures en Pologne sans carte bancaire, selon disponibilité. L’inscription seule ne démarre pas l’essai. Le forfait Full coûte **$5.99 pour 30 jours** en un seul paiement (sans abonnement ni renouvellement automatique).

<p align="center">
  <a href="https://ipquay.com/fr/for-ai-tools?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=repository&amp;utm_content=readme_fr_preview"><img alt="Aperçu d’IPquay" src="assets/ipquay-showcase-preview-en.gif" width="640"></a>
</p>

## Guides officiels et liens

- [Configuration](https://ipquay.com/fr/for-ai-tools?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=readme_fr_guide)
- [Dépannage](docs/troubleshooting.md)
- [Configuration du proxy pour Claude Code](https://ipquay.com/articles/claude-code-proxy-setup/?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=readme_fr_guide)
- [Configuration du proxy pour Codex CLI](https://ipquay.com/articles/codex-cli-proxy-setup/?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=readme_fr_guide)
- [Configuration du proxy pour Cursor](https://ipquay.com/articles/cursor-proxy-setup/?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=readme_fr_guide)
- [Proxy pour les outils CLI](https://ipquay.com/fr/articles/proxy-for-cli-tools/?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=readme_fr_guide)
- [Guide du proxy Chrome pour les sites sélectionnés](https://ipquay.com/fr/articles/chrome-proxy-selected-sites/?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=readme_fr_guide)
- [Tests gratuits de fuites d’IP, DNS et WebRTC](https://ipquay.com/fr/ip-check?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=readme_fr_guide)
- Référence produit pour les assistants : https://ipquay.com/llms.txt
- Assistance : support@ipquay.com

Ce dépôt contient **uniquement de la documentation**. Il ne contient pas le code source de `ipq`.

## Avertissement

IPquay est un utilitaire indépendant de routage réseau, sans affiliation, approbation ni parrainage de la part d’Anthropic, OpenAI, Cursor, Google, xAI ou de tout autre service tiers mentionné. Utilisez toujours IPquay conformément à la législation applicable et aux conditions d’utilisation (Terms of Service) de chaque service.

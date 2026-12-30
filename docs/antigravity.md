# Antigravity CLI and desktop through ipq

Route Antigravity CLI or the Antigravity desktop app through your IPquay dedicated IP. Other apps stay on the regular connection.

Official pages:

- [AI tools setup](https://ipquay.com/for-ai-tools?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=antigravity_body) (published launch commands for `antigravity-cli` and `antigravity-desktop`)
- [Proxy for CLI tools](https://ipquay.com/articles/proxy-for-cli-tools/?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=antigravity_body)
- [Product reference](https://ipquay.com/llms-full.txt)

IPquay is a dedicated-IP HTTPS network proxy. Antigravity keeps its official API endpoint and OAuth sign-in. IPquay provides no model API or OAuth relay.

## Confirm targets

```bash
ipq login
ipq account
ipq targets
ipq cli --country PL --check-gateway --json
```

Replace `PL` with the country from `ipq account` (`PL`, `DE`, or `FR`). Use the names printed by `ipq targets` for your installed version. The live setup page currently publishes:

| Tool | Target | Command |
| --- | --- | --- |
| Antigravity CLI | `antigravity-cli` | `ipq cli --country PL antigravity-cli` |
| Antigravity desktop | `antigravity-desktop` | `ipq app --country PL antigravity-desktop` |

## Antigravity CLI

```bash
ipq cli --country PL antigravity-cli
```

Supported CLI launches on Apple Silicon (macOS 15+) use the system sandbox. On Linux they use `bubblewrap` network namespaces. On Windows, programs receive proxy settings without an OS firewall rule blocking direct connections.

## Antigravity desktop

Completely quit the desktop app first, then run:

```bash
ipq app --country PL antigravity-desktop
```

Keep the `ipq` terminal open for the app session if the launcher holds the local proxy for that process. Opening a second window of an already running app can reuse the first process and its network settings.

## Browser sign-in

If Antigravity opens a sign-in page in the system browser, that request follows the browser route. Set the [IPquay Chrome extension](https://chromewebstore.google.com/detail/ipquay/jnkhekabjllfmokkhaomaobpfngfiakn) to the same country. In Selected sites mode, include the login and API domains. Check [IP Check](https://ipquay.com/ip-check?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=antigravity_nav).

See [troubleshooting](./troubleshooting.md) if the browser works and the terminal times out.

IPquay is an independent network-routing utility and is not affiliated with Google or any other service mentioned. Use it in accordance with applicable laws and each service's Terms of Service.

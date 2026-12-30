# OpenCode CLI through ipq

Route only OpenCode CLI through your IPquay dedicated IP. Other apps stay on the regular connection.

Official pages:

- [AI tools setup](https://ipquay.com/for-ai-tools?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=opencode_body) (published launch command for `opencode-cli`)
- [Proxy for CLI tools](https://ipquay.com/articles/proxy-for-cli-tools/?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=opencode_body)
- [Product reference](https://ipquay.com/llms-full.txt)

The live setup page lists OpenCode among supported editors and apps as well as OpenCode CLI. It currently publishes a launch command for the CLI target `opencode-cli`. Run `ipq targets` to see which OpenCode entries your installed version supports. Do not guess a desktop target name.

## Launch

```bash
ipq login
ipq account
ipq targets
ipq cli --country PL --check-gateway --json
ipq cli --country PL opencode-cli
```

Replace `PL` with the country from `ipq account` (`PL`, `DE`, or `FR`). A reachable gateway check confirms connectivity only. It does not report the exit IP.

Supported CLI launches on Apple Silicon (macOS 15+) use the system sandbox. On Linux they use `bubblewrap` network namespaces. On Windows, programs receive proxy settings without an OS firewall rule blocking direct connections. Test helper processes separately if a child program ignores proxy environment variables.

## Browser sign-in

If OpenCode opens a sign-in page in the system browser, that request follows the browser route. Set the [IPquay Chrome extension](https://chromewebstore.google.com/detail/ipquay/jnkhekabjllfmokkhaomaobpfngfiakn) to the same country and check [IP Check](https://ipquay.com/ip-check?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=opencode_nav).

See [troubleshooting](./troubleshooting.md).

IPquay is an independent network-routing utility and is not affiliated with the OpenCode project or any other service mentioned. Use it in accordance with applicable laws and each service's Terms of Service.

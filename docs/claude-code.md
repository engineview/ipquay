# Claude Code through ipq

Route only Claude Code through your IPquay dedicated IP. Other apps stay on the regular connection.

Official pages:

- [AI tools setup](https://ipquay.com/for-ai-tools?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=claude_code_body)
- [Claude Code proxy setup with HTTPS_PROXY or ipq](https://ipquay.com/articles/claude-code-proxy-setup/?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=claude_code_body)
- [Proxy for CLI tools](https://ipquay.com/articles/proxy-for-cli-tools/?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=claude_code_body)

## Launch

Install `ipq` and Claude Code in the same environment, then sign in:

```bash
ipq login
ipq account
ipq targets
```

Look for `claude-cli` marked `installed`. Replace `PL` with the country from `ipq account` (`PL`, `DE`, or `FR`). Check the gateway, then start Claude Code from the project directory:

```bash
ipq cli --country PL --check-gateway --json
ipq cli --country PL claude-cli
```

A reachable gateway check confirms connectivity only. It does not report the exit IP.

## HTTPS_PROXY (existing proxy)

Claude Code supports `HTTP_PROXY`, `HTTPS_PROXY`, and `NO_PROXY`. If you already have a proxy address from your administrator, you can start one session with that variable. Choose one method for the first test so you know which settings took effect.

On macOS or Linux:

```bash
HTTPS_PROXY=https://proxy.example.com:8080 claude
```

On Windows PowerShell:

```powershell
$env:HTTPS_PROXY = 'https://proxy.example.com:8080'
claude
```

Claude Code reads lowercase `https_proxy` first in a Unix shell. A matching `NO_PROXY` entry sends requests directly. Restart Claude Code after changing these variables. Keep passwords out of command history.

With `ipq` on Apple Silicon (macOS 15+) and on Linux with `bubblewrap`, supported CLI launches use process-level isolation. You do not need to export global proxy variables for that launch.

## Check the session

In the interactive Claude Code session, enter `/status` and read the `Proxy` row. With `ipq`, a loopback address such as `127.0.0.1` is expected because `ipq` runs a local proxy. Keep the full URL private.

Ask Claude to reply `OK` without reading files. A reply confirms that a model request completed. A browser IP check measures the browser, not Claude Code.

## Browser sign-in

If Claude Code opens a sign-in page in the system browser, that request follows the browser route. Set the [IPquay Chrome extension](https://chromewebstore.google.com/detail/ipquay/jnkhekabjllfmokkhaomaobpfngfiakn) to the same country and check [IP Check](https://ipquay.com/ip-check?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=claude_code_nav).

If `CLAUDE_CONFIG_DIR` is unset, the official Claude Code guide notes that `ipq` can use a separate local profile directory. Sign in through Claude Code’s normal flow for that profile.

## Platform notes

- **macOS:** Apple Silicon and macOS 15 or later.
- **Linux:** `bubblewrap` must be installed and allowed to create namespaces.
- **Windows:** programs receive proxy settings without an OS firewall rule blocking direct connections.

See [troubleshooting](./troubleshooting.md) if Chrome works and the terminal times out.

IPquay is an independent network-routing utility and is not affiliated with Anthropic or any other service mentioned. Use it in accordance with applicable laws and each service's Terms of Service.

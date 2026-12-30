# Codex CLI through ipq

Route one Codex CLI session through your IPquay dedicated IP without changing global proxy settings.

Official pages:

- [AI tools setup](https://ipquay.com/for-ai-tools?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=codex_cli_body)
- [Codex CLI proxy setup for one project](https://ipquay.com/articles/codex-cli-proxy-setup/?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=codex_cli_body)
- [Proxy for CLI tools](https://ipquay.com/articles/proxy-for-cli-tools/?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=codex_cli_body)

## Launch

Install Codex CLI and `ipq` in the same environment. Pair the device once, then confirm the country and that the launcher found Codex:

```bash
ipq version
codex --version
ipq login
ipq targets
ipq account
```

Look for `installed` next to `codex-cli`. Open the project folder and replace `PL` with `DE` or `FR` if that is your plan country:

```bash
ipq cli --country PL --check-gateway --json
codex login status
ipq cli --country PL codex-cli
```

A successful gateway check returns `ok` set to `true` and `gateway` set to `reachable`. Also check the `country` value. `codex login status` can succeed even when a model is unavailable to the account.

The route applies to this launch. Opening the same repository in a separate terminal does not activate a project-wide rule.

## First read-only test

Pass Codex options after `--`:

```bash
ipq cli --country PL codex-cli -- --sandbox read-only
```

Use a test folder without sensitive files. Ask for a short reply without tools, then ask the agent to list only the top-level filenames. If the first request works and the second fails, inspect local tool permissions and the working directory before changing the proxy.

A reply shows the model was reachable. A command the agent runs may have its own network restrictions. A browser IP test only checks that browser.

## Sign-in and profile

`ipq` respects `CODEX_HOME` and otherwise uses `~/.codex`. Opening a different directory does not automatically select a new account.

If Codex opens a sign-in page in the system browser, set the IPquay Chrome extension to the same country and check [IP Check](https://ipquay.com/ip-check?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=codex_cli_body).

## If the CLI fails to start

- **macOS:** Apple Silicon and macOS 15 or later. Run `command -v codex` in the same shell. Check the platform printed by `ipq version` if the launcher reports an architecture error.
- **Linux:** `command -v bwrap` should find bubblewrap. A restricted container can fail the sandbox probe before any gateway connection.
- **Windows:** run `Get-Command codex, ipq` in PowerShell. Inside WSL, check both tools in that Linux environment. The native Windows launcher sets proxy variables without blocking direct traffic through the system firewall.

The official Codex guide notes that `ipq` can add `--no-daemon` to avoid a shared background server. Check `codex --help` for support in your installed Codex version. That option conflicts with remote mode and `codex agents`.

See [troubleshooting](./troubleshooting.md) for gateway and child-process checks.

IPquay is an independent network-routing utility and is not affiliated with OpenAI or any other service mentioned. Use it in accordance with applicable laws and each service's Terms of Service.

# Troubleshooting

Common browser, terminal, and `ipq` errors. Commands below use Poland (`PL`) as an example. Replace it with the country from `ipq account` (`PL`, `DE`, or `FR`).

Official pages:

- [AI tools setup and troubleshooting table](https://ipquay.com/for-ai-tools?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=troubleshooting_body)
- [Proxy for CLI tools](https://ipquay.com/articles/proxy-for-cli-tools/?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=troubleshooting_body)
- [Claude Code proxy setup](https://ipquay.com/articles/claude-code-proxy-setup/?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=troubleshooting_body)
- [Codex CLI proxy setup](https://ipquay.com/articles/codex-cli-proxy-setup/?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=troubleshooting_body)
- [Cursor proxy setup](https://ipquay.com/articles/cursor-proxy-setup/?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=troubleshooting_body)
- [IP Check](https://ipquay.com/ip-check?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=troubleshooting_body)

## Common errors

| Symptom | Likely cause | What to check |
| --- | --- | --- |
| Claude, Codex, or another site works in Chrome, but the terminal tool times out or reports `fetch failed` | Chrome extension rules apply to browser requests. Terminal processes do not read those rules. | Start the CLI with `ipq`, for example `ipq cli --country PL claude-cli`. Or check `HTTPS_PROXY` and `NO_PROXY` in the same shell that launches the tool. |
| A helper or child process connects directly | Some spawned binaries ignore proxy environment variables, or a build script calls the original executable by full path and skips a saved `ipq` wrapper. | For supported CLI tools, use `ipq` isolation on Apple Silicon with macOS 15+ or on Linux with `bubblewrap`. Test the helper separately. Compare `ipq status` with the executable path (`type -a` in Bash, `Get-Command -All` in PowerShell). After an app update, run `ipq sync`, open a fresh terminal, and check the path again. |
| Cursor or another desktop app keeps its old route | An editor or app process is still running and reused previous network settings. | Quit completely (`Cmd+Q` or exit from the system tray), then relaunch with `ipq app`, for example `ipq app --country PL cursor-desktop`. Keep the `ipq` terminal open for the session. |
| Browser sign-in shows a different country or IP | The system browser handles the sign-in page separately from the CLI or editor. | Choose the same country in the IPquay Chrome extension. In Selected sites mode, include the sign-in and API domains. Check [IP Check](https://ipquay.com/ip-check?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=troubleshooting_body). |
| Gateway check fails | Wrong plan country, missing pairing, or a network that restricts proxies. | Run `ipq account` and use that country code. Run `ipq login` if the device is not paired. Then run `ipq cli --country PL --check-gateway --json`. Ask a network administrator whether a proxy connection is allowed. |
| `HTTPS_PROXY` seems ignored | The variable is set in another tab or GUI app, lowercase `https_proxy` takes priority, or `NO_PROXY` excludes the destination. | Check the variables in the exact shell that starts the tool. Restart the tool after changes. Claude Code reads these settings at startup. |
| HTTP 407 | The proxy requires authentication. | Confirm `ipq login` and that the plan or trial is active. A third-party service login is separate from proxy authentication. |
| Gateway works, but the tool still fails after browser sign-in | Account, workspace, or app-level auth is separate from gateway reachability. | Check the tool’s own login status. For Codex, `codex login status` can succeed even when a model is unavailable to the account. |
| Repeated security checks or unexpected sign-in prompts after switching networks | The exit IP changed between sessions, or the browser and the CLI/desktop tool exit through different countries. | Keep one consistent dedicated IP for the tool and the browser sign-in (same country in `ipq` and in the Chrome extension). Check IP, DNS, and WebRTC on [IP Check](https://ipquay.com/ip-check?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=troubleshooting_body). |
| `ipq` cannot find a tool | The executable is missing from this environment, or a desktop app is installed in a non-standard location. | Run `ipq targets`. Install the tool in the same environment as `ipq`. On WSL, check both tools inside Linux. |
| Sandbox or architecture error on launch | macOS needs Apple Silicon and macOS 15+. Linux needs a working `bubblewrap` sandbox. | Run `ipq version`. On Linux, `command -v bwrap` should find bubblewrap. A restricted container can fail the sandbox probe before any gateway connection. |

## Useful checks

```bash
ipq account
ipq targets
ipq status
ipq cli --country PL --check-gateway --json
```

A reachable gateway result confirms the gateway connection only. It does not report the exit IP and does not prove that a specific app used the proxy.

## Saved rules

`llms-full.txt` documents these related commands:

```bash
ipq enable --country PL claude-cli
ipq status
ipq disable claude-cli
ipq sync
```

Run `ipq` with no arguments to open the interactive menu, toggle tools, and pick a country.

## Isolation limits

- **macOS / Linux CLI:** supported launches can use process-level isolation.
- **Windows:** programs receive proxy settings without an OS firewall rule blocking direct connections.
- **Desktop editors:** proxy preferences are set at launch. They do not block every direct connection at the operating system level.

IPquay is an independent network-routing utility and is not affiliated with Anthropic, OpenAI, Cursor, Google, xAI, or any other service mentioned. Use it in accordance with applicable laws and each service's Terms of Service.

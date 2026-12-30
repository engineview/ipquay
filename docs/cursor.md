# Cursor desktop through ipq

Start a new Cursor process through `ipq` so Chat uses your IPquay dedicated IP. An editor that is already open keeps its previous network settings.

Official pages:

- [AI tools setup](https://ipquay.com/for-ai-tools?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=cursor_body)
- [Cursor proxy settings for the desktop editor](https://ipquay.com/articles/cursor-proxy-setup/?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=cursor_body)
- [Proxy for CLI tools](https://ipquay.com/articles/proxy-for-cli-tools/?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=cursor_body)

## Launch

Save your work and quit Cursor completely (`Cmd+Q` on macOS, or exit from the system tray). From a terminal outside the editor:

```bash
ipq login
ipq account
ipq targets
ipq cli --country PL --check-gateway --json
ipq app --country PL cursor-desktop
```

Replace `PL` with the country from `ipq account`. Look for `cursor-desktop` in `ipq targets`. Keep that terminal open while you work. `ipq` runs the local proxy for the lifetime of the editor session. Opening a second window of a running editor can reuse the first process and its network settings.

## Check Chat and sign-in separately

Open a new chat in an empty folder. Ask for a short reply without tools. A reply confirms that the editor completed a request.

| Request | Where to check the connection |
| --- | --- |
| Chat in the editor | Network diagnostics in the new Cursor process |
| Sign-in page | The external browser and the profile it opened |
| Local development server | Connections to localhost stay on the computer |
| Command on a remote host | The network on the host running the command |

A browser window opened for sign-in follows its own proxy rules. Set the IPquay Chrome extension to the same country and check [IP Check](https://ipquay.com/ip-check?utm_source=github&utm_medium=referral&utm_campaign=repository&utm_content=cursor_body). A browser IP check cannot confirm the editor’s public address.

Starting the local editor through `ipq` does not reconfigure a remote host.

## If Chat stalls

1. If the gateway check fails, confirm the country in `ipq account` and run `ipq cli --country PL --check-gateway` again.
2. If the gateway works but Chat stalls, open Cursor settings, select `Network`, and run the diagnostic if your version offers it.
3. If HTTP/2 fails and the editor offers `HTTP Compatibility Mode`, note the current value, try `HTTP/1.1`, restart through `ipq`, and repeat the same prompt. Restore the original value if nothing changes.

`ipq` supplies the proxy rules at launch. If Cursor already has a manually configured proxy, check that setting before adding another one. Keep any settings required by your organization.

## If ipq cannot find or reopen Cursor

- `already running`: quit the application, then start it again.
- `not found`: check the desktop installation.

**macOS.** Quit with `Cmd+Q`. `ipq` looks in `/Applications` and `~/Applications` for Cursor.app. The launcher requires macOS 15 or later on Apple Silicon.

**Linux.** Run `command -v cursor`. `ipq` also checks `/opt/Cursor/cursor`. If the launcher reports a sandbox probe error, check that bubblewrap is installed and permitted to create namespaces.

**Windows.** Use a separate PowerShell window. Check `Cursor.exe` under `%LOCALAPPDATA%\Programs\cursor` or `%ProgramFiles%\cursor`. A command in WSL may refer to a different installation.

The Cursor launcher sets proxy preferences for the app. It does not block every direct connection at the operating system level. An extension with its own network client needs a separate check. For command-line agents, use the [Claude Code](./claude-code.md) or [Codex CLI](./codex-cli.md) guides.

See [troubleshooting](./troubleshooting.md).

IPquay is an independent network-routing utility and is not affiliated with Cursor or any other service mentioned. Use it in accordance with applicable laws and each service's Terms of Service.

---
name: troubleshoot-gpt-latency
description: Diagnose slow ChatGPT or Codex replies, long Thinking delays, and repeated reconnects for nontechnical users. Distinguish network or proxy failures, service incidents, browser issues, and model or conversation latency. Use when users report GPT 回复慢、一直思考、重连 or ask whether a proxy is causing slow replies.
---

# Troubleshoot slow ChatGPT or Codex replies

Explain the evidence in the user's language. For a beginner, give at most one immediate action at a time when they need to operate the app.

## Identify the affected machine

- This skill installs as a single folder on macOS and Windows. Choose commands at run time using the affected device's OS. Use the local environment context first. On a known local shell, PowerShell's `[System.Environment]::OSVersion.Platform` returns `Win32NT` on Windows, and `uname -s` returns `Darwin` on macOS.
- Terminal output describes the shell host. If using WSL, SSH, a sandbox with different networking, or a cloud runner, verify that it represents the affected device and route before running probes or changing settings. Ask a short question if the affected OS or device is unclear.
- For local network diagnostics, read only the matching reference: [Windows](references/windows.md) or [macOS](references/macos.md). On other systems, use the shared diagnosis below and verify any OS-specific commands independently.

## Isolate the delay

- Identify the surface (ChatGPT web or app, or Codex desktop or CLI), whether the delay is before the first visible text or during output, and whether the UI shows reconnecting. Infer from available context before asking.
- Check [OpenAI service status](https://status.openai.com/) when the delay is happening now. A green dashboard does not rule out individual issues.
- Use a new chat and a short prompt such as “只回复 OK” as a control. Keep the model, effort and speed setting fixed when comparing conditions. Measure time to first visible text separately from total time when possible. Compare a long chat with a new one, or a private browser window with the normal browser, if those comparisons fit the symptoms. A CLI test does not verify the desktop UI.
- In Codex, inspect a narrow recent slice of local diagnostics, if available. Count timeouts and reconnects and note the interval between them. Avoid quoting raw log bodies or reading authentication files, browser data, shell history or proxy subscriptions. A sequence of request timeouts can explain the waiting time without identifying which network component caused it.
- If connections look healthy and only complex tasks or long chats are slow, compare a fresh chat or a lower reasoning setting where available. Treat changes to paid speed settings as the user's choice.

## Check the network only when relevant

- Inspect system and app proxy settings read-only. Verify the actual local HTTP proxy scheme and listener from the running configuration. Keep credentials out of command lines and reports.
- Compare routes to the same relevant endpoint with the bounded probes in the OS reference. Repeat each route up to three times when useful. Respect managed network rules. A direct probe bypasses curl proxy settings. VPNs and transparent routing can still affect either probe.
- An HTTP response shows the HTTP path responded. A 401, 403 or 405 can still show reachability while indicating authentication, blocking or method restrictions. A curl probe does not validate WebSocket stability, model inference or desktop reply speed. If fixing Codex, compare one bounded, trivial end-to-end request before and after with the same model and settings when a test is authorized.

## Apply and verify a targeted fix

- Start read-only. When the user asks for a fix and the evidence supports it, make the smallest reversible change and preserve unrelated settings. Keep a rollback path. Escalate managed proxy, VPN, DNS and firewall changes to the appropriate administrator.
- If direct access is unreliable and a trusted existing HTTP proxy works, test an app- or process-scoped proxy. For Codex, verify the installed version's support for its own startup dotenv before using it. The [Codex startup source](https://github.com/openai/codex/blob/main/codex-rs/arg0/src/lib.rs) shows how supported versions read `$CODEX_HOME/.env`, typically `~/.codex/.env`. A project dotenv is not evidence that the running desktop app received those values. Use the verified proxy scheme and address for `HTTP_PROXY` and `HTTPS_PROXY`. Preserve any existing bypass list and ensure local services can connect directly when applicable.
- For a supported Codex startup dotenv, create it if absent. If present, preserve unrelated entries and back it up before editing. Merge existing `NO_PROXY` entries with loopback exceptions as needed. Explain how to restore the backup or disable a file created solely for this fix.
- If the proxy route alone is slow or failing, test without it where permitted or ask the user to select another trusted route. Do not install proxies, disable security checks, or edit system-wide settings as a default fix.
- Verify a real reply on the affected surface. If a desktop restart is needed, tell the user how to fully quit, reopen, and send the same short test message. Do not terminate the app hosting the current chat. Report what was checked, what changed, what remains unverified, and how to undo any change. Stop after a bounded test when more attempts would repeat the same evidence.

See [OpenAI's troubleshooting guide](https://help.openai.com/en/articles/7996703-troubleshooting-chatgpt-error-messages) for browser and app-specific steps.

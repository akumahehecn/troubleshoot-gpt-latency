# macOS diagnostics

Use a local shell on the affected Mac.

- Check system proxy and PAC settings with `scutil --proxy`. Check whether the shell has proxy environment variables without displaying credentials. System settings and shell variables do not establish the running desktop app's route.
- If the user already runs a trusted proxy, verify its HTTP port in the app configuration and match the loopback listener to its process using `lsof -nP -iTCP -sTCP:LISTEN`. Summarize only the relevant listener. A listening port alone does not identify the protocol.

Run the first probe as written. For the second, set `proxy_url` to the verified existing HTTP proxy URL. Use the Codex endpoint for Codex or the ChatGPT homepage for ChatGPT.

```sh
endpoint='https://chatgpt.com/backend-api/codex/responses'
curl -q --noproxy '*' --connect-timeout 4 --max-time 8 -sS -o /dev/null -w 'HTTP %{http_code}, first byte %{time_starttransfer}s\n' "$endpoint"
curl -q --noproxy '' --proxy "$proxy_url" --connect-timeout 4 --max-time 8 -sS -o /dev/null -w 'CONNECT %{http_connect}, HTTP %{http_code}, first byte %{time_starttransfer}s\n' "$endpoint"
```

An HTTP 405 from the Codex endpoint is sufficient to show that this unauthenticated GET reached the service.

# Windows diagnostics

Use native PowerShell on the affected Windows PC.

- Check Windows user proxy and PAC settings with `Get-ItemProperty 'HKCU:\Software\Microsoft\Windows\CurrentVersion\Internet Settings'`. Show only the enabled state, whether PAC is configured, and verified loopback endpoints. Check WinHTTP separately with `netsh winhttp show proxy`. These settings do not establish the running Codex process's route.
- Check whether process proxy variables are present. Avoid printing values that may contain credentials. If the user already runs a trusted proxy, verify its HTTP port in the app configuration and match the loopback listener to its process using `Get-NetTCPConnection -State Listen` or `netstat -ano -p TCP`. A listening port alone does not identify the protocol.
- If available, inspect only recent timeout and reconnect counts in Codex diagnostics. Some builds have `logs_2.sqlite` under the Codex home. With an available SQLite reader, open read-only, inspect the schema, and summarize the last 15–30 minutes without displaying raw log bodies.

In PowerShell, run the first probe as written. For the second, set `$proxyUrl` to the verified existing HTTP proxy URL. Use the Codex endpoint for Codex or the ChatGPT homepage for ChatGPT.

```powershell
$endpoint = 'https://chatgpt.com/backend-api/codex/responses'
curl.exe -q --noproxy '*' --connect-timeout 4 --max-time 8 -sS -o NUL -w 'HTTP %{http_code}, first byte %{time_starttransfer}s\n' $endpoint
curl.exe -q --noproxy 'none.invalid' --proxy $proxyUrl --connect-timeout 4 --max-time 8 -sS -o NUL -w 'CONNECT %{http_connect}, HTTP %{http_code}, first byte %{time_starttransfer}s\n' $endpoint
```

An HTTP 405 from the Codex endpoint is sufficient to show that this unauthenticated GET reached the service. If the sandbox reports a Schannel credential or TLS error, repeat on the affected host outside the sandbox when authorized, with TLS verification enabled. Avoid concluding that the proxy is broken from a sandbox-only failure.

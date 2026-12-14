# v0.16.1 — Diagnose session renewal after SMS sign-in

Home Assistant's **Enable debug logging** now adds `PGE auth trace:` lines. They show whether Cognito offered device metadata and a refresh token, whether a poll forced renewal before the bearer was due, and a fixed rejection category or refresh success. Only share the trace lines, not the entire log. See [Troubleshooting](docs/HA_TROUBLESHOOTING.md).

This is a diagnostic release. It does not change sign-in, register a device, or retry failed requests.

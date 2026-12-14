# v0.16.3 — Retry missed days and show when PGE is still publishing

A failed day no longer gets stranded when it leaves the correction window. Home Assistant retries one older date per poll within your hourly history range. A successful import clears the flag without counting that day twice.

The PGE panel shows **Waiting for PGE** while yesterday's last hours are missing. **Last checked** advances on completed usage checks, not failed logins. **Historical gaps** stay visible without making a healthy poll look broken. Missing hours in the current correction window and actual sync errors still show **Sync issue**.

Turning off billing no longer leaves an earlier billing error blocking retries. If PGE rejects the session during a retry, Home Assistant prompts you to sign in again.

Restart Home Assistant after updating. Keep your existing entry and history.

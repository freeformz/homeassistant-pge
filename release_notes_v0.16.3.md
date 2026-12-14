# v0.16.3 — Retry missed days and show when PGE is still publishing

A failed day no longer gets stranded when it leaves the correction window. Home Assistant retries one older date per poll within your hourly history range. A successful import clears the flag without counting that day twice.

The PGE panel shows **Waiting for PGE** while yesterday's last hours are missing. **Last checked** shows that polling is still running even when **Last full success** hasn't changed. Missing hours in the middle of a day and actual sync failures still show **Sync issue**.

Restart Home Assistant after updating. Keep your existing entry and history.

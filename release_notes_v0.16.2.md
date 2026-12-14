# v0.16.2 — Keep PGE sync working after SMS sign-in

Home Assistant now confirms the device PGE issues at sign-in and includes its key when renewing the session. Polls and backfills reuse a valid access token rather than requesting a new session immediately. SMS verification stays enabled. HA does not ask PGE to remember the device for future sign-ins.

If your first sync failed with “PGE refresh credential rejected,” update the integration and restart Home Assistant. Then use **Configure → Update credentials** once and enter the SMS code when prompted. Do not remove the entry. Check the next scheduled sync after the access token expires as well as the first sync.

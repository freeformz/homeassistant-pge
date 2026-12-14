# v0.16.0 — Interactive PGE SMS sign-in

When PGE asks for SMS verification, enter the six-digit code in Home Assistant during setup, reauthentication or **Configure → Update credentials**. A rejected code can be corrected without requesting another text. If the session expires, start sign-in again.

**Upgrade:** Home Assistant no longer saves the PGE password. Setup removes previously saved passwords. Entries without a usable refresh token require interactive sign-in. Keep two-step authentication enabled and protect HA backups, which contain session tokens. Other verification methods and CAPTCHA remain unsupported.

The integration keeps its existing `pge_energy` statistics. It does not migrate externally imported data. Do not add a second grid source for the same meter.

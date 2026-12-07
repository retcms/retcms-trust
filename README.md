# RET CMS — trust anchors

Independent source for verifying RET CMS releases. This repository is separate from
retcms.com on purpose: if the website were ever compromised, the values below would still
let you tell a genuine installer from a forged one.

New to RET CMS? Start at <https://retcms.com/> (getting started, downloads, licence).

Checksum tables below list the release in which a file **last changed**. A row stays valid for
all later releases until a newer row is added; `https://retcms.com/…` always serves the newest row.

This repository (<https://github.com/retcms/retcms-trust>) is the official location. `install.sh` and
`ret-setup.php` before RET CMS 0.26.1 printed the address `github.com/0556043/retcms-trust`, which never
existed; use this one.

## Release signing keys (Ed25519)

Releases (`ret-cms-X.Y.Z.json`, `latest.json`, `index.json`) are signed offline. A release is
valid if its signature verifies with **any** active key below. Fingerprint = SHA-256 of the raw
32-byte public key.

| key_id | role | public key (base64) | fingerprint |
|---|---|---|---|
| `release-primary-2026` | primary | `7wTZdxhzNOsfSqz0S56TP3Yv8On5hIMagzKQ6YYV7/0=` | `SHA256:098c9d9d22288476a98aeb2457eba9ee6a071a293df857f76bc1b2756767c58e` |
| `release-backup-2026` | backup | `ougsjIxkJkNpisnA0hns3ttyFdJVpL4DUex1tKu2biI=` | `SHA256:4300fff70fe7772d64b7daec4f52abf29617d30d8573819bf9dae6be984f3d6c` |

The backup key signs only during a key rotation or after loss or compromise of the primary key.
Key changes are announced here and shipped in a release signed by a previous key.

## How to read the checksum tables

Rows are "since version": a file that did not change in a release keeps its earlier row. Compare with the
**newest row not newer than the version you install** — e.g. RET CMS 0.26.2 with `install.sh` unchanged since
0.26.1 → the 0.26.1 row.

## install.sh

`https://retcms.com/install.sh` is `tools/install.sh` from the latest release.

| Since RET CMS | SHA-256 of install.sh |
|---|---|
| 0.21.0 | `4c864d6ad38cf3e98861f9885599bc28f2e6f9e5f8eb70d0875f912dbd1a7b37` |
| 0.26.1 | `eb54244d5d9ba657464ed1d06b89f273229473dae4fa2b951091648d2a313b6c` |

## ret-setup.php

`https://retcms.com/ret-setup.php` is `tools/ret-setup.php` from the latest release — a one-file
installer for shared hosting. Check it before uploading:

| Since RET CMS | SHA-256 of ret-setup.php |
|---|---|
| 0.25.1 | `4d0a0bf4f71d14260aeb872531c74f5da8382426b5173ceefcfb869458492835` |
| 0.26.1 | `a475797bea89b77d2dfa5002ed9660ce77845d20b20f5bf2187607a16f34035b` |
| 0.26.2 | `82bfc6ab52928fb6b0b3d56a66158d1ad7e1309096eebe26c69909db8c441e7a` |
| 0.26.3 | `18263f8eb00baa8c99094c76352cbb0eae78a14a644a2bc72866eb6a3a266077` |

Windows (PowerShell): `Get-FileHash ret-setup.php -Algorithm SHA256`;
`php ret-setup.php --keys` prints its key fingerprints (must match the key table above).

## Careful install

Download the installer, check it, then run it:

```sh
curl -fsSL https://retcms.com/install.sh -o install.sh
sha256sum install.sh              # must match the table above
bash install.sh --keys            # fingerprints must match the key table above
bash install.sh /var/www/example.com --db-name … --db-user … --host example.com \
     --owner-login … --owner-email …            # plan; add --apply to install
```

Windows (PowerShell): `Get-FileHash install.sh -Algorithm SHA256`.

The quick install (`curl -fsSL https://retcms.com/install.sh | bash -s -- …`) relies on HTTPS
and on control of the retcms.com domain. Existing installations are protected more strongly:
`tools/update.php` checks new releases with the keys already in the installed core.

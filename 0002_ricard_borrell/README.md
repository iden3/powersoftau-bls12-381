# 0002 — Ricard Borrell

| | |
|-|-|
| Attestation | [0002_ricard_borrell_attestation.md](./0002_ricard_borrell_attestation.md) |
| Signature | [0002_ricard_borrell_attestation.md.asc](./0002_ricard_borrell_attestation.md.asc) |

## Checking the signature

The attestation is signed with GPG. The signature is detached: it is the `.asc` file.

| | |
|-|-|
| Key | `030D4F492ACC547D5D48079947C230E1BC729252` |
| Where to get it | <https://github.com/rickb80.gpg> |

Run these two commands in this folder:

```bash
curl -s https://github.com/rickb80.gpg | gpg --import
gpg --verify 0002_ricard_borrell_attestation.md.asc 0002_ricard_borrell_attestation.md
```

The first one imports every key of that GitHub account. The second one must report a good
signature made with the key above.

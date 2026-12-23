# 0015 — Cliff Syner

| | |
|-|-|
| Attestation | [0015_cliff_syner_attestation.md](./0015_cliff_syner_attestation.md) |
| Signature | [0015_cliff_syner_attestation.md.sig](./0015_cliff_syner_attestation.md.sig) |

## Checking the signature

The attestation is signed with an SSH key, with `ssh-keygen -Y sign` and the namespace
`file`. The signature is detached: it is the `.sig` file.

| | |
|-|-|
| Key | ED25519 `SHA256:+gQNsJ/lOpM6VLG29asV7LEhDOls/yrLccnRxKvbfuc` |
| Where to get it | <https://api.github.com/users/alpinevm/ssh_signing_keys>, the SSH signing keys of the GitHub account |

Run these two commands in this folder:

```bash
curl -s https://api.github.com/users/alpinevm/ssh_signing_keys | jq -r '.[].key' | sed 's/^/alpinevm /' > allowed_signers
ssh-keygen -Y verify -f allowed_signers -I alpinevm -n file \
  -s 0015_cliff_syner_attestation.md.sig < 0015_cliff_syner_attestation.md
```

The first one writes every SSH signing key of that GitHub account to a list of allowed
signers. The second one must report a good signature made with the key above.

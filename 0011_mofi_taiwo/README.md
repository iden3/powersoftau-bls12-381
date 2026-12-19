# 0011 — Mofi Taiwo

| | |
|-|-|
| Attestation | [0011_mofi_taiwo_attestation.md](./0011_mofi_taiwo_attestation.md) |
| Signature | [0011_mofi_taiwo_attestation.md.sig](./0011_mofi_taiwo_attestation.md.sig) |

## Checking the signature

The attestation is signed with an SSH key, with `ssh-keygen -Y sign` and the namespace
`file`. The signature is detached: it is the `.sig` file.

| | |
|-|-|
| Key | ED25519 `SHA256:qfcVgqzwMQdeKdUxHNlosjK5vvir1gSkkbNs+rRvGw4` |
| Where to get it | <https://github.com/inphi.keys> |

Run these two commands in this folder:

```bash
curl -s https://github.com/inphi.keys | sed 's/^/inphi /' > allowed_signers
ssh-keygen -Y verify -f allowed_signers -I inphi -n file \
  -s 0011_mofi_taiwo_attestation.md.sig < 0011_mofi_taiwo_attestation.md
```

The first one writes every SSH key of that GitHub account to a list of allowed
signers. The second one must report a good signature made with the key above.

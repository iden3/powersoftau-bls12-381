# 0014 — Mahdi Sedaghat

| | |
|-|-|
| Attestation | [0014_mahdi_sedaghat_attestation.md](./0014_mahdi_sedaghat_attestation.md) |
| Signature | [0014_mahdi_sedaghat_attestation.md.sig](./0014_mahdi_sedaghat_attestation.md.sig) |

## Checking the signature

The attestation is signed with an SSH key, with `ssh-keygen -Y sign` and the namespace
`file`. The signature is detached: it is the `.sig` file.

| | |
|-|-|
| Key | ECDSA P-384 `SHA256:EGBjFq4ET8V3jF+shWcuFo83uGqXvGD7YcA2hrjWI8g` |
| Where to get it | <https://github.com/mahdi-mysten.keys> |

Run these two commands in this folder:

```bash
curl -s https://github.com/mahdi-mysten.keys | sed 's/^/mahdi-mysten /' > allowed_signers
ssh-keygen -Y verify -f allowed_signers -I mahdi-mysten -n file \
  -s 0014_mahdi_sedaghat_attestation.md.sig < 0014_mahdi_sedaghat_attestation.md
```

The first one writes every SSH key of that GitHub account to a list of allowed
signers. The second one must report a good signature made with the key above.

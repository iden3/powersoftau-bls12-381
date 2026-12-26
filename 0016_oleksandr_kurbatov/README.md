# 0016 — Oleksandr Kurbatov

| | |
|-|-|
| Attestation | [0016_oleksandr_kurbatov_attestation.md](./0016_oleksandr_kurbatov_attestation.md) |
| Signature | [0016_oleksandr_kurbatov_attestation.md.sig](./0016_oleksandr_kurbatov_attestation.md.sig) |

## Checking the signature

The attestation is signed with an SSH key, with `ssh-keygen -Y sign` and the namespace
`file`. The signature is detached: it is the `.sig` file.

| | |
|-|-|
| Key | ED25519 `SHA256:g7t/xmNqdraj0zLMVBjmkFVMNYYUhkEvD6p1IA0ldAk` |
| Where to get it | <https://github.com/mjthatch.keys> |

Run these two commands in this folder:

```bash
curl -s https://github.com/mjthatch.keys | sed 's/^/mjthatch /' > allowed_signers
ssh-keygen -Y verify -f allowed_signers -I mjthatch -n file \
  -s 0016_oleksandr_kurbatov_attestation.md.sig < 0016_oleksandr_kurbatov_attestation.md
```

The first one writes every SSH key of that GitHub account to a list of allowed
signers. The second one must report a good signature made with the key above.

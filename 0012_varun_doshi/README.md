# 0012 — Varun Doshi

| | |
|-|-|
| Attestation | [0012_varun-doshi_attestation.md](./0012_varun-doshi_attestation.md) |
| Signature | [0012_varun-doshi_attestation.md.sig](./0012_varun-doshi_attestation.md.sig) |

## Checking the signature

The attestation is signed with an SSH key, with `ssh-keygen -Y sign` and the namespace
`file`. The signature is detached: it is the `.sig` file.

| | |
|-|-|
| Key | ED25519 `SHA256:pPl8JxiAnqnjI+I/vyiT83j5AVqbrZ35JiyhPZ3WoGU` |
| Where to get it | <https://github.com/varun-doshi.keys> |

Run these two commands in this folder:

```bash
curl -s https://github.com/varun-doshi.keys | sed 's/^/varun-doshi /' > allowed_signers
ssh-keygen -Y verify -f allowed_signers -I varun-doshi -n file \
  -s 0012_varun_doshi_attestation.md.sig < 0012_varun_doshi_attestation.md
```

The first one writes every SSH key of that GitHub account to a list of allowed
signers. The second one must report a good signature made with the key above.

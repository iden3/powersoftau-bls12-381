# 0013 — wwared

| | |
|-|-|
| Attestation | [0013_wwared_attestation.md](./0013_wwared_attestation.md) |
| Signature | [0013_wwared_attestation.md.sig](./0013_wwared_attestation.md.sig) |

## Checking the signature

The attestation is signed with an SSH key, with `ssh-keygen -Y sign` and the namespace
`file`. The signature is detached: it is the `.sig` file.

| | |
|-|-|
| Key | ECDSA P-521 `SHA256:+g6UEhd3uFS/Tq0MIW+dsDyWnZBTZKrInKu9a4OPsBo` |
| Where to get it | <https://github.com/wwared.keys> |

Run these two commands in this folder:

```bash
curl -s https://github.com/wwared.keys | sed 's/^/wwared /' > allowed_signers
ssh-keygen -Y verify -f allowed_signers -I wwared -n file \
  -s 0013_wwared_attestation.md.sig < 0013_wwared_attestation.md
```

The first one writes every SSH key of that GitHub account to a list of allowed
signers. The second one must report a good signature made with the key above.

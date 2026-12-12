# 0003 — Eduardo Antuña Díez

| | |
|-|-|
| Attestation | [0003_eduadiez_attestation.md](./0003_eduadiez_attestation.md) |
| Signature | [0003_eduadiez_attestation.md.sig](./0003_eduadiez_attestation.md.sig) |

## Checking the signature

The attestation is signed with an SSH key, with `ssh-keygen -Y sign` and the namespace
`file`. The signature is detached: it is the `.sig` file.

| | |
|-|-|
| Key | ED25519 `SHA256:yyJdhGVaFcUjgZstxNgC3/Z5VSSAWpMxwakm4qGoES8` |
| Where to get it | <https://github.com/eduadiez.keys> |

Run these two commands in this folder:

```bash
curl -s https://github.com/eduadiez.keys | sed 's/^/eduadiez /' > allowed_signers
ssh-keygen -Y verify -f allowed_signers -I eduadiez -n file \
  -s 0003_eduadiez_attestation.md.sig < 0003_eduadiez_attestation.md
```

The first one writes every SSH key of that GitHub account to a list of allowed signers. The
second one must report a good signature made with the key above.

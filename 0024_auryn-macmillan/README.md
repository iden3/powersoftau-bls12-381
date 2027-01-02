# 0024 — auryn-macmillan

| | |
|-|-|
| Attestation | [0024_auryn-macmillan_attestation.md](./0024_auryn-macmillan_attestation.md) |
| Signature | [0024_auryn-macmillan_attestation.md.sig](./0024_auryn-macmillan_attestation.md.sig) |

## Checking the signature

The attestation is signed with an SSH key, with `ssh-keygen -Y sign` and the namespace
`file`. The signature is detached: it is the `.sig` file.

| | |
|-|-|
| Key | ED25519 `SHA256:KOfiv2aeYEdJJxmZkuYSYlYuctESP+YGKozdKREcdO4` |
| Where to get it | <https://github.com/auryn-macmillan.keys> |

Run these two commands in this folder:

```bash
curl -s https://github.com/auryn-macmillan.keys | sed 's/^/auryn-macmillan /' > allowed_signers
ssh-keygen -Y verify -f allowed_signers -I auryn-macmillan -n file \
  -s 0024_auryn-macmillan_attestation.md.sig < 0024_auryn-macmillan_attestation.md
```

The first one writes every SSH key of that GitHub account to a list of allowed
signers. The second one must report a good signature made with the key above.

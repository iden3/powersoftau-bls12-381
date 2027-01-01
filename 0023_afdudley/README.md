# 0023 — afdudleyi

| | |
|-|-|
| Attestation | [0023_afdudley_attestation.md](./0023_afdudley_attestation.md) |
| Signature | [0022_afdudley_attestation.md.sig](./0023_afdudley_attestation.md.sig) |

## Checking the signature

The attestation is signed with an SSH key, with `ssh-keygen -Y sign` and the namespace
`file`. The signature is detached: it is the `.sig` file.

| | |
|-|-|
| Key | ECDSA P-384 `SHA256:CB+DP7Ml0L6s47rvZ6i95ND1P402SDjZCrkj02THA8w` |
| Where to get it | <https://github.com/afdudley.keys> |


Run this command in this folder:

```bash
ssh-keygen -Y verify -f <(curl -s https://github.com/afdudley.keys | grep "ecdsa-sha2-nistp384 " | sed 's/^/afd /') -n file -I afd -s 0023_afdudley_attestation.md.sig < 0023_afdudley_attestation.md
```


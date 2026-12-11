# 0000 — Initial file

The ceremony starts from a file with no contributions. It holds no secret: every point is
the generator of its group (tau = alpha = beta = 1), so the file is fully deterministic and
anyone can regenerate it instead of downloading it.

## Command

```bash
snarkjs powersoftau new bls12-381 28 pot28_bls12381_0000.ptau -v
```

## Output

```
[DEBUG] snarkJS: Blank Contribution Hash:
                786a02f7 42015903 c6c6fd85 2552d272
                912f4740 e1584761 8a86e217 f71f5419
                d25e1031 afee5853 13896444 934eb04b
                903a685b 1448b755 d56f701a fe9be2ce
[INFO]  snarkJS: First Contribution Hash:
                b8e04177 cf3afbe1 c815fa7b 70f6e84b
                729c3b62 282d1aa3 81e3ece7 7458ddbf
                3727b0fb 3ef299d6 a6a337c5 8d606117
                ae988efe 2359f1f2 e69ec6cc 8bfd96a6
```

- **Blank Contribution Hash** is the BLAKE2b-512 of the empty string. It stands in for the
  "previous response hash" of the first challenge, since there is no previous response.
- **First Contribution Hash** is the hash of the initial challenge: the state that the
  first contribution is built on. It depends only on the curve and the power, and it is
  the BLAKE2b-512 of the file that
  `snarkjs powersoftau export challenge pot28_bls12381_0000.ptau challenge_0001` writes.
  The first contribution, if it is made with ptau-native, prints it as its *Current
  Challenge Hash*.

## File

| | |
|-|-|
| Name | `pot28_bls12381_0000.ptau` |
| Size | 154,618,822,912 bytes (154.6 GB) |
| BLAKE2b-512 (`b2sum`) | `42aefbdd4da0af8864605720bb5ba31bf1e73597e1b5b470c5e53d59b67050181abbd715d95aa1391cccd6b1e626044546768d217f582a9bace3d0cc41716965` |

## Reproducing it

Run the command above with snarkjs 0.8.0 or later. It needs 155 GB of free disk and a few
minutes. Check that the *First Contribution Hash* it prints and the `b2sum` of the file
match the values on this page.

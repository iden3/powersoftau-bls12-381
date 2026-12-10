# Using the ceremony: beacon and phase 2 preparation

The ceremony has no end, so a project that wants to use it takes the latest file at some
point, closes it with a random beacon and prepares it for phase 2. These steps add no
secret: they are deterministic, anyone can repeat them, and they can be run again if
something fails.

In the commands below `NNNN` is the contribution the files are prepared from.

## 1. Take the latest file and verify it

Ask the coordinator for the download instructions of the file of the last contribution in
the [table](./README.md#ceremony-progress), check its `b2sum`, and verify it:

```bash
snarkjs powersoftau verify pot28_bls12381_NNNN.ptau
```

Compare the contributions it lists with the ones recorded in this repository.

## 2. Apply a random beacon

The beacon is a last contribution whose randomness is public and could not be known, or
chosen, by anyone before a given moment. It prevents the last participant from biasing
the result.

Announce where the randomness will come from **before** it exists, in a place that
records the date of the announcement. For instance: the RANDAO reveal of a future slot of
the Ethereum beacon chain, a future round of [drand](https://drand.love), or the hash of
a future Bitcoin block. Once the value exists, apply it:

```bash
snarkjs powersoftau beacon pot28_bls12381_NNNN.ptau pot28_bls12381_NNNN_beacon.ptau <beaconHash> <numIterationsExp> -n="Final Beacon" -v
```

- `<beaconHash>` is the random value in hexadecimal, without `0x`.
- `<numIterationsExp>` is the number of iterations of SHA-256 applied to the value before
  it is used, as a power of two: with 10 the hash is iterated 2^10 times.

Publish the announcement, the value, its source and the number of iterations, so that
anyone can run the same command and obtain the same file.

## 3. Prepare phase 2

```bash
snarkjs powersoftau prepare phase2 pot28_bls12381_NNNN_beacon.ptau pot28_bls12381_NNNN_final.ptau -v
```

This adds to the file the points in the Lagrange basis, for every power from 0 to 28. The
result is about 464 GB.

## 4. Verify the prepared file

```bash
snarkjs powersoftau verify pot28_bls12381_NNNN_final.ptau
```

The list of contributions now ends with the beacon. For that contribution the command
also prints the beacon value and its number of iterations.

## 5. Truncate

Most circuits are much smaller than 2^28 constraints, and they do not need the whole file.
This command writes a file for each lower power:

```bash
snarkjs powersoftau truncate pot28_bls12381_NNNN_final.ptau
```

It creates `pot28_bls12381_NNNN_final_01.ptau` to `pot28_bls12381_NNNN_final_27.ptau`.
The file for a power `p` serves circuits of up to 2^p constraints and is about
1728 × 2^p bytes:

| Power | Maximum constraints | Size |
|:-:|-:|-:|
| 16 | 65,536 | 113 MB |
| 20 | 1,048,576 | 1.8 GB |
| 24 | 16,777,216 | 29 GB |
| 25 | 33,554,432 | 58 GB |
| 26 | 67,108,864 | 116 GB |
| 27 | 134,217,728 | 232 GB |
| 28 | 268,435,456 | 464 GB |

Choose the smallest file whose power covers the circuit.

## Resources

At a power of 28 the beacon, the preparation and the verification each run for a long
time and work on hundreds of gigabytes. Run them inside `tmux` or `screen`, on a machine
with many cores and with free disk for the input and the output of each step (about
1.1 TB to hold the beacon file, the prepared file and the truncated ones together).

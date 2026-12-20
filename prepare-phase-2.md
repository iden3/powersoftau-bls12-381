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

This adds to the file the points in the Lagrange basis, for every power from 0 to 28. The
result is about 464 GB. It can be done with snarkjs or with
[ptau-native](https://github.com/0xPolygonHermez/ptau-bls12-381-contribute).

With snarkjs:

```bash
snarkjs powersoftau prepare phase2 pot28_bls12381_NNNN_beacon.ptau pot28_bls12381_NNNN_final.ptau -v
```

With ptau-native, v0.3.0 or later, built as in
[step 1 of the README](./README.md#option-2-ptau-native):

```bash
./ptau-bls12-381-contribute/target/release/ptau-native powersoftau prepare phase2 pot28_bls12381_NNNN_beacon.ptau pot28_bls12381_NNNN_final.ptau --gpu -v
```

At the size of this ceremony ptau-native takes 1 h 47 min on a GPU, where snarkjs would
take about 12 days ([timings](#resources)). It keeps a work file of 52 GB beside the
output until it ends. Without `--gpu` it has been run up to a power of 18 only.

At the powers where both programs have been run, up to 18, the two files are the same
byte for byte. With `--gpu`, ptau-native does not compute again what the GPU returns:
whichever program prepared the file, use it only after step 4.

## 4. Verify the prepared file

With snarkjs 0.8.1 or later (`snarkjs --version | head -1`):

```bash
snarkjs powersoftau verify pot28_bls12381_NNNN_final.ptau -v 2>&1 | tee verify_final.log
```

It must end with `[INFO]  snarkJS: Powers of Tau Ok!`. The list of contributions now ends
with the beacon. For that contribution the command also prints the beacon value and its
number of iterations.

On a prepared file the verification also checks the new points against the points of the
ceremony. At the size of this ceremony it takes 37 minutes and 6.5 GB of memory
([timings](#resources)). Versions of snarkjs before 0.8.1 hold each size in memory for that
check: at this size they need several hundred gigabytes of memory and about a day.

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

The preparation with ptau-native needs 14 GB of memory, and the verification of the
prepared file 6.5 GB.

Measured at a power of 28 on an Intel Core i9-14900K (32 threads) with 62 GB of memory, an
RTX 5090 and an NVMe disk. One run per figure, except the estimate. snarkjs is 0.8.1 for
the verifications and 0.8.0 for the estimate.

| Step | Program | Time |
|-|-|-:|
| `powersoftau verify`, before the preparation | snarkjs | 8 minutes |
| `powersoftau prepare phase2` | snarkjs | about 12 days (estimate) |
| `powersoftau prepare phase2` | ptau-native with `--gpu` | 1 h 47 min |
| `powersoftau verify`, prepared file | snarkjs | 37 minutes |

The estimate comes from a run at a power of 18, where the preparation with snarkjs takes
679 seconds, and assumes that the time grows as the number of points times the power.
Every figure depends on the machine.

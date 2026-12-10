# Perpetual Powers of Tau for BLS12-381

This repository coordinates and records phase 1 of a multi-party trusted setup ceremony,
a *powers of tau* ceremony, for the **BLS12-381** curve. It follows the model of the
[Perpetual Powers of Tau](https://github.com/privacy-ethereum/perpetualpowersoftau)
ceremony, which did the same for BN254, and it is run with
[snarkjs](https://github.com/iden3/snarkjs).

The goal is to securely generate zk-SNARK parameters for circuits of up to 2^28
(268,435,456) constraints over BLS12-381. The result serves as phase 1 of a Groth16 setup
and as the setup of KZG-based proof systems such as PLONK.

The ceremony is perpetual: it has no end. Participants contribute one after the other,
and a project that needs a setup can take the latest file at any time, apply a random
beacon to it and move on to its own phase 2.

As long as one participant in the chain is honest and is not compromised, the whole setup
is trustworthy.

To take part, contact the coordinator on Telegram: <https://t.me/+vVH6a3YK0PowZDMy>.

---

_Contents:_

- [Parameters](#parameters)
- [Ceremony progress](#ceremony-progress)
- [How the ceremony works](#how-the-ceremony-works)
- [Instructions for each participant](#instructions-for-each-participant)
- [Examples of entropy sources](#examples-of-entropy-sources)
- [Verifying the ceremony](#verifying-the-ceremony)
- [Using the result](#using-the-result)

---

## Parameters

| | |
|-|-|
| Curve | BLS12-381 |
| Power | 28: 2^29 − 1 powers of tau in G1 and 2^28 in G2 |
| Software | [snarkjs](https://github.com/iden3/snarkjs) 0.8.0 or later |
| File format | `.ptau`, the powers of tau format of snarkjs |
| Size of each file | 154.6 GB |
| Hashes | BLAKE2b-512, the hash that `b2sum` calculates |

## Ceremony progress

The file to contribute to is the one of the last row. **The next contribution is 0001.**

| ID | Participant | Public key | Attestation | File |
|:-:|-|-|-|-|
| 0000 | Initial file, no contribution | | [0000_initial](./0000_initial/README.md) | `pot28_bls12381_0000.ptau` |

The folder of each contribution has the attestation of its participant, the hashes of the
contribution and the log of its verification.

The files are too large to be kept in this repository. The coordinator gives the download
instructions to each participant individually.

## How the ceremony works

There is a coordinator and any number of participants. The ceremony runs in sequential
rounds, one participant per round, in the order that the coordinator sets.

1. The coordinator tells the participant of the round how to download the latest file,
   `pot28_bls12381_NNNN.ptau`, and how to upload the result. The first file,
   [`pot28_bls12381_0000.ptau`](./0000_initial/README.md), has no contribution and no
   secret.
2. The participant downloads it, runs the contribution on their own machine
   with a secret that only exists there, and obtains `pot28_bls12381_MMMM.ptau`, where
   `MMMM` = `NNNN` + 1.
3. The participant sends the new file to the coordinator, with a signed attestation of
   what they did, and destroys the secret.
4. The coordinator verifies the new file, records the contribution in this repository and
   starts the next round with it.

A `.ptau` file carries the public key of every contribution made so far, so anyone can
verify the whole chain from the initial file with a single command. See
[Verifying the ceremony](#verifying-the-ceremony).

Whenever a project needs a setup, it takes the latest file, verifies it, applies a random
beacon and prepares it for phase 2. See [Using the result](#using-the-result).

## Instructions for each participant

In the commands below, `NNNN` is the number of the last contribution in the
[table](#ceremony-progress) and `MMMM` is yours: `NNNN` + 1, with four digits.

### What you need

- **A slot.** Ask the coordinator before you start. Only one participant can work on a
  given file: a second contribution on the same file would have to be discarded. With the
  slot, the coordinator gives you the instructions to download the file and to upload
  your result.
- **Disk:** 320 GB free. The file you download and the file you produce are 154.6 GB each.
- **Time:** several days of uninterrupted computing. The contribution takes about 4 days on
  a laptop with 12 cores (Apple M2 Max), a figure extrapolated from runs at smaller powers.
  The time is spent in the arithmetic of the curve, which uses all the cores, so a server
  with more cores should be faster in proportion.
- **Memory:** 16 GB or more. The file is processed in blocks of points: it is never
  loaded in memory as a whole.
- **Node.js:** an LTS version that is still supported (v22, v24 or v26).
- **A terminal that survives a disconnection:** run everything inside `tmux` or `screen`.

Any machine will do, and your own hardware is better than a rented one. What matters is
that the secret of your contribution, the *toxic waste*, does not leave the machine and is
destroyed at the end. It only exists in the memory of the process while it runs: snarkjs
never displays it and never writes it to disk.

### 1. Install snarkjs

Use snarkjs **0.8.0 or later**.

```bash
npm install -g snarkjs@latest
snarkjs --version | head -1
```

If that prints a version lower than 0.8.0, the release is not in npm yet. Build it from
its branch instead, and use `node /path/to/snarkjs/build/cli.cjs` wherever the commands
below say `snarkjs`:

```bash
git clone https://github.com/iden3/snarkjs.git
cd snarkjs
git checkout release/0.8.0
git rev-parse HEAD        # write it down for your attestation
npm ci
cd ..
```

**Do not use snarkjs 0.7.6.** In a ceremony of this size it stores a wrong response hash
in the file.

### 2. Download the latest file

Download `pot28_bls12381_NNNN.ptau` with the instructions that the coordinator gave you.
The file is 154.6 GB, so use a tool that can resume an interrupted download. Then
calculate its hash:

```bash
b2sum pot28_bls12381_NNNN.ptau
```

It must be the hash recorded in the folder of contribution `NNNN`. Write it down for your
attestation.

If `b2sum` is not installed (macOS), `openssl dgst -blake2b512 <file>` gives the same hash.

The initial file does not need to be downloaded: it has no secret and anyone can generate
it in a few minutes. See [0000_initial](./0000_initial/README.md).

### 3. Run your contribution

```bash
snarkjs powersoftau contribute pot28_bls12381_NNNN.ptau pot28_bls12381_MMMM.ptau --name="yourname" -v 2>&1 | tee contribute_MMMM.log
```

- `--name` is the name shown next to your contribution whenever someone verifies the
  file. Use letters, digits, `-` and `_` only.
- The command starts by asking for a random text:

  ```
  Enter a random text. (Entropy):
  ```

  Type something long and hard to reproduce, and press Enter. See the
  [examples of entropy sources](#examples-of-entropy-sources). snarkjs mixes what you type
  with random bytes from the operating system, and the text is not written to the log.
- Do not pass the random text with the `-e` option: it would stay in the history of your
  shell and be visible in the list of processes.

While it runs, try your best to keep the machine away from surveillance and tampering.

When it finishes, the last lines are the two hashes of your contribution. They look like
this, with other values:

```
[INFO]  snarkJS: Contribution Response Hash imported:
                dcc2ea02 c1129c16 3ecff7aa cb5f618b
                6cf822b9 5de9f8ae 3d0d985b d9d08e8d
                4c362f4f 80ffcdb6 7b0b89b7 899f0618
                c64fa833 af9903f2 fb9bed36 4cc5c7d2
[INFO]  snarkJS: Next Challenge Hash:
                5fedf947 aee8e781 a2168e98 0319bf25
                f15b7c16 2df85f7e a204cfbc d9110904
                7bef02b5 110a300c 747accc6 b08b60be
                e7edc124 613b8485 d53f6c8a fb8b141f
```

- The **Contribution Response Hash** identifies your contribution. Anyone who verifies a
  later file of the ceremony will see it listed, with your name.
- The **Next Challenge Hash** is the hash of the state of the ceremony after your
  contribution. The next participant builds on it.

### 4. Calculate the hash of the new file

```bash
b2sum pot28_bls12381_MMMM.ptau
```

### 5. Write and sign your attestation

Copy [attestation_template.md](./attestation_template.md) to
`MMMM_yourname_attestation.md` and fill it in: the hashes of the two files, the two hashes
of your contribution, the machine and the software you used, your sources of entropy, and
what you did to protect and destroy the secret.

Sign it with a key that is publicly associated with you, so that others can tell that the
attestation is yours. For example:

```bash
# GPG
gpg --armor --detach-sign MMMM_yourname_attestation.md

# or an SSH key, such as the one of your GitHub account
ssh-keygen -Y sign -f ~/.ssh/id_ed25519 -n file MMMM_yourname_attestation.md
```

You can contribute anonymously. In that case the attestation is not signed.

### 6. Send your contribution

1. Upload `pot28_bls12381_MMMM.ptau` with the instructions that the coordinator gave you.
2. Send the attestation and its signature: open a pull request that adds them in a folder
   `MMMM_yourname/`, or send them to the coordinator. Tell the coordinator where your
   public key can be found.

### 7. Destroy the secret

When the command of step 3 finishes, nothing needs the secret any more. Shut the machine
down or restart it, so that no trace of it remains in memory. Describe in your
attestation anything else you did, such as wiping or destroying the disk.

Keep `pot28_bls12381_MMMM.ptau` until the coordinator confirms that it is verified, in
case the upload has to be repeated.

### Alternative: challenge and response files

Instead of the new `.ptau` file you can send a *response* file. It holds the same
contribution with the points compressed, so the upload is 77.3 GB instead of 154.6 GB.
It needs more disk (390 GB), because the *challenge* file has to be written first.

```bash
snarkjs powersoftau export challenge pot28_bls12381_NNNN.ptau challenge_MMMM
snarkjs powersoftau challenge contribute bls12-381 challenge_MMMM response_MMMM_yourname
b2sum challenge_MMMM response_MMMM_yourname
```

The second command asks for the random text, as in step 3. Run it without `-v`: with
that option it prints millions of lines.

The hash of `challenge_MMMM` is the *Next Challenge Hash* of contribution `NNNN` (for the
first contribution, the *First Contribution Hash* of the
[initial file](./0000_initial/README.md)), and the hash of your response file is your
*Contribution Response Hash*. In your attestation, give these two hashes and the names of
these two files. Then upload `response_MMMM_yourname`. The coordinator builds
`pot28_bls12381_MMMM.ptau` from it and calculates its *Next Challenge Hash*.

## Examples of entropy sources

1. `/dev/urandom` from one or more devices
2. The most recent Bitcoin or Ethereum block hash
3. Randomly mashing keys on the keyboard
4. Dice
5. Asking random people on the street for numbers
6. Geiger readings of radioactive material
7. Environmental data, such as the weather or seismic activity

Combine several of them.

## Verifying the ceremony

Ask the coordinator for the download instructions of the file of any contribution, and
run:

```bash
snarkjs powersoftau verify pot28_bls12381_NNNN.ptau
```

The command checks every contribution in the file against the one before it, back to the
initial file, and checks that the points of the file are the powers of tau that those
contributions produce. It lists the contributions from the last one to the first one,
with the name and the hashes of each, and ends with:

```
[INFO]  snarkJS: Powers of Tau Ok!
```

Compare the hashes it prints with the ones recorded in the folders of this repository,
and with the attestations of the participants. If you contributed, look for your
*Contribution Response Hash*: if it is in the list of a later file, your contribution is
part of it.

The steps that the coordinator follows to accept a contribution are in
[COORDINATOR.md](./COORDINATOR.md).

## Using the result

To use the ceremony in a project, take the latest file, apply a random beacon and prepare
it for phase 2. The steps are in [prepare-phase-2.md](./prepare-phase-2.md).

No prepared files have been published yet.

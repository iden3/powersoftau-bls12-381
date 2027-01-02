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
| Software | [snarkjs](https://github.com/iden3/snarkjs) 0.8.0 or later. A contribution can also be made with [ptau-native](https://github.com/0xPolygonHermez/ptau-bls12-381-contribute) or [snarkrs](https://github.com/zemse/snarkrs), which write the same file |
| File format | `.ptau`, the powers of tau format of snarkjs |
| Size of each file | 154.6 GB |
| Hashes | BLAKE2b-512, the hash that `b2sum` calculates |

## Ceremony progress

The file to contribute to is the one of the last row. **The next contribution is 0024.**

| ID | Participant | Public key | Attestation | File |
|:-:|-|-|-|-|
| 0000 | Initial file, no contribution | | [0000_initial](./0000_initial/README.md) | `pot28_bls12381_0000.ptau` |
| 0001 | Jordi Baylina | [GPG 7480C80C1BE43112](https://github.com/jbaylina.gpg) | [0001_jordi](./0001_jordi/0001_jordi_attestation.md) | `pot28_bls12381_0001.ptau` |
| 0002 | Ricard Borrell | [GPG 47C230E1BC729252](https://github.com/rickb80.gpg) | [0002_ricard_borrell](./0002_ricard_borrell/README.md) | `pot28_bls12381_0002.ptau` |
| 0003 | Eduardo Antuña Díez | [SSH ED25519 yyJdhGVa](https://github.com/eduadiez.keys) | [0003_eduadiez](./0003_eduadiez/README.md) | `pot28_bls12381_0003.ptau` |
| 0004 | Vikas Rushi | [SSH ED25519 mHblcAKz](https://github.com/0xvikasrushi.keys) | [0004_vikas_rushi](./0004_vikas_rushi/README.md) | `pot28_bls12381_0004.ptau` |
| 0005 | Oleksandr Brezhniev | [SSH ECDSA-P521 A1kkcykC](https://api.github.com/users/OBrezhniev/ssh_signing_keys) | [0005_oleksandr_brezhniev](./0005_oleksandr_brezhniev/README.md) | `pot28_bls12381_0005.ptau` |
| 0006 | mandrigin | [GPG 4A22807C22594963](https://github.com/mandrigin.gpg) | [0006_mandrigin](./0006_mandrigin/README.md) | `pot28_bls12381_0006.ptau` |
| 0007 | Moven Tsai | [SSH ED25519 /vfpw11G](https://github.com/moven0831.keys) | [0007_moven](./0007_moven/README.md) | `pot28_bls12381_0007.ptau` |
| 0008 | Xavier Pinsach | [SSH ED25519 p6UGvlaF](https://api.github.com/users/xavi-pinsach/ssh_signing_keys) | [0008_xavier_pinsach](./0008_xavier_pinsach/README.md) | `pot28_bls12381_0008.ptau` |
| 0009 | David Rodríguez García | [SSH ED25519 QSBnwkjF](https://github.com/daveroga.keys) | [0009_daveroga](./0009_daveroga/README.md) | `pot28_bls12381_0009.ptau` |
| 0010 | Vivian Plasencia | [SSH ED25519 kVd26gto](https://api.github.com/users/vplasencia/ssh_signing_keys) | [0010_vivian_plasencia](./0010_vivian_plasencia/README.md) | `pot28_bls12381_0010.ptau` |
| 0011 | Mofi Taiwo | [SSH ED25519 qfcVgqzw](https://github.com/inphi.keys) | [0011_mofi_taiwo](./0011_mofi_taiwo/README.md) | `pot28_bls12381_0011.ptau` |
| 0012 | Varun Doshi | [SSH ED25519 pPl8JxiA](https://github.com/varun-doshi.keys) | [0012_varun_doshi](./0012_varun_doshi/README.md) | `pot28_bls12381_0012.ptau` |
| 0013 | wwared | [SSH ECDSA-P521 +g6UEhd3](https://github.com/wwared.keys) | [0013_wwared](./0013_wwared/README.md) | `pot28_bls12381_0013.ptau` |
| 0014 | Mahdi Sedaghat | [SSH ECDSA-P384 EGBjFq4E](https://github.com/mahdi-mysten.keys) | [0014_mahdi_sedaghat](./0014_mahdi_sedaghat/README.md) | `pot28_bls12381_0014.ptau` |
| 0015 | Cliff Syner | [SSH ED25519 +gQNsJ/l](https://api.github.com/users/alpinevm/ssh_signing_keys) | [0015_cliff_syner](./0015_cliff_syner/README.md) | `pot28_bls12381_0015.ptau` |
| 0016 | Oleksandr Kurbatov | [SSH ED25519 g7t/xmNq](https://github.com/mjthatch.keys) | [0016_oleksandr_kurbatov](./0016_oleksandr_kurbatov/README.md) | `pot28_bls12381_0016.ptau` |
| 0017 | Gaylord Warner | [SSH ED25519 au0nQj32](https://github.com/guelowrd.keys) | [0017_gaylord_warner](./0017_gaylord_warner/README.md) | `pot28_bls12381_0017.ptau` |
| 0018 | Furkan Sevim | [SSH ED25519 1vM6nsdN](https://github.com/black-fs.keys) | [0018_black-fs](./0018_black-fs/README.md) | `pot28_bls12381_0018.ptau` |
| 0019 | Olaf van Wijk | [SSH ED25519 Yuk4fA6W](https://github.com/ovanwijk.keys) | [0019_olaf_van_wijk](./0019_olaf_van_wijk/README.md) | `pot28_bls12381_0019.ptau` |
| 0020 | Soham Zemse | [SSH ED25519 mWUtlawC](https://github.com/zemse.keys) | [0020_soham_zemse](./0020_soham_zemse/README.md) | `pot28_bls12381_0020.ptau` |
| 0021 | teddav | [SSH ED25519 NgBzyPuU](https://github.com/teddav.keys) | [0021_teddav](./0021_teddav/README.md) | `pot28_bls12381_0021.ptau` |
| 0022 | pardis-toolabi | [SSH RSA DGStklLr](https://api.github.com/users/pardis-toolabi/ssh_signing_keys) | [0022_pardis-toolabi](./0022_pardis-toolabi/README.md) | `pot28_bls12381_0022.ptau` |
| 0023 | Rick Dudley | [SSH ECDSA-P384 CB+DP7Ml](https://github.com/afdudley.keys) | [0023_afdudley](./0023_afdudley/README.md) | `pot28_bls12381_0023.ptau` |
| 0024 | auryn-macmillan | [SSH ED25519 KOfiv2ae](https://github.com/auryn-macmillan.keys) | [0024_auryn-macmillan](./0024_auryn-macmillan/README.md) | `pot28_bls12381_0024.ptau` |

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
- **A program for the contribution.** There are three, and you choose one in
  [step 1](#1-install-the-program). All write the same new file, with the same hashes:

  | | Option 1: snarkjs | Option 2: ptau-native | Option 3: snarkrs |
  |-|-|-|-|
  | Runs on | any machine that runs Node.js | Linux x86-64, with or without an NVIDIA GPU; macOS, on the CPU | macOS on Apple silicon, on the GPU (Metal) |
  | Time of the contribution | from half a day to several days | 11 minutes with a GPU, about 3 hours without | 46 minutes on an M2 Max |

  The times of ptau-native were measured at the size of this ceremony on an Intel Core
  i9-14900K with an RTX 5090 ([details](./COORDINATOR.md#reference-timings)). The time of
  snarkjs is an estimate: about 13 hours on that machine, several days on a laptop.
- **Memory:** 16 GB or more. The file is processed in blocks of points: it is never
  loaded in memory as a whole.
- **A terminal that survives a disconnection:** run everything inside `tmux` or `screen`.

Any machine will do, and your own hardware is better than a rented one. What matters is
that the secret of your contribution, the *toxic waste*, does not leave the machine and is
destroyed at the end. It only exists in the memory of the process, and of the GPU if you
use one, while it runs: neither program displays it or writes it to disk.

### 1. Install the program

Install one of the three. ptau-native is much faster, with a GPU and on the CPU alone
([times](#what-you-need)). On Macs with Apple silicon, snarkrs can speed up the
contribution by using both the CPU and GPU. Every other step is the same whichever you
choose, except the command of [step 3](#3-run-your-contribution).

#### Option 1: snarkjs

It needs Node.js, an LTS version that is still supported (v22, v24 or v26). Use snarkjs
**0.8.0 or later**.

```bash
npm install -g snarkjs@latest
snarkjs --version | head -1
```

It must print 0.8.0 or a later version. **Do not use snarkjs 0.7.6.** In a ceremony of
this size it stores a wrong response hash in the file.

#### Option 2: ptau-native

[ptau-native](https://github.com/0xPolygonHermez/ptau-bls12-381-contribute) is a native program for the
contribution, on the CPU or on an NVIDIA GPU. With the same randomness it writes the same
file as snarkjs, byte for byte. It is a first version and it has not been audited by a
third party; like every contribution, yours is verified by the coordinator with snarkjs.

It needs Linux on x86-64, Rust 1.88 or later (<https://rustup.rs>) and a C compiler. To use
a GPU it also needs the CUDA toolkit (`nvcc` on the `PATH`) and 1.2 GB of free GPU memory.
It has run on one GPU model only, an RTX 5090: if it does not build or does not run on
yours, use it without the GPU.

It also builds and runs on macOS, on the CPU: contributions 0004 and 0006 of this ceremony
were made there. Its protections of the secret in memory exist on Linux only: on macOS it
runs with the option `--allow-swap` ([step 3](#3-run-your-contribution)).

```bash
git clone https://github.com/0xPolygonHermez/ptau-bls12-381-contribute.git
cd ptau-bls12-381-contribute
git checkout -q v0.3.0    # the version this ceremony uses
git rev-parse HEAD        # write it down for your attestation
```

Then one of these two commands. With an NVIDIA GPU:

```bash
cargo build --release --features gpu
```

Without a GPU:

```bash
cargo build --release
```

Go back to the folder where the ceremony file will be (`cd ..`). The program is
`./ptau-bls12-381-contribute/target/release/ptau-native`.

#### Option 3: snarkrs (Apple Metal)

[snarkrs](https://github.com/zemse/snarkrs) is a native program that uses the GPU of a Mac
with Apple silicon. Contribution 0020 of this ceremony was made with it. It has not been
audited by a third party. It needs Rust 1.98 or later (<https://rustup.rs>).

```bash
git clone https://github.com/zemse/snarkrs.git
cd snarkrs
git checkout -q v0.3.2    # the version this ceremony uses
git rev-parse HEAD        # write it down for your attestation
```

Build with Metal support:

```bash
cargo build --release --locked -p snarkrs --bin snarkrs --features metal
```

Go back to the folder where the ceremony file will be (`cd ..`). The program is
`./snarkrs/target/release/snarkrs`.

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

One command, with the program you installed in step 1.

With snarkjs (option 1):

```bash
time snarkjs powersoftau contribute pot28_bls12381_NNNN.ptau pot28_bls12381_MMMM.ptau --name="yourname" -v 2>&1 | tee contribute_MMMM.log
```

With ptau-native (option 2):

```bash
ulimit -l unlimited
time ./ptau-bls12-381-contribute/target/release/ptau-native powersoftau contribute pot28_bls12381_NNNN.ptau pot28_bls12381_MMMM.ptau --name="yourname" --gpu -v 2>&1 | tee contribute_MMMM.log
```

Without a GPU, leave `--gpu` out.

`ulimit -l unlimited` is recommended: it lets the program lock its memory in RAM, so that
the secret cannot be written to the swap space of the disk. If the shell refuses it
(`cannot modify limit`), turn the swap off for the run instead: `sudo swapoff -a`, and
`sudo swapon -a` afterwards. With neither, on a machine with swap space, the program stops
before it asks for the random text and says why. On Linux, do not pass `--allow-swap` in
the ceremony.

On macOS the command has no `ulimit` and no `--gpu`, and it needs `--allow-swap`:

```bash
time ./ptau-bls12-381-contribute/target/release/ptau-native powersoftau contribute pot28_bls12381_NNNN.ptau pot28_bls12381_MMMM.ptau --name="yourname" --allow-swap -v 2>&1 | tee contribute_MMMM.log
```

With snarkrs (option 3):

```bash
time ./snarkrs/target/release/snarkrs powersoftau contribute pot28_bls12381_NNNN.ptau pot28_bls12381_MMMM.ptau --name="yourname" --backend metal -v 2>&1 | tee contribute_MMMM.log
```

With any of the programs:

- `--name` is the name shown next to your contribution whenever someone verifies the
  file. Use letters, digits, `-` and `_` only.
- The command starts by asking for a random text:

  ```
  Enter a random text. (Entropy):
  ```

  Type something long and hard to reproduce, and press Enter. See the
  [examples of entropy sources](#examples-of-entropy-sources). The program mixes what you
  type with random bytes from the operating system, and the text is not written to the
  log.
- Do not pass the random text with the `-e` option: it would stay in the history of your
  shell and be visible in the list of processes.
- `-v` prints the progress, in lines that start with `[DEBUG]`.
- `time` prints how long the command ran, in the line `real` (in zsh, the figure before
  `total`), once it has finished. Write it down for your attestation: no program
  prints it.

While it runs, try your best to keep the machine away from surveillance and tampering.

If the command is interrupted, run it again. ptau-native leaves a file
`pot28_bls12381_MMMM.ptau.partial` behind when its process is killed: delete it first.

When it finishes, the last lines are the two hashes of your contribution. With snarkjs
they look like this, with other values:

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

ptau-native prints the same lines under its own name, `[INFO]  ptau-native:`. Before them
it prints the `Current Challenge Hash`, the state of the ceremony that you built on: check
that it is the *Next Challenge Hash* of contribution `NNNN` in the folder of that
contribution (for contribution 0001, the *First Contribution Hash* of the
[initial file](./0000_initial/README.md)).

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
of your contribution, the machine and the program you used, your sources of entropy, and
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

When the command of step 3 finishes, nothing needs the secret any more. The random text
you typed is still on the screen: clear the terminal. Shut the machine down or restart
it, so that no trace of the secret remains in memory. Describe in your
attestation anything else you did, such as wiping or destroying the disk.

Keep `pot28_bls12381_MMMM.ptau` until the coordinator confirms that it is verified, in
case the upload has to be repeated.

### Alternative: challenge and response files

Instead of the new `.ptau` file you can send a *response* file. It holds the same
contribution with the points compressed, so the upload is 77.3 GB instead of 154.6 GB.
It needs more disk (390 GB), because the *challenge* file has to be written first. The
coordinator then builds the `.ptau` file from your response: 10 more minutes with
ptau-native on a GPU, about 4 hours with snarkjs
([timings](./COORDINATOR.md#reference-timings)).

With snarkjs (option 1):

```bash
snarkjs powersoftau export challenge pot28_bls12381_NNNN.ptau challenge_MMMM
snarkjs powersoftau challenge contribute bls12-381 challenge_MMMM response_MMMM_yourname
b2sum challenge_MMMM response_MMMM_yourname
```

Run the second command without `-v`: with that option snarkjs prints millions of lines.

With ptau-native (option 2):

```bash
./ptau-bls12-381-contribute/target/release/ptau-native powersoftau export challenge pot28_bls12381_NNNN.ptau challenge_MMMM
ulimit -l unlimited
./ptau-bls12-381-contribute/target/release/ptau-native powersoftau challenge contribute bls12381 challenge_MMMM response_MMMM_yourname --gpu
b2sum challenge_MMMM response_MMMM_yourname
```

Without a GPU, leave `--gpu` out. The first command uses no secret and no GPU, and takes a
few minutes.

With either program, the second command asks for the random text, as in step 3.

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

# Attestation to contribution 0015

**Ceremony:** Perpetual Powers of Tau for BLS12-381 (2^28)

**Contribution number:** 0015

**Name:** Cliff Syner

**Date:** 2026-12-23

**Location:** San Francisco, United States

**Device:** Intel Core i9-14900K (32 threads), 62 GiB RAM, Ubuntu 24.04.2 LTS (Linux 6.8.0-147-generic), NVIDIA GeForce RTX 5090 (32 GiB, driver 595.112.07). Own on-premises machine.

**Software:** ptau-native v0.3.0, git commit `eb27e084c99e5cc6874f3970f69e0e3f98fe3e7b`, built with Rust 1.99.0 and CUDA 13.0.88 (`cargo build --release --features gpu`), run with `--gpu`

**Entropy sources:** 64 bytes from the Linux kernel CSPRNG (`getrandom`), as read by ptau-native, mixed with ~20 seconds of keyboard mashing typed at the prompt

**Time taken:** 13 min 42 s (`real 13m41.711s`, from `time`)

**Side channel defences:** Ran on my own on-premises machine with swap disabled (`swapoff -a`), entropy typed interactively at the prompt, `tmux` session closed immediately afterwards, and machine rebooted after.

## Input file

**Name:** `pot28_bls12381_0014.ptau`

**BLAKE2b-512 of the file:**
```
6677e706dc6fad5eb1221ddef038dae8399371544aad782f7b5d97f2e63db2b3b3aafc6c26c18ceac215ffbbc3e01a856091f0a27f0cc01944b5e8f76c163142
```

## Contribution

**Contribution Response Hash:**
```
0510a4d7 90e9f6f2 bfa4574f fca3f202
b0f63e3e ce091936 0bf9189e 4fdadf6d
3a2bed4e 5c307e14 6a85f47c 7d7f39d2
fdfce5c0 0832998d d93c1f75 2e17316c
```

**Next Challenge Hash:**
```
3637f939 b4fba93e ee25d733 ad521ab4
da85cf55 8f23f29d 23b6a97b fe3d19a5
d4702bf5 b89f24eb 3677ba92 5d8d2f36
c1170108 8c0d6e1c 9c7a1e1d 38261966
```

## Output file

**Name:** `pot28_bls12381_0015.ptau`

**BLAKE2b-512 of the file:**
```
884fc27b0178b01c9d1467a4ec1ae4501b11ce336e736e00d4741164b950ae5b395cd4e62246fa9119b71a000e7e5f8bdd3ae5f49f1e7fc275f7ea80f18f7317
```

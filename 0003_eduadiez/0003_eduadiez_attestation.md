# Attestation to contribution 0003

**Ceremony:** Perpetual Powers of Tau for BLS12-381 (2^28)

**Contribution number:** 0003

**Name:** Eduardo Antuña Díez (eduadiez)

**Date:** 11-12-2026

**Location:** León

**Device:** Device: NVIDIA DGX Spark (GB10 Grace Blackwell), on-premises, not a cloud instance

CPU: 20-core ARM64 (aarch64). The machine reports Cortex-X925 and Cortex-A725 cores; per NVIDIA's spec that's 10 of each.
Memory: 128 GB unified LPDDR5x, shared between CPU and GPU. The OS reports 121 GiB usable.
OS: Ubuntu 24.04.5 LTS (DGX OS), kernel 7.0.0-1025-nvidia
GPU: NVIDIA GB10 (Blackwell, integrated), driver 580.178.04, CUDA 13.0. It has no separate VRAM, which is why nvidia-smi shows memory as N/A; it uses the unified memory above.

**Software:** ptau-native, tag v0.1.0, git commit f3c062e6d6c1843932e9e91f83831daef23b2420, with --gpu

**Entropy sources:** A random seed done by me

**Time taken:** 31m53.585s

**Side channel defences:**  machine that is not rented, without swap space. The program locked its memory in RAM and erased the secret when it ended. The terminal was cleared afterwards.

## Input file

**Name:** `pot28_bls12381_0002.ptau`

**BLAKE2b-512 of the file:**
```
3462a89f6282d4feb700f9e97f378038467c8f4faa331bc2ada7f245d9e546cce9f52ff5b595ef3b2fa09e85c2e3a3513d6f421bc7e15d825fff34c52fe70a69  pot28_bls12381_0002.ptau
```

## Contribution

**Contribution Response Hash:**
```
90745ed3 645505d4 9e1a8101 c9df1f4a
c1faadea 416c24bd bf28f804 abedc48b
9e73bc46 1723d09e 186f3f5f af53feef
de7b89ba 6edfd4be e8aeb1cd 2da8ca4c
```

**Next Challenge Hash:**
```
27488c53 08f589c0 a92a7dec f5239f09
580f897b 23fdf84b 88c5e06f 2fde1606
47fc0ea3 e991efb0 cea4c359 b5d88d48
da58219c b379cf23 4755e72c 0ad86e1d
```

## Output file

**Name:** `pot28_bls12381_0003.ptau`

**BLAKE2b-512 of the file:**
```
231f66814a13ac700eb18a144a9725b26dda02dc18f8fe617a45a35dbed9963e45207b403222d5f375b02d8812e30d1beed45c3ce637c434b7d5165c85d6e191
```
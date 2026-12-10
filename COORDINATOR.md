# Coordinator's guide

What the coordinator does for each round: hand out the slot, receive the contribution,
verify it, record it in this repository and make the new file available for the next
round.

The file names below use `NNNN` for the last accepted contribution and `MMMM` = `NNNN` + 1
for the new one.

## 1. Assign the slot

The chain is sequential. Only one participant works on a given file at a time: two
contributions made on the same input would fork the chain, and only one of them could be
kept.

Give the participant:

- the instructions to download `pot28_bls12381_NNNN.ptau`, and its `b2sum` (it is
  recorded in the folder of contribution `NNNN`),
- their contribution number `MMMM`,
- the instructions to upload the result.

These instructions are given to each participant individually. They are not published in
this repository.

## 2. Receive the contribution

The participant sends:

- `pot28_bls12381_MMMM.ptau` (or `response_MMMM_name` if they used the
  [challenge and response files](./README.md#alternative-challenge-and-response-files)),
- their attestation and its signature.

Check that the upload is complete: its `b2sum` must be the one in the attestation.

```bash
b2sum pot28_bls12381_MMMM.ptau
```

### If a response file was sent

Build the `.ptau` file from it. The import fails if the response does not carry the
challenge hash of the previous file. It does not check the points: the verification of
step 3 does.

```bash
b2sum response_MMMM_name
snarkjs powersoftau import response pot28_bls12381_NNNN.ptau response_MMMM_name pot28_bls12381_MMMM.ptau --name="name" -v
```

The `b2sum` of the response file is the *Contribution Response Hash* of the attestation,
and the import prints the same hash as `Contribution Response Hash imported`.

## 3. Verify it

```bash
snarkjs powersoftau verify pot28_bls12381_MMMM.ptau -v 2>&1 | tee verify_MMMM.log
```

This checks every contribution of the file against the one before it, back to the initial
file, and checks that the points of the file are consistent powers of tau. It must end
with:

```
[INFO]  snarkJS: Powers of Tau Ok!
```

The contributions are listed from the last one to the first one. For each of them the
command prints its name and three hashes: `Next Challenge`, `Response Hash`, and a second
`Response Hash` that is in fact the challenge the contribution was built on.

Then check by hand what the command cannot know:

1. The file has exactly `MMMM` contributions.
2. Contribution `MMMM` has the hashes of the attestation: its `Next Challenge` and its
   first `Response Hash`.
3. The challenge it was built on is the *Next Challenge Hash* of contribution `NNNN`
   recorded in this repository (for contribution 0001, the *First Contribution Hash* of
   [0000_initial](./0000_initial/README.md)).
4. Contributions 0001 to `NNNN` have the same hashes as recorded in this repository.

A file can pass the verification and still not belong to this ceremony, for instance one
that was built from the initial file by a single person. Points 3 and 4 are what ties it
to the chain recorded here.

Check also the signature of the attestation against the public key of the participant.

## 4. Record it

1. Create the folder `MMMM_name/` with:
   - the attestation and its signature, as the participant sent them,
   - a `README.md` with the name of the participant, the date, the hashes (response hash,
     next challenge hash, `b2sum` of the file), and the verification log.
2. Add the row of the contribution to the table of the [README](./README.md#ceremony-progress).
3. Commit and push.

## 5. Make the file available

Store `pot28_bls12381_MMMM.ptau` where the next participant will download it from, and
check that it downloads with the same `b2sum`. It is now the file the next participant
contributes to.

Keep the earlier files available, or at least archived: together with this repository
they are the public transcript of the ceremony.

## Reference timings

Measured with the `release/0.8.0` branch of snarkjs on a laptop with 12 cores (Apple M2
Max), at small powers. The commands are linear in the number of points, so the column
of the power of 28 is 1024 times the one of the power of 18. It is an estimate: nothing
has been measured at that size yet.

| Command | Power 16 | Power 18 | Power 28 (estimate) |
|-|-:|-:|-:|
| `powersoftau contribute` | 85 s | 342 s | 4 days |
| `powersoftau verify` | 2.6 s | 8.8 s | 2.5 hours |
| `powersoftau export challenge` | 0.5 s | 1.1 s | 20 minutes |
| `powersoftau challenge contribute` | 89 s | 347 s | 4 days |
| `powersoftau import response` | 20 s | 77 s | 22 hours |

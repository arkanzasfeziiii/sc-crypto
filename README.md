<p align="center"><img src="assets/banner.svg" width="100%" alt="sc: post-quantum file encryption and signatures"></p>

> [!NOTE]
> This repository describes the project. The source code is private and nothing here can be built or run.

`sc` is a command-line tool, written in Rust, for encrypting and signing files with post-quantum algorithms.
The idea behind it: no single hardness assumption should be able to break your data. The strongest profile
combines three unrelated key-exchange problems and two unrelated signature families, so it stays secure
as long as any one of them holds.

### Profiles

| Profile | Construction | Survives |
| --- | --- | --- |
| **OTP** | One-time pad + Poly1305 one-time MAC, with Shamir `(k, n)` key shares over GF(256) | any adversary, if the key is truly random, secret and used once |
| **Hybrid** | ML-KEM-1024 (FIPS 203) + X448 → HKDF-SHA512 → AES-256-GCM | a break of either lattice or elliptic-curve crypto |
| **Sign** | ML-DSA-87 (FIPS 204), detached signatures | — |
| **Paranoid** | ML-KEM-1024 + FrodoKEM-1344 + X448, signed with ML-DSA-87 **and** SLH-DSA-256s | a break of structured lattices, unstructured LWE or ECDH; a signature verifies only if both schemes agree |

It also contains **Anti Matter**, a stateful hash-based signature (WOTS+ over a Merkle tree, 1,024 signatures
per key) written from scratch, with its own CLI and a written comparison against the NIST Round 3 signature candidates.

<p align="center"><img src="assets/terminal.svg" width="100%" alt="Output of sc selftest and sc info from a release build"></p>
<p align="center"><sub>Real output of <code>sc selftest</code> and <code>sc info</code> from a release build.</sub></p>

### Measured

`sc bench --iterations 3`, release build, Windows x86-64:

| Operation | Time |
| --- | --- |
| OTP, 1 MiB encrypt + decrypt | 6.0 ms (333 MiB/s) |
| Hybrid, 1 KiB encrypt + decrypt | 1.25 ms |
| Paranoid, 1 KiB encrypt + decrypt | 16.6 ms |
| ML-DSA-87 sign + verify | 2.05 ms |
| SLH-DSA-256s sign + verify | 383 ms |

The price of the Paranoid profile is size: a 25.8 KB public key and about 23.4 KB of overhead per ciphertext.

### What it is not

- **Not audited.** It builds on the RustCrypto implementations, which have not been independently audited, and
  it has had no side-channel testing. It is a prototype for study, not for protecting real secrets yet.
- **Not "unbreakable".** Only the OTP profile is information-theoretically secure, and only under its strict
  key rules. Everything else is computationally secure.
- **Not a new primitive.** Anti Matter uses well-understood hash-based constructions; it does not introduce a
  new hardness assumption.

### Engineering

Versioned binary formats with magic headers for every key, ciphertext and signature file; a deployment
self-test (`sc selftest --full`); built-in benchmarks; 37 tests covering round-trips, tamper detection and
wrong-key rejection for every profile.

<sub>© 2026 Alireza Fazlollahi. All rights reserved. See [LICENSE](LICENSE).</sub>

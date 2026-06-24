# Latinum

**Formally-verified Solana smart contracts, written in Lean 4.**

Latinum is a fork of the Lean 4 compiler that cross-compiles Lean to Solana
SBF (eBPF) bytecode. You write your contract *and its safety proofs* in Lean;
the proofs are machine-checked at build time, and the same source compiles to
the `.so` that runs on-chain.

## Install (Homebrew)

Apple Silicon, macOS 13+:

```bash
brew install MohammedImaad/latinum/latinum
```

That puts `lean` and `lake` on your PATH, with the Solana SBF backend and
linker bundled — nothing else to set up.

## Run a contract

```bash
cd Colosseum
lake build                                       # checks proofs → emits eBPF .so
solana program deploy .lake/build/solana/Colosseum.so
bun install && bun demo.ts deposit 100           # real devnet transaction
```

Or one shot — build, deploy, deposit, withdraw:

```bash
./demo.sh
```

## The example: a verified vault

`Colosseum/Colosseum.lean` defines a vault with the invariant

```
balance + totalOut == totalIn
```

and *proves* in Lean that `deposit` and `withdraw` preserve it. The proof is
checked during `lake build` — delete the `balance := v.balance - amount` line
in `Vault.withdraw` and the build refuses to compile. The exact same source
then becomes the eBPF program deployed to Solana.

## Without Homebrew

The repo also ships `install.sh` (prebuilt toolchain, ~5 min) for a direct
install. See `install.sh --help`-style usage at the top of the script.

## Scope

The prebuilt toolchain is **Apple Silicon / macOS 13+** only. Intel Macs and
older macOS need a from-source build of the fork.

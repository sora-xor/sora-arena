# SORA Arena: Nyaagyu Rebellion

First-release development of a Japanese samurai-cat FPS for Unreal Engine 5.8.3,
with an offline campaign and planned P2P multiplayer settled through native Iroha
execution proofs. Japanese is the primary language for dialogue and interfaces;
English subtitles are enabled by default.

The campaign's production-only XOR is a fictional story premise. The supplied
SORA Nexus article describes a broader monetary design with a purchasing-power
anchor, reserves, and separate Phoenix investment interests; its editorial
notes are source context, not game requirements. Arena's proposed XOR bonds
are a separate gameplay rule and remain disabled for real-value play.

**Current state: foundation prototype, not a finished or qualified game.** The
Rust reference kernel, payout rules, signed input evidence, bounded prediction
and rollback, durable evidence recovery, and Unreal C ABI run locally. Unreal game code, original prototype
models, campaign data and a native Connect subsystem are present. The Unreal
project still requires a qualified release build and playtest on the pinned
UE 5.8.3 engine. Full FPS proofs, live
networking, complete campaign content and photoreal assets remain in development.
Real-value bonding and trading are disabled.
The [packaged Mac visual review](docs/visual-reviews/README.md) shows the current
prototype honestly; the [Nyaakoto photoreal target](docs/art-direction/NYAAKOTO_PHOTOREAL_TARGET.md)
is a modeling reference, not an in-game capture.
The monolithic native hit-proof layout exceeds Iroha's 4 MiB proof cap before
proving. Narrow, unregistered movement, fixed-scene hit, and fixed-scene kill
research proofs fit individually; [the feasibility record](docs/proof/arena-feasibility.md) tracks
their measured scope and the required staged full-match proof work.

## Cloning source art

A normal Git LFS clone leaves files under `Content/SourceArt/` as pointers.
For art production, Unreal imports, or full source validation, download all
LFS files for the current revision:

```sh
git lfs pull --exclude=""
```

Repeat after switching revisions when you need the new art. To work on audio
alone, use `git lfs pull --exclude="" --include="Content/SourceArt/Audio/**"`.

## Run the deterministic reference

```sh
cargo test --workspace
cargo clippy --workspace --all-targets -- -D warnings
cargo run --release -p arena-cli -- simulate 36000 12
cargo run --release -p arena-cli -- qualification
cargo build --release -p arena-ffi
python3 scripts/unreal/stage_kernel.py
```

The simulation command uses synthetic controls. Its timing is not a rendering or
cryptographic proving benchmark. A state hash or gameplay-key signature is not an
execution proof, and the native ABI reports proof qualification as false.
The [full-state witness command](docs/proof/full-state-witness.md) exports or
checks every executed boundary from a signed research journal for future proof
stages; it does not authorize settlement.

## Unreal and native integration

Use the project-specific setup and build commands in [toolchain.md](docs/toolchain.md).
The release engine is the Epic Games Launcher build of UE 5.8.3, changelist
58210709 (re-pinned from the no longer installable 5.8.2 on 2026-09-25).
`scripts/toolchain/doctor.py` verifies that exact build; do not substitute any
other installed engine. `rust-toolchain.toml` pins the Rust kernel toolchain to
1.97.1, which the doctor also checks.

- `crates/arena-core`: integer combat, bond allocation, evidence, rollback and recovery.
- `crates/arena-ffi`: versioned native ABI for Unreal presentation.
- `Source/SoraArena`: Unreal offline gameplay, HUD, kernel and wallet subsystems.
- `Content/Data`: Japanese campaign, class, weapon and arena data with English text.
- `scripts/art` and `scripts/unreal`: original asset generation, import and staging.
- [Iroha integration](docs/iroha-integration.md): native changes in the isolated
  sibling `iroha-arena` worktree and outstanding proof/custody gates.
- [Implementation status](docs/implementation-status.md): milestones and release gates.

No backward-compatible formats, aliases or legacy implementations are permitted
for this first release. Development uses an explicitly configured isolated Nexus
network and test XOR. Wallet keys remain in the wallet, and gameplay keys cannot
authorize deposits or purchases. Paid software, assets and services are excluded.

# Agent instructions

id_vwhy is one small tool in its own repository: a crate (`id_vwhy`, library and
binary `vwhy`) and a flake (package, overlay, checks). It was `rust/tools/vwhy`
in Industrial/nixos-dotfiles, where its NixOS module still lives. It is part of
a set of `id_v*` tools kept on each other's latest releases by
[equilibrium](https://github.com/Industrial/equilibrium).

The store primitives come from [id_vstore](https://github.com/Industrial/id_vstore)
under their old name (`nix-store-core = { package = "id_vstore", … }`), so the
source did not change when the crate moved.

## Commands

```sh
devenv shell -- check       # fmt, clippy, tests, cargo package
devenv shell -- check-nix   # alejandra, nix flake check
devenv shell -- coverage    # cargo llvm-cov, then id_vcov check
devenv test                 # check and check-nix: the CI gate
```

## Rules

- Source is Voltaic (`.vlt`) on id_effect. No hand-rolled loops, timers or
  retries around effects.
- Voltaic and id_effect are pinned exactly (`=x.y.z`). id_effect must be the
  version id_vstore pins: types from two versions do not unify.
- The binary name `vwhy` is an interface (the dotfiles module runs it).
- `Cargo.lock` is committed and is what Nix builds from. Never hand-edit it.
- Commits are conventional: equilibrium picks the next release version from them.

## Releases

A tag `vX.Y.Z` is a release. `publish.yml` checks the tag against Cargo.toml's
version, creates the GitHub Release, attaches the binary, .crate, SBOM and build
provenance, and publishes to crates.io. Flake consumers pin the tag
(`github:Industrial/id_vwhy/vX.Y.Z`), and equilibrium moves that pin.

# lamplighter-comparator

Independent verification, via
[leanprover/comparator](https://github.com/leanprover/comparator), that the
[lamplighter-lean](https://github.com/vidick/lamplighter-lean) library proves
the main theorem:

> Polynomial Hilbert-Schmidt stability of the lamplighter group.

## What to audit

Only [`Challenge.lean`](Challenge.lean), which imports **only Mathlib**. It
defines the normalized Hilbert-Schmidt norm `normHS` and states the theorem
with `sorry`.

If you believe `Challenge.lean` says the intended theorem, then a successful
comparator run certifies that the library proves it using only the standard
axioms:

```text
propext, Quot.sound, Classical.choice
```

`Solution.lean` bridges the challenge statement to
`LamplighterStability.lamplighter_HS_stability` in the `lamplighter-lean`
library. Comparator rebuilds both modules in a sandbox, exports them with
`lean4export`, compares the statements, checks the axioms, and replays the
proof through the Lean kernel.

## Run it

```bash
./verify.sh
```

This script is intended for Linux, WSL, or GitHub Actions. It downloads
`leanprover/comparator`, `lean4export`, and `landrun` pinned to this project's
Lean toolchain, fetches available Lake caches, and runs the comparator check.

Expected final output:

```text
Your solution is okay!
```

## NixOS note

`landrun` needs the Nix store mounted read-only in its sandbox. The provided
script automatically adds `/nix/store` when it exists.

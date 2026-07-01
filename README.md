# lamplighter-comparator

Independent verification, via
[leanprover/comparator](https://github.com/leanprover/comparator), that the
[lamplighter-lean](https://github.com/vidick/lamplighter-lean) library proves
the main theorem:

> **Polynomial Hilbert-Schmidt stability of the lamplighter group.**
>
> For $A\in M_d(\mathbb{C})$ let
>
> $$\left\lVert A\right\rVert_{\mathrm{HS}}^2=\frac{1}{d}Tr(AA^*).$$
> 
> Let $0 < \kappa \leq 1/2$. Let
>
> $$
> M = \left\lceil C\kappa^{-20}\log(2/\kappa)\right\rceil,
> \qquad
> \varepsilon = c \kappa^7/M^2,
> $$
>
> for universal constants $C,c>0$.
>
> Then for every $d \in \mathbb{N}$ and $A,T \in U(d)$ unitaries such that
>
> $$
> \left\lVert A^2 - 1 \right\rVert_{\mathrm{HS}} \leq \varepsilon
> $$
>
> and
>
> $$
> \left\lVert [A, T^{-i}AT^i] \right\rVert_{\mathrm{HS}} \leq \varepsilon
> \qquad \text{for all } 0 \leq i \leq 2M,
> $$
>
> there exist unitaries $\widetilde{A},\widetilde{T} \in U(d)$ such that
>
> $$
> \widetilde{A}^2 = 1
> $$
>
> and
>
> $$
> \widetilde{T}^{-i}\widetilde{A}\widetilde{T}^i
> \text{ commutes with } \widetilde{A}
> \qquad \text{for all } i \in \mathbb{Z},
> $$
>
> and further
>
> $$
> \left\lVert A - \widetilde{A} \right\rVert_{\mathrm{HS}} \leq \kappa,
> \qquad
> \left\lVert T - \widetilde{T} \right\rVert_{\mathrm{HS}} \leq \kappa.
> $$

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
`LamplighterStability.lamplighter_HS_stability` in the [lamplighter-lean](https://github.com/vidick/lamplighter-lean) library. Comparator rebuilds both modules in a sandbox, exports them with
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

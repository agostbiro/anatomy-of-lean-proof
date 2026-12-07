# Anatomy of a Lean Proof

This repository has the Lean code for the blog post
[Anatomy of a Lean Proof for Software Engineers](https://agostbiro.net/posts/2026-10-anatomy-of-a-lean-proof/).

The code solves Problem 1.32 from
[Introduction to the Theory of Computation](https://math.mit.edu/~sipser/book.html)
by Michael Sipser. It proves that the language `B` of correct binary additions
is regular. To do this, it builds a deterministic finite automaton (DFA) that
reads one three-bit column at a time, starting with the least significant
column. Then it proves that this DFA recognizes the reverse of `B`.

## Files

| File | Contents |
| ---- | -------- |
| [`AnatomyOfLeanProof/Specification.lean`](AnatomyOfLeanProof/Specification.lean) | The problem statement: the alphabet `Σ₃` and the language `B`. |
| [`AnatomyOfLeanProof/Implementation.lean`](AnatomyOfLeanProof/Implementation.lean) | The adder DFA that recognizes `B.reverse`. |
| [`AnatomyOfLeanProof/Proof.lean`](AnatomyOfLeanProof/Proof.lean) | The proof that the DFA is correct and that `B` is regular. |

## Build

You need [elan](https://github.com/leanprover/elan). It installs the Lean
version in `lean-toolchain`.

```sh
lake exe cache get
lake build
```

`lake exe cache get` downloads prebuilt Mathlib files. If you skip it, the
first build compiles Mathlib from source, which takes a long time.

If the build succeeds, Lean has checked the proof.

## License

[MIT](LICENSE)

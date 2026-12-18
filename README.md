# Baris Ari · BarisLabs

I'm an independent researcher and open-source maintainer. I run **BarisLabs**, where I
use AI agents to help develop and check mathematical proofs. I maintain a Lean 4
complexity package and contribute to open-source braille translation software.

## Which numbers have descending digits in three bases?

In binary, 12 is `1100`. In base 3 it is `110`, and in base 4 it is `30`.
In all three, the digits never increase from left to right. How many numbers do that?

**Exactly nine** — 0, 1, 2, 3, 4, 8, 12, 63 and 240.

I used AI agents to develop and check a Lean proof of the conjecture Charles R. Greathouse IV
recorded in 2016 on [OEIS A272615](https://oeis.org/A272615). The proof combines
finite calculations with Matveev’s theorem. The final statement was checked with Lean
4.36.0. Human peer review and historical priority are unconfirmed.

[Read the proof](https://github.com/barislabs/open-math-agents/blob/3a5d6d4029b9224aa0936db0ecf0697dec0c1ff5/research/oeis-a272615/Proof.md)
· [Check the Lean source](https://github.com/barislabs/open-math-agents/blob/3a5d6d4029b9224aa0936db0ecf0697dec0c1ff5/research/oeis-a272615/A272615.lean)
· [Reproduce the result and see contributor credits](https://github.com/barislabs/open-math-agents/tree/3a5d6d4029b9224aa0936db0ecf0697dec0c1ff5/research/oeis-a272615)

## Can you check a SAT proof on your own machine?

I maintain the [Lean complexity package](https://github.com/barislabs/open-math-agents/tree/main/research/p-vs-np)
in my fork of Open Math Agents. It proves that CNF-SAT and 3-SAT belong to NP in the
Left to Solve bitstring model. You can browse the [theorem index](https://github.com/barislabs/open-math-agents/blob/main/research/p-vs-np/THEOREMS.md)
and see [what remains to be proved](https://github.com/barislabs/open-math-agents/blob/main/research/p-vs-np/README.md#open-obligations).

[Run the first example](https://github.com/barislabs/open-math-agents/blob/main/research/p-vs-np/QUICKSTART.md)
to see Lean accept one assignment and reject another. If a build fails,
[report it here](https://github.com/barislabs/open-math-agents/issues/new) with your operating
system, Lean version, command and first error. If you reuse a theorem, I’d like to know
which one and where.

[Release](https://github.com/barislabs/open-math-agents/releases/tag/lean-complexity-v0.1.0) ·
[Example checks](https://github.com/barislabs/open-math-agents/actions/workflows/lean-research-quickstart.yml) ·
[Contributions to the package](https://github.com/barislabs/open-math-agents/pulls?q=is%3Apr+base%3Amain)

## Selected contributions

* **Google DeepMind’s Formal Conjectures** — I contributed Lean proofs for
  [small self-avoiding walk counts](https://github.com/google-deepmind/formal-conjectures/pull/10647),
  [the first two cases of Property B](https://github.com/google-deepmind/formal-conjectures/pull/10649)
  and [a chromatic-number characterisation in Erdős 835](https://github.com/google-deepmind/formal-conjectures/pull/9184).
* **Liblouis** — I helped fix how the braille translator
  [handles multi-cell search patterns in `swapdd`](https://github.com/liblouis/liblouis/pull/2100).
* **Green Metrics Tool** — I contributed a fix to
  [validate container targets](https://github.com/green-coding-solutions/green-metrics-tool/pull/1854).

I use AI coding assistants for development and review. My formal proof workflow includes
checking the statement against its source, compiling with Lean and auditing the axioms.

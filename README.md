# Catalytic Magic Memory

A reusable magic-state factory can consume a constant number of fresh noisy inputs per output. Improving its accuracy still requires a growing stock of magic in persistent quantum memory. This project proves a logarithmic lower bound on that stored resource and derives matching CCZ memory scaling from established distillation constructions.

For a fixed depolarized CCZ source with sufficiently low nonzero noise and a sufficiently large fixed input budget, the minimum quantum catalyst width satisfies

```math
q_{\min}(\epsilon)=\Theta\!\left(\log\frac{1}{\epsilon}\right).
```

Here $`\epsilon`$ is state infidelity. The factory is deterministic, uses ideal stabilizer operations, and returns its catalyst marginal exactly. Outputs may be correlated with the catalyst and with one another. All persistent quantum memory and correlated control are counted; an arbitrary amount of free classical storage is allowed.

## Principal results

| Result | Scope | Scientific account |
|---|---|---|
| Finite-error bounds on stored magic | Relative entropy, stabilizer fidelity and max-relative entropy; arbitrary mixed catalyst | [Converse](science/converse.md) |
| Logarithmic quantum-memory necessity | T and CCZ targets; every fixed finite noisy-input budget, with unrestricted finite free classical storage | [Model](science/model.md) and [converse](science/converse.md) |
| Nonzero error floors | Finite stored-resource budgets, without an input–target resource ordering assumption | [Converse](science/converse.md#7-an-explicit-error-floor) |
| Matching logarithmic CCZ memory | Fixed below-threshold depolarized source and a sufficient constant input budget | [Construction](science/construction.md) |
| Source-only initialization and ongoing costs | Logarithmic startup cost; preparation, retained memory and per-call inputs charged separately | [Resources](science/resources.md) |

The lower bound is the contribution developed here. The upper construction combines [Wills–Hsieh–Yamasaki batch distillation](references/related-work.md#why2025) with [Fang–Liu catalytic conversion](references/related-work.md#fl2026). The target-overlap identities are due to [Bravyi and collaborators](references/related-work.md#b2019).

## Run the stationary CCZ factory

1. **Select the batch.** Given a fixed below-threshold CCZ source and a target infidelity, [choose the code](science/construction.md#6-choosing-a-batch-for-every-target-accuracy). Its [inherited batch circuit](science/construction.md#2-the-inherited-batch-protocol) consumes `K` noisy CCZ states and returns `M` outputs using the code and its measurement-dependent corrections. Fix the fresh block size `r = 24C`, where `C` is the chosen CCZ conversion cost. Pad each distilled output with free stabilizer registers to the same `3r`-qubit size as a raw block.
2. **Initialize the buffer and flag.** Draw a uniform classical phase `i` from 1 through `M`. [Run the batch once](science/resources.md#2-exact-initialization-from-the-same-noisy-source), keep its first `M − i` outputs with padding, and put `i − 1` independent raw blocks in front. Retain the phase with these `M − 1` blocks. The preparation uses only the same noisy CCZ source and free operations.
3. **Apply one call.** Prepend a fresh independent block of `r` noisy CCZ states. When the flag is `M`, discard the excess raw inputs above `K`, run the batch to produce `M` padded outputs and reset the flag to 1. Otherwise advance the flag without distilling. In both cases emit the last block with its padding removed, retaining the other blocks and the updated flag. [The cycle](science/construction.md#one-call) emits one approximate CCZ state on every call without postselection.

Exact return holds for the complete buffer-and-flag marginal. The emitted registers can remain correlated. [Charge separately](science/resources.md#1-resource-ledger) the startup copies, padded quantum buffer, classical flag, batch gates and decoding time on wraparound, and any routing cost.

## Why repetition reveals the memory cost

Let the fresh input satisfy $`\chi\ge w\sigma_0`$, where $`\sigma_0`$ is free and $`w>0`$. After $`L`$ nominal reuses, the joint output has infidelity at most $`L\epsilon`$ to the product target, even when its components are correlated.

The same circuit with all fresh inputs replaced by $`\sigma_0`$ has weight $`w^L`$ in a positive decomposition of the nominal experiment. Its joint error is therefore at most $`\delta_L=L\epsilon/w^L`$. In that experiment the initial catalyst is the only source of magic. A binary target test and relative-entropy monotonicity give

```math
E_R(\tau)\ge
(1-\delta_L)L\log_2(1/f)-h_2(\delta_L),
\qquad \delta_L\le\tfrac12,
```

where $`F_{\mathrm{STAB}}(\psi^{\otimes L})=f^L`$. Choosing $`L`$ proportional to $`\log(1/\epsilon)`$ gives the lower bound. The proof uses the tensor powers of the target, without assuming additivity involving an arbitrary catalyst.

The [closest-work comparison](references/related-work.md) explains the distinction from earlier correlated-catalysis bounds: no assumption that the fresh input contains less resource than the target is required.

## Read the science

The [scientific route](science/README.md) connects the model, converse, attaining construction and resource interpretation, with direct links to the main results. The [related-work account](references/related-work.md) identifies inherited ingredients, exact theorem pointers and the scope of the contribution; structured citations are in the [bibliography](references/references.bib).

The [LLM reading guide](llms.txt) maps reading goals to authoritative pages. Historical sources and restoration records are in [project provenance](references/PROVENANCE.md).

## Learn the project

The [30-milestone understanding map](learning/MILESTONES.md) moves from 13 background/preliminaries milestones to 17 narrative/innovation milestones. Each phase connects local ideas into the complete model or result, with prerequisites and direct scientific source pointers.

The single educational anchor is John Watrous's *The Theory of Quantum Information*. The [Watrous bridge](learning/WATROUS_BRIDGE.md) identifies focused readings, translates fidelity and trace-distance conventions, and develops a two-phase catalyst example before connecting the textbook tools to the converse and construction.

## Reproduce the finite checks

From the repository root, with Python 3.10 or newer:

```bash
python3 verification/run_all.py
```

The standard-library checks enumerate all 6 one-qubit, 60 two-qubit and 1,080 three-qubit stabilizer projectors for the stated T and CCZ overlaps, verify correlated catalyst marginal identities with exact rational matrices, reproduce the resource-gap and free-weight examples, and check explicit code-family parameters. See [verification and expected outputs](verification/README.md) for what each calculation establishes. The general theorem and all-accuracy scaling are analytical results.

## Physical scope

The sharp scaling concerns persistent logical quantum memory. One explicit sufficient construction uses 1,680 noisy CCZ inputs per output, with a conservative source-infidelity threshold about $`2.23\times10^{-5}`$. Its first displayed code-family member gives a padded catalyst of 206,035,200 logical qubits. These constants establish attainability of the scaling; they are not a practical factory recommendation.

[Resource accounting](science/resources.md) keeps preparation, classical storage, transient workspace, and periodically executed batch circuits explicit. The claim does not optimize physical fault-tolerant qubits, circuit depth or elapsed time. Exact nominal catalyst return and deterministic processing are the operational assumptions; return only on heralded success needs a different analysis.

## Purpose and contact

This repository serves as a record of the work and a guide for the author’s self-directed learning. For discussion or potential collaboration, please contact Ruge Lin at [gogoko699@gmail.com](mailto:gogoko699@gmail.com).

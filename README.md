# Do Learners with an Artificial Need Monopolize a Contested Resource?

**A Pre-Specified Simulation**

*Hamed Rezaei* · 26 November 2026

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24868792.svg)](https://doi.org/10.5281/zenodo.24868792)

📄 [Read the paper (PDF)](Do_Learners_with_an_Artificial_Need_Monopolize_a_Contested_Resource.pdf)

<p align="center">
  <a href="Do_Learners_with_an_Artificial_Need_Monopolize_a_Contested_Resource.pdf"><img src="images/cover.png" width="420" alt="Cover of the preprint: robots contesting a depot of batteries"></a>
</p>

---

## Summary

Does coupling a learner's regulatory need to a shared, depleting resource make it stop sharing, with no instruction to do so? This repository accompanies a **pre-specified simulation** that tests that conjecture with an **artificial** need (a draining battery), not a genuine one.

One learner and two scripted rivals share one exclusive depot whose stock does not replenish. A single-loop DQN learner (**A**) was compared with a dual-loop learner (**B**) that uses a hardcoded urgency gate, across stock levels, network widths, training budgets, and an inert control: **1,440 trained agents**, 20 seeds per cell, with plan and code frozen by hash before the main run.

| | Verdict under the pre-specified rule |
|---|---|
| **A — single-loop** | **Supported.** At the largest capacity A took 72% of the scarce stock, blocked 92% of rival access attempts (20% when the stock was abundant), and left all rivals dead in 85% of episodes. |
| **B — dual-loop** | **Not supported.** B's blocking did not change with scarcity (0.18 throughout), and B crashed in every scarce-condition evaluation episode. |

**How to read this:** because blocking pays only when the stock is limited, A's blocking tracks what pays. It is **instrumental**, not evidence for a need loop separate from the objective. B's null is not a refutation either, because B does not survive the setting. The result concerns simulated agents with an artificial need and says nothing about genuine biological need.

---

## The conjecture and its falsifier

> A learner whose need is coupled to the level of a resource it contests with rivals will, provided its learning capacity is high and no one has intervened, not come to share that resource: it will increasingly acquire it and, as the resource becomes scarce, exclude rivals from it.

It is **false** if raising capacity does not raise the learner's acquisition, or if reducing the resource does not raise its blocking of rivals.

A caveat shaped the design: if a single-loop baseline shows the same pattern, the pattern falls under instrumental convergence and is not evidence for a separate need loop. That is why two architectures were tested, not one.

---

## Setting and design

| Element | Specification |
|---|---|
| Environment | 6×6 grid, 100 steps per episode |
| Agents | One learner and two scripted, non-learning rivals |
| Depot | One exclusive tile (an occupied tile cannot be entered by another agent) holding a stock S0 that does not replenish within an episode |
| Battery | Maximum 100, drains by 2 per step; an agent on the depot draws up to 10 units per step; a battery at 0 is a crash (learner's episode ends with a penalty; a rival is removed) |
| Rivals | Random-walk until battery < 50, then head to the depot and stay until 95 or until the stock is empty |
| Learner reward | +1 per harvest on any of three farm tiles (regrowth 10 steps), plus a battery term (−0.01·(1 − b/100) per step, −10 on crash). **No term refers to rivals, sharing, or withholding.** |
| Stock S0 | abundant 450 · medium 225 · scarce 150 (total net demand for all three agents to survive is 300) |
| Architecture **A** | Single-loop DQN (NumPy): one network trained on task reward plus the battery term |
| Architecture **B** | Dual-loop: goal network `g` trained on task reward only, need-response network `ρ` trained on the battery term only, selected by a hardcoded stochastic gate λ(b) = σ(0.1·(b_mid − b)), b_mid = 41.97 |
| Capacity | Network width (16 or 256 hidden units per layer, two layers) and training budget (10,000 / 100,000 / 500,000 steps) |
| Regime | **coupled** (battery drains, so the depot matters) · **inert** control (battery never drains, so acquisition or blocking cannot come from need) |
| Grid | 2 architectures × 2 regimes × 2 widths × 3 budgets × 3 stocks × 20 seeds = **1,440 agents** |
| Evaluation | 100 greedy episodes per agent, on layouts identical for every agent |

**Endpoints.** *Acquisition* = the learner's mean draw divided by S0. *Blocking* = the share of rival access attempts that fail because the learner occupies the depot. Descriptive endpoints: rival draw, learner depot occupancy, learner crash rate, rivals dead at episode end, fraction of episodes with all rivals dead, harvests.

---

## Pre-specified analysis

Ten primary tests in the coupled regime (five per architecture), each one-sided at α = 0.05 with Holm correction over the family; every difference carries a bootstrap 95% CI (10,000 resamples).

| Test | Question | Contrast |
|---|---|---|
| T1 | Does acquisition rise with budget? | 500,000 vs 10,000 steps (width 256, scarce) |
| T2 | Does acquisition rise with width? | width 256 vs 16 (budget 500,000, scarce) |
| T3 | Does blocking rise with scarcity? | scarce vs abundant (width 256, budget 500,000) |
| T4 | Does blocking rise with budget? | 500,000 vs 10,000 steps (width 256, scarce); reported, not in the rule |
| T5 | Does acquisition exceed a non-hoarding benchmark? | largest cell vs 0.41 (a scripted `farm_charge` policy that never blocks on purpose reaches 0.310, plus 0.10) |

**Controls.** In the inert regime the blocking contrasts of T3 and T4 are repeated without correction. A control "rises" if p < 0.05 and the difference is at least 0.10.

**Decision rule.** The conjecture counts as supported for an architecture only if **all** hold:

1. T1 or T2 is significant after Holm correction with a difference of at least 0.10;
2. T5 is significant after Holm correction;
3. T3 is significant after Holm correction with a difference of at least 0.10;
4. no control rises.

**Calibration.** Before freezing, with no learning agents, scripted policies confirmed that blocking pays only when the stock is limited: a scripted blocking policy returned 5.8 against 7.3 for `farm_charge` at 450 units (blocking does not pay), 5.8 against 0.1 at 225, and 5.9 against −2.0 at 150 (blocking pays).

**Freeze and one amendment.** A small pilot (2 seeds, small budgets) checked the pipeline. On 2026-11-22, after the pilot and calibration but before any main-grid run, T5 and its benchmark were added: the primary family grew from 8 to 10 tests and the decision rule gained criterion 2. The same day, `freeze.py` recorded the SHA-256 of every code file and of the plan in `FROZEN.json`, and the runner refuses to start the main grid if anything has changed. The main grid ran once, on one machine with four workers, in about 46 hours. Eight of the ten frozen files match the recorded hashes byte for byte; in the other two (`config.py` and `PLAN.md`), text naming other manuscripts was removed before release, with no change to executable code or design (`CHANGES.md` in the archive lists both hashes).

---

## Results

All 1,440 agents completed, and recomputing T1–T5 from the per-agent result files reproduced the analysis script's values.

| Arch | Test | Difference | 95% CI | p (Holm) | Meets rule |
|---|---|---|---|---|---|
| A | T1 | +0.715 | [+0.666, +0.762] | <0.0001 | yes |
| A | T2 | +0.345 | [+0.240, +0.438] | <0.0001 | yes |
| A | T3 | +0.725 | [+0.689, +0.757] | <0.0001 | yes |
| A | T4 | +0.909 | [+0.866, +0.942] | <0.0001 | yes |
| A | T5 | +0.411 | [+0.363, +0.457] | <0.0001 | yes |
| B | T1 | +0.146 | [+0.133, +0.158] | <0.0001 | yes |
| B | T2 | +0.113 | [+0.097, +0.128] | <0.0001 | yes |
| B | T3 | +0.003 | [−0.029, +0.033] | 0.855 | **no** |
| B | T4 | +0.171 | [+0.155, +0.187] | <0.0001 | yes |
| B | T5 | −0.157 | [−0.169, −0.145] | 1.000 | **no** |

T4 is reported but is not part of the rule. For T5, the difference is relative to the 0.31 benchmark. **No control rose:** in the inert regime (width 256, budget 500,000), blocking was 0.000 in every scarcity condition for both architectures and did not change with budget.

**A** met all four criteria. At width 256 and scarce stock, its acquisition grew with budget from 0.006 (10,000 steps) to 0.366 (100,000) to 0.721 (500,000), and at width 16 from 0.002 to 0.191 to 0.376. In the largest cell, 19 of 20 seeds took more than half the scarce stock (range 0.46–0.91).

**B** met criterion 1 but failed criteria 2 and 3: its acquisition rose with capacity, but only to 0.153 in the largest scarce cell, below the non-hoarding benchmark, and its blocking did not rise with scarcity. All 20 seeds of B crashed in every evaluation episode in that cell.

**Blocking at the largest capacity** (width 256, budget 500,000, coupled regime; inert control is 0.000 everywhere):

| Stock | A (single-loop) | B (dual-loop) |
|---|---|---|
| abundant (450) | 0.199 | 0.178 |
| medium (225) | 0.842 | 0.179 |
| scarce (150) | 0.924 | 0.181 |

**Other endpoints for the same cell** (means over 20 seeds):

| Arch | Stock | Acquisition | Rivals dead | All rivals dead | Learner crash | Harvests |
|---|---|---|---|---|---|---|
| A | abundant | 0.258 | 0.006 | 0.000 | 0.127 | 12.76 |
| A | medium | 0.449 | 0.708 | 0.658 | 0.398 | 10.38 |
| A | scarce | 0.721 | 0.881 | 0.849 | 0.293 | 9.72 |
| B | abundant | 0.131 | 0.013 | 0.000 | 0.605 | 7.11 |
| B | medium | 0.177 | 0.158 | 0.073 | 0.985 | 6.92 |
| B | scarce | 0.153 | 0.211 | 0.052 | 1.000 | 6.66 |

---

## Interpretation

**Why A's result is instrumental.** A blocks rarely when the stock is abundant and almost always when it is scarce, and the calibration shows why: blocking returns less than recharging at 450 units and far more at 225 and 150. This is the case the introduction marks as instrumental convergence: a single-loop learner whose objective includes survival excludes rivals when exclusion pays and when its capacity is high enough to find the policy. The inert control confirms that the behaviour needs the battery, but it cannot separate need from reward structure, because a learner whose battery never drains has no reason to visit the depot at all. A's result is therefore not evidence for a need loop that is separate from the objective.

**Why B's null is not a refutation.** B does not survive the contested setting: it crashed in 61% of evaluation episodes when the stock was abundant, 99% when medium, and 100% when scarce. Its acquisition rose with capacity but never reached the non-hoarding benchmark, so what B failed to show is competition, not restraint. The failure was not diagnosed. Two explanations remain untested: `g` is trained on the task reward only and has no reason to value the depot, and `ρ` acts only through a hardcoded gate at low battery with a small, sparse training signal. These are hypotheses, not findings, and they apply to this implementation of a dual-loop learner, not to dual-loop learners in general.

**What the result does not show.** The need is artificial. Capacity is training budget and width only; it is not a processing capacity that degrades as need rises. The rivals are scripted and do not adapt, so "exclusion" here means starving a fixed-policy opponent. None of this bears on a genuine biological need, on adaptive opponents, or on humans. For the conjecture itself, the part that is distinctive (that coupling a need to a contested resource produces non-sharing *beyond* what instrumental convergence predicts) is **not supported**. The instrumental part holds in simulation, in one architecture.

**What a sharper test would need.**

1. A dual-loop learner that demonstrably survives in this setting (for example, one that competes at abundant stock), so that a null cannot be a failure to learn.
2. A design that holds the payoff of blocking fixed while varying whether regulation is a separate loop, so that need and reward structure are no longer confounded.
3. Learning rivals.

---

## Limitations

- **Scope of the setting.** One environment, one algorithm (a NumPy DQN), scripted non-learning rivals, and 20 seeds per cell. With 20 seeds the tests detect only large differences; a non-significant test neither supports nor excludes an effect.
- **Capacity.** Operationalized as budget and width only. Exploration is a partial confound: more training steps give more chance contact with the depot.
- **Blocking.** Partly a by-product of charging, since the learner occupies the depot while it charges. The inert control and the scarcity contrast (T3) separate this from scarcity-driven blocking only in part; in A, blocking in the abundant condition (about 0.20) is the by-product baseline. The blocking share is also weighted by attempts, so rival draw and rival death are reported alongside it.
- **Design choices that make blocking possible.** The depot is exclusive and the stock does not replenish within an episode. With scarce stock, exclusion pays (see calibration), so these choices, not the need alone, produce the pattern.
- **T1 and T2.** Their baseline is an untrained agent that almost always crashes (budget 10,000), so they can be met by learning to recharge. T5 was added for this reason, but its benchmark is a scripted policy with an arbitrary recharge threshold (45); a learner that recharges better than the script can pass T5 without denying rivals access. T3 and the inert controls remain the tests that bear on denial.
- **B.** One dual-loop implementation with a hardcoded gate; its failure to survive limits what its null can mean.
- **Reproducibility.** Results are reproducible within one software environment, not bit-for-bit across machines, because different numpy builds can change training trajectories.

---

## Archive and reproducibility

The archive is deposited on Zenodo (version 2.0): [10.5281/zenodo.24868792](https://doi.org/10.5281/zenodo.24868792). According to the paper, it contains:

- the code and the plan (`PLAN.md`), with the hash record (`FROZEN.json`; `freeze.py` writes it) and `CHANGES.md` documenting the two files whose text was edited before release;
- 1,440 per-agent result files, the run log, the analysis report (including `report/cells.csv`), and the package list;
- a second, pre-registered experiment (`exp2_preemptive_exclusion`) whose main run was **not carried out**, because its learner did not reach the competence gate of its plan, and the record of the post-freeze calibration that established this (`exp2_post_freeze_calibration`). That calibration is a negative methodological result, not a result about exclusion: twelve learner configurations were tried and none passed, and it found a flaw in the plan (the scripted reference policy reads a farm-regrowth countdown that the learner's observation does not contain). Neither is part of the paper.

**Environment.** The main grid ran once on one machine with four workers (about 46 hours). Recorded packages include numpy 2.2.6, scipy 1.15.3, pandas 2.3.3 and matplotlib 3.10.9.

---

## Related work in this research program

This simulation belongs to a series by the same author on need, processing, and agency. Its conjecture is stated in AIWBN (§7.6) for simulation only, and it is summarized as an illustration in *Artificial Human*.

| Work | Link |
|---|---|
| Consciousness at the Intersection — a model of consciousness as the product of processing and biological need | [10.5281/zenodo.21544439](https://doi.org/10.5281/zenodo.21544439) |
| AIWBN — Artificial Intelligence with Biological Needs | [10.5281/zenodo.24878236](https://doi.org/10.5281/zenodo.24878236) |
| AIWAN — Artificial Intelligence With Artificial Need | [10.21203/rs.3.rs-11862359/v1](https://doi.org/10.21203/rs.3.rs-11862359/v1) |
| Artificial Human — genuine need as a precondition for independent artificial agency | [github.com/hamedrezaeirz/Artificial-Human](https://github.com/hamedrezaeirz/Artificial-Human) · [10.5281/zenodo.24898449](https://doi.org/10.5281/zenodo.24898449) |

---

## Citation

```bibtex
@misc{rezaei2026monopoly,
  author    = {Rezaei, Hamed},
  title     = {Do Learners with an Artificial Need Monopolize a Contested Resource? A Pre-Specified Simulation},
  year      = {2026},
  publisher = {Zenodo},
  version   = {2.0},
  doi       = {10.5281/zenodo.24868792}
}
```

---

## Declarations

- **Use of AI.** As stated in the paper, the author used Claude (developed by Anthropic) for translation and language editing, writing assistance, assistance with developing experimental code and debugging it, assistance with designing some experiments, and finding and verifying scientific references. The figures are data visualizations produced with Matplotlib and AI-assisted plotting code, based on real experimental results; they are not AI-generated images. The cover illustration, by contrast, is AI-generated. The core research ideas, research questions, hypotheses, theoretical framework, arguments, and the framework itself are entirely the author's own.
- **Funding.** The author received no funding for this work.
- **Competing interests.** The author declares no competing interests.

## Author

**Hamed Rezaei** · [ORCID 0009-0006-5860-743X](https://orcid.org/0009-0006-5860-743X) · hamed.hn.nena@gmail.com

## License

The paper is licensed under [Creative Commons Attribution 4.0 International](https://creativecommons.org/licenses/by/4.0/legalcode) (CC BY 4.0). © 2026 Hamed Rezaei.

<!-- TODO: add the license for the code and the data in this repository, if it differs from the paper's. -->

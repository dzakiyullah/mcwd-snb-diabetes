# E7 — pre-specified revision of MCWD-SNB (written before any E7 run)

Date: 2026-11-26 (before implementation and before any result of the new variants was seen)

## Why a revision
E5/E6 showed: (a) MCWD-SNB > standard dropout where regularization matters, but (b) not > L2, and
(c) not > the shuffled-target control. Theorem 2 predicts (c) when channels are not specialised: the
allocation can differentiate labels only as much as their channel-reliance vectors differ. Group lasso
did not produce enough specialisation. Two variants, derived from the theory, are fixed here.

## Variants (only these two; no further variants will be tried on these benchmarks)
V1  SPEC   — structural specialisation. The hidden layer is split into K channels; channel 0 is shared by
             all labels, channels 1..K-1 are private to label groups (output-weight mask). Labels are grouped
             by training-set prevalence (sorted, contiguous, near-equal groups; one label per channel when
             C <= K-1, extra channels cycled over labels). Rates are set by the same noise-budgeted,
             Fisher-calibrated allocation; group lasso as before.
             Controls: SPEC_SHUF (same architecture, shuffled target), SPEC_U (same architecture, gamma = 0,
             i.e. uniform target).
V2  L2SNB  — MCWD-SNB on top of tuned L2 weight decay (L2 strength tuned jointly).
             Control: L2SNB_SHUF.

## Protocol
Identical to E5 (BRFSS, n = 1,000 / 5,000 / 20,000, 5 disjoint samples, fixed 50,000 test set, 128 units,
15 trials) and E6 (6 Mulan datasets, standard splits, 5 seeds, 128 units, 20 trials). Same seeds, splits and
tuning samples as E5/E6, so the existing A0/A1/L2/SNB results are reused.

## Success criterion (primary metric macro-AUPRC, the tuning objective)
A variant passes if, against BOTH tuned L2 AND its own shuffled control:
  E5: Wilcoxon signed-rank over the 15 samples, one-sided p < 0.05 after Holm over the 2 variants,
      and mean difference > 0;
  E6: wins on at least 5 of 6 datasets and mean difference > 0.
If both pass, the variant with the better average macro-AUPRC rank over E5+E6 is reported as the method.
If neither passes, the paper is submitted in the v5 framing (theory + negative result).
All variants and controls are reported in the paper whatever the outcome.

## Amendment 1 (2026-11-27, ~00:35, before any decision-relevant result)
At the author's request the implementation was moved from TensorFlow/Keras to PyTorch. The TensorFlow E7
run was stopped after the first of six benchmark datasets (emotions); those partial results are kept but are
NOT used for the decision. Because the final paper is produced with the PyTorch code, the whole of E5, E6
and E7 (all 14 methods: A0, A1, L2, CHANNELDROP, A5, NB, GL, SNB, SNB_SHUF, SPEC, SPEC_U, SPEC_SHUF,
L2SNB, L2SNB_SHUF) is re-run with PyTorch under the identical protocol, seeds, splits and tuning budgets.
Variants, controls, primary metric and success criterion are unchanged. The decision is taken on the
PyTorch run. An equivalence check of the port (same tuned hyperparameters, six benchmarks, five seeds)
gave a mean absolute difference in macro-AUPRC of 0.007 against the TensorFlow results.

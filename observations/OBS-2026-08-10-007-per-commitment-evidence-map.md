---
id: OBS-2026-08-10-007
type: observation
slug: per-commitment-evidence-map
created: 2026-08-10
updated: 2026-08-31
status: recorded
confidence: 3
where: [T007]
tags: [evidence-map, commitments, micronscale, rung-1, micronsdataset, predictions, pre-registration, T006-crosslink]
provenance:
  - "conversation 2026-08-10 between @reh3376 and Claude executing T007 next-action 1"
  - "README 'Sharpened substrate-level commitments' and D-2026-04-30-012 Instantiation claim — the commitments and BNN-evidence items mapped here"
  - "OBS-2026-08-10-005 (modality evidence-gap ladder) — the rungs used as the map's columns"
  - "OBS-2026-08-10-006 (fMRI/EEG measurement limits) — constrains what rungs 3-4 may adjudicate"
  - "D-2026-04-28-004 (working agreement) — division of labor governing this artifact: candidate predictions below are derivations offered for @reh3376 confirmation, not Claude-proposed architecture; none is registered until confirmed"
  - "conversation 2026-08-27: @reh3376 confirmed C1, C2, and C5 as written; C3 and C4 not filed. Registered as H-2026-08-27-001/002/003"
---

# Observation: per-commitment evidence map (T006 commitments × T007 rungs)

## What this records

T007 next-action 1: each sharpened substrate-level commitment,
mapped to (a) the neocortical claim it leans on, (b) the rung(s)
of OBS-2026-08-10-005 that can adjudicate that claim, and (c)
where a Rung-1 (MICrONS-class) structural prediction is
derivable *now*. C1, C2, and C5 were confirmed as written by @reh3376 on
2026-08-27 and are registered as H-2026-08-27-001,
H-2026-08-27-002, and H-2026-08-27-003. They were
pre-registered **before** any MICrONS data is queried.
C3 still requires an @reh3376 derivation. C4 still has no
Rung-1 proxy.

## Commitment 1 — prediction-error-driven topology growth

- **Neocortical claim leaned on:** connectivity is
  experience-dependent — wiring reflects input statistics and
  co-activation history, not a fixed genetic blueprint.
- **Rungs:** 1 (structure ↔ prior function), 2 (learning-driven
  change in vivo, animal), asymptote (human, during learning).
- **Rung-1 prediction (confirmed 2026-08-27 as H-2026-08-27-001):**
  functionally co-tuned neurons are preferentially and more
  strongly connected than chance ("like-to-like" connectivity),
  and the effect strengthens with tuning similarity. Note: this
  is partially reported in the MICrONS literature already, which
  makes it a *calibration* prediction — the program's analysis
  pipeline should recover the known result before testing novel
  ones.

## Commitment 2 — hybrid α+β generative modeling, action-conditioned

- **Neocortical claim leaned on:** laminar predictive coding —
  functionally distinct prediction-carrying and error-carrying
  populations with segregated feedforward (to L4) and feedback
  (to L1/L6) projection motifs.
- **Rungs:** 2 (laminar dynamics during behavior), 3 (human
  laminar feedforward/feedback separation, seconds-scale), 4
  (millisecond temporal signatures, coarse space). Rung-3/4 use
  carries the OBS-006 dense-sampling / ICC caveat.
- **Rung-1 prediction (confirmed 2026-08-27 as H-2026-08-27-002):**
  within the volume, excitatory cells separate into
  connectivity-motif classes whose laminar projection targets
  match the predictive-coding segregation (distinct
  ascending-to-L4 vs descending-to-L1/L6 motif populations).
  This is the thinnest-evidence claim in the map — consensus is
  genuinely lacking — which makes it the highest-value test.

## Commitment 3 — reference frames = topologies, emergent from co-activation

- **Neocortical claim leaned on:** column-level functional
  units exist; reference-frame construction (grid/place-cell
  style) operates in neocortex proper, not only in
  hippocampal/entorhinal specializations.
- **Rungs:** 1 (columnar structural modularity), 2 (column
  dynamics during learning), asymptote (human columns during
  continuous learning — the terminal requirement's core case).
- **Rung-1 candidate prediction (requires @reh3376 derivation):**
  the commitment implies *some* recurrent-motif signature of
  discrete functional modularity at column scale — but which
  graph-level statistic (modularity score, motif recurrence,
  bounded-radius recurrent loops) the architecture actually
  predicts must come from the framework itself. Flagged as the
  map's principal open derivation task.

## Commitment 4 — meta-learning as recursion product

- **Neocortical claim leaned on:** none directly — the
  commitment is about the identity of learning and
  meta-learning in the substrate, a claim about dynamics and
  perspective rather than anatomy.
- **Rungs:** no structural (Rung-1) proxy identified; candidate
  adjudication only at dynamics rungs during extended learning,
  plausibly only at the asymptote. Recorded honestly as the
  commitment with the weakest near-term falsification surface.
  If a structural implication exists, deriving it is @reh3376's
  call; absent one, this commitment should not be cited as
  BNN-evidenced.

## Commitment 5 — recursive composability / self-similarity

- **Neocortical claim leaned on:** cortical-column uniformity —
  a canonical microcircuit motif repeats across cortex, with
  the same wiring pattern at each hierarchical level
  (self-similar composition via inter-areal wiring).
- **Rungs:** 1 (motif-statistics homogeneity within the
  volume), with cross-areal generality requiring datasets
  beyond a single-area volume.
- **Rung-1 prediction (confirmed 2026-08-27 as H-2026-08-27-003):**
  laminar connectivity-motif statistics are invariant across
  functional sub-regions of the imaged volume — the canonical-
  microcircuit claim in testable form. A confirmed failure
  (strong motif heterogeneity) would pressure the uniformity
  leg of the Instantiation claim in D-2026-04-30-012.

## Cross-cutting observations

- The Instantiation claim's four BNN-evidence items decompose
  cleanly: column uniformity → commitment 5's test; hierarchical
  bidirectional connections and predictive-coding dynamics →
  commitment 2's test; grid/place-cell reference frames →
  commitment 3's open derivation. The foundational assumption
  is therefore partially Rung-1-testable *today*.
- Three of five commitments have derivable structural
  predictions; one requires a framework-side derivation; one
  has no near-term falsification surface. That distribution is
  itself program-relevant: the evidence pivot can begin without
  waiting for the hardest derivations.
- Pre-registration discipline: confirmed predictions are filed
  as H-artifacts with the test statistic and pass/fail criteria
  stated before MICrONS is queried, so the vault's first
  hypotheses enter with the same falsifiability standard the
  README promises collaborators.

## Follow-on work

1. Done 2026-08-27: C1/C2/C5 confirmed as written and filed as
   H-2026-08-27-001/002/003. C3 not confirmed (still needs
   derivation). C4 not filed (no Rung-1 proxy).
2. Commitment-3 derivation: which graph statistic does the
   framework predict for columnar modularity?
3. Build the Rung-1 analysis harness (MICrONS public data
   access + motif/tuning statistics) only after these
   H-artifacts are on `main`. No MICrONS query in this change.

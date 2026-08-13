---
id: OBS-2026-08-10-006
type: observation
slug: fmri-eeg-measurement-limits
created: 2026-08-10
updated: 2026-08-10
status: recorded
confidence: 4
where: [T007]
tags: [fmri, eeg, bold, measurement-physics, reliability, inverse-problem, rung-3, rung-4, terminal-requirement]
provenance:
  - "conversation 2026-08-10 between @reh3376 and Claude during T007 modality review"
  - "D-2026-08-10-014 (neuroimaging evidence pivot) — the terminal requirement these limits are measured against"
  - "OBS-2026-08-10-005 (modality evidence-gap ladder) — this observation deepens rungs 3 (laminar fMRI) and 4 (MEG/EEG-class) with measurement physics and reliability evidence"
  - "Elliott et al. 2020, Psychological Science ('What is the test-retest reliability of common task-fMRI measures?') — meta-analysis of 90 experiments, mean ICC = .397; HCP and Dunedin a-priori-ROI ICCs .067–.485; structural measures in the same datasets show ICC ~.85–.99"
  - "Spinal cord fMRI test-retest reliability, bioRxiv 2025.09.07.674708 → Human Brain Mapping 2026 (doi 10.1002/hbm.70593) — well-powered (N=30) two-visit study: anatomically valid activation, low test-retest reliability; authors attribute part of the instability to genuine within-individual neurophysiological variability, not measurement error alone"
  - "Individual-specific precision neuroimaging of learning-related plasticity, arXiv 2512.02503 (Dec 2025) — restates poor reliability of task activation and connectivity at conventional trial counts; dense-sampling remedy (~40 min resting data per person for stable connectivity estimates)"
---

# Observation: what fMRI and EEG actually measure, and where each fails the terminal requirement

## Why this is recorded

The terminal requirement (D-2026-08-10-014) is the conjunction
**human ∧ mesoscale ∧ millisecond ∧ during-continuous-learning**.
The two dominant human functional-imaging modalities each satisfy
a different fragment. This observation records the measurement
physics of both — what the signal *is*, not just its resolution —
because the physics, not the engineering maturity, is what bounds
each modality. Any instrument the program eventually specifies
must escape these bounds, not refine them.

## fMRI: what the signal is

fMRI does not measure neurons; it measures blood. The BOLD signal
is a magnetic-susceptibility contrast between oxygenated and
deoxygenated hemoglobin. Neural work triggers neurovascular
coupling, which over-delivers oxygenated blood to the active
patch; local deoxyhemoglobin concentration falls; the MR signal
rises slightly. Consequences:

- **Temporal bound (physiological, not instrumental).** The
  hemodynamic response peaks ~4–6 s after the neural event.
  Faster scanners do not fix this; the vasculature is the
  low-pass filter. Millisecond dynamics are unrecoverable in
  principle from a hemodynamic proxy.
- **Spatial bound.** Voxels of 1.5–3 mm contain on the order of
  10⁶ neurons; the signal is additionally smeared to the scale
  of the supplying vasculature (draining-vein displacement).
  Sub-millimeter laminar work at 7T (ladder rung 3) partially
  mitigates but does not reach column-level mesoscale mapping.
- **Signal identity.** BOLD correlates better with local field
  potentials — synaptic input and local processing — than with
  spiking output. It reports that a region received and
  processed signal, not what it transmitted. For a program whose
  object is *topology and its change*, an input-weighted proxy
  is a category mismatch, not just a resolution shortfall.
- **The images are statistics, not photographs.** Activation
  maps are model-fit contrasts (t-values against an assumed
  hemodynamic response function), typically A-minus-B task
  contrasts. What survives is *where processing differs between
  conditions*, at millimeter scale, whole-brain.

## fMRI: the reliability evidence

- Elliott et al. 2020 (meta-analysis, 90 experiments): mean
  test-retest ICC = .397 for task-fMRI measures — below the .6
  "good" threshold, far below the .8–.9 needed for clinical or
  individual-level use. A-priori ROI reliabilities across 11
  common tasks in HCP/Dunedin: .067–.485.
- The widely repeated claim that "fMRI results are unreliable in
  over 40% of instances" appears to be a garbling of this mean
  ICC ≈ 0.4. An ICC of 0.4 means ~40% of measure variance
  reflects stable individual differences; it is not a 40% error
  rate. The claim is wrong in form but points at a real problem.
- The failure is specific to **individual-differences /
  biomarker use**. Group-level activation maps replicate well,
  and structural measures in the same datasets reach ICC
  .85–.99 — the scanner is not the problem; the construct is.
- 2025–2026 additions continue the pattern: spinal fMRI shows
  anatomically valid but test-retest-unreliable motor activation
  (N=30, two visits), with the authors arguing part of the
  instability is genuine within-individual neurophysiological
  variability; the precision-imaging response is dense sampling
  (4–10× more data per individual) rather than any claim that
  conventional designs suffice.

**Program-relevant reframe:** "the substrate reconfigures across
sessions" is either noise or *the phenomenon*, depending on
whether the instrument can resolve it. fMRI cannot distinguish
these; an instrument meeting the terminal requirement must. This
is a design consideration, not merely a criticism of fMRI.

## EEG: what the signal is

Scalp EEG measures microvolt-scale voltage fluctuations produced
by **summed postsynaptic potentials** — not action potentials,
which are too brief and asynchronous to superpose at the scalp.
Detection depends on geometry: cortical pyramidal neurons are
aligned in parallel, perpendicular to the cortical surface, so
tens of thousands receiving synchronous synaptic input sum into
a detectable dipole. Consequences:

- **Temporal capability.** Millisecond fidelity — event-related
  components with known functional signatures (sensory
  registration ~100 ms, P300 salience, N400 semantic violation,
  error-related negativity <100 ms), oscillatory bands indexing
  brain state. This is the temporal half of the terminal
  requirement, already achieved non-invasively.
- **Spatial bound (mathematical, not instrumental).** Source
  reconstruction from scalp potentials is an ill-posed inverse
  problem: infinitely many source configurations produce any
  given recording. Localization is therefore model-dependent
  and ~centimeter-scale at best. More electrodes narrow but
  cannot close this; the ill-posedness is in the physics of
  volume conduction through skull and scalp.
- **Selection bias.** Only large, synchronous, favorably
  oriented (open-field) populations are visible. Deep sources,
  closed-field geometries, and asynchronous computation —
  plausibly including exactly the fine-grained columnar
  dynamics the program cares about — are invisible regardless
  of amplifier quality.

## Joint implication for the terminal requirement

fMRI delivers *where* (mm, whole-brain, deep structures) at
seconds, filtered through vasculature and weighted toward
synaptic input. EEG delivers *when* (ms) at centimeters,
filtered through volume conduction and weighted toward
synchronous superficial populations. The terminal requirement's
conjunction — mesoscale ∧ millisecond, in humans, during
learning — falls in the region neither can reach, and the
reasons are physical (hemodynamic low-pass; ill-posed inverse
problem), not engineering-maturity gaps. This sharpens
OBS-2026-08-10-005: rungs 3 and 4 are partial by construction,
and the residual gap the ladder exists to characterize is
bounded by these two physics limits from opposite sides.

## Follow-on work this observation implies

- When instrument specification begins, the spec must state
  explicitly how the proposed signal path escapes both bounds:
  a non-hemodynamic contrast mechanism (vs. fMRI's limit) and
  a sensor geometry that avoids the scalp inverse problem
  (vs. EEG's limit) — consistent with the intra-parenchymal
  direction hypothesized in Q-2026-08-10-015
- Any use of rung-3/rung-4 evidence in support of substrate
  commitments should carry the reliability caveat: dense-
  sampling designs only, individual-level claims held to the
  ICC ≥ .8 standard the clinical literature uses

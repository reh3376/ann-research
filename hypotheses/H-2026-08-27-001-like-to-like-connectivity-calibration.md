---
id: H-2026-08-27-001
type: hypothesis
slug: like-to-like-connectivity-calibration
created: 2026-08-27
updated: 2026-08-27
status: untested
confidence: 3
where: [T007]
tags: [T007, rung-1, microns, calibration, like-to-like, commitment-1, pre-registration]
provenance:
  - "OBS-2026-08-10-007 Commitment 1 Rung-1 candidate prediction, confirmed as written by @reh3376 on 2026-08-27"
  - "OBS-2026-08-10-005 Rung 1 (MICrONS-class volumetric EM + co-registered function)"
  - "Ding, Fahey, et al., Nature 2025, DOI 10.1038/s41586-025-08840-3 (the known like-to-like result this prediction calibrates against)"
  - "D-2026-04-28-004 — confirmed derivation from OBS-007, not assistant-proposed architecture"
falsification_criteria: "In the public MICrONS / minnie65 volume, after matching the analysis to the like-to-like operationalization in Ding et al. 2025 (DOI 10.1038/s41586-025-08840-3), connection probability or strength among functionally co-tuned excitatory pairs is not above chance, or does not increase with tuning similarity. Because this is a calibration prediction, a failure first falsifies the analysis pipeline, not the neocortical claim, until any discrepancy with Ding et al. is resolved."
---

# Like-to-like connectivity (Rung-1 calibration)

## Hypothesis

Functionally co-tuned neurons are preferentially and more
strongly connected than chance ("like-to-like" connectivity),
and the effect strengthens with tuning similarity.

## Falsification criteria

In the public MICrONS / minnie65 volume, after matching the
analysis to the like-to-like operationalization in Ding et al.
2025 (DOI 10.1038/s41586-025-08840-3), connection probability
or strength among functionally co-tuned excitatory pairs is
not above chance, or does not increase with tuning similarity.

Because this is a calibration prediction, a failure first
falsifies the analysis pipeline, not the neocortical claim,
until any discrepancy with Ding et al. is resolved.

## Reasoning

OBS-2026-08-10-007 derived this as the Rung-1 structural
prediction of Commitment 1 (prediction-error-driven topology
growth): connectivity is experience-dependent — wiring reflects
input statistics and co-activation history, not a fixed genetic
blueprint. @reh3376 confirmed the candidate as written on
2026-08-27.

This is a calibration prediction, not a novel architectural
discovery. Like-to-like connectivity is already partially
reported in the MICrONS literature (Ding et al. 2025). The
program's analysis pipeline should recover that known result
before testing novel ones. A "supported" result that merely
recovers Ding et al. does not adjudicate a novel architectural
claim.

## Evidence so far

- OBS-2026-08-10-007 — candidate prediction, now confirmed
- OBS-2026-08-10-005 — Rung 1 is the test surface
- Ding, Fahey, et al. 2025 — known like-to-like result in this
  dataset family
- No MICrONS query has been run by this program. Pre-registration
  of this artifact is the point.

## Status notes

Untested. Harness and query remain gated on these H-artifacts
being on `main`. Commitment 3 (graph statistic) and Commitment 4
(no Rung-1 proxy) are not in scope here.

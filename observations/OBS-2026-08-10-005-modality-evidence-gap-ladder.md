---
id: OBS-2026-08-10-005
type: observation
slug: modality-evidence-gap-ladder
created: 2026-08-10
updated: 2026-08-10
status: recorded
confidence: 4
where: [T007]
tags: [neuroimaging, modalities, evidence-ladder, mesoscale, micronscale, de-risking, datasets, instrumentation]
provenance:
  - "conversation 2026-08-10 between @reh3376 and Claude during T007 evidence-pivot capture"
  - "D-2026-08-10-014 (neuroimaging evidence pivot) — states the terminal requirement this ladder approaches incrementally"
  - "Public dataset/instrument lineages: MICrONS (IARPA/Allen/Princeton/Baylor), Allen Brain Observatory + IBL Neuropixels releases, 7T laminar fMRI literature, OPM-MEG literature, functional ultrasound (fUSI) literature, human intracranial (sEEG/ECoG) learning-task literature"
  - "Claude's role per T006 working method: research support and gap-surfacing; the requirement and the pivot are @reh3376's"
---

# Observation: modality evidence-gap ladder toward the terminal measurement requirement

## What this records

The terminal requirement (D-2026-08-10-014) is the conjunction
**human ∧ mesoscale ∧ millisecond ∧ during-continuous-learning**.
No existing modality satisfies it. Each existing modality,
however, satisfies a *subset*, and each subset can adjudicate
*some* of the program's open questions. This observation records
the ladder: what each rung delivers, what it cannot, and which
program questions it can reach.

## The ladder

**Rung 1 — MICrONS-class volumetric EM + co-registered function
(mouse, ex vivo structure / in vivo prior function).**
Delivers: complete synaptic-resolution connectome of ~1 mm³ of
visual cortex with calcium-imaging function from the same
neurons. Cannot deliver: human, live dynamics, learning over
time. Reaches: structural predictions of the topology-growth and
reference-frame commitments — what should the anatomy look like
if the architecture's claims are right? Testable now, at a desk,
against public data.

**Rung 2 — Neuropixels-class high-density electrophysiology
(animal, invasive, in vivo).**
Delivers: thousands of units, laminar resolution, millisecond
timing, during behavior and learning. Cannot deliver: human,
dense areal coverage (probes are sparse in space). Reaches:
column-level dynamics during learning in a living mammal —
the strongest near-term test of the laminar predictive-coding
and column-functional-unit questions.

**Rung 3 — 7T laminar fMRI (human, non-invasive).**
Delivers: sub-millimeter layer separation in humans; can
distinguish middle-layer feedforward from deep/superficial
feedback signal. Cannot deliver: millisecond timing (hemodynamic
integration, seconds-scale). Reaches: human laminar predictive-
coding evidence at slow timescale; whether the animal-derived
laminar story transfers to human cortex.

**Rung 4 — OPM-MEG (human, non-invasive, wearable).**
Delivers: millisecond dynamics in humans during natural learning
behavior. Cannot deliver: mesoscale localization (source
resolution remains ~cm-scale, improving with array density).
Reaches: human millisecond learning dynamics at coarse spatial
grain; temporal signatures the theory predicts, without spatial
confirmation.

**Rung 5 — Human intracranial recordings (sEEG/ECoG in clinical
patients, invasive, opportunistic).**
Delivers: human, millisecond, real neurons/field potentials
during learning tasks. Cannot deliver: coverage (electrode
placement is clinically determined and sparse); healthy-subject
generality. Reaches: the closest existing approach to the full
conjunction — human column-vicinity dynamics during learning —
sampled sparsely. Access is via collaboration with epilepsy-
surgery research programs, not via instrument-building.

**Asymptote — the terminal instrument.**
Whatever closes the residual gap after rungs 1–5: human,
mesoscale, millisecond, dense coverage, during continuous
learning. Candidate instrument class held as strong-prior
hypothesis in Q-2026-08-10-015. The residual gap is not yet
characterized because rungs 1–5 have not yet been climbed.

## The observation, plainly

The program's fundamental questions decompose across the ladder.
Some (structural predictions) are answerable today with public
data and analysis. Some (laminar dynamics during learning)
require animal electrophysiology already being done at scale by
others. Only the residue — whatever survives rungs 1–5
unanswered — justifies terminal-instrument work. Climbing the
ladder is therefore both the fastest route to evidence and the
only honest way to specify the instrument.

## Follow-on work this observation implies

- Enumerate the program's substrate commitments against the
  rungs: which commitment is adjudicated at which rung
  (candidate next artifact: a per-commitment evidence map)
- Rung 1 is actionable immediately: derive the architecture's
  structural predictions and test against MICrONS public data
- Rungs 2/3/5 are collaboration surfaces, not build targets:
  identify labs working at laminar/mesoscale resolution and the
  introduction paths to them

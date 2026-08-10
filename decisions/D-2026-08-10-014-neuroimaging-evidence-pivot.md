---
id: D-2026-08-10-014
type: decision
slug: neuroimaging-evidence-pivot
created: 2026-08-10
updated: 2026-08-10
status: committed
confidence: 4
where: [T007]
tags: [evidence, neuroimaging, neocortex, mesoscale, measurement-requirement, pivot, phase-a, incremental-method]
provenance:
  - "conversation 2026-08-10 between @reh3376 and Claude during meeting preparation for a translational-neuroscience contact"
  - "@reh3376's stall statement (verbatim): 'My research into ANNs based on neocortical BNNs is stalled due to a lack of hard evidence to support further findings. My pivot to neuro imaging, specifically the mammalian neocortex is necessary to answer fundamental questions that currently lack consensus in the neuroscience community.'"
  - "@reh3376's requirement statement (verbatim): 'I will require human, mesoscale, milliseconds spatiotemporal resolution to watch a neocortical substrate and its topology, including column-level dynamics during continuous learning in a living person to truly build the ANNs I seek to create. The process is not completely non-invasive.'"
  - "@reh3376's method statement (verbatim): 'I will use existing tools and AI to assist and as those tools as the AI tools improve I will use them, if they don't exist I will build them. This will be a slow incremental process, but permanent failure is not an option. Failures are merely setbacks and opportunities to learn and reassess.'"
  - "D-2026-04-30-012 (foundational assumption) — the BNN-as-evidence claim this pivot exists to feed with hard evidence"
  - "OBS-2026-08-10-005 (modality evidence-gap ladder) — the incremental instrument path this decision commits to"
  - "Q-2026-08-10-015 (nanite BBB instrumentation necessity) — the terminal-instrument hypothesis this decision explicitly does NOT commit to"
---

# Decision: pivot to neocortical neuroimaging as the program's evidence pipeline

## Decision

The program's architectural work is **stalled on evidence**. The
substrate-level commitments (topology growth, reference-frame
construction, recursive composability) lean on claims about
neocortical organization — cortical-column functional unity,
laminar predictive-coding populations, reference frames in
neocortex proper — that currently lack consensus in the
neuroscience community. Further sharpening without hard evidence
risks building theory on contested foundations.

The program therefore commits to a **neuroimaging evidence
pivot**: acquiring, and where necessary producing, direct
measurement of the mammalian neocortex sufficient to support,
refine, or falsify the program's substrate commitments.

## The terminal measurement requirement

The evidence the architecture ultimately requires is:

> **Human. Mesoscale. Millisecond.** Observation of a neocortical
> substrate and its topology — including column-level dynamics —
> during continuous learning, in a living person.

Properties of the requirement as stated:

- **Human** — the framework's evidence base is the human BNN;
  animal models inform but cannot close the loop
- **Mesoscale** — column-level (order 10²–10³ µm), between
  single-unit microscale and voxel-level macroscale
- **Millisecond** — fast enough to resolve predictive dynamics,
  not integrated seconds-scale hemodynamics
- **During continuous learning** — the phenomenon of interest is
  topology change under learning, not resting structure
- **Not completely non-invasive** — the requirement is accepted
  to exceed what fully non-invasive modalities can deliver

No existing modality satisfies the conjunction. The requirement
is held as the **asymptote** of an incremental instrument path
(OBS-2026-08-10-005), not as a near-term build target.

## Method commitment

The pivot proceeds under an explicit incremental method:

1. Use existing tools (public datasets, current modalities) and
   AI assistance first
2. Adopt improved AI and instrumentation tools as they mature
3. Build tools that do not exist, only where a rung of the
   evidence ladder proves the gap is real
4. Treat failures as setbacks and learning opportunities;
   permanent failure of the program is not an option, but
   individual commitments remain falsifiable per vault discipline

## Alternatives considered and rejected

- **Continue sharpening on published literature alone** —
  rejected: the load-bearing questions (column function, laminar
  predictive coding, cortical reference frames) are exactly where
  the literature lacks consensus; more reading cannot resolve them
- **Commit directly to building the terminal instrument** —
  rejected: the full-spec instrument depends on capabilities
  (see Q-2026-08-10-015) that are decades-scale and cannot be
  scheduled; a program whose evidence pipeline begins at the far
  end of the instrument path has no near-term falsification path,
  which violates the vault's own epistemic discipline
- **Restrict to animal-model evidence permanently** — rejected as
  a terminal position (human evidence is required by the
  foundational assumption), accepted as intermediate rungs

## Consequences

- Opens thread **T007-neuroimaging-evidence** as the organizing
  thread for this line of work
- The program's collaboration surface expands to include
  neuroscience, neuroimaging, and clinical-research contacts;
  outreach and meetings in this domain are provenance for T007
  artifacts
- Phase A remains the current phase: the pivot feeds Phase A
  sharpening with evidence; it does not start Phase C

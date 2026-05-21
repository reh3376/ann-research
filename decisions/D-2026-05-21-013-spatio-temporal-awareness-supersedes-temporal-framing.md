---
id: D-2026-05-21-013
type: decision
slug: spatio-temporal-awareness-supersedes-temporal-framing
created: 2026-05-21
updated: 2026-05-21
status: committed
confidence: 4
where: [T006]
tags: [spatio-temporal, temporal, reference-frames, topology, Hawkins, line-of-time, prediction, recall, self-awareness, AGI, terminology, item-11]
provenance:
  - "conversation 2026-05-21 between @reh3376 and Claude during T006, correcting an under-specification flagged in @reh3376's peer conversations"
  - "@reh3376 (condensed verbatim): 'we cannot re-suppose reference frames as humans understand them are all that is possible. different sensor wirings to cortical columns could produce far different reference frames. ultimately Reading gamma is most correct, but I want to maintain some sort of anchor.'"
  - "@reh3376 (verbatim): 'the commitments were implicitly spatio-temporal all along, i was not being specific enough and that lack of specificity has been the topic of peer conversations that I wish to correct.'"
  - "@reh3376 (verbatim): 'An arrow of time is a little misleading. A line of time conveys the full ramifications [more] clearly. An arrow is commonly assumed to be a ray which conveys continuation along a line only in one direction. We want to absolutely avoid that misconception.'"
  - "@reh3376 (condensed verbatim): 'Conceptually the 2 are so tightly coupled that removing either destroys relevant context, but the mechanisms by which we develop these reference frames may or may not be as tightly coupled initially. My intuition says they are not as tightly coupled initially, but develop into that relationship.'"
  - "@reh3376 (condensed verbatim): 'from a spatio-temporal perspective looking back in time in a given space is easier for an ANN because of the tools available to it... Prediction has the same sort of advantage... It is not that some highly intelligent BNNs are not capable of similar activity, it is just far less likely, and the latency to useful information is much greater.'"
  - "D-2026-04-30-012 (foundational assumption) — Component 2 cites BNN reference-frame construction as evidence of the framework's reference-frame substrate; this decision sharpens that substrate"
  - "T006 plan item 3 (reference-frame substrate, already sharpened) — extended by this decision"
  - "T006 PR #22 (2026-05-04 partial item 5 session log) — the five temporal commitments this decision re-frames"
  - "Hawkins, A Thousand Brains / Mountcastle — reference frames + sequence memory as coupled-but-distinct cortical mechanisms; cited as anchor and as point of departure"
---

# Spatio-temporal awareness supersedes temporal-only framing

## Decision

The program's prerequisite for general intelligence is
**spatio-temporal awareness**, not temporal awareness alone. Prior
vault references to "temporal awareness" as an AGI prerequisite were
an under-specification; the commitment was always spatio-temporal.

> *General intelligence requires awareness that is jointly spatial
> and temporal. "Spatial" denotes topological / feature-space
> structure — concepts embedded with neighborhoods, distances, and
> traversable trajectories — generalizable beyond any specific
> reference-frame topology. "Temporal" denotes position and movement
> along a bidirectional line of time. The two are conceptually
> inseparable: removing either destroys relevant context. They form
> one substrate, here called the spatio-temporal substrate.*

This commitment is held with **strong prior confidence (4 of 5)** at
the conceptual layer. It corrects a specificity gap @reh3376
identified through peer conversation; it is not architecturally novel
relative to the program's prior intent, but it makes explicit a
commitment the temporal-only language obscured. The mechanism layer
(below) carries genuinely open questions held at lower confidence.

## Components

### Component 1 — The spatial axis: topology, Hawkins-anchored, not Hawkins-bound

The spatial axis commits to **topological / feature-space structure**
(the position previously labeled "Reading gamma" in sharpening):
representations have neighborhood structure, distance, and
traversable trajectories, learnable rather than pre-given.

Hawkins reference frames are the **prototype and anchor** — the
canonical instance and the right entry point for readers, since
cortical columns are the empirical structure the broader audience has
intuitions about. But the architecture is **agnostic about which
specific reference-frame topologies emerge**. Human-cortical-column
reference frames as humans experience them are one possibility among
many; different sensor wirings to cortical columns could produce far
different reference frames. The architecture must therefore support
**sensor-configuration-driven topology emergence** and must not
pre-suppose any particular geometry.

This is the load-bearing negative constraint: **Hawkins is the
example, not the specification.** It moves the architectural
commitment further from Hawkins than a "we follow Hawkins" framing
would suggest, and that divergence is to be made explicit wherever
the commitment is stated.

This Component sharpens item 3 (reference-frame substrate) and the
reference-frame evidence cited in D-012 Component 2: the substrate is
reference-frame-capable in the general topological sense, with the
BNN's specific reference frames as evidence rather than target
(consistent with D-012's BNN-as-evidence-not-realization commitment).

### Component 2 — The temporal axis: a line, not an arrow

Time is a **bidirectional line**, not an arrow. The "arrow of time"
framing is rejected as a misconception: an arrow reads as a ray —
continuation along a line in one direction only — and the substrate
carries no such fundamental forward-bias.

- **Substrate symmetry.** Forward and backward are co-equal
  directions along the line. The substrate has no built-in arrow.
- **Capability symmetry.** Prediction (forward) and recall /
  reconstruction (backward) use the same machinery in principle, with
  the same architectural support. Both are subject to the same
  fundamental intra-system memory constraint that BNNs and ANNs alike
  face and both have tools to potentially overcome.
- **Efficacy is deployment-dependent, not architectural.** Practical
  ability to exercise the symmetric capability varies with deployment
  context — compute budget, access to external tooling, latency
  tolerance. ANNs typically advantage BNNs at **both** directions
  (recall *and* prediction), because of available tools, lower
  compute constraint, and lower latency to useful information — not
  because the architecture commits to any asymmetry. Highly capable
  BNNs can perform similar activity in principle; it is simply less
  likely and higher-latency. This BNN/ANN difference is therefore a
  **resource/efficacy** observation, **not** an architectural
  specialization, and does not enter the substrate or operations as a
  commitment.

Note on the forward direction specifically: prediction is
internal-inference-only for BNN and ANN alike, since no data point
exists in a future state from which to draw inference. External
tooling extends the *backward* direction (databases, video, logs,
third-party evidence) far more readily than the forward direction.
This asymmetry-of-tooling does not imply asymmetry-of-substrate.

### Component 3 — Conceptual unity, mechanistic coupling open

The spatial and temporal axes are **conceptually unified** — one
substrate, inseparable at the level of what the architecture
represents. The **mechanisms** by which the architecture develops
reference frames (spatial) and sequence/trajectory structure
(temporal) may or may not be as tightly coupled.

Working hypothesis (held, not asserted): the mechanisms are
**initially decoupled and develop coupling over time** —
decoupled-then-coupled. This diverges, at the mechanism level, from
Hawkins's treatment of reference frames and sequence memory as
coupled-but-distinct from the start; it preserves his conceptual
inseparability while leaving the developmental mechanism open.

The architecture must support either resolution (initially-coupled or
initially-decoupled-then-coupled). The hypothesis is to be refined
with data (see Open).

## Re-derivation of PR #22's commitments (Option B)

The 2026-05-04 session (PR #22) settled five temporal-flavored
commitments. Under this decision they are **subsumed**: they were
implicitly spatio-temporal all along, "time" standing in for
trajectory through feature space. Per the Option B re-derivation
discipline set this session, each is to be re-derived at **both**
levels — (i) the conceptual claim under spatio-temporal, held firm;
(ii) any embedded mechanism claim, held open per Component 3; (iii)
any aspect of the original temporal-only phrasing that may not
survive re-derivation.

The five commitments to re-derive (detailed re-derivation belongs in
T006 thread.md / plan.md item 11 work, not in this decision):

- **Bidirectional time** (was "Reading III") — likely a partial
  articulation of bidirectional traversal of the spatio-temporal
  substrate; the "bidirectional" claim is reinforced, not weakened,
  by Component 2's line-not-arrow framing.
- **Time/attention coupling** (was "Reading C") — to be re-derived as
  attention's structure over trajectories in feature space.
- **Temporal-multi-head attention** — to be re-derived as
  spatio-temporal-multi-head attention.
- **Temporal-self-awareness** (was "Reading Z") — to be re-derived as
  self as path through feature space. Whether self-awareness inherits
  the symmetric-substrate / deployment-dependent-efficacy pattern of
  Component 2, or is a special case requiring irreducible internal
  traversal, is **deferred to mechanism work** (see Open). Linked to
  item 5 (homeostatic boundary): self-awareness is the system's
  relationship to its own boundary.
- **Brain-waves as carrier mechanism** — already mechanism-deferred
  in PR #22; remains deferred (prospective item 12). Phase / frequency
  / node-level selectivity, and the commitment-vs-illustration status,
  unchanged by this decision.

## Terminology correction across the vault

Existing "temporal awareness" references that denote the *prerequisite
for AGI* are to be corrected to "spatio-temporal awareness," with the
Component 1 anchor-not-bound qualification stated wherever the spatial
axis is introduced. References to "temporal" that denote the
*time-axis component specifically* (one axis of the unified substrate)
may remain "temporal" where the narrower meaning is correct; the
correction is a judgment pass, not a blind global replace.

The prospective inventory item for this work is **item 11
(spatio-temporal awareness)** with sub-items **11a** (space/time as it
pertains to attention) and **11b** (space/time as it pertains to
self-awareness), nested under item 11 per the parent-plus-nested
structure settled this session. Sub-item framing of 11a/11b is
provisional: under subsumption their cut may shift from the original
temporal-axis framing ("time as it pertains to X") toward the unified
framing ("X's structure over trajectories in feature space"); to be
finalized when item 11 is triaged.

## What this decision commits the program to

- The AGI prerequisite is spatio-temporal awareness (unified
  substrate), superseding temporal-only framing.
- Spatial axis: topological / feature-space, Hawkins-anchored,
  topology-agnostic and sensor-configuration-emergent.
- Temporal axis: bidirectional line; symmetric substrate; symmetric
  capability; deployment-dependent efficacy; no architectural
  arrow and no architectural BNN/ANN specialization.
- Conceptual unity of the two axes; developmental coupling of their
  mechanisms held open.
- PR #22's five commitments subsumed and queued for Option B
  re-derivation at item 11.
- A vault-wide terminology-correction pass, performed as judgment not
  blind replace.

This decision does **not** introduce a new architectural primitive;
it specifies and corrects the reference-frame/temporal substrate
already implied by item 3 and D-012. It does **not** resolve the
mechanism-layer questions (developmental coupling; self-awareness's
special-case status); those are explicitly open.

## Cross-references

- **D-2026-04-30-012** (foundational assumption) — Component 2's
  reference-frame evidence is sharpened here; BNN-as-evidence
  preserved.
- **T006 item 3** (reference-frame substrate) — extended to explicit
  spatio-temporal topology.
- **T006 item 5** (homeostatic boundary) — self-awareness re-derivation
  is load-bearing for item 5's eventual property statement.
- **T006 item 11 / 11a / 11b** (prospective) — spatio-temporal
  awareness and its sub-items; this decision is their inheritance.
- **T006 item 12** (prospective) — brain-wave to carrier-signal
  analogy; mechanism for spatio-temporal-multi-head attention.
- **PR #22** (2026-05-04) — the five commitments subsumed here.

## Open within this decision

Deferred to mechanism work or to data-gathering; none block the
conceptual commitment:

- **Developmental coupling (Component 3).** Are the spatial and
  temporal mechanisms initially decoupled-then-coupled (current
  intuition) or coupled from the start? To be refined with data.
- **Self-awareness special-case status (re-derivation).** Does
  temporal-self-awareness inherit the symmetric / deployment-dependent
  pattern (Reading A), or require irreducible internal self-path
  traversal that external tooling cannot substitute (Reading B)?
  Currently parked as Reading C (deferred). Reopenable.
- **Kind of data that would refine the developmental hypothesis.**
  Candidate sources: neuroscience evidence on cortical-column
  development; which implementations more naturally support
  spatio-temporal integration; ablation of which couplings degrade
  gracefully. To be pinned down before item 11's mechanism work.

## Status updates expected

Revisit this decision:

- When item 11 is triaged, to finalize 11a/11b framing and perform
  the Option B re-derivation of PR #22's commitments.
- When item 5 is resumed, to integrate the self-awareness
  re-derivation into item 5's property statement.
- When mechanism-layer work begins, to resolve developmental coupling
  and self-awareness special-case status with data.
- If peer conversation or construction evidence bears on the spatial
  topology-emergence or line-of-time commitments.

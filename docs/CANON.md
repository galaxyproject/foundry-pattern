# Authoring canon — The Foundry Pattern site

This is the shared terminology, claims, and tone contract for every document on this
site. It exists so independently-drafted pages stay consistent. Read it before writing
or editing any content page. It is an internal authoring doc, not a reader-facing page.

## What this site is

An **abstract** site that explains *the Foundry Pattern* — the design pattern behind three
concrete projects: the Galaxy Workflow Foundry, the Statistical Genomics Foundry, and the
TDA Bioinformatics Foundry. Its core specification is deliberately domain-free. The
reader-facing **Foundries for Bioinformatics** page is the one applied domain profile: it shows
how the stable pattern composes with scientific sources, executable environments, packaging,
citation evidence, and domain checks without promoting those choices into universal substrate.
The concrete projects are
"instances"; this site is the pattern they share. The pattern first earned its abstraction
at the original N=2 **diff**. The TDA Bioinformatics Foundry is the active falsification and hardening
exercise: what survives all three is the **substrate**, while each domain's additions are its
**extension**. The pattern is a substrate to extend, not a cookie cutter — meant to be
*applied and extended* per domain, never stamped out.

Three products under one roof:
- **The Pattern** — the timeless, descriptive spec (what a Foundry *is*).
- **The Case** — the argument (why skills should be a *packaging* format, not a *source*
  format). Front door: the flagship essay "Skills: Package, Not Source."
- **The Blog / Lab** — evidence, experiments, and anything *dated* (so the *spec* never
  carries a date). Exception by design: Comparisons (in The Case) carries a dated Part B —
  a periodically-refreshed landscape snapshot. Dating the *argument's* landscape reading is
  honest; it does not date the Pattern spec, which is a separate product.

## Naming (use exactly these)

- **The Foundry Pattern** — the pattern this site documents. Capitalized.
- **A Foundry** / **an instance** — a concrete project applying the pattern. The current
  instances are **the Galaxy Workflow Foundry**, **the Statistical Genomics Foundry**, and
  **the TDA Bioinformatics Foundry**. In reader-facing
  lists, put TDA before Statistical Genomics: TDA is the active rigorous reference build, and
  shared improvements now flow back from it into SGF.
- Avoid "Foundry" bare when you mean the pattern; say "the Foundry Pattern."

## The substrate (invariant — identical across instances)

A **Knowledge Base (KB)** of deep domain knowledge whose *structure* makes it executable,
compiled into frozen skill artifacts:

- **Knowledge Base (KB)** — an inspectable, human-readable source-of-truth. Authored to
  be *read and learned by a human*, not merely stored for an agent to retrieve.
- **Mold** — the unit of the KB: an abstract, typed *reference manifest* describing one
  action. It declares the references it depends on (other KB pages, schemas, CLI manual
  pages, prompts, examples). Molds are abstract source artifacts, independent of any
  agent runtime.
- **Cast** — the deterministic compilation step
  that turns a Mold into a target-specific **skill artifact**. Casting is the
  *integration boundary*: artifacts are scoped, isolated, frozen, with no links back.
- **Provenance** — a record (`_provenance.json`) emitted beside every cast artifact:
  which Mold revision, which target, which references resolved, which checks ran.
  The durable, universal non-commodity asset — present in every instance.
- **Target** — the format a cast produces (e.g. an Anthropic Agent Skill, a generic
  skill, a baked-in bundle). The KB stays the source of truth; the target is one output.

`SKILL.md` (or any skill file) is therefore a **compile target**, never the authoring
surface. The KB is the source; the skill is the package.

## The extension surface (per-domain — NOT universal vocabulary)

Applying the pattern means bringing deep domain knowledge and **extending** the substrate
with what the domain needs: its grounding corpus, target format(s), any composition layer,
and the external check its notion of "correct" admits. These are extensions, not required
slots — another Foundry will need its own. **Do not hoist instance terms into general
pattern vocabulary.** In particular:

- **Pipelines belong to the Galaxy Workflow Foundry.** An ordered sequence of Molds for an
  inherently sequential task (workflow construction). A composition extension; Statistical Genomics
  (Mold-primary) needs none. Not part of the substrate.
- **"The gate" belongs to the Statistical Genomics Foundry.** It is that instance's name
  for its external check.
- **The frontier → hardening → delivery arc belongs to the TDA Bioinformatics Foundry.** It
  connects research to reproducible software and eventual Galaxy delivery; it is not a universal
  Foundry lifecycle.

The **Foundries for Bioinformatics** domain profile may be concrete while remaining timeless.
Its boundaries are load-bearing:

- biopixi grades packaging portability, never scientific correctness.
- Citation auditing checks that an identifier names the described work, never that the work
  supports the surrounding claim.
- Pixi/conda environments make computation rerunnable and transferable; they do not replace the
  domain's external check.
- Kinds and metadata are examples derived from the bioinformatics corpus. Share their contract
  machinery, not one instance's taxonomy.

**The external check** is the role every mature instance must fill (honoring "deterministic tools do
deterministic work" / don't let the model grade itself), but *what it is* differs completely
by domain and there is no universal "gate":

- **Galaxy Workflow Foundry — "the rails."** `gxwf` parses and validates gxformat2 and tool
  steps. Failure modes (hallucinated tool IDs, dropped `+galaxyN` revisions, bad
  `tool_state`) are caught *mechanically*, not by prose caveats. A parser you call.
- **Statistical Genomics Foundry — "the gate" / an empirical referee ("doing never
  self-certifies").** No CLI can decide "is this statistical method valid," so the check is
  *authored knowledge cast into a skill*. Its current casts primarily *critique* known
  invalidity patterns. The stronger `analyze → referee → revise` form also *calibrates* by
  constructing and running an empirical check—permutation under the null,
  simulation-under-truth, or another field-appropriate test. State clearly that critique ships
  today while that calibration strength remains the target.
- **TDA Bioinformatics Foundry — evolving.** Reproducible environments and evidence-bearing
  replication are its current teeth while its domain correctness check is still being derived.
  Say that plainly; do not relabel its extensive build validation as a scientific verdict.

Write neutrally about "the domain's external check" at the pattern level; use "the rails"
and "the gate"/"referee" only on or about the instance that coined them.

## The argument (The Case) — claims we make

Thesis: **skills are a packaging/distribution format, not a source/authoring format.**

The dominant pattern ("agent skills for X") treats `SKILL.md` as the authoring surface —
a human (often with an LLM) writes the skill, and the skill *is* the source of record.
The Foundry Pattern inverts this: the skill is a compile target cast from a curated KB,
with provenance back to the source revision.

Skills-as-source has two compounding costs:
1. **No traceability.** You cannot tell, from a skill, which claims/citations/thresholds
   are real-and-verified vs. plausibly-confabulated. Humans can't scrutinize or correct
   against a source; agents can't reason about what knowledge exists.
2. **Depreciating moat + a training-data feedback loop.** For canonical content, a frontier
   model regenerates equal-or-better material on demand, so a static restatement adds
   little — and that margin shrinks as models improve. Worse: a corpus of unverified,
   model-generated restatements becomes training data — model output fed back as ground
   truth, with no provenance to catch errors. A degenerative loop for the scientific
   record *and* for future training corpora.

The two **non-commodity assets** that answer both costs:
- **Provenance** *(the universal asset)* — which specific claim is real and where it came
  from; rides with every cast in every domain.
- **An enforced check** *(realized per domain)* — an external verdict, not an optional
  caveat. Knowing ≠ gating: a model may *mention* a caveat, but only an enforced check makes
  doing *not terminate* until it clears. The most sharply non-commodity version is the one a
  domain must *construct* — marquee example: the stat-gen referee.

Restating canonical knowledge is a commodity. *Traceable, check-backed* knowledge is not.

Compile-time framing: the field defaults to *attach KB, retrieve at runtime*. The Foundry
Pattern bets on **compile-time grounding with provenance** — a deterministic pipeline
casts selected KB slices into target artifacts, provenance is recorded, drift becomes
mechanically detectable. Runtime fetch augments, never replaces, compiled grounding.

## The Case's five planks (page order)

The Case develops its five-plank argument, then locates it in the field through Comparisons. The
planks build: **1 the inversion** (skills-as-source is the wrong choice) → **2 the two
assets** (what survives instead: provenance + the enforced check) → **3 the human surface**
→ **4 the domain-shaped boundary** → **5 the outside witness**. Planks 1–2 are the thesis
above; 3–5 add these claims and carry their own tone rules.

**Plank 3 — the human surface ("The Explainer Is the Source").** Defends the KB's *"read
and learned by a human"* clause, which the substrate only ever asserted. The clause needs an
argument because it is *strippable*: strip the human surface and provenance still records,
the check still gates (Biomni is a real machine-facing instance with no human surface). The
defense rests on exactly two legs — do not add a third:

- **Flatness.** A cast artifact is scoped/isolated/frozen by construction ("the wiki-links
  that make the KB navigable are resolved away or stripped"). Flattening *is* what packaging
  is, so any structure understanding needs can only live at a source layer. The inversion is
  what makes a structured surface possible at all.
- **Expert task-fit.** Structure/signaling genuinely aid comprehension (Mayer: spatial
  contiguity, signaling — *clarity, never ornament*); a linked KB fits how an expert
  *works* (repeated search/manipulation), not how a student *learns*.

The plank explicitly **does not claim the KB teaches.** Two tempting supports were researched
against primary sources and **refuted — never re-add them**: *"navigation/hyperlinking aids
understanding"* (DeStefano & LeFevre; learner-control g≈0.05) and *"aesthetics aid learning"*
(Mayer's coherence principle; seductive details harm recall). Matuschak's transmissionism
critique is conceded: the pattern has no comprehension gate (Litt's quiz is the thing it
lacks). The full citations for the two refutations live in the `human-surface-evidence`
memory note.

**Plank 4 — the domain-shaped boundary ("The Edge Has a Shape").** Grants the strongest
future-model premise: the model is not a human-sized wedge but may come to span the circle
of recorded human knowledge. The Foundry still has work because coverage is not a shared
coordinate system for progress. The boundary has domain-specific concepts, relations,
evidence, actions, failure modes, and checks. Flat files, RAG, and a catch-all wiki/graph
may all participate, but none is sufficient alone: files are a persistence format, RAG is
an access mechanism, and a universal ontology loses resolution precisely where expert work
begins. The Foundry is a domain-owned, executable model of one edge, shared by humans and
agents. The circle/changed-view metaphor is explicitly credited to Matt Might; the AGI port
is ours, never attributed to him. The page must also concede that this site's KB uses plain
files — the distinction is logical model vs. physical storage, not rich format vs. Markdown.

**Plank 5 — the outside witness ("FAIR Skills: The Same Lesson, Twice").** Reasoning only
from what survives as models improve, the Case landed on two of FAIR's own reusability
sub-principles: **provenance ↔ R1.2** and **the enforced check ↔ R1.3**. Non-negotiable tone
rules, because FAIR has fifteen sub-principles and "we hit most" is what a failing analogy
sounds like:

- **Grade the mappings unequally.** Exactly one is load-bearing: provenance ↔ R1.2, a
  property-for-property identity. R1.3 is mechanism-for-outcome and *corroborates*.
  Everything under F/A/I is *illustration* — it gives the failure a vocabulary and would not
  rescue the page if R1.2 did not hold alone.
- **Soften "independent."** The derivation did not route through FAIR, but the instances live
  in bioinformatics where FAIR is ambient — claim "two derivations landing together," never
  "two strangers."
- **FAIR ≠ correct.** A perfectly FAIR skill can be confidently wrong; that gap is what the
  enforced check (not R1.2) covers. And a `_provenance.json` nobody reads is a FAIR badge, not
  a FAIR property — the defense is that provenance is *consumed* by the build (re-hash, license
  refusal), not merely emitted.

## The evidence — the blind-regeneration experiment

A falsifiable test of "redundant for frontier models": an independent frontier-model agent
authored a skill *cold* (never shown the original), then we diffed against the real one.
A light page (`single-cell/clustering`) and a decision-grade page
(`experimental-design/multiple-testing`) were regenerated blind. The blind model
reproduced the canonical spine and default parameters — and reproduced *citations from
memory*, including fuzzy ones — so you cannot tell from the output which are correct. It
even *spontaneously added* more validity caveats than the original. Conclusion: restatement
is commodity (stronger for lighter/more-canonical skills); what no static skill provides is
**enforcement** (an enforced check) and **traceability** (provenance). "Knowing ≠ gating." This is the
empirical backbone of The Case. (Honest caveats: N=2 skills, single model family, overlap
judged by the same model, citations not independently verified — verifying them would
*itself* demonstrate the provenance gap.)

## Tone contract (non-negotiable, applies site-wide)

Every system we compare against is **good at what it does**. We link to it, credit its
strengths honestly, and claim distinctness only on axes we can defend. The goal is to
*locate ourselves*, not to diminish anyone. Where a "distinction" turns out false on
verification, strike it — positioning built on a strawman is worse than no positioning.
In particular, The Case is an argument *about a distribution choice (source vs package)*,
framed at the pattern level — **not** a critique of any specific skills project. Name
neighbors graciously (e.g. bioSkills is good at the artifact layer and valuable for weaker
models; our claim is about the layer beneath and the human surface above).

Conceded similarities (never claim as uniquely ours): building skills; multi-runtime
portability; running empirical non-self-certifying checks (POPPER does this); inspectable
file storage; LLM self-critique.

## Style

- Concise; sacrifice grammar for concision where it sharpens.
- Prefer the abstract noun ("the target format", "the grounding corpus") over instance
  specifics ("gxformat2", "IWC") *in Pattern pages*; use concrete instances only as
  illustration. The **Foundries for Bioinformatics** domain profile is the named exception: its
  purpose is to compose the abstract pattern with concrete research-software infrastructure while
  preserving the substrate/extension boundary. The Case and Instances pages may be concrete.
- Wiki-link related pages with `[[slug]]`.
- Markdown, KaTeX allowed for math.

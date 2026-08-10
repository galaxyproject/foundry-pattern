---
title: The Edge Has a Shape
description: Even if an agentic model comes to span the circle of human knowledge, pushing beyond it still requires a shared, domain-specific model of the boundary — its concepts, relations, evidence, actions, and checks. A Foundry is that model made executable.
section: case
order: 4
---

# The Edge Has a Shape

[Matt Might's](https://matt.might.net/) [*illustrated guide to a
Ph.D.*](https://matt.might.net/articles/phd-school-in-pictures/) begins with a circle containing all of
human knowledge.

<figure class="not-prose my-8">
  <div style="display:grid; grid-template-columns:repeat(auto-fit,minmax(190px,1fr)); gap:0.75rem">
    <div style="overflow:hidden; border:1px solid var(--rule); border-radius:0.55rem; background:#fff">
      <img
        src="../../images/case/the-edge-has-a-shape/PhDKnowledge.006.jpg"
        alt="A circle representing human knowledge, with one person's education narrowing toward its boundary"
        style="display:block; width:100%; aspect-ratio:4/3; object-fit:cover"
      />
      <div style="padding:0.65rem 0.75rem; color:#272b31; font-size:0.78rem">Reach the boundary</div>
    </div>
    <div style="overflow:hidden; border:1px solid var(--rule); border-radius:0.55rem; background:#fff">
      <img
        src="../../images/case/the-edge-has-a-shape/PhDKnowledge.010.jpg"
        alt="A close view of a small dent pushed beyond the boundary and labeled Ph.D."
        style="display:block; width:100%; aspect-ratio:4/3; object-fit:cover"
      />
      <div style="padding:0.65rem 0.75rem; color:#272b31; font-size:0.78rem">Make a dent</div>
    </div>
    <div style="overflow:hidden; border:1px solid var(--rule); border-radius:0.55rem; background:#fff">
      <img
        src="../../images/case/the-edge-has-a-shape/PhDKnowledge.011.jpg"
        alt="The dent enlarged until the original circle is mostly outside the frame"
        style="display:block; width:100%; aspect-ratio:4/3; object-fit:cover"
      />
      <div style="padding:0.65rem 0.75rem; color:#272b31; font-size:0.78rem">See a different world</div>
    </div>
  </div>
  <figcaption style="margin-top:0.65rem; color:var(--ash); font-size:0.78rem; line-height:1.5">
    Panels from <a href="https://matt.might.net/articles/phd-school-in-pictures/"><em>The illustrated
    guide to a Ph.D.</em></a> by <a href="https://matt.might.net/">Matt Might</a>, shared under
    <a href="https://creativecommons.org/licenses/by-nc/2.5/">CC BY-NC 2.5</a>.
  </figcaption>
</figure>

Education fills a small region inside it. Specialization becomes a narrowing path. Reading the
literature carries that path to one point on the circumference: the edge of what humanity knows. A
researcher presses there until the line gives way. That tiny dent is a Ph.D.

Then Might changes the scale. The guide zooms so far into the dent that the original circle almost
disappears, under the line: *"Of course, the world looks different to you now."*

That final frame is the argument's force. Expertise is not merely one more fact added to the interior.
At the boundary, distinctions that were invisible at the scale of the whole circle become the terrain.
The tiny dent becomes a world a researcher can inhabit, navigate, and push against again.

## Change one thing

Might's red shape is one person's knowledge: a small beginning, a long specialization, one point of
contact with the frontier. An agentic model is not another red shape.

**The model is the circle.** It is trained across the recorded surface of human knowledge, not educated
into one human-sized slice of it. As models advance toward general intelligence, that difference grows
rather than shrinks. The model can approach almost any point on the circumference from the full
interior.

That sounds like the end of the knowledge base. If the circle is already in the model, why build
another one outside it?

Because the work in Might's last frame is not circle-scale work. No researcher and no agent pushes on
the whole circumference at once. Progress happens at a particular boundary, where resolution matters
more than coverage and where the field's local distinctions become load-bearing.

The model may contain the circle. It does not follow that one model, one prompt, or one retrieval system
contains a shared, inspectable account of the edge. That account has a shape, and the shape is different
in every field: concepts the field distinguishes, relationships it treats as meaningful, evidence it
accepts, actions practitioners repeat, failures they have learned to recognize, and checks by which a
claimed advance earns trust.

That is the work of a Foundry. Not to fill the model's missing interior, but to make one boundary
explicit enough that humans and agents can push there together.

## Coverage is not a coordinate system

A sufficiently capable model may contain the relevant facts. It may even infer the relevant structure
when asked. But an inferred structure inside one run is not yet a shared model of a domain. It has no
stable address, no public revision, no declared authority, no way for a community to say *this relation
is real, this one is conjectural, this procedure supersedes that one, this result failed this check*.
The next run may infer a different structure just as fluently.

This is the same distinction [[the-two-assets|The Two Assets]] makes about provenance: a claim in the
weights and a claim with a traceable source can produce identical prose, but they are not the same
epistemic object. The distinction here is one level up. A set of facts and an explicit domain model can
answer the same question, but only one can be inspected, corrected, extended, compiled, and held in
common.

**Coverage is what the model can say. A coordinate system is how a field locates the next move.**

The coordinate system cannot be universal because fields do not agree on what a move is. In one domain,
the boundary may be a typed workflow whose tool identifiers and state can be parsed. In another, it may
be a statistical claim whose validity can only be challenged through permutation, simulation, or
calibration. A proof assistant, a wet-lab protocol, a clinical review board, and an archive all divide
the world differently. Each has its own units, relations, admissible transformations, and meaning of
"this counts."

That is why the [[anatomy-of-an-instance|extension surface]] is not incidental architecture. It is the
thesis made concrete. The substrate can be shared; the shape at the boundary must come from the domain.

## Three useful things that are not the model

This is easy to blur because the surrounding tools are useful. A Foundry may use all three. The claim is
that none is sufficient by itself.

### A directory of Markdown files

Plain files are an excellent persistence format. They are inspectable, diffable, portable, and friendly
to version control. This project's own [[the-model|Knowledge Base]] is stored in plain files.

But a directory is a container, not a knowledge architecture. Proximity is not a typed relationship;
a filename is not a domain concept; a hyperlink does not say whether it means *depends on*, *contradicts*,
*implements*, *was derived from*, or *must be checked by*. Those semantics can be encoded in Markdown,
but the encoding — the controlled vocabulary, typed references, schemas, and validation — is the model.
The files are where it lives.

### Retrieval-augmented generation

RAG answers an access question: *which passages should enter this context now?* That is important, and
runtime retrieval can [[the-model|augment a compiled artifact]]. But retrieval does not decide what the
domain's units are, how they relate, which source is authoritative, what action follows, or what must
happen before the result is trusted. Similarity is not dependency; relevance is not validity.

RAG can fetch a warning about confounding. It cannot, by being retrieval, turn that warning into an
obligation to calibrate before an analysis certifies itself. It can retrieve a tool's documentation. It
cannot, by being retrieval, make a hallucinated identifier fail a parser. Those are properties of the
domain model and the workflow around it, not of the mechanism that found the text.

### One catch-all wiki or knowledge graph

A universal wiki gives knowledge a shared surface, and a general knowledge graph can make broad
relations explicit. Both are valuable. The problem begins when their generic ontology is mistaken for
the domain's own model.

At useful resolution, domains mint distinctions a catch-all system should not pretend to know in
advance. The [[galaxy-workflow-foundry|Galaxy Workflow Foundry]] needs sequential pipelines and a
validator that understands its target format. The
[[statistical-genomics-foundry|Statistical Genomics Foundry]] needs a bipolar corpus of established
methods and known failure patterns, plus an empirical referee. Hoist either set of concepts into a
universal schema and the abstraction becomes false; erase them to preserve universality and the model
becomes too weak to guide work.

There can be common infrastructure. There cannot be one final, domain-neutral vocabulary for every
edge worth pushing. The abstraction earns itself only at the [[the-diff|diff]]: share what really stays
the same, and leave the rest to the field that gives it meaning.

## What the changed view contains

Return to Might's zoomed frame. What changed after the dent?

Not just the amount the researcher knows. The local neighborhood has acquired structure. A once-small
difference now separates two methods. A negative result rules out an attractive route. A measurement
that looked direct is now known to be a proxy. A standard that seemed bureaucratic encodes the memory
of a failure. A tool, dataset, citation, and caveat have become one decision rather than four related
documents.

That changed view is the durable knowledge. If it is flattened into a retrospective page of prose, the
conclusion survives and the local geometry disappears. The next reader learns that a dent was made but
not how the terrain now fits together. The next agent can restate the conclusion but cannot distinguish
which relationships were observed, inferred, tested, or merely convenient.

A Foundry gives that view an explicit home:

- **a pinned vocabulary**, so the domain's distinctions keep their meaning;
- **typed, qualified references**, so a link says what kind of dependence it carries;
- **Molds**, so recurring expert actions become addressable units rather than prose suggestions;
- **grounding and provenance**, so claims and transformations retain their lineage;
- **composition where the work demands it**, so a sequence is represented as a sequence; and
- **the domain's external check**, so the local meaning of "this counts" is enforced rather than
  narrated.

This is richer than a flat artifact, but richness alone is not the point. The structure is executable.
It can determine what loads up front, what waits behind a trigger, what is copied verbatim, what is
condensed, what can compose, what must validate, and what provenance the result must carry. The model
of the edge participates in the work done at the edge.

## A Foundry is a boundary instrument

The Foundry is not a second brain for an agent that lacks one. It is not an attempt to reproduce the
circle outside the model, and it should not compete with a frontier model at recalling canonical
knowledge. [[skills-package-not-source|That material is already becoming a commodity.]]

It is closer to an instrument placed at one region of the boundary: domain-owned, higher-resolution
than the circle-scale view, and coupled to the procedures by which that field moves. The model brings
broad synthesis, translation, and reach. The Foundry supplies the local coordinate system, the public
record, and the constraints that make movement cumulative rather than merely plausible.

This also explains why a Foundry compiles. An agent should not have to load the entire local map for
every action. A Mold selects one meaningful slice and a Cast makes that slice executable in the target
at hand. The resulting skill is deliberately flat because action needs a package. The source remains
rich because the next action — and the next idea — depends on relationships the package did not need.

The source and package therefore answer different scales of the same picture: the KB preserves the
shape of the boundary; the cast gives an agent one place to push.

## Humans and agents at the same edge

If the model is the circle, the human contribution is not to compete on circumference. A person still
brings things a shared model does not own: the choice of which boundary matters, contact with evidence
not yet stabilized into text, judgment about which distinctions deserve to become durable, and
responsibility for what the field accepts. The agent brings reach across the circle and the ability to
connect, compare, and act at a scale no individual can.

Without a shared domain model, those strengths pass like ships. The human has a transformed local view
that is difficult to externalize; the agent has a vast internal representation that is difficult to
inspect. They exchange prompts and prose, but little accumulates between them.

A Foundry is the common surface on which both representations can leave a mark. The human can correct a
concept, qualify a relationship, reject an invented abstraction, or strengthen a check. The agent can
survey a corpus, expose a pattern, cast an action, and test the structure against new cases. Provenance
records what changed; the domain's check decides what survives. The result is not human knowledge on one
side and machine knowledge on the other. It is a domain model both can work against and neither can
silently redefine.

That is the collaborative promise of the pattern: not agents helping humans search the circle, and not
humans supplying missing trivia to agents, but humans and agents building the high-resolution view from
which the next dent becomes possible.

## The strongest objection

A genuinely general intelligence, the objection goes, will infer the right domain model on demand. Why
freeze today's ontology around tomorrow's model?

It should infer — and then submit the inference to a shared, inspectable structure. Capability does not
remove the need for external state. Two scientists do not stop publishing methods because both can
reason; a community does not stop versioning standards because its members can reconstruct them. What
must be criticized, coordinated, cited, handed off, and remembered has to exist outside any one mind,
biological or artificial.

Nor should the structure freeze. [[guiding-principles|Corpus-First]] keeps it answerable to real cases;
provenance makes revisions explicit; the extension surface lets the domain grow concepts the substrate
did not anticipate. A Foundry is not a final ontology of the field. It is the field's current,
executable account of where the boundary is and how work may cross it.

The better the model becomes, the more valuable that external account is. A stronger model can generate
more candidate connections and act on them faster. That increases, rather than decreases, the need to
say which connections the domain recognizes, which evidence supports them, and which checks stand
between fluent motion and accepted progress.

## Close

Might's circle is usually read as a lesson in humility: the dent is tiny against everything humanity
knows. For agentic models it supports a second reading. Even if the model grows to span the circle, the
work of knowledge does not become circle-shaped. It remains local, structured, contested, and judged by
the domain at the place where the boundary moves.

The view after the dent will never be captured *by a pile of files alone*, retrieved into existence one
similar passage at a time, or made universal by putting every field into the same wiki. Those can be
parts of the machinery. The view is the domain's concepts and connections, its actions and negative
space, its evidence and tests — held in a structure rich enough for a person to inspect and explicit
enough for an agent to execute.

The model may be the circle. The Foundry is how humans and agents learn the shape of one edge — and push
there together.

Keep pushing.

*The circle and changed-view metaphor is adapted from Matt Might's
[*The illustrated guide to a Ph.D.*](https://matt.might.net/articles/phd-school-in-pictures/), shared
under [CC BY-NC 2.5](https://creativecommons.org/licenses/by-nc/2.5/). The interpretation here is ours.*

For why the richer surface has to remain upstream, see [[explainer-is-the-source]]. For the substrate
and domain-specific extension surface that realize the argument, see [[anatomy-of-an-instance]]. For the
outside witness on qualified references and provenance, continue to [[fair-skills|FAIR Skills]].

---
title: Data Flow Diagrams
description: >-
  A data flow diagram shows where data enters, moves, rests and leaves your
  system — the single artefact that makes privacy, security and compliance
  conversations concrete. A practical introduction for European product teams.
eyebrow: Knowledge bank
order: 7
reading_time: 6
lead: >-
  A data flow diagram is a picture of your system that answers three questions:
  where does data come from, where does it go, and who can touch it on the way.
  It is the artefact every audit, threat model and privacy assessment starts
  from — and your team can draw the first version in an afternoon.
card_text: >-
  You cannot protect data you cannot place on a map. A practical introduction
  to data flow diagrams for product teams: what to draw, what the CRA, NIS2
  and GDPR expect of them — and how AI now keeps them current instead of stale.
offerings:
  - product-security-engineering
  - security-champions
  - security-due-diligence
cta_title: Map your product's data flows before someone else has to
cta_text: Book a 30-minute call and we will map data flow diagrams to your architecture and compliance needs.
---

## What a data flow diagram actually is

A data flow diagram (DFD) is a deliberately simple picture of your system:
the places data lives (stores), the places it moves (flows), the things
that transform it (processes), and the actors and systems outside your
control (external entities). Add the trust boundaries — the lines where
data crosses from one party's control to another — and you have the single
most reused artefact in security and privacy work.

The first principle behind it is that you cannot reason about what you
have not drawn. Threat modeling, GDPR records of processing, NIS2 risk
assessments and CRA technical documentation all start from the same
question: show us the data. A DFD is how you answer in minutes, from a
picture that lives next to the code instead of in a compliance folder.

Its power is timing. A data store drawn on the wrong side of a trust
boundary costs a line to move in a diagram; found after launch, it costs
a migration, a contract renegotiation and possibly a reportable incident.
The regulatory context makes it matter now: the GDPR's accountability
principle expects you to know your processing, NIS2 expects the mapping
that a risk assessment requires, and the Cyber Resilience Act's technical
documentation asks you to describe data flows and protection measures
for the product's lifetime. Enterprise procurement increasingly asks
for the same picture.

Three ideas carry the whole practice:

- **Data has a location and a path.** Every flow has a source, a
  destination, and a format. Most findings fall out of just writing
  these down.
- **Trust boundaries are where the risk lives.** A flow crossing a
  boundary is where encryption, authentication and consent questions
  become non-optional.
- **The diagram belongs to the code.** It is maintained like code —
  updated in the pull request that changes the flow, not redrawn once a
  year for an audit.

## The quick steps, in practice

1. **Agree on the four shapes.** Stores, flows, processes, external
   entities — plus a notation for trust boundaries. One meeting, about
   30 minutes, is enough to agree the legend and pick the tool (a
   whiteboard, Mermaid in the repository, or a diagramming tool that
   exports to the repo).
2. **Draw the system as it is today.** Start with the external entities:
   users, browsers, third-party APIs, payment providers. Then the stores:
   databases, object storage, queues, logs. Connect them with the flows
   that actually exist, labelled with data categories (personal data,
   credentials, telemetry), not just protocol names.
3. **Mark the trust boundaries and the sensitive crossings.** Colour or
   annotate every flow that crosses a boundary. These crossings are your
   checklist items: encryption in transit, authentication, data
   minimisation, retention.
4. **Store the diagram next to the code.** A first version takes an
   afternoon. Wiring the first automation — generating diagram fragments
   from the pipeline or validating the diagram in CI — is a day of work
   at most, and it is optional to start.
5. **Use it.** Link the diagram from the threat model, the privacy
   record, and the pull-request template, so it gets consulted rather
   than archived.

## Making it stick

The failure mode is the one-off workshop: a beautiful architecture
diagram drawn for a certification, outdated within a sprint, and treated
as decoration ever after. What works instead:

- **Update the diagram at design time, in the pull request.** New
  integration, new data category? The diff includes the diagram, and the
  reviewer checks the boundary crossings the way they check the tests.
- **Security champions carry the bar.** A trained champion per team
  keeps the notation consistent and asks the awkward "where does this
  data go?" question in review.
- **Revisit when the design changes, not when the auditor asks.** A
  diagram that is wrong is worse than none. Tie its review to the
  moments the architecture changes: new third party, new region, new
  personal data category.
- **Keep it selective.** One diagram per system context, a handful of
  levels deep. Do not try to draw every service in the estate — draw
  what carries data that matters.

## Where AI changes the game

Generative AI cuts both ways. It increases the volume: AI-assisted code
and AI features add new data flows faster than teams can document them,
and every flow to an AI service is a boundary crossing with its own
contract questions. It also provides the speed: a model can turn a
service manifest, an OpenAPI spec or Terraform into a candidate diagram
in minutes, and flag flows that cross boundaries without encryption or
authentication. That turns the humans' job from drawing to reviewing —
a much faster loop, and one that keeps the diagram honest between
releases. The accountability stays human: the named reviewer owns every
merged change, including the diagram.

## How Scandinavian Dev helps

Data flow diagrams are not a standalone product; they are the backbone
of what we deliver. In the [Product Security Engineering Training](/offerings/product-security-engineering/),
diagramming your real architecture is the first exercise — your team
leaves with a DFD of their own system, annotated with trust boundaries,
that the threat-modeling module is then built on. The [Security Champions
programme](/offerings/security-champions/) keeps the picture alive: the
champion reviews diagram diffs, keeps the notation consistent, and
reopens the map when an integration changes. And in [Security Due
Diligence](/offerings/security-due-diligence/), we map your product's
data flows end to end and deliver a maturity report that names the owner
of every undocumented or unprotected crossing — the input your GDPR
records, CRA file and threat models all reuse.

## The bottom line

A data flow diagram is a small artefact with outsized leverage: the
common ancestor of your threat model, your privacy documentation and
your CRA evidence file, maintained in minutes by the engineers who
change the flows. The services below are where we build exactly this
practice into your team.

## Further reading

- [ENISA Secure by Design and Default Playbook](https://www.enisa.europa.eu/publications/enisa-secure-by-design-and-default-playbook) —
  the EU agency's practical guidance, including the mapping of data
  flows and protection measures that CRA documentation expects.
- [NIST Secure Software Development Framework (SSDF)](https://csrc.nist.gov/pubs/sp/800/218/final) —
  the reference secure-development framework whose design-time practices
  assume you can describe your data and its flows.

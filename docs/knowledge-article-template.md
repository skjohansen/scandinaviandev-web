# Knowledge article template

One file per article in `_knowledge/`. The filename is the slug and the
URL (`/knowledge/<filename>/`). Order articles with `order`, and couple
them to offerings with `offerings` — the layouts render the links in both
directions automatically. Place this file in `docs/`, which is excluded
from the Jekyll build.

---

---
title: TOPIC
description: >-
  One to three sentences summarising the article for search engines and
  the knowledge index card.
eyebrow: Knowledge bank
order: N
reading_time: N
lead: >-
  Two or three sentences that define the practice and why it matters,
  ending with what the reader will be able to do after reading.
card_text: >-
  One or two sentences for the card shown on the knowledge index page
  and on the offering pages that link to this article.
offerings:
  - offering-slug-1
  - offering-slug-2
cta_title: One line that names the outcome the reader wants
cta_text: Book a 30-minute call and we will map TOPIC to your team.
---

## What TOPIC actually is

Define the practice in plain words, then the first principles behind it
and why its power is timing: what it costs to fix a weakness here versus
in production. State the regulatory or market context that makes it
matter now (CRA, NIS2, procurement), and list the three ideas that carry
the whole practice.

## The quick steps, in practice

3 to 5 numbered steps, each one concrete enough to do this week. Include
how long the first step takes to agree and how long the first automation
takes to wire, so the reader can see the practice is cheap to start.

## Making it stick

The failure mode (the big-initiative approach that gets ignored under
delivery pressure), then what works instead: design-time decisions in the
pull request, security champions carrying the bar, revisiting when the
design changes, and keeping the record selective.

## Where AI changes the game

How generative AI changes the practice in both directions: the volume
problem it creates and the speed it provides. Always end with
accountability staying human — the named reviewer owns every merged
change.

## How Scandinavian Dev helps

Prose, not a sales pitch: explain how the subject is already a part of
what we deliver. Either describe how it is woven into one of the
offerings (for example: threat modeling is a module of the Product
Security Engineering Training), or how we help a team adopt the practice
end to end (embedded in a workshop, an exercise or an assessment). Name
the concrete deliverable — the trained team, the rehearsed plan, the
maturity report — so the reader knows what working with us produces.

The layouts do the rest automatically: every slug listed in `offerings`
is rendered as a card below this section, and the article appears in the
"From the knowledge bank" grid on those offering pages. Keep this
section about the how and the outcome; the cards carry the what.

## The bottom line

Sum up the practice in two or three sentences and connect it to the
selling angle: the services listed in `offerings` are where we build
exactly this practice. The layout renders them as cards below this
section automatically.

## Further reading

- [Official source](URL) — one line on what it is and why it is
  authoritative.

---

*Disclaimer: this article describes our practical understanding of how to
read the applicable regulation. It is not legal advice — always check the
Commission's and ENISA's official pages and consult your own adviser
before acting on it.*

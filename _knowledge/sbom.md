---
title: SBOM
description: >-
  A software bill of materials lists every component in your product, so
  you can answer "are we affected?" in minutes instead of days. What an
  SBOM actually is, what the CRA and buyers demand of it, and how to start
  generating one this week.
eyebrow: Knowledge bank
order: 5
reading_time: 7
lead: >-
  An SBOM is a machine-readable inventory of every component in your
  software, produced by your build pipeline rather than by hand. From
  December 2027 the Cyber Resilience Act expects you to know your
  dependencies, and your enterprise buyers already ask. Here is what an
  SBOM is, why it matters now, and how your team can start generating one
  this week.
card_text: >-
  You cannot patch what you do not know you ship. A practical introduction
  to SBOMs for product teams: the formats, the CRA and procurement
  pressure, and how to make the inventory appear as a by-product of the
  build.
offerings:
  - product-security-engineering
  - security-due-diligence
  - fractional-ciso
cta_title: Know what you ship, before a CVE forces you to find out
cta_text: Book a 30-minute call and we will map SBOM generation and vulnerability triage to your build pipeline.
---

## What an SBOM actually is

A software bill of materials (SBOM) is a formal, machine-readable inventory
of every component in your software: direct dependencies, transitive
dependencies, build tools and, ideally, the versions and licenses of each.
The name comes from manufacturing, where a bill of materials tells you
exactly what a product contains so a defective part can be traced and
recalled. An SBOM does the same for software: when the next Log4Shell or
xz-utils lands, you look up the component once and know within minutes
which of your products are affected and which are not.

The first principle is simple: **you cannot manage what you have never
listed.** Modern products assemble hundreds of open-source packages, most
of them pulled in transitively without anyone deciding to use them
consciously. The second principle: **the inventory must be generated, not
written.** A hand-maintained list is wrong the day after it is finished,
because the lockfile changes daily. The power of an SBOM is timing: knowing
your exposure minutes after a CVE drops costs an afternoon of triage;
not knowing costs days of panicked archaeology across repositories, or
worse, an unpatched product your customers discover first.

The regulatory context makes it urgent. The Cyber Resilience Act expects
manufacturers to know the components of their products and to manage
vulnerabilities throughout the support period, and SBOMs are the practical
way to do both. NIS2 pushes the same expectation onto operators'
supply chains. Meanwhile, procurement teams increasingly request an SBOM
before signing: in public tenders and enterprise sales, "please provide a
software bill of materials" is now a standard questionnaire line.

Three ideas carry the whole practice:

1. **Inventory**: every component, generated automatically at build time.
2. **Traceability**: from a CVE identifier to affected products in
   minutes, because the inventory is queryable.
3. **Governance**: a named policy for what happens when a critical
   vulnerability appears in the list.

## The quick steps, in practice

1. **Generate your first SBOM from your lockfile.** Tools like Syft,
   CycloneDX plugins for Maven/Gradle/npm, or your container scanner
   produce one from what you already build. This takes an afternoon to
   wire into CI: one command in the pipeline, the artifact stored next to
   the build. Do not start with policy or formats; start with one real
   product.
2. **Agree on one format and stick to it.** CycloneDX is purpose-built
   for security, SPDX for license compliance; CycloneDX is the usual
   default. Getting the team to agree takes one short discussion, not a
   committee.
3. **Store the SBOM with the release, not on a laptop.** Attach it to the
   build artifact or container image so every shipped version has an
   inventory that matches it exactly. The SBOM is evidence, so treat it
   like one: versioned, retained for the support period.
4. **Wire up monitoring.** Feed the SBOM into a vulnerability scanner
   (Trivy, Grype, or your existing scanner) so every new CVE is matched
   against your components automatically. The first automation here takes
   a day or two.
5. **Write the one-page triage rule.** Who is notified, what severity
   triggers an emergency patch, what the SLA is. A rule anyone can read in
   five minutes beats a ten-page policy nobody opens.

## Making it stick

The failure mode is the big-initiative approach: SBOM as a six-month
compliance programme with a steering group, a tool selection process and a
governance framework. It produces documents, and the moment delivery
pressure hits, the inventory stops being updated and quietly rots.

What works instead is treating the SBOM as a build artifact, not a
project. It is generated in the pull request pipeline alongside the binary,
so a dependency change shows up in the diff like any other change.
Reviewers see "this PR upgrades a package with a known critical CVE" at
merge time, when changing course costs one line, not a release. Security
champions carry the bar: they are the ones who ask "did the SBOM change?"
in review, and they keep the triage rule honest when the pager goes off.
Revisit the inventory whenever the design changes: a new service, a base
image swap or a build tool change all belong in the SBOM by default.
And keep the record selective: the SBOM you hand a customer answers
their questions, it is not a dump of your internal architecture.

## Where AI changes the game

Generative AI cuts both ways. It creates the volume problem: AI coding
assistants import dependencies at a pace no human reviewer tracks, and
generated code arrives with supply-chain provenance that is murkier than
ever. An unassisted pull request might add one new dependency; an
AI-assisted one can add five before lunch.

But AI also provides the speed. Assistants can read an SBOM, map a fresh
CVE to the affected components, draft the upgrade patch and summarise the
blast radius for stakeholders in minutes. SBOM triage is exactly the kind
of work AI handles well: structured data, a well-defined question, a
draftable answer. What it does not do is decide. Whether a critical
vulnerability in a dependency you cannot easily upgrade is an acceptable
risk for this release is a judgement call with your customers' names on
it. The named reviewer owns every merged change, AI-assisted or not.

## The bottom line

An SBOM turns "what do we actually ship?" from a research project into a
database query, and it is the cheapest control you can add to a pipeline:
one build step, one format decision, one triage rule. Under the CRA and
increasingly picky procurement, you will need it anyway, so generate it as
a by-product of the work you already do. This is exactly the practice we
build with teams in product security engineering, security due diligence
and our fractional CISO work.

## Further reading

- [CycloneDX specification](https://cyclonedx.org/specification/) — the
  de facto SBOM standard for security use, maintained by the OWASP
  Foundation.
- [SPDX specification](https://spdx.dev/specifications/) — the Linux
  Foundation's open standard for SBOMs and license compliance, the
  format named in many procurement requirements.
- [NTIA SBOM resources](https://www.ntia.gov/SBOM) — the US trade
  agency work that put SBOMs on the policy map, with the minimum
  elements an SBOM must contain.
- [CISA SBOM community](https://www.cisa.gov/topics/cybersecurity-best-practices/software-supply-chain-security/sbom) —
  US cybersecurity agency guidance and tooling references for
  operationalising SBOMs.

# Credits and Acknowledgments

Legal Reviewer is built on the work of multiple people and projects. This page acknowledges
every contribution, tool, dataset, and intellectual source that made the project possible.

---

## Ingar Haaland — Original Reviewer Framework

**[Ingar30/reviewer](https://github.com/Ingar30/reviewer)**

The entire pipeline architecture of Legal Reviewer — the preprocessing workflow, the
multi-agent reviewer pattern, the schema-validated JSON outputs, the normalization and
deduplication layer, the editor-synthesis pattern, the parser repair overlay system, the
Codex integration, the smoke-check scripts, and the reproducible project structure — comes
directly from Ingar Haaland's `reviewer` repository.

Ingar Haaland built a production-quality, open multi-agent academic paper review system and
published it publicly under an MIT licence. This project would not exist without that
foundation. Legal Reviewer is a domain adaptation of that work, not an independent creation.

Repository: https://github.com/Ingar30/reviewer
License: MIT

---

## Larissa Meredith-Flister — Persuasive Legal Writing Skill

**[jrklaus8/persuasive-legal-writing](https://github.com/jrklaus8/persuasive-legal-writing)**

The editor's synthesis approach in this reviewer — framing findings persuasively, prioritising
by impact rather than by agent, using conversational structure over mechanical section headings
— is informed by the `persuasive-legal-writing` skill authored by Larissa Meredith-Flister.

That skill distils techniques from Justice Elena Kagan's opinions and dissents, the Supreme
Court advocacy of David Boies and Ted Olson, Ross Guberman's analytical framework, and Bryan
A. Garner's plain-language method. The skill covers:

- **Architecture**: syllogistic and binary openings, argument sequencing by persuasive force,
  conversational signposting, endings that reframe rather than summarise
- **Craft**: razor-sharp clarity, narrative hypotheticals, recruited-intuition analogies,
  parallel construction, strategic quoting, human voice
- **AI-Prose Avoidance**: a detailed catalogue of structural and phrase-level tells that make
  legal writing sound machine-generated, with before-and-after examples
- **The Garner Plain-Language Method**: Bryan A. Garner's ten principles (clarity over
  complexity, thinking before drafting, earning every word, structure over decoration, human
  voice, revision discipline, typography, example-driven teaching, bridging authority with
  readability, ethical communication) plus substitution lists, the strong-verb test, the
  reading-aloud test, and a ten-step revision checklist

Skill repository: https://github.com/jrklaus8/persuasive-legal-writing
Author: Larissa Meredith-Flister
License: AGPL-3.0

---

## Bryan A. Garner — Plain-Language Method

Bryan A. Garner is the author of *Legal Writing in Plain English*, *The Winning Brief*,
*The Elements of Legal Style*, *Making Your Case* (with Justice Antonin Scalia), and
*Garner's Modern English Usage*, among many other works. His plain-language method —
treating legal writing as a practical craft that serves readers rather than impresses peers
— is the single most influential systematic approach to legal prose of the last four decades.

His ten core teachings (clarity over complexity, good thinking before drafting, earning every
word, structure over decoration, human voice, editing discipline, typography, example-driven
teaching, authority with readability, ethical communication) and his signature techniques
(strong verbs, short issue statements, topic sentences, active voice, clean transitions,
cutting throat-clearing) are documented in the Larissa Meredith-Flister skill above.

Key works cited: *Legal Writing in Plain English* (2001, 2nd ed. 2013), *The Winning Brief*
(1999, 3rd ed. 2014), *Making Your Case* (with Antonin Scalia, 2008).

Website: https://lawprose.org

---

## World Wide Law / Legal Data Hunter

**[worldwidelaw/legal-sources](https://github.com/worldwidelaw/legal-sources)**
**[legaldatahunter.com](https://legaldatahunter.com)**

Legal Data Hunter is the external data backbone of this reviewer's search-enabled agents.
The World Wide Law project maintains 960+ open-source collection scripts that index 16M+
legal documents — case law, legislation, and treaties — from 110+ countries, and makes them
searchable through the Legal Data Hunter platform.

Search-enabled reviewer agents (precedent, statutory interpretation, jurisdiction, citation
format, comparative law, human rights framework, institutional context, and literature) query
Legal Data Hunter as their first external source before falling back to jurisdiction-specific
official databases.

The project is available as a Claude connector:
https://claude.com/connectors/legal-data-hunter

Repository: https://github.com/worldwidelaw/legal-sources
Platform: https://legaldatahunter.com
License: AGPL-3.0 (software); legal documents subject to source jurisdiction terms

---

## Anthropic — Claude and Codex

This reviewer runs its agent pipeline through **Codex** and uses **Claude** (Anthropic) as
the underlying language model. The reviewer skill for this project was developed using
**Claude Code** (Anthropic's CLI for Claude), with Claude Sonnet 4.6 as the primary model.

Anthropic: https://anthropic.com
Claude Code: https://claude.ai/code

The adaptation of the original reviewer to the legal domain was performed interactively with
Claude, including the design of all new reviewer prompts, the Legal Data Hunter integration,
and the project documentation.

---

## Additional Intellectual Sources

The reviewer roster design draws on established doctrines and traditions in legal scholarship:

- **IRAC / CREAC framework**: standard legal argument structure taught across common law
  jurisdictions
- **Bluebook**: *The Bluebook: A Uniform System of Citation*, Columbia Law Review et al.
- **OSCOLA**: Oxford University Standard for the Citation of Legal Authorities, University
  of Oxford Faculty of Law
- **McGill Guide**: *Canadian Guide to Uniform Legal Citation*, McGill Law Journal
- **ABNT NBR 6023**: Brazilian legal citation standard, Associação Brasileira de Normas
  Técnicas
- **Vienna Convention on the Law of Treaties** (1969): used as the interpretive framework
  in the `statutory_interpretation_auditor` for international instruments
- **European Court of Human Rights case law corpus** (HUDOC): referenced in the
  `human_rights_framework_auditor`

---

## How to Add a Credit

If you contributed a reviewer prompt, schema, normalization rule, test, or data source and
are not listed here, please open an issue at:

```
https://github.com/jrklaus8/legal-reviewer/issues
```

Include your name, the contribution, and the date.

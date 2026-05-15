# Reviewer Roster

All reviewers are configured in `config/reviewers.json`. Each entry specifies the prompt
template, output filename, finding ID prefix, normalization role, whether external search is
used, the pipeline stage, and the selection policy.

## Mandatory Reviewers

These always run on every document, regardless of dynamic selection.

### parser_quality_auditor (PARSER)

**Stage**: preflight | **Search**: no

Checks the parsed artifacts for extraction quality before substantive review begins. Identifies
OCR errors, truncated text, garbled tables, missing footnotes, and other parser artifacts that
would corrupt downstream review. Blocking high-confidence findings stop the pipeline before
substantive reviewers run.

### crossref_auditor (CROSSREF)

**Stage**: review | **Search**: no

Audits internal cross-references specific to legal documents: `supra note N` and `infra note N`
targets, `id.` agreement with the immediately preceding citation, `hereinafter` definitions,
section and paragraph references, footnote anchor/text pairing, and references to annexes or
schedules not present in the document.

### citation_format_auditor (CITE)

**Stage**: review | **Search**: yes

Detects the citation style used by the document (Bluebook, OSCOLA, McGill Guide, ABNT NBR 6023,
or house style) and audits compliance: case citations (reporter, volume, first page, pinpoint,
year, court parenthetical), statute citations, treaty citations, secondary source citations,
signal usage errors, and `id.`/`supra`/`infra`/`hereinafter` format errors. Uses Legal Data
Hunter to verify source existence and citation details.

### grammar_auditor (GRAM)

**Stage**: review | **Search**: no

Copyediting and grammar audit: sentence-level clarity, punctuation, usage, consistency of
terminology and defined terms, and technical legal grammar. Findings appear only in the grammar
appendix of the final report unless they materially affect the meaning of a substantive claim.

---

## Optional Reviewers — Core

These are selected dynamically based on the document type and content signals.

### claim_evidence_auditor (CEA)

**Search**: no

Whether legal and factual claims are supported by the cited authorities and evidence: legal
propositions cited to authority that does not state them, overstated empirical claims, missing
citations for significant assertions, and construct mismatches between the cited source's
context and the claim's context.

### legal_argument_structure_auditor (IRAC)

**Search**: no

Logical and rhetorical structure of each legal argument: missing or underdeveloped IRAC/CREAC
components, rule statements not supported by cited authority, application sections that skip
from rule to conclusion without engaging the text or facts, conclusions that exceed the
application, de lege lata / de lege ferenda conflations, and normative claims presented as
descriptive holdings.

### precedent_auditor (PREC)

**Search**: yes — prefers Legal Data Hunter

Whether cited cases actually hold what the manuscript claims: cases cited for holdings they do
not contain, dicta cited as ratio without flagging, selective quotation, overruled or
distinguished authority cited without acknowledgment, and majority/concurrence/dissent
conflation. Uses Legal Data Hunter and jurisdiction-specific case law databases.

### statutory_interpretation_auditor (STAT)

**Search**: yes — prefers Legal Data Hunter

Quality of statutory and regulatory text analysis: inaccurate quotation, method mismatch
(textual vs. purposive), reliance on stale versions, purposive readings that exceed the
statute's scope, constitutional provisions applied without engaging settled interpretive
doctrine, and treaty text interpreted without engaging VCLT canons. Uses Legal Data Hunter
and official legislation portals.

### literature_auditor (LIT)

**Search**: yes — prefers Legal Data Hunter

Engagement with the secondary legal literature: overstated novelty claims, mischaracterization
of prior scholarship, failure to engage with directly relevant work, reliance on outdated
secondary sources, and misattribution of ideas. Grounds critiques in concrete works or marks
them `cannot_verify`.

### abstract_conclusion_consistency_auditor (CONSIST)

**Search**: no

Consistency between summary sections and the body: abstract or conclusion claims that overstate
or contradict the body, thesis stated in the introduction but not answered in the conclusion,
caveats acknowledged in the body but absent from the summary, policy recommendations that exceed
the analysis, and jurisdiction-specific findings inflated into universal assertions.

### scope_generalizability_auditor (SCOPE)

**Search**: no

Claims about the geographic, temporal, or doctrinal reach of the arguments: conclusions stated
as universal but grounded only in one jurisdiction's doctrine, historical context treated as
current, arguments developed in one legal tradition applied to another without acknowledgment,
and policy recommendations that exceed the analyzed jurisdiction or time period.

### jurisdiction_auditor (JUR)

**Search**: yes — prefers Legal Data Hunter

Jurisdictional accuracy: correct court or tribunal identified, applicable law in force in the
jurisdiction, federal/subnational conflation, treaty obligations attributed to non-ratifying
states, temporal jurisdiction errors, and cases cited from the wrong court tier. Uses Legal
Data Hunter and the UN Treaty Collection.

---

## Optional Reviewers — Pilot

These run only when the document has a clear, specific cue for the risk they audit. At most
two pilot reviewers are selected by default.

### comparative_law_auditor (COMP)

**Search**: yes — prefers Legal Data Hunter

Methodological quality of comparative legal analysis: unjustified comparator selection, missing
tertium comparationis, temporal asymmetry, false-friend translations, reliance on English-language
secondary sources about foreign law without primary verification, cherry-picked foreign
authorities, and legal transplant claims that ignore receiving-system adaptation.

### human_rights_framework_auditor (HR)

**Search**: yes — prefers Legal Data Hunter + HUDOC + UN Treaty Collection

Accuracy of human rights framework application: rights invoked without identifying the
applicable instrument and state obligations, treaty body output cited as binding, proportionality
analysis missing, margin of appreciation misapplied outside ECHR contexts, derogation clauses
ignored, non-derogable rights treated as limitable, regional instruments conflated with UN
treaty regimes, and state responsibility attributed without establishing required elements.

### institutional_context_auditor (INST)

**Search**: yes — prefers Legal Data Hunter

Material institutional and legal system context: court structure descriptions that are stale or
incorrect, regulatory framework claims that do not match current law, institutional facts that
affect interpretation, procedural rules attributed to the wrong institution, and chronology
errors in describing doctrine or institution evolution.

### logical_consistency_auditor (LOGIC)

**Search**: no

Internal logical coherence: conclusions that contradict earlier premises, circular arguments,
inconsistent use of legal terms across sections, equivocation, false dichotomies, inconsistent
positions between sections, and normative inconsistency (recommending X in one context and
not-X in an equivalent one without distinction). Reports only clear logical errors, not
stylistic choices or contestable normative positions.

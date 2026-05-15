# Legal Data Hunter Integration

## What Is Legal Data Hunter?

[Legal Data Hunter](https://legaldatahunter.com) is the live interface of the
[World Wide Law](https://github.com/worldwidelaw/legal-sources) open-source project — a
community-driven initiative that indexes 16M+ legal documents (case law, legislation, and
treaties) from 110+ countries. All source collection scripts are published under AGPL-3.0.

In this reviewer, Legal Data Hunter is the **primary external data source** for all
search-enabled reviewers. It allows reviewers to:

- verify whether a cited case exists and holds what the manuscript claims
- check the current text of statutes and regulations in their original jurisdiction
- confirm treaty ratification status and applicable reservations
- locate parallel authorities across jurisdictions for comparative analysis
- ground human rights framework claims in official instruments and treaty body output

## Claude Connector

Legal Data Hunter publishes an official Claude connector:

```
https://claude.com/connectors/legal-data-hunter
```

When running reviewer agents through Codex with search mode enabled, connecting Legal Data
Hunter gives the agent direct, structured access to the full indexed corpus without needing
to scrape individual court or parliament websites.

## How Search-Enabled Reviewers Use It

The following reviewers are configured with `"search": true` in `config/reviewers.json` and
should prefer Legal Data Hunter over generic web search:

| Reviewer | What it looks up |
|---|---|
| `precedent_auditor` | Case citations — full text, holding, subsequent treatment |
| `statutory_interpretation_auditor` | Statutory text in force at the relevant time |
| `jurisdiction_auditor` | Court structure, treaty ratification, jurisdictional facts |
| `citation_format_auditor` | Source existence, correct reporter, publication details |
| `comparative_law_auditor` | Foreign primary sources for comparator jurisdictions |
| `human_rights_framework_auditor` | Treaty instruments, ECtHR/IACtHR/ACHPR decisions, treaty body output |
| `institutional_context_auditor` | Court structure, agency mandate, regulatory timeline |
| `literature_auditor` | Secondary legal scholarship — existence and correct attribution |

## Source Priority

Reviewers should query sources in this order, defined in `config/data_sources.json`:

1. **Legal Data Hunter** — first choice for all jurisdictions it covers
2. **EUR-Lex** — for EU primary and secondary law and CJEU decisions
3. **HUDOC** — for ECtHR case law
4. **UN Treaty Collection** — for ratification status and treaty text
5. **Google Scholar (cases)** — fallback for case law not in the above

## Using Legal Data Hunter Outside of Codex

If you are running reviewer prompts manually or with a different LLM interface, you can
query Legal Data Hunter directly:

- **Web interface**: search by jurisdiction, document type, or keyword at legaldatahunter.com
- **GitHub**: browse or contribute collection scripts at github.com/worldwidelaw/legal-sources
- **API**: see the project's documentation for programmatic access

## Cannot Verify Protocol

If Legal Data Hunter and the fallback sources together cannot confirm or refute a legal claim,
the reviewer must set `issue_type: "cannot_verify"` and include a `cannot_verify_reason`
explaining which sources were checked and why verification was not possible. Do not guess;
do not assert based on training-data impressions of what the law says.

## Contributing Back

Legal Data Hunter is a community project. If a reviewer run surfaces a broken source, a
missing jurisdiction, or an error in indexed documents, consider opening an issue or
contributing a fix at:

```
https://github.com/worldwidelaw/legal-sources
```

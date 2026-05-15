# Legal Data Hunter Integration

## What Is Legal Data Hunter?

[Legal Data Hunter](https://legaldatahunter.com) is the live interface of the
[World Wide Law](https://github.com/worldwidelaw/legal-sources) open-source project — a
community-driven initiative that indexes 16M+ legal documents from 110+ countries. Coverage
includes case law, legislation, and treaties from EU Member States, Council of Europe members,
EFTA/EEA, Latin America, Asia-Pacific, Middle East & Africa, and more.

All collection scripts are published under AGPL-3.0 at
https://github.com/worldwidelaw/legal-sources.

## Claude Connector

Legal Data Hunter publishes an official Claude connector:

```
https://claude.com/connectors/legal-data-hunter
```

Adding this connector to your Claude or Codex session gives search-enabled reviewer agents
structured access to the full indexed corpus without manual web searches.

## Which Reviewers Use It

| Reviewer | `search` | What it looks up |
|---|---|---|
| `citation_format_auditor` | true | Source existence, correct reporter, publication details |
| `precedent_auditor` | true | Full case text, actual holding, subsequent treatment |
| `statutory_interpretation_auditor` | true | Statutory text in force at the relevant time |
| `jurisdiction_auditor` | true | Court structure, treaty ratification, jurisdictional facts |
| `comparative_law_auditor` | true | Foreign primary sources for comparator jurisdictions |
| `human_rights_framework_auditor` | true | Treaty instruments, ECtHR/IACtHR/ACHPR decisions, treaty body output |
| `institutional_context_auditor` | true | Court structure, agency mandate, regulatory timeline |
| `literature_auditor` | true | Secondary legal scholarship — existence and attribution |

## Source Priority

Defined in `config/data_sources.json`:

1. **Legal Data Hunter** — primary for all covered jurisdictions
2. **EUR-Lex** — EU primary/secondary law and CJEU decisions
3. **HUDOC** — ECtHR case law
4. **UN Treaty Collection** — ratification status and treaty text
5. **Google Scholar (cases)** — fallback for case law not above

## Cannot Verify Protocol

If Legal Data Hunter and all fallback sources cannot confirm or refute a claim, the reviewer
sets `issue_type: "cannot_verify"` and explains which sources were checked and why
verification was not possible. Reviewers never assert from memory when external verification
fails.

## Contributing to Legal Data Hunter

If a reviewer run surfaces a broken source, a missing jurisdiction, or a data quality issue
in Legal Data Hunter, consider contributing a fix:

```
https://github.com/worldwidelaw/legal-sources
```

The project welcomes developers, legal researchers, and anyone who can identify and verify
legal data sources from additional jurisdictions.

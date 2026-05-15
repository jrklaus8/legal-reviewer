# Extending the Reviewer

This page documents the main extension points for adding new reviewer types, adapting prompts,
and integrating new external data sources. The upstream extension guide at
`docs/extension_guide.md` has the full technical detail.

## Adding a New Reviewer

1. **Write a prompt template** in `prompts/templates/your_reviewer_audit.txt`. Follow the
   structure of any existing template: role declaration, parsed_dir and schema_path parameters,
   reviewer name and paper_id, focus list, per-finding requirements, and a process-notes ban.

2. **Add a schema for new finding types** in `schemas/` if your reviewer introduces issue_type
   or category values not covered by `reviewer_output.schema.json`.

3. **Register the reviewer** in `config/reviewers.json`. Specify:
   - `name`: snake_case reviewer name
   - `prompt`: filename of the template in `prompts/templates/`
   - `output`: JSON output filename (reviewer_name.json)
   - `id_prefix`: short uppercase prefix for finding IDs (e.g. `MYREV`)
   - `search`: true if the reviewer needs external data access
   - `enabled`: true
   - `normalization_role`: manuscript, reference, crossref, or copyedit
   - `stage`: preflight or review
   - `selection_policy`: mandatory or optional

4. **Update the reviewer_selection prompt** in `prompts/templates/reviewer_selection.txt` to
   add a selection rule for the new reviewer: what document type signals trigger it and what
   distinct risk it audits.

5. **Add normalization rules** in the normalization scripts if the new reviewer produces
   finding types that need deduplication logic.

6. **Add tests** in `tests/` for the new reviewer config entry, validation, and any new
   normalization rules.

## Adding an External Data Source

1. **Add an entry** in `config/data_sources.json` specifying the name, display name,
   description, URL, coverage list, and which reviewers should prefer it.

2. **Update the source_priority list** in `config/data_sources.json` to place the new source
   in the correct fallback order.

3. **Update relevant prompt templates** to mention the new source by name when describing
   where to look for external verification.

4. **Update `docs/legal_data_hunter_integration.md`** if the new source overlaps with or
   complements Legal Data Hunter's coverage.

## Adapting to a New Jurisdiction or Citation Style

The `citation_format_auditor` detects the citation style in use and applies its rules. To
add a new citation style:

1. Add the style name to the style-detection logic in the prompt template.
2. Add its key rules to the focus section of `prompts/templates/citation_format_audit.txt`.
3. If the style has jurisdiction-specific official primary sources, add those to
   `config/data_sources.json`.

## Forking for a Different Legal Domain

The architecture is generic. To adapt for a specific domain (e.g., patent law, administrative
law, international arbitration):

1. Replace the optional reviewer roster in `config/reviewers.json` with domain-specific
   reviewers following the pattern above.
2. Update `prompts/templates/reviewer_selection.txt` with domain-specific classification
   guidance and selection rules.
3. Update `AGENTS.md`, `README.md`, and `SKILL.md` with domain-specific descriptions.
4. Retain the four mandatory reviewers (parser_quality, crossref, citation_format, grammar)
   unchanged — they are domain-agnostic.

See `docs/extension_guide.md` for the full technical extension guide inherited from the
upstream [Ingar30/reviewer](https://github.com/Ingar30/reviewer) project.

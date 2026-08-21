# Run data contract

Each run contains UTF-8 JSON Lines files. Use one JSON object per line.

## `config.json`

Required keys:

```json
{
  "journal": "Journal name",
  "journal_url": "https://example.org/journal",
  "period": "6m",
  "start_date": "2026-01-23",
  "end_date": "2026-07-23",
  "date_rule": "first_publication_date",
  "timezone": "Asia/Shanghai",
  "article_types": "default_scientific_content",
  "output_language": "zh-CN",
  "created_at": "ISO-8601 timestamp"
}
```

## `inventory.jsonl`

Required for every record:

```json
{
  "article_id": "doi:10.xxxx/example",
  "title": "Article title",
  "url": "https://...",
  "doi": "10.xxxx/example",
  "canonical_date": "2026-06-01",
  "status": "included",
  "article_type": "research-article",
  "discovery_source": "official archive",
  "discovery_page": "https://...",
  "access_status": "abstract_conclusion",
  "accessed_at": "2026-06-02T10:30:00+08:00",
  "access_url": "https://...",
  "authors": ["A. Author"],
  "online_date": "2026-05-20",
  "issue_date": "2026-06-01",
  "volume": "10",
  "issue": "4",
  "abstract": "...",
  "author_keywords": ["..."],
  "discovery_notes": []
}
```

Allowed `status`: `included`, `excluded`, `uncertain`.

Allowed `access_status`: `abstract_conclusion`, `abstract_only`, `metadata_only`, `failed`, `unknown`.

`access_status` describes what the agent actually accessed, not whether the article is nominally open access. `unknown` is permitted during discovery but must be resolved before the final strict audit.

## `reading-notes.jsonl`

Required for each included article:

```json
{
  "article_id": "doi:10.xxxx/example",
  "reading_level": "abstract_conclusion",
  "source_url": "https://...",
  "accessed_at": "2026-06-02T10:30:00+08:00",
  "sections_read": ["Title", "Abstract", "Keywords", "Conclusion"],
  "research_focus": "...",
  "abstract_text": "...",
  "author_keywords": ["..."],
  "key_findings": ["..."],
  "conclusion": "...",
  "open_codes": ["article-derived phrase", "method or population code"],
  "topics": ["inductively merged theme"],
  "keywords": ["..."],
  "evidence_locations": ["Abstract", "Conclusion"],
  "confidence": "high",
  "notes": ""
}
```

Allowed `reading_level`: `abstract_conclusion`, `abstract_only`, `metadata_only`, `failed`.

Allowed `confidence`: `high`, `medium`, `low`.

Do not store long copied passages. `abstract_text` and `conclusion` may be concise faithful paraphrases rather than copied text. `evidence_locations` may name only the permitted elements: Title, Abstract, Keywords, or Conclusion.

Access-label rules:

- `abstract_conclusion`: require the complete abstract and conclusion, their article source URL, and `Title`, `Abstract`, and `Conclusion` in `sections_read`.
- `abstract_only`: require the complete abstract source URL plus `Title` and `Abstract` in `sections_read`; use this when a conclusion cannot be accessed.
- `metadata_only`: do not populate scientific findings that were not present in metadata.
- `failed`: record the failed URL and reason in `notes`; do not infer content.

This workflow deliberately has no `full_text` level. Do not inspect Methods, Results, figures, tables, supplements, or other body sections merely because they are accessible. Missing author keywords should be an empty list, not model-generated keywords; derived analytic keywords belong in `keywords`.

Create open codes article by article before forming themes. Populate `topics` only after the corpus-wide strict audit and second-cycle clustering.

## `frontier-sources.jsonl`

```json
{
  "source_id": "doi:10.xxxx/frontier",
  "topic": "...",
  "title": "...",
  "url": "https://...",
  "doi": "10.xxxx/frontier",
  "published_date": "2026-01-01",
  "source_type": "systematic-review",
  "role": "established-progress",
  "claim_supported": "...",
  "limitations": ["..."],
  "reading_level": "abstract_conclusion"
}
```

Apply the same summary-element boundary to frontier sources. If a conclusion is unavailable, use `abstract_only`; do not upgrade a source based on open-access status.

Allowed `role`: `established-progress`, `emerging-progress`, `contradictory-evidence`, `bottleneck`, `benchmark`, `consensus`.

## `discovery-log.jsonl`

Record every archive, issue, search, or index page used:

```json
{
  "url": "https://...",
  "source": "official archive",
  "visited_at": "ISO-8601 timestamp",
  "visible_count": 25,
  "date_min": "2026-05-01",
  "date_max": "2026-07-23",
  "pagination_complete": true,
  "notes": ""
}
```

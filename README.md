# checkcitations — Citation Verification Methodology & Benchmarks

Public evaluation summary, verdict specification, and benchmark results behind **[checkcitations.com](https://checkcitations.com/)**, a free academic reference checker that verifies bibliographies against **Crossref**, **OpenAlex**, **DataCite**, and a daily mirror of the **Retraction Watch** database.

## What It Checks

For every pasted reference — or client-side parsed `.docx`, PDF, `.bib`, or `.ris` file (the file is read inside the browser and never uploaded):

1. **Existence** — Resolves DOIs via Crossref → DataCite → `doi.org`, or searches OpenAlex + Crossref by title and authors when no DOI is present.
2. **Field-by-field accuracy** — Compares authors, year, journal (including standard abbreviations), volume, first page, and verifies that any cited DOI actually belongs to the cited paper rather than a neighbouring entry.
3. **Retractions & Expressions of Concern** — Checks live Crossref publisher notices plus a daily mirror of Crossref's open Retraction Watch dataset (68,800+ DOI-indexed retraction records, including retraction reasons).
4. **Formatting & BibTeX checks (optional dedicated pages)** — Plain-text formatting rules for [APA 7](https://checkcitations.com/apa-citation-checker/), [MLA 9](https://checkcitations.com/mla-citation-checker/), [Harvard](https://checkcitations.com/harvard-referencing-checker/), and [BibTeX `.bib` validation](https://checkcitations.com/bibtex-checker/) (missing required fields, duplicate keys, unclosed braces, URL-formatted DOIs).

## Core Guarantees

- **Retracted papers are never marked verified.** Even when every bibliographic detail matches, a retracted or withdrawn paper is always flagged red with the retraction date, Retraction Watch reasons, and notice link.
- **Unindexed non-journal works are never called fake.** Books, theses, government/NGO reports, web pages, preprints, and non-Latin works without a matching registry record return `can't verify` (grey).
- **Upstream errors never become "not found".** Network timeouts, HTTP 429 rate limits, or incomplete retraction lookups return `review` (failed lookup) rather than flagging a real citation as missing.
- **Evidence-first verdicts.** Every matched record links directly to its public `doi.org` record so readers can verify the result by hand.

## Automated Evaluation Benchmarks

Before engine changes ship, the matching and comparison pipeline is tested against generated holdout sets built from random Crossref and OpenAlex records **with all DOIs stripped** (forcing full title/author retrieval and field comparison). Scoring is strict: both the verdict and the exact set of mismatched fields (no missing flags and no false extra flags) must match.

| Benchmark Set | Scope | Score |
|---|---|---|
| Journal articles (6 sets, 410 entries) | Clean entries, single-field perturbations (year, first author, journal), fabricated titles, retractions, and expressions of concern across APA, MLA, Chicago, Harvard, Vancouver, and IEEE | **409 / 410** |
| Retraction subset (50 retracted papers) | Matching retracted journal articles with no DOI given and flagging them red | **49 / 50** |
| Non-journal holdout (2 sets, 116 entries) | Books, theses, arXiv preprints, non-Latin articles, web pages, reports, and synthetic book titles (0 of 96 real non-journal items mislabelled red) | **113 / 116** |

Structured benchmark metadata is available in [`benchmarks/summary.json`](benchmarks/summary.json).

## Known Limitations

- Checks the reference list itself; does not match in-text citations against the bibliography.
- Plain-text formatting checks cannot inspect italics, hanging indents, or alphabetical sorting lost on paste.
- Very recent publications or retractions appear once registered by the publisher or added to Retraction Watch.
- A verification verdict is a prompt to inspect the linked scholarly record, not proof that a paper supports a given claim.

## Links

- Web app (free: 60 refs/day without signup, 200/day with a free account): https://checkcitations.com/
- BibTeX `.bib` checker: https://checkcitations.com/bibtex-checker/
- Retraction checker: https://checkcitations.com/retraction-checker/
- Fake / AI citation checker: https://checkcitations.com/fake-citation-checker/
- Reference checker (field-by-field): https://checkcitations.com/reference-checker/
- DOI checker & bulk DOI lookup: https://checkcitations.com/doi-checker/
- About, data sources & full methodology: https://checkcitations.com/about/
- Contact / bug reports: hello@checkcitations.com

# Academic Citation Verification Checklist & Reference Audit Guide (2026)

> An open, practical reference verification checklist for graduate students, researchers, LaTeX/Overleaf authors, and journal reviewers to catch fabricated ChatGPT DOIs, chimera citations, and retracted papers before submission.
>
> **Live Batch Verification Tool:** [CiteDig AI Citation Checker](https://citedig.com/citation-checker) · [Academic Source Finder](https://citedig.com/source-finder)

## Why Formatting Checkers Are Not Enough

Tools like Grammarly, Word Editor, and reference managers (Zotero, EndNote, Mendeley) validate punctuation and citation style (APA 7th, MLA 9th, Chicago, BibTeX), **not** whether an AI-generated paper actually exists. A hallucinated citation with a synthetic `10.xxxx/xxxx` DOI will pass a grammar checker with zero warnings.

Read the full breakdown: [Does Grammarly Check If Citations Are Real? (2026)](https://citedig.com/blog/does-grammarly-check-fake-citations)

## The 4-Step Cross-Database Verification Protocol

1. **Resolve Identifiers (`DOI` / `PMID` / `arXiv`):** Test every DOI at `https://doi.org/<DOI>` and verify the landing page title and author list match your citation verbatim.
2. **Cross-Check Titles Across Multiple Registries:** Query **OpenAlex**, **CrossRef**, **PubMed**, **Europe PMC**, **DataCite**, and **arXiv** in parallel so preprints and multilingual (including GB/T 7714) papers are not falsely flagged.
3. **Audit Authors, Year & Venue:** Verify the first author surname, co-author order, and journal/conference name. Allow a 1-year publication difference only when Online First precedes the print issue year.
4. **Screen for Retractions:** Check every citation against official retraction flags before submission, and replace any fabricated or retracted entry using a verified primary peer-reviewed paper.

## Disciplinary Coverage of the 6 Core Open Scholarly Registries

| Registry | Primary Coverage | Core Identifiers |
| :--- | :--- | :--- |
| **OpenAlex** | 250M+ multidisciplinary works, global & multilingual journals, retraction flags | DOI, OpenAlex ID, ORCID |
| **CrossRef** | Official publisher DOI registration & cross-language `original-title` metadata | DOI |
| **PubMed / Europe PMC** | Biomedical, clinical medicine, life sciences, open-access abstracts | PMID, PMCID, DOI |
| **arXiv** | Computer science, AI/ML, physics, mathematics preprints | Versioned arXiv ID |
| **DataCite** | Research datasets, software, theses, institutional repositories | DOI |

## Helpful Guides & Free Tools

- **Batch Verify PDF / DOCX / BibTeX / RIS (up to 50 refs):** [CiteDig Citation Checker](https://citedig.com/citation-checker)
- **Find Real Peer-Reviewed Papers for Any Claim:** [CiteDig Academic Source Finder](https://citedig.com/source-finder)
- **2026 Tool Benchmark:** [Best AI Citation Checkers in 2026: 6 Tools Compared](https://citedig.com/blog/best-ai-citation-checkers-2026)
- **Overleaf & LaTeX Guide:** [How to Verify BibTeX References in LaTeX & Overleaf](https://citedig.com/blog/verify-bibtex-references-latex)
- **Chimera Detection Guide:** [What Are Chimera Citations? How to Detect Them](https://citedig.com/blog/detect-chimera-citations-in-research)
- **APA 7th Checklist:** [APA 7 Reference Verification Checklist (2026 Guide)](https://citedig.com/blog/apa-7-reference-verification-checklist)

Maintained by [CiteDig](https://citedig.com) — AI Citation Checker & Academic Source Finder.

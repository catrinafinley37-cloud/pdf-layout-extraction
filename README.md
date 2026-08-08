# PDF Layout-Based Text Extraction Pipeline

A coordinate-based extraction pipeline that parses structured term–definition data out of a visually complex, multi-column PDF with no delimiters, no exportable format, and no API — using word-level position data instead of pattern matching.

## Overview

Some source documents don't hand you clean, delimited data. This project builds a pipeline that reconstructs structure from a PDF where the only real signal is *where text sits on the page* — column position and vertical spacing — rather than any explicit markup. It was developed against a two-column, 46-page reference document, but the underlying approach applies to any layout-driven, non-tabular PDF: reports, catalogs, glossaries, or scanned forms where content is visually organized but not machine-structured.

## Problem

The source PDF has vocabulary terms and definitions arranged in two visual columns, grouped under chapter and section headers, with no consistent delimiter, no accompanying export format, and definitions that sometimes wrap across multiple lines or spill across page breaks. The goal: turn this into a clean, structured dataset — one row per entry, with full chapter/section context — suitable for downstream filtering, sorting, and analysis.

## Approach

**First attempt (abandoned):** extract plain text and apply regular expressions. This is a reasonable starting point for delimited or single-column text, but it failed here for a specific reason: text-only extraction discards visual layout. Column position, indentation, and line grouping — the only cues separating a term from its definition — don't survive the conversion to plain text. Terms and definitions from separate columns were interleaved unpredictably, and no amount of additional pattern refinement could recover a relationship that the extraction step had already destroyed.

**Final approach:** extract text with positional metadata intact (`pdfplumber`, word-level `x0`/`top` coordinates) and reconstruct structure from that data directly:
- **Horizontal position (`x0`)** distinguishes headers, terms, and definitions — each occupies a stable, distinct horizontal band across the document.
- **Vertical spacing (`Δy`)** distinguishes wrapped text within a single entry from the start of a new one.

This wasn't a one-pass design — several edge cases only surfaced during validation against real output, not during initial planning, and each required a targeted structural rule rather than a one-off patch:

> *The diagram below is a constructed reference — built to illustrate two specific layout challenges encountered during development, not a reproduction of the actual source document or its content. All text shown is placeholder.*

![Illustrative diagram of layout edge cases and their resolution](images/edge-case-mockup.png)

*Reference diagram illustrating two edge cases handled during iterative development: entries spanning a page break, and inline text rendered at a different font size than surrounding content. Both required structural detection rules beyond the initial x0/Δy logic — refined over several validation passes, not solved in the first implementation.*

## Result

![Total vocabulary entries extracted](images/total-entries.png)

*Final entry count after a full pipeline run across all 46 pages.*

580 structured entries extracted, each with complete chapter and section context, one row per entry — ready for direct use in sorting, filtering, or downstream analysis.

![Δy threshold validation](images/delta-y-validation.png)

*Empirical validation of the vertical spacing threshold: wrapped text (~17px) and new entries (≥30px) separate cleanly across the full document, confirming the threshold rather than assuming it.*

![Entries by chapter](images/audit-counts-by-chapter.png)

*Structural audit confirming extracted entries map cleanly and completely to the document's real chapter boundaries — a check against silent data loss, not just a raw count.*

## Data & Licensing Note

This pipeline was developed against content from a proprietary online textbook platform, accessed through a paid course subscription. Per the platform's terms of use, extracted content is not reproduced in this repository — results above are shown as aggregate metrics and validation output only, not as source text. The edge-case diagram above is a constructed illustration using placeholder text for the same reason.

## Tech Stack

Python · pdfplumber · pandas · regular expressions (limited to header detection only)

## Notebook

Full pipeline, including validation and diagnostic tooling: [`pdf-layout-extraction-pipeline.ipynb`](pdf-layout-extraction-pipeline.ipynb)

## Development Note

AI assisted with code drafting, documentation, and the illustrative diagram above. Architecture decisions, threshold validation (see the Δy breakdown and structural audit), and edge-case identification were directed and verified against the source document throughout.

## Background

Developed as part of the MSBA program at Gonzaga University (Fundamentals of Technology for Business Analytics).

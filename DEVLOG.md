# Devlog

Short, dated notes on what actually got built and verified. Failures stay in.

## 2026-11-30

- Verity: the document-ingest lane passed its blind reader bar and was installed on the development instance. Session answers were unchanged by construction; the document lane is what moved.
- Psi, my in-house fine-tune for structured judgment: a training-data construction flaw was making two different teacher models misread swapped statement pairs as contradictions, dropping 15.4% of one class. Fixed the rubric, not the data. Drop rate after the fix: 1.77%, and all build gates pass.

## 2026-11-29

- veritymcp.tech verified in Google Search Console; sitemap submitted and the homepage is indexed. datafort.ltd research and architects pages indexed, with www consolidated onto the apex domain.
- Verity: an independent audit of the wider codebase (run by a different model family than the one that built it) found 4 critical, 11 major, and 10 minor issues. Core arithmetic checked out clean. Fixes were installed and verified with a 24-case must-fail suite, 24/24 passing.
- Research corpus passed 140 entries, each claim-checked before filing.

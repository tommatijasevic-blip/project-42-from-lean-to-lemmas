# Project 42 — From Lean to Lemmas

**A Human-Readable Reconstruction of Alpöge’s Proof of GRH for Dirichlet L-Functions**

Version 42.2 · First edition · Open for expert review  
Editor: Tomislav R. Matijasevic

This project seeks to make a formally verified mathematical argument accessible in conventional mathematical language. It follows the shorter grh-lean formalization at commit [72fead1](https://github.com/lsernau/grh-lean/tree/72fead102f663d5c7a407964a13dc0cf9d977207), produced by Luke Sernau and colleagues at Anthropic with Claude, based on Levent Alpöge’s proof with Claude.

**Status:** This is a reconstruction of an existing formal proof, not a new proof or an independently certified classical proof. Hypothesis 2.1 and obligations O1–O6 remain open for expert review. The independent round-trip Lean experiment formally checked selected conditional reasoning, not the entire construction.

## Read and review

The frozen edition contains an English paper and six AI-assisted translations. The Readers ZIP includes the paper, Supporting Arguments (Supplement A), Source Concordance (Supplement B), whiteboards, and the editor’s personal note. The Research ZIP also includes the 104-task classical proof library, Supplement D (independent derivations and cross-checks), Supplement E (round-trip formal verification) and the mathematical laboratory.

**Permanent research record:** [10.5281/zenodo.25588511](https://doi.org/10.5281/zenodo.25588511). The final edition is identified by version 42.2 and the exact hashes in SHA256SUMS.txt.

## Contribute

See [CONTACT.md](CONTACT.md) for the review template. Report one issue at a time, citing the version, document, page and theorem or equation. We welcome proof corrections, missing hypotheses, independent derivations, source-locator fixes and expert-review contributions. Please distinguish a translation error or missing interface from a defect in the original formal proof.

## Attribution and license

The original mathematical proof is Alpöge’s with Claude. This reconstruction was developed with extensive AI assistance (Claude, GPT, Grok, Gemini) under the editor’s direction. No priority claim or human specialist certification is made. See the repository LICENSE and CITATION.cff, and the LICENSES/ directory in each release archive, for licensing, provenance and citation details. Original written work is CC BY 4.0 to the extent rights are held; project software is CC0; third-party terms remain intact.


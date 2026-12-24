# Reporting a correction

Version 42.2 is the first edition of *From Lean to Lemmas*, corrected after its post-release review and the editor's final instructions, and open for expert review. We invite the academic mathematics, science and computer-science communities to review it, and we will credit accepted corrections in later editions.

**Where to send it.** Send your report through the contact given where this edition is published.

**Where to start.** Supplement A, Module 34, §5, states the six open obligations, O1–O6; the paper's §9 summarizes them. Module 34, §§1–4, Module 33 and Appendices A–K of the classical reduction are written arguments on stated premises, and checking them is useful in its own right. Every source key in Supplement A, such as [M34.12], is listed in Supplement B with a declaration name and its line in lsernau/grh-lean at commit 72fead102f663d5c7a407964a13dc0cf9d977207.

**What to send.** Please report one problem at a time, with:

1. **Version:** 42.2.
2. **Document and edition:** the paper, Supplement A or Supplement B; and the edition you read (PDF, Word, Markdown, plain text or LaTeX, or one of the six translations, which the English edition governs).
3. **Locator:** the page, and the section, theorem, proposition, lemma or equation. For a statement about the formal proof, add the Supplement B key or the Lean file and line at commit 72fead1.
4. **Kind:** a mathematical error, a gap in an argument, a wrong citation or locator, a notational problem, or a typographical error.
5. **The exact problem:** what the text says, and why it is wrong or incomplete.
6. **Counterexample or proof:** a counterexample to the statement, or a proof of the missing step, if you have one.
7. **Downstream effect:** which later statements depend on it, if you know.
8. **Attribution:** how you would like to be credited, or that you prefer not to be named.

A template you can copy:

```
Version: 42.2
Document and edition:
Locator (page; section, proposition, lemma or equation; Supplement B key or Lean file:line at 72fead1):
Kind (mathematical error / gap / citation or locator / notation / typography):
The exact problem:
Counterexample or proof:
Downstream effect:
Attribution:
```

Each report is checked against the text, the cited literature and the pinned source. The research package's `REVIEWING.md` gives the same guidance and explains how reports are handled.

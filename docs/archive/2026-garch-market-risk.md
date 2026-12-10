---
title: "Forecasting Market Risk from Scratch: Revising GARCH into an Asymmetric, Heavy-Tailed Model for Value-at-Risk"
status: Coursework
date: "2026-10-12"
venue: "DS 623: Math and Statistics for Data Science (MS Data Science), School of Technology & Computing, City University of Seattle"
authors:
  - Clark Ngo
  - Manas Teja Katakam
tags:
  - volatility-modeling
  - GARCH
  - GJR-GARCH
  - value-at-risk
  - maximum-likelihood
  - NumPy
pdf_link: /research/pdfs/ngo-2026-garch-market-risk.pdf
code_repo: https://github.com/clarkngo/garch-market-risk
bibtex: |
  @misc{ngo2026garch,
    title        = {Forecasting Market Risk from Scratch: Revising GARCH into an Asymmetric, Heavy-Tailed Model for Value-at-Risk},
    author       = {Ngo, Clark Jason and Katakam, Manas Teja},
    howpublished = {Course project, DS 623, City University of Seattle},
    year         = {2026}
  }
abstract: >
  Derives GARCH(1,1) from first principles, implements it and its
  maximum-likelihood fitting in NumPy with a hand-written Nelder–Mead
  optimizer, and tests it as a daily Value-at-Risk model on real US
  market returns from the Kenneth R. French Data Library (fit on
  1990–2014, test on 2015–Aug 2026, including the 2020 COVID crash).
  The two assumptions that fail, equal reaction to good and bad news
  and normal shocks, are revised into GJR-GARCH(1,1) with Student-t
  errors. On 2,932 unseen test days the revised model breaks its 1%
  limit 51 times (about 29 expected) against 60 for the original,
  only 2 times during Feb–Apr 2020 against 6 for the original and 12
  for a naive past-year rule, and has the best out-of-sample fit of
  six models (−log L per day 1.287 vs 1.337). Both GARCH models pass
  the 5% backtests; at 1% every model still fails, so the revision
  narrows the gap without closing it. The fitted α is near 0 while
  γ ≈ 0.14, so in this data only bad days push risk up. A companion
  GitHub Pages portal replays the 2020 crash and other periods in an
  in-browser Value-at-Risk lab.
---

<PaperMeta />

## Notes

Final term project for DS 623, MS in Data Science, City University of
Seattle. Completed December 2026.

- Project portal, paper and interactive lab: [clarkngo.github.io/garch-market-risk](https://clarkngo.github.io/garch-market-risk/)
- Source repo: [github.com/clarkngo/garch-market-risk](https://github.com/clarkngo/garch-market-risk)
- Slides: [DS 623 GARCH market risk deck](https://clarkngo.github.io/garch-market-risk/presentations/ds623-garch-market-risk.html)
- Defense and study guide (plain-language explanations, quizzes): [defense-guide.html](https://clarkngo.github.io/garch-market-risk/presentations/defense-guide.html)

Videos:

- [Narrated walkthrough](https://clarkngo.github.io/garch-market-risk/assets/video/garch-walkthrough.mp4) (3 min): lab, code, tests, study-guide simulator and the COVID-crash animation
- [Narrated code walkthrough](https://clarkngo.github.io/garch-market-risk/assets/video/code-walkthrough.mp4) (4 min): the variance recursion, likelihood, optimizer, quantiles and backtests

Everything (likelihoods, optimizer, quantiles, backtests) is written
from scratch with NumPy, with no SciPy and no GARCH library. The date
above is the repository's creation date.

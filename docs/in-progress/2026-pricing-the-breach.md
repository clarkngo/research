---
title: "Pricing the Breach: How Markets React to SEC Item 1.05 Cyber Incident Disclosures"
status: Active WIP
date: "2026-12-28"
venue: "Target: CyAD 2027 Summit (NCyTE Center), proposal in preparation"
authors:
  - Clark Ngo
tags:
  - cybersecurity
  - event-study
  - GARCH
  - financial-risk
  - SEC-disclosure
  - critical-infrastructure
pdf_link: null
code_repo: https://github.com/clarkngo/pricing-the-breach
bibtex: null
abstract: >
  Since December 2023, U.S. public companies must disclose material
  cybersecurity incidents on Form 8-K Item 1.05 within four business
  days. This study collects all 61 original Item 1.05 filings from SEC
  EDGAR and measures the market response with a market-model event
  study (SPY benchmark), GARCH(1,1)-t volatility forecasts, a GARCH-X
  model with an event dummy in the variance equation, and a placebo
  test on the same firms. Preliminary findings (41 firms, microcaps
  excluded): disclosures move the price, not the risk. The mean 3-day
  abnormal return is -2.3% (t = -3.9) and 80% of reactions are
  negative, while placebo dates show no significant move. Volatility
  after the filing is no higher than the GARCH forecast or the placebo
  windows (paired p = 0.31).
---

<PaperMeta />

## Notes

- Live results page: [clarkngo.github.io/pricing-the-breach](https://clarkngo.github.io/pricing-the-breach/)
- Source repo and data: [github.com/clarkngo/pricing-the-breach](https://github.com/clarkngo/pricing-the-breach)
- Venue: [CyAD 2027 Call for Proposals](https://www.ncyte.net/resources/events/cyad-summit-cybersecurity-across-disciplines/cyad-call-for-proposals)

Results are preliminary: sector splits are small, and the sample does
not yet include cyber-related Item 8.01 filings, which the SEC's May
2024 guidance directed non-material incidents toward. This entry stays
`Active WIP` until that extension and a fuller write-up exist.

The pipeline, analysis, and results page were built with Claude
(Anthropic) via Claude Code, while the author directed the research
question, reviewed the methodology, and is responsible for the final
content.

---
title: "Agentic Fraud Mining: Combining Local LLM Orchestration with Anomaly Detection for Privacy-Preserving Financial Log Analysis"
status: Coursework
date: "2026-10-12"
venue: "DS 520: Data Mining (MS Data Science), School of Technology & Computing, City University of Seattle"
authors:
  - Clark Ngo
  - Bhargavi Udari
  - Mrunali Manohar Vaidya
  - Yashasree Duggiempudi
tags:
  - data-mining
  - fraud-detection
  - anomaly-detection
  - LLM-agents
  - open-weight-models
  - privacy
pdf_link: /research/pdfs/ngo-2026-agentic-fraud-mining.pdf
code_repo: https://github.com/clarkngo/agentic-fraud-miner
bibtex: |
  @misc{ngo2026agenticfraud,
    title        = {Agentic Fraud Mining: Combining Local LLM Orchestration with Anomaly Detection for Privacy-Preserving Financial Log Analysis},
    author       = {Ngo, Clark Jason and Udari, Bhargavi and Vaidya, Mrunali Manohar and Duggiempudi, Yashasree},
    howpublished = {Course project, DS 520, City University of Seattle},
    year         = {2026}
  }
abstract: >
  Pairs classical anomaly detection with a locally hosted LLM agent for
  fraud triage, so that alerts come with explanations and no
  transaction data leaves the machine. Isolation Forest and Local
  Outlier Factor (label-free) are compared with a supervised
  gradient-boosted reference on leak-free behavioral features
  (balance-drain ratio, 24-hour velocity, fan-in, amount z-score) and a
  chronological 70/30 split of 27,632 synthetic transactions that
  follow the PaySim mobile-money schema. Each of the top 16 Isolation
  Forest alerts is then investigated by qwen2.5:7b in Ollama, which
  sees only pseudonymized account IDs, calls four read-only,
  Pydantic-validated Pandas tools, and returns a schema-constrained
  audit report. Isolation Forest was the strongest label-free detector
  (PR-AUC 0.485, 12 of its top 16 alerts were fraud) against 0.957 for
  the supervised reference, while LOF was close to random (0.017). The
  agent's 5 FRAUD verdicts were all correct (precision 1.00, recall
  0.42); it escalated the other 11 alerts, including all 4 legitimate
  ones, to human review, at about 136 seconds per case. A hand review
  found well-formed, mostly grounded reports, but also conclusions that
  contradicted the agent's own tool output, partly because
  pseudonymization hid the difference between merchant and customer
  accounts. The agent is best used as decision support for analysts,
  not as a replacement.
---

<PaperMeta />

## Notes

Final team project for DS 520, MS in Data Science, City University of
Seattle. Completed December 2026.

- Project page and interactive anomaly explorer: [clarkngo.github.io/agentic-fraud-miner](https://clarkngo.github.io/agentic-fraud-miner/)
- Source repo: [github.com/clarkngo/agentic-fraud-miner](https://github.com/clarkngo/agentic-fraud-miner)
- Slides: [HTML deck](https://clarkngo.github.io/agentic-fraud-miner/slides.html) and the [final presentation (PPTX)](https://github.com/clarkngo/agentic-fraud-miner/blob/main/paper/DS520%20TP04%20ClarkNgo%20BhargaviUdari%20MrunaliVaidya%20YashasreeDuggiempudi.pptx), which includes a code and demo walkthrough video

Video:

- [Narrated walkthrough](https://clarkngo.github.io/agentic-fraud-miner/assets/video/agentic-fraud-mining-walkthrough.mp4) (3 min): the code (features, detectors, the agent's tools, pseudonymization and investigation loop), a benchmark run, one live agent audit, and the interactive dashboard

Roles: Clark Ngo designed and built the prototype, ran the
experiments, and wrote the Introduction, Background, and Conclusion;
Bhargavi Udari wrote the Methodology; Mrunali Manohar Vaidya wrote the
Implementation; Yashasree Duggiempudi wrote the Evaluation and
Discussion.

All results come from one run on a seeded synthetic dataset that
follows the PaySim schema; evaluation on the full PaySim dataset is
future work. The dashboard also compares the agent with a rule-based
auditor, but that auditor encodes the synthetic generator's own fraud
typology, so it serves as an upper-bound oracle rather than a fair
competitor. The date above is the repository's creation date.

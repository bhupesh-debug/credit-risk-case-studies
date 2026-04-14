# Credit Risk Case Studies

> Consultant-style credit risk analysis write-ups: real business problems, structured thinking, actionable recommendations.

Each case follows the same structure a senior credit officer or risk consultant would use:
**Problem → Data → Approach → Analysis → Recommendation → Limitations**

These aren't tutorials — they're documented investigations into credit risk questions with actual conclusions and explicit acknowledgment of what the analysis *cannot* answer.

---

## Case Index

| # | Title | Domain | Key Question |
|---|---|---|---|
| 01 | Leveraged Loan Deterioration Anatomy | Credit Analysis | What signals precede a leveraged borrower's downgrade — and how early? |
| 02 | Portfolio Stress Test Under Rate Shock | Portfolio Risk | How does a +300bp rate shock propagate through a leveraged loan portfolio? |
| 03 | Covenant Breach Prediction vs. Detection | Risk Monitoring | Can we predict a covenant breach before the certificate arrives? |

---

## Structure of Each Case

```
case-XX-title/
├── README.md          ← Full write-up (consultant brief format)
├── analysis/
│   └── analysis.py    ← Reproducible Python analysis
├── data/
│   └── sample.csv     ← Synthetic data
└── output/
    └── findings.md    ← Findings summary
```

**Why this format:** Credit risk analysis lives and dies by the quality of its reasoning — not just its conclusions. Each case documents what assumptions were made, what the data couldn't answer, and what the analyst would do differently with more information. That's the standard regulators and senior credit committees hold risk analysis to.

---

## About

Built by **Bhupesh Chandra Dimri** — 11+ years in financial operations and credit risk analytics, M.S. Accounting Analytics & Data Technology (Pace University, 2025), CPA Candidate.

[LinkedIn](https://linkedin.com/in/bhupeshdimri) · [Email](mailto:bhupesh7cd@gmail.com)

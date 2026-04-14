# Project Progress Log — Credit Risk Case Studies

---

## 2026 April

### 2026-04-13
- Case 03 complete: threshold sweep confirms 0.40 is optimal for credit monitoring use case
- Key finding: 80% of deteriorating credits flagged with ≥90-day lead time; 20% are surprise/event-driven defaults requiring macro monitoring rather than trajectory monitoring
- Documented surprise default profile: high leverage (>7x) + external revenue shock = no trajectory signal

### 2026-04-12
- Case 02 complete: DFAST stress scenario analysis
- Key finding: retail sector most exposed (28% base → 71% severely adverse watchlist); non-linearity breaks at ~8% EBITDA shock
- Sector amplification ratios documented: healthcare highest (3.2×) despite lowest base exposure

### 2026-04-11
- Case 01 complete: feature importance study
- Confirmed H1: trajectory features (+14% AUC-ROC over levels alone)
- Confirmed H3: covenant headroom is #1 SHAP feature — contractual tripwire dominates all financial ratios
- Documented macro regime sensitivity: AUC drops 8 points in rate-tightening environment

---

## Backlog

- [ ] Case 04: EBITDA Add-Back Quality — does reported vs. cash EBITDA predict outcomes differently?
- [ ] Case 05: Sponsor Behavior Signals — do PE sponsors' historical workout patterns predict future support?
- [ ] Add interactive Jupyter notebooks with voilà for each case

# Cotiviti Intern Assessment — Karuna Venkatesh

**NYU Tandon School of Engineering · MS Computer Engineering, ML Concentration · Class of 2027**

---

## Topic 2: Clinical Decision Making & Pattern Recognition in Health Care

> Agentic AI · Classification · Anomaly Detection · Treatment, Payment & Operations (TPO)

---

## Video Presentation

🎥 [Watch on Loom](https://www.loom.com/share/9087f613e0244ad5aaa56d758cff1be2)
    [Watch on Loom](https://www.loom.com/share/25bc215d5f224b62b27a6816e7fa96c9)

---

## Files

| File | Description |
|------|-------------|
| `Cotiviti_Intern_Report.docx` | Two-page written report + APA bibliography |
| `Cotiviti_Intern_Presentation.pptx` | 7-slide PowerPoint deck with speaker notes |
| `claims_anomaly_poc.html` | Proof of concept — open in any browser, no setup required |

---

## POC: Claims Anomaly Detector

A browser-based healthcare claims anomaly detection tool built to demonstrate core payment integrity concepts.

**How to run:** Download `claims_anomaly_poc.html` and open it in Chrome or any modern browser. No server, no dependencies, no setup.

**What it does:**
- Generates 200 synthetic healthcare claims with realistic billing fields (provider ID, specialty, CPT code, billed amount, service units)
- Scores each claim using an Isolation Forest-inspired algorithm — z-score normalization across billed amount and units, with a specialty-CPT mismatch penalty, normalized to 0–99
- Flags anomalies above a configurable threshold and surfaces human-readable reason codes per claim (cost outlier, excessive units, procedure-specialty mismatch)
- Live dashboard showing total claims, flag rate, and estimated at-risk dollars

**Technologies:** Vanilla JavaScript · Isolation Forest scoring · Synthetic data generation

---

## Report Summary

The report covers:
- **Concept definition** — clinical decision making AI across the TPO framework
- **Three key trends** — rise of agentic AI (66% physician adoption in 2024), chain-of-thought reasoning for explainability (+7.7% benchmark accuracy), ML anomaly detection in payment integrity ($1.9B CMS overpayments flagged in 2024)
- **Opportunities & threats** — prepay FWA prevention, agentic prior authorization, explainable AI compliance vs. hallucination risk, regulatory uncertainty, adversarial manipulation
- **Strategic recommendations for Cotiviti** — Agentic Claims Intelligence Platform and time-series behavioral profiling for predictive FWA

---

## About

Karuna Venkatesh · [LinkedIn](https://www.linkedin.com/in/YOUR-LINKEDIN-HERE) · karunavenkatesh@nyu.edu

NYU Tandon School of Engineering · Brooklyn, NY · Class of 2027

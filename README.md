<p align="center">
  <img src="assets/caselense-logo.jpg" alt="CaseLense AML" width="420">
</p>

<h3 align="center">Intelligence for Suspicious Transaction Reporting</h3>
<p align="center">A <strong>Fekra Technologies</strong> solution · شركة فكرة للتكنولوجيا</p>

<p align="center"><a href="https://caselense-aml.vercel.app"><strong>Open the live app → caselense-aml.vercel.app</strong></a></p>

---

**CaseLense AML** is a privacy-first STR investigation workbench that runs **entirely in the browser**. It turns raw core-banking transaction extracts into investigation-ready intelligence through a guided four-step workflow — with **zero network calls and no data ever leaving the device**.

## The workflow

| Step | Function | Outcome |
|------|----------|---------|
| **01** | Clean & Split by Customer | Raw IT extract → plain-language columns, normalised dates and debit/credit markers, auto-split into one sheet per customer |
| **02** | Segregate by Type | One customer's activity → separate totalled sheets per transaction type and direction, with a side-by-side credit/debit summary, downloaded as `Segregated_By_Type_<sheet>.xlsx` |
| **03** | Analyze & Flag | Bilingual (English/العربية) dashboard: customer identity cross-checked against the statement, turnover, third-party cash deposits, cheque returns, related-party matching, money-movement network graph (multi-statement), time-behaviour heatmap with timeline summary, 23 behavioural red-flag detectors, AML typology mapping with confidence scoring, an auto-drafted investigator narrative, and a one-click full analysis report |
| **04** | Portfolio Summary | Upload several full analysis reports, name the final report and press **Execute**: every report is validated, the valid cases are ranked from the highest risk (No. 1) to the lowest, and a consulting-style portfolio report highlights the most significant risks across all cases |

## Key capabilities

- **Full analysis report** — one click exports a consulting-grade, print-ready report: cover, important notice and document control, executive summary with risk rating, scope and methodology, customer profile and declarations, activity charts, key findings, counterparty network, time behaviour, red flags, typology assessment, narrative, recommended next steps and a sign-off block. Export as a self-contained HTML file, or print / save as an A4 PDF with running headers and page numbers. Each exported HTML report also carries its key results as structured data sealed with a SHA-256 fingerprint (shown under *Document control*), so Step 04 can verify it has not been altered
- **Portfolio summary & case ranking** — consolidates several full analysis reports into one MLRO-ready report:
  - *Validation* of every file before it is used: format, CaseLense provenance, report structure, integrity seal and visible-content cross-check, key data, internal consistency, customer-number verification, duplicates and superseded reports (same customer — the most recent report is ranked), currency and report age. Excluded files are listed with the reason
  - *Ranking* by a disclosed Composite Risk Score (0–100), banded by each case's indicative rating (High 67–100, Medium 34–66, Low 0–33) and ordered within the band by typology strength (40%), red-flag severity (25%), financial exposure (20%) and aggravating factors (15%)
  - *Most significant risks* — portfolio risk register (each risk lists its affected cases by rank and customer number alongside the evidence), typology heat map and prevalence, highest-severity indicators, aggravating factors and **cross-case linkages** (counterparties shared between cases and customers transacting with one another)
  - *Final report* named by the user, in a consulting layout: cover, notice and document control, executive summary with key messages and priority actions, scope and validation approach, methodology, ranked case register with charts and risk map, risk sections, case profiles, recommended actions with timing and owners, case decision record and sign-off, scoring appendix and glossary. Downloaded as a self-contained HTML file and printable to an A4 PDF
  - *Customer identity* — cases are identified by customer number throughout the report and the on-screen summary. Customer names are withheld everywhere, including free text and the embedded data, unless **Include customer names** is ticked. The option (like the report name) can be changed after Execute; the report is rebuilt without re-validating
  - Reports exported before integrity sealing was introduced are still accepted: their content is read from the document and checked for internal consistency (a report that appears to have been edited is excluded). PDF printouts cannot be validated — upload the HTML export
- **Money-movement graph** — directional, value-scaled counterparty network; combine multiple statements to reveal cross-account webs
- **AML Typology Mapping** — structuring, rapid movement, pass-through/conduit, mule activity, layering through third parties, cash-intensive placement — each with heuristic confidence and *why flagged / evidence / regulatory concern / STR relevance*
- **AI Investigator Narrative** — executive summary, key observations and risk assessment, copy-ready for the STR working paper
- **Fully bilingual** — complete English/Arabic operation with right-to-left layout
- **Governed by design** — analysis is gated behind mandatory investigator declarations (customer number, full name and ID/CR, related accounts, corporate registrations), and the declared customer number is cross-checked against the statement

## Privacy & security by design

- All processing executes in the browser's JavaScript engine on the local workstation — uploads are read into memory only
- **Zero network egress**: no server, no database, no telemetry, no third-party calls (enforced at the edge by the CSP in `vercel.json`, including `connect-src 'none'`)
- Nothing is persisted by the application; closing the tab clears the session
- Suitable for air-gapped use — see `offline/CaseLense_AML_Offline.html`, a single self-contained file with all libraries embedded

## Running it

**Hosted** — live at **https://caselense-aml.vercel.app**, served by [Vercel](https://vercel.com) as a static site (framework preset: *Other*, no build command). Every push to `main` redeploys automatically, and `vercel.json` applies hardened security headers.

**Locally** — keep `index.html` and `libs/` together and open `index.html` in any modern browser (Edge/Chrome/Firefox 100+). No installation, no admin rights, no internet.

**Air-gapped** — distribute the single file in `offline/` (also downloadable from the live site at `/offline/CaseLense_AML_Offline.html`).

## Test data

`test-data/` contains seven **synthetic** statements. They contain no real customer data and are for demonstration only.

- **222222, 333333, 444444** — counterparties interlink: upload them together in Step 03's *Combine multiple statements* panel to demo the consolidated money-movement graph.
- **555555–888888** — contrasting risk profiles for a Step 04 demo: structuring with third-party cash deposits and a high-risk geography reference (555555), an ordinary salaried account (666666), a round-figure velocity spike (777777) and a mule-style pass-through account (888888). 555555 and 888888 transact with each other.

To demo Step 04, run each statement through Step 03 (any answers to the two declaration questions), export each report, then upload the reports together in Step 04 and press **Execute**. Suggested identities, which make the cross-case links and third-party deposits appear:

| Statement | Customer number | Full name | ID / CR |
|-----------|-----------------|-----------|---------|
| 222222 | 222222 | GULF HORIZON CONTRACTING WLL | CR-102938 |
| 333333 | 333333 | NOOR AHMED SIDDIQUI | 28735600333 |
| 444444 | 444444 | SAMI KHALIL HADDAD | 28142200444 |
| 555555 | 555555 | SAHARA PRISM TRADING WLL | 28435612345 |
| 666666 | 666666 | FATIMA HASSAN | 28966600066 |
| 777777 | 777777 | KHALID RASHID | 28777700077 |
| 888888 | 888888 | QUICKSILVER LINK SERVICES WLL | CR-88888 |

## Project structure

```
index.html                      the application (Steps 01–04)
libs/xlsx.full.min.js           SheetJS 0.18.5 (Apache-2.0) — Excel read/write in browser
libs/chart.umd.min.js           Chart.js 4.4.1 (MIT) — chart rendering
offline/                        single-file fully-offline build
test-data/                      synthetic statements for the network-graph and portfolio demos
vercel.json                     static hosting config + security headers
```

## Disclaimer

CaseLense AML provides rule-based analytical **decision support**. Detections are deterministic rules with disclosed thresholds; typology confidence scores are heuristic weightings, not statistical probabilities, and the portfolio Composite Risk Score is a relative prioritisation index for the reports consolidated. All findings must be corroborated against the customer's KYC profile, source of funds and screening results before any STR decision, in line with the institution's reporting governance. It is not a sanctions screening system and does not constitute legal or regulatory advice.

---

<p align="center">
  <img src="assets/fekra-logo.jpg" alt="Fekra Technologies" width="300"><br>
  <sub>© 2026 Fekra Technologies. All rights reserved.</sub>
</p>

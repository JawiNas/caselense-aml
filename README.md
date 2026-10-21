<p align="center">
  <img src="assets/caselense-logo.jpg" alt="CaseLense AML" width="420">
</p>

<h3 align="center">Intelligence for Suspicious Transaction Reporting</h3>
<p align="center">A <strong>Fekra Technologies</strong> solution · شركة فكرة للتكنولوجيا</p>

<p align="center"><a href="https://caselense-aml.vercel.app"><strong>Open the live app → caselense-aml.vercel.app</strong></a></p>

---

**CaseLense AML** is a privacy-first STR investigation workbench that runs **entirely in the browser**. It turns raw core-banking transaction extracts into investigation-ready intelligence through a guided three-step workflow — with **zero network calls and no data ever leaving the device**.

## The workflow

| Step | Function | Outcome |
|------|----------|---------|
| **01** | Clean & Split by Customer | Raw IT extract → plain-language columns, normalised dates and debit/credit markers, auto-split into one sheet per customer |
| **02** | Segregate by Type | One customer's activity → separate totalled sheets per transaction type and direction, with a side-by-side credit/debit summary, downloaded as `Segregated_By_Type_<sheet>.xlsx` |
| **03** | Analyze & Flag | Bilingual (English/العربية) dashboard: customer identity cross-checked against the statement, turnover, third-party cash deposits, cheque returns, related-party matching, money-movement network graph (multi-statement), time-behaviour heatmap with timeline summary, 23 behavioural red-flag detectors, AML typology mapping with confidence scoring, an auto-drafted investigator narrative, and a one-click full analysis report |

## Key capabilities

- **Full analysis report** — one click exports a consulting-grade, print-ready report: cover, important notice and document control, executive summary with risk rating, scope and methodology, customer profile and declarations, activity charts, key findings, counterparty network, time behaviour, red flags, typology assessment, narrative, recommended next steps and a sign-off block. Export as a self-contained HTML file, or print / save as an A4 PDF with running headers and page numbers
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

`test-data/` contains three **synthetic** statements (customers 222222, 333333, 444444) whose counterparties interlink — upload them together in Step 03's *Combine multiple statements* panel to demo the consolidated money-movement graph. They contain no real customer data and are for demonstration only.

## Project structure

```
index.html                      the application (Steps 01–03)
libs/xlsx.full.min.js           SheetJS 0.18.5 (Apache-2.0) — Excel read/write in browser
libs/chart.umd.min.js           Chart.js 4.4.1 (MIT) — chart rendering
offline/                        single-file fully-offline build
test-data/                      synthetic linked statements for the network-graph demo
vercel.json                     static hosting config + security headers
```

## Disclaimer

CaseLense AML provides rule-based analytical **decision support**. Detections are deterministic rules with disclosed thresholds; typology confidence scores are heuristic weightings, not statistical probabilities. All findings must be corroborated against the customer's KYC profile, source of funds and screening results before any STR decision, in line with the institution's reporting governance. It is not a sanctions screening system and does not constitute legal or regulatory advice.

---

<p align="center">
  <img src="assets/fekra-logo.jpg" alt="Fekra Technologies" width="300"><br>
  <sub>© 2026 Fekra Technologies. All rights reserved.</sub>
</p>

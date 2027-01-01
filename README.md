# A Company’s Story — FileSure Take-Home Project

A responsive, zero-dependency web page that turns raw Indian company JSON filings into a clear financial story a business owner, CA, or lawyer can understand in a minute.

**Live Demo:** https://anujlondhe.github.io/filesure-company-story/  
**Repository:** https://github.com/anujlondhe/filesure-company-story  
**AI Chat Exports:** [`./ai-chats`](./ai-chats)

---

## What It Does

* **60-Second Executive Summary & KPI Strip:** Surfaces latest revenue, net profit, net margin, unique filings processed, and flagged data issues at a glance.
* **Normalized Revenue & Profit Chart:** Converts mixed currency units (`rupees`, `lakhs`, `crores`) into a single scale (`₹ Lakhs` / `₹ Crores` toggle) and renders missing financial years explicitly as shaded gaps rather than silently skipping them.
* **Suspected Unit Typo Toggle:** Keeps the raw reported filing figure by default (`FY 2023–24`, `S1239`) while letting the reader toggle a `100×` comparison to see how the number aligns with adjacent years if labeled in crores instead of lakhs.
* **Automated Data-Quality Audit Table:** Detects hidden problems programmatically (zero hardcoded filing IDs) and explains what was found and how it was handled.
* **Chronological Year-by-Year Timeline:** Combines Accounts, Annual Returns, Share Allotments, Loans, and Director changes with superseded filings clearly marked. Includes pagination for large (1,000+ row) inputs.
* **Interactive JSON Tester & Edge-Case Handling:** Built-in modal to paste or upload any company JSON, plus one-click buttons for **Empty**, **Invalid JSON**, and **1,000+ Row** inputs.

---

## Hidden Data Problems Detected Automatically

Using the sample dataset (`filings.json` for *Tarangini Packaging Private Limited*), the parser flags and handles:

| Issue Type | Filing Ref | What Was Found & How It Is Handled |
| :--- | :--- | :--- |
| **Mixed Currency Units** | All `Accounts` | Figures appear in `rupees`, `lakhs`, and `crores`. Normalized internally to INR for accurate comparison. |
| **Duplicate Filing** | `S1081` | Appears twice for FY `2018-19` with identical figures. Merged into one record (preferring the ISO-dated entry). |
| **Inconsistent Date Format** | `S1081` | Uses `DD/MM/YYYY` (`29/10/2019`) alongside ISO `YYYY-MM-DD`. Normalized to strict ISO for sorting. |
| **Revised Filing Override** | `S1166` / `S1171` | FY `2021-22` has two `Accounts` filings. `S1171` (`Revised`) is used in charts/KPIs; `S1166` stays struck through in the audit trail. |
| **Missing Financial Year** | `2020-21` | No `Accounts` filing exists between `2019-20` and `2021-22`. Shown as an explicit `MISSING` gap on the chart. |
| **Impossible Date Sequence** | `S1102` / `S1190` | Loan from Sample Bank is marked repaid (`2019-06-30`) nearly 7 months before it was registered (`2020-01-20`). Preserved and flagged as high priority. |
| **Suspected Unit Mislabel** | `S1239` | FY `2023-24` lists `8.91` in `lakhs` between `₹638L` and `₹1,124.6L`. Flagged as a probable `crores` vs `lakhs` typo with an opt-in comparison toggle. |

---

## Architecture & Design Decisions

* **Single-file HTML/CSS/JS (Zero Build Step):** Chose plain ES6+ inside `index.html` instead of React + Vite so the app loads instantaneously, requires no build pipeline, and deploys directly on GitHub Pages.
* **Strict Separation of Concerns:** All date normalization, unit conversion, deduplication, revision resolution, and anomaly detection live in a pure JavaScript parser layer completely decoupled from DOM rendering.
* **Safe Rendering & Input Guards:** Validates empty, malformed, oversized, and schema-invalid JSON without throwing uncaught exceptions, paginates large datasets (`200+` rows), and escapes rendered text from uploaded JSON to prevent XSS.
* **Transparent Defaults:** Never silently overwrites suspicious official values—raw numbers stay visible until the reader opts in to preview a likely fix.

---

## AI Steering & Conversations

Full, unedited Markdown exports of every AI conversation used to inspect the data, design the architecture, refine edge cases, and build this page are saved in the [`ai-chats/`](./ai-chats) folder.

---

## Running Locally

No installation or server required—clone the repository and open `index.html` in any browser:

```bash
git clone [https://github.com/anujlondhe/filesure-company-story.git](https://github.com/anujlondhe/filesure-company-story.git)
cd filesure-company-story

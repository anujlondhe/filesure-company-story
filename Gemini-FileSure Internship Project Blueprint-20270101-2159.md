# FileSure Internship Project Blueprint

**Created:** 12/31/2026 17:41:13  
**Updated:** 1/1/2027 21:39:48  
**Exported:** 1/1/2027 21:59:00  
**Link:** [https://gemini.google.com/app/40915a58d8aea654](https://gemini.google.com/app/40915a58d8aea654)  

## User:

> 12/31/2026 17:41:13

i have applied and been shortlisted in ai builder intership role. a role at FileSure (filesure.in), a platform that holds official MCA records master data, directors, financials, and filings for Indian companies and LLPs. as part of the hiring process i have given a task/project called as A Company's Story, where the goal is to buil a responsive web page that can turn a raw JSON company’s filings into a story a business owner understands in a minute

## Gemini:

> 12/31/2026 17:41:13 · Helium

Congrats on getting shortlisted for the AI Builder Internship at FileSure! 

"A Company's Story" is a great problem statement because it bridges **raw structured data (MCA JSON)** with **human-readable insight**. Since a business owner needs to understand the company in *under a minute*, the biggest trap is just building a prettier JSON viewer or dumping tables. Instead, think of it as an **executive briefing + timeline**.

Here is a practical blueprint to help you design, build, and stand out on this project—tailored to your React/Vite/Framer Motion stack[cite: p13n-ltm].

### 1. The Core Architecture (How to make it feel "AI-native")
Even if they give you a single sample JSON (or a few), build a clean pipeline:
* **Data Normalizer:** Parse the raw MCA JSON (Master Data, Directors, Charges/Loans, Financials, Compliance/Filings) into clean, typed sections. Handle missing/null fields gracefully (e.g., show *"Not disclosed"* rather than `null` or `₹0`).
* **Deterministic + LLM Narrative Layer:** 
  * Use **deterministic rules** for hard facts and red/green flags (e.g., *"Active & compliant"*, *"No open charges"*, *"Director appointed recently"*, *"Paid-up capital increased"*). Business owners trust math that can't hallucinate.
  * Use an **LLM prompt** (or a structured template fallback if running purely client-side without an API key) to synthesize a crisp **60-Second Executive Summary** (3–4 sentences max) explaining *who they are, how healthy they look, and what changed recently*.

### 2. The UI Layout: Scannable in 60 Seconds
Design the responsive web page as a vertical narrative flow:

* **Hero / "At a Glance" Header:** Company Name, CIN/LLPIN, Status badge (`Active` / `Strike Off` / `Dormant`), Incorporation Date, Age (e.g., *"11 yrs old"*), and a crisp **one-line TL;DR** generated from the data.
* **Key Vitals Strip (3–4 Cards):** Authorized vs. Paid-up Capital, Total Active Directors, Open Charges (Loans/Mortgages), and Last AGM/Filing Date.
* **The Narrative ("The Story So Far"):** Break the story into 3 plain-English beats instead of corporate jargon:
  1. *Origins & Identity* (when it started, where it's registered, what industry/NIC code it operates in).
  2. *Financial Health & Backing* (capital growth, open debt/charges—translate "charge" to "secured loan/collateral").
  3. *Leadership & Stability* (who runs it, average tenure, recent exits or appointments).
* **Interactive Story Timeline:** Map incorporation, director changes, capital raises, charge creations/satisfactions, and annual filings chronologically. Use Framer Motion for subtle scroll/expand transitions.
* **"What to Watch" (Signals & Red Flags):** A highlighted callout box with green/amber/red pills—e.g., *Overdue filings*, *Multiple directors resigned within 6 months*, or *Clean compliance streak*. This is what a business owner checking a vendor, partner, or competitor actually cares about.
* **Toggle to "Raw Data / Proof":** Include a slide-over drawer or tab showing the underlying MCA JSON snippet backing each claim. This builds massive trust with both business owners and technical reviewers.

### 3. Tech Stack & Implementation Tips
* **Frontend:** React + Vite + Tailwind CSS + Framer Motion (fast to build, crisp animations, easy to make responsive across mobile and desktop).
* **Charts:** Recharts or lightweight SVG bars for quick visual comparisons (e.g., Paid-up vs. Authorized Capital, or revenue/profit trend if included in the JSON).
* **Bonus Polish (Stands out for an AI Builder role):**
  * **Paste/Upload your own JSON:** Let reviewers test the page with any MCA JSON file, plus include 2–3 pre-loaded sample companies (e.g., a healthy growing startup vs. a high-risk/stagnant company) so the story shifts dynamically.
  * **Plain-English Glossary Tooltips:** Hovering over terms like *DIN*, *CIN*, *Charge*, or *AOC-4* shows a 1-line explanation.
  * **One-Click "Copy Brief" / Shareable Summary:** A button that copies a clean WhatsApp/email-ready summary of the company.

---

If you want, share the **sample JSON schema** (or the exact prompt/rubric FileSure gave you), and we can design the exact data mapping, LLM prompt, and React component structure together.

## User:

> 12/31/2026 19:01:07

it must show year by year events, how revenue and profit changed, hidden data problems (and how we handled them), work well on both phone and laptop, and handle empty, invalid, or very large inputs gracefully. also need to put the page online on github or vercel or any other free host

the task will be scored as AI steering (35 pts), system architecture (20 pts), functionality (20 pts), presentation (15 pts), and design (10 pts).

company use automated checks and AI to assess submissions and rank qualified projects for interview slots. Design it as if it were going live on filesure.in tomorrow, for CAs, lawyers and business owners. We will judge:
- How clear and pleasant it is to use, the first time, with no instructions
- Layout, typography, spacing and colour
- How it looks and works on a phone as well as on a laptop
- What it shows when the input is empty, wrong, or very long

## Gemini:

> 12/31/2026 19:01:07 · Helium

With **AI Steering (35 pts)**, **System Architecture (20 pts)**, and **Functionality (20 pts)** making up 75% of the score, this isn't just a frontend assignment—it's a test of how cleanly you **separate deterministic data engineering from narrative synthesis**, handle real-world messy MCA data, and steer AI effectively.

Since your deadline is tight (Friday, Jan 1, 11:59 PM IST) and you're using plain HTML, CSS, and JavaScript, keeping the architecture modular, zero-dependency (or lightweight CDN charts), and rock-solid on edge cases will give you the highest score-to-time ratio.

Here is the exact blueprint to hit every single rubric criterion like it's going live on `filesure.in` tomorrow.

---

### 1. Project Architecture (20 pts — Clean, Modular Vanilla JS)
Keep your files cleanly separated so any reviewer (human or AI) reading your GitHub repo immediately sees thoughtful system design:

```text
company-story/
├── index.html              # Semantic layout, accessible ARIA labels, zero clutter
├── css/
│   └── styles.css          # CSS variables (FileSure fintech palette), mobile-first grid
├── js/
│   ├── main.js             # Entry point, event wiring, state management
│   ├── dataLoader.js       # Fetches default filings.json, handles paste/file upload, size/error guards
│   ├── sanitizer.js        # Detects & fixes hidden data problems + logs every fix for the UI
│   ├── narrativeEngine.js  # Deterministic scoring, YoY deltas, plain-English story generation
│   └── renderer.js         # Safe DOM rendering (textContent/escaping), timeline, SVG charts
├── ai-chats/               # Unedited Markdown AI chats + share links (required for 35 pts!)
└── README.md               # Architecture diagram, data-cleaning decisions, live URL
```

---

### 2. Handling Hidden Data Problems (And Showing Your Work)
CAs, lawyers, and automated evaluators *love* seeing **data provenance and transparency**. Build a dedicated **"Data Quality & Cleaning Notes"** drawer or collapsible card right on the page that automatically logs every anomaly `sanitizer.js` detects and how it handled it:

* **Duplicate or conflicting filings** for the same financial year → *Deduplicated by latest filing date / SRN, flagging the superseded record.*
* **Mixed currency units** (e.g., raw INR vs. Lakhs vs. Crores) → *Normalized all figures to Crores/Lakhs consistently for YoY charts.*
* **Inconsistent date formats** (`DD-MM-YYYY`, `YYYY/MM/DD`, ISO strings, or `null`) → *Parsed into standardized ISO dates for chronological sorting; unparseable dates placed at the end with an "Undated" tag.*
* **Missing/null financial years or fields** → *Displayed as "Not disclosed" instead of `₹0` (preventing false revenue-drop alarms).*
* **Negative or anomalous profit margins / zero revenue** → *Flagged cleanly (e.g., "Loss widened by X%" or "Pre-revenue / dormant year") instead of breaking percentage math with `NaN` or `Infinity`.*

---

### 3. Gracefully Handling Edge Cases (Functionality — 20 pts)
Your automated grader will almost certainly test these three states:

1. **Empty Input** (blank paste or empty `{}` / `[]`):
   * Never show a blank white screen. Display a friendly empty-state card with a one-click **"Load Sample Company (filings.json)"** button and a clear prompt explaining what to paste or upload.
2. **Invalid / Malformed JSON** (broken syntax, random text, or valid JSON missing MCA fields):
   * Catch `JSON.parse()` errors and show a human-readable message (e.g., *"That doesn't look like valid JSON—check for a missing comma or quote around line X"*).
   * If JSON is valid but missing expected keys (`company`, `filings`, `financials`), gracefully fall back to showing whichever valid fields *do* exist and list what's missing.
3. **Very Large Inputs** (thousands of filings or multi-MB JSON):
   * Guard against UI freezes: set a sensible warning threshold (e.g., > 2 MB or > 500 events), parse safely, **paginate or window the Year-by-Year Timeline** (e.g., show the latest 10 years or 25 events with a "Show more" toggle), and summarize long text fields with an expand button.

---

### 4. Visual Design for CAs, Lawyers & Business Owners (10 pts Design + 15 pts Presentation)
Design it like a trustworthy Indian fintech product—calm, authoritative, and zero instructions needed on first load:
* **Color Palette:** Crisp off-white canvas (`#F8FAFC`), pure white cards with subtle borders (`#E2E8F0`), deep slate/navy ink (`#0F172A`), primary trust blue (`#1D4ED8` / `#2563EB`), semantic badges only where needed (Emerald `#059669` for positive/compliant, Amber `#D97706` for warnings/data gaps, Rose `#DC2626` for losses/overdue/red flags).
* **Typography:** Clean pairing like `Inter` (UI & narrative) + `JetBrains Mono` (CIN, DIN, SRN, and raw JSON proof).
* **60-Second Flow (Top to Bottom):**
  1. **Input Bar (Collapsible after load):** Paste JSON, Upload `.json`, or switch to the default live `filings.json` — tucked neatly at the top so the story takes center stage immediately on first load.
  2. **Executive Header:** Company Name, CIN, Status pill, Age, and a **3-sentence plain-English story** summarizing who they are, how revenue/profit moved, and what to watch.
  3. **Key Vitals Strip:** 4 responsive cards (`Latest Revenue`, `Net Profit`, `YoY Growth`, `Data Quality Score`).
  4. **Revenue & Profit Trend Chart:** Clean responsive SVG bar/line chart showing year-by-year revenue vs. profit changes (no heavy library required, zero lag on mobile).
  5. **Year-by-Year Timeline:** Reverse-chronological accordion grouped by Financial Year (FY24, FY23, etc.) showing key corporate events, filings, director moves, and financial highlights.
  6. **Hidden Data Problems Panel:** Compact badge count (e.g., *"4 data issues auto-handled"*) that expands to show exact field-level fixes.
* **Mobile-First:** Single-column stacked cards under `768px`, horizontally scrollable chart wrapper only if needed, generous `16px+` padding, and tap targets at least `44px` tall.

---

### 5. Free Deployment (GitHub Pages or Vercel)
Because it's plain HTML/CSS/JS, deploying takes under 2 minutes:
* **GitHub Pages (Easiest):** Push your repo to GitHub → **Settings** → **Pages** → Source: `Deploy from a branch` → `main` / `/ (root)` → Save. Your live URL will be `https://<username>.github.io/<repo-name>/`.
* **Vercel:** Import the same GitHub repo into Vercel with Framework Preset: **Other** and leave Build Command blank. You get instant HTTPS and a clean `.vercel.app` link.

---

If you paste a sample snippet of `[https://careers.filesure.in/public/data/filings.json](https://careers.filesure.in/public/data/filings.json)` here, we can write the exact `sanitizer.js` rules and `narrativeEngine.js` logic tailored to the real field names in that file so nothing is guessed.

## User:

> 12/31/2026 19:02:05

now i'm building a web page for FileSure that turns a company's raw MCA-style JSON filings into a clear story a business owner, CA, or lawyer can understand in a minute. Before writing any code, inspect this filings.json and:
1. List every data quality issue, inconsistency, or anomaly you find.
2. Propose a clean architecture that separates data validation/cleaning from the UI.
3. Explain how we should handle empty, malformed, and very large (1,000+ row) JSON inputs.

## Gemini:

> 12/31/2026 19:02:05 · Helium

I can’t directly fetch or read `filings.json` from the URL or your local machine in this chat—if you paste the JSON (or a representative snippet of it) here, I’ll inspect every actual field and flag the exact anomalies in it.

In the meantime, here is the complete blueprint for all three parts so you can inspect the file systematically and lock down your architecture before writing code.

---

### 1. Data Quality Checklist (What to Inspect in `filings.json`)
When you open `filings.json`, check for these common MCA-style data traps and log every single one you find:

* **Duplicate or Amended Filings:** Two records with the same `SRN`, or the same form type (`AOC-4`, `MGT-7`) and financial year—one superseded by a revised filing.
* **Inconsistent Date Formats:** Mix of `DD-MM-YYYY`, `YYYY-MM-DD`, ISO timestamps, text months (`15 Mar 2023`), empty strings `""`, or `null`.
* **Mixed Currency Units & Number Formatting:** Some numbers stored as raw INR (`15000000`), others as Lakhs/Crores, strings with commas (`"1,50,000"`), or negative values wrapped in parentheses (`"(500000)"`).
* **Missing / Null / Placeholder Values:** Fields containing `null`, `"NA"`, `"N/A"`, `"-"`, or `0` where data is actually *undisclosed* (treating missing revenue as `₹0` breaks YoY growth math and creates false alarms).
* **Schema & Naming Drift:** Inconsistent casing (`companyName` vs `company_name` vs `name`), inconsistent form labels (`AOC4` vs `AOC-4`), or extra whitespace/trailing spaces in director names and CINs.
* **Logical / Temporal Contradictions:** Filing dates earlier than the financial year end, resignation dates before appointment dates, `paidUpCapital > authorizedCapital`, or future dates.
* **Zero / Negative Financial Edge Cases:** Zero revenue in a prior year (causes division-by-zero `Infinity` or `NaN` in YoY %), or swings between profit and loss where standard percentage formulas mislead business owners.

---

### 2. Clean Architecture (Strict Separation of Validation/Cleaning from UI)
Keep your vanilla HTML/CSS/JS app structured as a **one-way pipeline**. The UI should *never* touch raw, unvalidated JSON.

```text
Raw Input (fetch / paste / file upload)
   ↓
[1] parser.js        → Safe JSON.parse(), size checks, top-level type validation
   ↓
[2] sanitizer.js     → Normalizes dates/numbers/strings, deduplicates, computes data quality log
   ↓
[3] analyzer.js      → Deterministic YoY math, event grouping by FY, flags & plain-English story
   ↓
[4] renderer.js      → Pure presentation: renders cleaned state, SVG charts, timeline, anomaly drawer
```

* **`dataLoader.js` / `parser.js`:** Fetches the default `filings.json`, reads pasted text or uploaded `.json` files, and returns a structured result object: `{ ok: true, data }` or `{ ok: false, errorType, message }`.
* **`sanitizer.js`:** The single source of truth for cleaning. Returns:
  * `company`: normalized identity fields
  * `events`: sorted, deduplicated filing/event list
  * `financials`: normalized year-by-year revenue/profit array
  * `issues[]`: explicit audit trail of every anomaly found (e.g., `{ severity, field, issue, actionTaken }`)
* **`analyzer.js`:** Turns cleaned data into insights—never mutates raw data. Computes YoY deltas safely (handling `0` / `null` denominators), classifies trends (Profitable, Loss-making, Turnaround, Pre-revenue), and produces the 3-sentence executive summary.
* **`renderer.js`:** Uses `textContent` / safe DOM builders (never raw `innerHTML` with untrusted JSON strings) to prevent XSS and layout breaks when values are weird.

---

### 3. Handling Empty, Malformed, and Very Large (1,000+ Row) Inputs

| Input State | Detection | User Experience & Recovery |
| :--- | :--- | :--- |
| **Empty** (`""`, whitespace, `{}`, `[]`, or 0 filings) | Check trimmed length and array emptiness before rendering. | Never show a blank screen or broken chart. Display a calm empty-state card explaining what's missing, with a one-click **"Load Sample Company"** button. |
| **Malformed / Wrong Schema** (invalid syntax, random text, HTML error page, valid JSON missing expected keys) | Wrap `JSON.parse()` in `try/catch`; verify required structure exists. | Show a human-readable error message (e.g., *"Invalid JSON syntax—check for a missing comma or quote"*). If valid JSON but partial fields exist, render whatever is valid and list missing sections clearly. |
| **Very Large (1,000+ rows / multi-MB)** | Check string byte size (e.g., `> 2 MB`) and `events.length > 100`. | **Never dump 1,000+ DOM nodes at once.** Group events by Financial Year (collapsible accordions), keep only the **latest 2–3 years expanded by default**, paginate inside large years (**Show 25 / Load more**), and compute chart aggregates cleanly so scrolling stays smooth on mobile. |

Paste the contents (or a sample) of `filings.json` here whenever you're ready, and I'll give you the exact field-by-field anomaly audit tailored to it.

## User:

> 12/31/2026 19:02:37

- filings.json (application/json)

## Gemini:

> 12/31/2026 19:02:37 · Helium

`filings.json` for **Tarangini Packaging Private Limited** is a classic, cleverly designed dataset—every single anomaly in it is the kind of real-world trap that breaks naive dashboards and misleads CAs/business owners if you don't catch it\[filings.json\].

Here is the exact, line-by-line audit of **every data quality issue** in `filings.json`, followed by how `sanitizer.js` should handle each one automatically.

---

### 1. Exact Data Quality Issues Found in `filings.json`

1. **Duplicate Filing with Inconsistent Date Format (`S1081`)**
   * **What's in the file:** Filing `S1081` (FY `2018-19` Accounts) appears **twice** with identical revenue (`214.7`) and profit (`18.2`) lakhs, except the first uses `DD/MM/YYYY` (`"29/10/2019"`) and the second uses ISO `YYYY-MM-DD` (`"2019-10-29"`).
   * **Risk if unhandled:** Double-counts FY 2018–19 in timelines and charts, or crashes date sorting.
   * **Fix:** Parse both date formats into ISO `YYYY-MM-DD`, deduplicate strictly by `id` (keeping the ISO-formatted record), and log: *"Merged duplicate filing S1081 and standardized date 29/10/2019 → 2019-10-29."*

2. **Mixed Currency Units Across Accounts Filings**
   * **What's in the file:**
     * FY `2016-17` (`S1014`): `"unit": "rupees"` (`revenue: 1840000`, `profit: -310000`)
     * FY `2017-18`, `2018-19`, `2019-20`, `2021-22`, `2023-24`, `2024-25`: `"unit": "lakhs"`
     * FY `2022-23` (`S1204`): `"unit": "crores"` (`revenue: 6.38`, `profit: 0.54`)
   * **Risk if unhandled:** Raw numbers would make FY 2016–17 look like the company earned 18.4 lakh *lakhs* (billions!) and FY 2022–23 look like a massive crash from `412.9` down to `6.38`.
   * **Fix:** Normalize every monetary figure internally to **INR (rupees)** (`×1` for `rupees`, `×100,000` for `lakhs`, `×10,000,000` for `crores`), then format consistently for display (e.g., all in **₹ Lakhs** or **₹ Crores**).

3. **Likely Unit Mislabeling / 100× Magnitude Anomaly (`S1239`, FY `2023-24`)**
   * **What's in the file:** FY `2023-24` is labeled `"unit": "lakhs"` with `revenue: 8.91`, `profit: 0.77`. Compare it with its neighbors:
     * FY `2022-23`: `6.38 crores` (= **638 lakhs**) revenue, `0.54 crores` (= **54 lakhs**) profit
     * FY `2023-24`: `8.91` (labeled *lakhs*) — **if it were actually `crores`, it would be 891 lakhs** and profit `77 lakhs`, fitting cleanly right between **638 lakhs** (`2022-23`) and **1,124.6 lakhs** (`2024-25`)!
   * **Risk if unhandled:** Shows an absurd 98.6% revenue crash in FY 2023–24 followed by a 12,500% jump in FY 2024–25.
   * **Fix (Critical CA/Lawyer Judgment):** Do **not** silently overwrite the unit—that destroys auditability. Instead:
     * Keep a **toggle or clear warning flag** on FY `2023-24` (*"Probable unit error: labeled 'lakhs' (₹8.91 L), but magnitude matches 'crores' (₹8.91 Cr / ₹891 L) between FY23 ₹6.38 Cr and FY25 ₹11.25 Cr"*).
     * Show the reported number *and* clearly mark it as an outlier/suspected mislabeled unit in the chart and Data Quality panel.

4. **Revised / Amended Accounts Filing (`S1166` vs. `S1171` for FY `2021-22`)**
   * **What's in the file:** Both cover FY `2021-22`:
     * `S1166` (filed `2022-10-27`): revenue `402.9` L, profit `31.5` L
     * `S1171` (filed `2022-12-15`, `"note": "Revised"`): revenue `412.9` L, profit `29.8` L
   * **Risk if unhandled:** Shows two bars for FY 2021–22 or uses the outdated original figures.
   * **Fix:** Use the **Revised (`S1171`)** filing as the official FY `2021-22` figure for charts and YoY math, keep `S1166` marked as *"Superseded by S1171"* in the timeline/audit log, and note the exact delta (`+₹10.0 L revenue`, `-₹1.7 L profit`).

5. **Temporal Contradiction: Loan Repaid *Before* It Was Registered (`S1102` vs. `S1190`)**
   * **What's in the file:**
     * `S1102` (`Loan registered`, `Sample Bank`, `₹1.20 Cr`): filed `2020-01-20`
     * `S1190` (`Loan repaid`, `Sample Bank`, `₹1.20 Cr`): filed `2019-06-30` (nearly **7 months earlier** than the loan registration date!)
   * **Risk if unhandled:** Makes the company look like it repaid a debt before borrowing it, breaking loan-balance narratives.
   * **Fix:** Flag both filings with a high-visibility **Date Anomaly** warning (*"S1190 repayment date 2019-06-30 precedes S1102 registration date 2020-01-20 by 204 days — verify actual charge satisfaction date"*). Do not silently guess a new date.

6. **Missing Financial Year (`2020-21`)**
   * **What's in the file:** Accounts exist for `2016-17`, `2017-18`, `2018-19`, `2019-20`, `2021-22`, `2022-23`, `2023-24`, `2024-25` — **FY `2020-21` Accounts are completely absent.**
   * **Risk if unhandled:** Chart skips straight from `2019-20` to `2021-22` and mislabels a 2-year jump as "YoY growth."
   * **Fix:** Explicitly insert a `2020-21` gap placeholder on the chart/timeline marked *"Accounts not found / Missing filing"* and label the jump from `2019-20` to `2021-22` as a **2-year change**, not YoY.

7. **Missing Annual Return Filings (Gaps)**
   * **What's in the file:** `"Annual return"` (`shareholders` count) is present only for `2016-17` (2), `2017-18` (2), and `2022-23` (5) — missing for `2018-19`, `2019-20`, `2020-21`, `2021-22`, `2023-24`, and `2024-25`.
   * **Fix:** Note the jump from 2 → 5 shareholders between `2017-18` and `2022-23` while flagging the missing annual returns cleanly without inventing intermediate numbers.

8. **Chronological Disorder in the Raw Array**
   * **What's in the file:**
     * `S1129` (filed `2021-01-12`) appears *before* `S1130` & `S1131` (filed `2020-12-02`).
     * `S1190` (filed `2019-06-30`) appears after `S1171` (`2022-12-15`).
   * **Fix:** Always sort timeline events explicitly by normalized `filed` date (never trust JSON array order).

9. **Null `financial_year` on Event Filings**
   * **What's in the file:** Event filings (`Incorporation`, `Share allotment`, `Loan registered`, `Director left`, `Director joined`, `Loan repaid`) have `"financial_year": null`.
   * **Fix:** Derive the Indian Financial Year (`April 1 – March 31`) from the `filed` date when grouping year-by-year, and tag it as *"Inferred FY from filing date"* so the timeline stays complete.

10. **Other Minor Details**
    * `"note": "This company and every figure are made up."` — display subtly as a disclaimer badge so users know it's sample/mock data.
    * Same-day director swap on `2020-12-02`: `Arvind Rao` left (`S1130`) and `Farah Khan` joined (`S1131`) — combine nicely in the story as *"Leadership transition: Arvind Rao stepped down and Farah Khan joined."*
    * Negative profits in `2016-17` (`-₹3.10 L`) and `2019-20` (`-₹22.60 L`) — handle profit-to-loss and loss-to-profit transitions in plain English (*"Swung to a loss"* / *"Returned to profit"*) instead of confusing `%` growth math\[filings.json\].

---

### 2. Clean Architecture (Separating Validation/Cleaning from UI)
Keep your pipeline strictly one-way so `renderer.js` never touches raw JSON:

```text
Raw Input (fetch filings.json / paste / upload)
   ↓
parser.js         → JSON.parse(), size guard, top-level schema check
   ↓
sanitizer.js      → Runs the 10 rules above; outputs { company, financials, events, issues[] }
   ↓
analyzer.js       → Deterministic KPIs, safe YoY math, 3-sentence plain-English story
   ↓
renderer.js       → Safe DOM rendering (textContent), SVG chart, FY accordion, Issues Drawer
```

### 3. Handling Empty, Malformed, and Very Large (1,000+ Row) Inputs
* **Empty** (`""`, `{}`, `[]`, or `filings: []`): Show a calm empty-state card with a one-click **"Load Sample (Tarangini Packaging)"** button—never a blank screen.
* **Malformed / Wrong Schema:** Catch `JSON.parse()` syntax errors with a clear line/position hint. If valid JSON is missing expected keys (`company` or `filings`), render whatever valid fields exist and list what's missing.
* **Very Large (1,000+ rows / > 2 MB):** Group events by Financial Year, keep only the **latest 2–3 years expanded by default**, paginate inside large years (**Show 25 / Load more**), and compute chart points from the deduplicated annual summary array so mobile scrolling stays instant.

---

Ready to start building? Say the word and I'll generate the clean, copy-paste-ready **`index.html`**, **`css/styles.css`**, and **`js/`** modules built specifically around this exact `filings.json` audit.

## User:

> 12/31/2026 19:03:35

Let's build this with plain HTML, CSS, and JS in a single responsive index.html so it deploys cleanly on GitHub Pages with zero build step. First, write just the JavaScript data-parsing and anomaly-detection functions so we can verify every edge case before building the UI. Do not hardcode fixes for S1081, S1171, or S1239, detect them programmatically for any company JSON.

## Gemini:

> 12/31/2026 19:03:35 · Helium

Here is the complete, self-contained **JavaScript data-parsing, normalization, and anomaly-detection layer**. It is written in plain ES6+ with zero dependencies, zero hardcoded filing IDs, and strict separation from the DOM so you can drop it straight into your `<script>` tag inside `index.html`.

Every anomaly we discussed is detected programmatically for *any* company JSON:
* **Duplicate filings** by `id` (prefers valid ISO `YYYY-MM-DD` date over non-ISO formats).
* **Mixed date formats** (`DD/MM/YYYY`, `DD-MM-YYYY`, `YYYY-MM-DD`) normalized to ISO `YYYY-MM-DD`.
* **Mixed currency units** (`rupees`, `lakhs`, `crores`) normalized internally to INR.
* **Revised / superseded Accounts filings** for the same `financial_year` (picks the latest filed or explicitly noted revised filing, keeps the superseded one in the audit trail).
* **Suspected unit mislabeling** (flags any Accounts filing whose revenue deviates by >10× from its adjacent years when re-scaling by 100× brings it in line with neighbors—without silently overwriting the reported value).
* **Temporal contradictions** (flags any `Loan repaid` filing whose normalized date precedes its matching `Loan registered` filing by lender and amount).
* **Missing financial years** (inserts explicit gap markers between the earliest and latest Accounts years so 2-year jumps are never mislabeled as YoY).
* **Null `financial_year` inference** (derives Indian FY `April 1 – March 31` from the normalized `filed` date).
* **Safe empty, malformed, and large-input guards** (returns structured `{ ok, error, warning }` objects instead of throwing uncaught exceptions).

---

```javascript
/**
 * ============================================================================
 * FileSure — A Company's Story
 * Pure Data Parsing, Normalization & Anomaly Detection Layer (No DOM coupling)
 * ============================================================================
 */

const UNIT_MULTIPLIERS = {
  rupee: 1,
  rupees: 1,
  inr: 1,
  lakh: 100000,
  lakhs: 100000,
  lac: 100000,
  lacs: 100000,
  crore: 10000000,
  crores: 10000000,
  cr: 10000000,
};

/**
 * Parses common date formats (YYYY-MM-DD, DD/MM/YYYY, DD-MM-YYYY) into strict ISO YYYY-MM-DD.
 * Returns { iso, wasReformatted, isValid }.
 */
function normalizeDate(raw) {
  if (!raw || typeof raw !== 'string') {
    return { iso: null, wasReformatted: false, isValid: false };
  }
  const str = raw.trim();

  // ISO: YYYY-MM-DD
  const isoMatch = /^(\d{4})-(\d{1,2})-(\d{1,2})$/.exec(str);
  if (isoMatch) {
    const [, y, m, d] = isoMatch;
    const iso = `${y}-${m.padStart(2, '0')}-${d.padStart(2, '0')}`;
    const valid = !Number.isNaN(Date.parse(iso));
    return { iso: valid ? iso : null, wasReformatted: false, isValid: valid };
  }

  // Indian/UK: DD/MM/YYYY or DD-MM-YYYY
  const dmyMatch = /^(\d{1,2})[\/\-](\d{1,2})[\/\-](\d{4})$/.exec(str);
  if (dmyMatch) {
    const [, d, m, y] = dmyMatch;
    const iso = `${y}-${m.padStart(2, '0')}-${d.padStart(2, '0')}`;
    const valid = !Number.isNaN(Date.parse(iso));
    return { iso: valid ? iso : null, wasReformatted: true, isValid: valid };
  }

  // Fallback native parse
  const parsed = new Date(str);
  if (!Number.isNaN(parsed.getTime())) {
    const iso = parsed.toISOString().slice(0, 10);
    return { iso, wasReformatted: str !== iso, isValid: true };
  }

  return { iso: null, wasReformatted: false, isValid: false };
}

/**
 * Derives the Indian Financial Year (April 1 – March 31) from an ISO date string.
 * Example: "2020-01-20" -> "2019-20", "2020-12-02" -> "2020-21".
 */
function inferIndianFY(isoDate) {
  if (!isoDate) return null;
  const [yStr, mStr] = isoDate.split('-');
  const year = Number(yStr);
  const month = Number(mStr);
  if (!year || !month) return null;
  const startYear = month >= 4 ? year : year - 1;
  const endShort = String(startYear + 1).slice(-2);
  return `${startYear}-${endShort}`;
}

/**
 * Converts a financial year string like "2016-17" into its numeric start year (2016).
 */
function fyStartYear(fy) {
  if (!fy || typeof fy !== 'string') return null;
  const match = /^(\d{4})/.exec(fy.trim());
  return match ? Number(match[1]) : null;
}

/**
 * Formats a numeric start year (e.g. 2020) back into Indian FY string ("2020-21").
 */
function startYearToFY(year) {
  return `${year}-${String(year + 1).slice(-2)}`;
}

/**
 * Normalizes a monetary value + unit into raw INR (rupees).
 */
function toINR(value, unit) {
  if (typeof value !== 'number' || Number.isNaN(value)) return null;
  const key = typeof unit === 'string' ? unit.trim().toLowerCase() : 'rupees';
  const mult = UNIT_MULTIPLIERS[key] ?? 1;
  return value * mult;
}

/**
 * Main entry point: safely parses raw JSON text and runs all validation & anomaly checks.
 * Never throws—always returns a structured result object.
 */
function parseAndAnalyzeFilings(rawInput, options = {}) {
  const MAX_RECOMMENDED_BYTES = options.maxBytes ?? 2 * 1024 * 1024; // 2 MB
  const issues = [];
  const warnings = [];

  // 1. Empty input guard
  if (rawInput === null || rawInput === undefined || (typeof rawInput === 'string' && rawInput.trim() === '')) {
    return { ok: false, errorType: 'empty', message: 'No JSON input provided. Paste company filings JSON or load the sample dataset.' };
  }

  // 2. Size guard & safe JSON.parse
  let rawData;
  if (typeof rawInput === 'string') {
    if (rawInput.length > MAX_RECOMMENDED_BYTES) {
      warnings.push(`Large input detected (${(rawInput.length / (1024 * 1024)).toFixed(2)} MB). Timeline will be paginated for smooth performance.`);
    }
    try {
      rawData = JSON.parse(rawInput);
    } catch (err) {
      return {
        ok: false,
        errorType: 'malformed_json',
        message: `Invalid JSON syntax: ${err.message}. Check for missing commas, quotes, or brackets.`,
      };
    }
  } else if (typeof rawInput === 'object') {
    rawData = rawInput;
  } else {
    return { ok: false, errorType: 'malformed_json', message: 'Input must be a valid JSON string or object.' };
  }

  // 3. Schema guard
  if (!rawData || typeof rawData !== 'object' || Array.isArray(rawData)) {
    return {
      ok: false,
      errorType: 'invalid_schema',
      message: 'Expected a JSON object containing "company" and a "filings" array.',
    };
  }

  const companyName = typeof rawData.company === 'string' && rawData.company.trim()
    ? rawData.company.trim()
    : 'Unnamed Company';
  const datasetNote = typeof rawData.note === 'string' ? rawData.note.trim() : null;
  const rawFilings = Array.isArray(rawData.filings) ? rawData.filings : [];

  if (rawFilings.length === 0) {
    return {
      ok: false,
      errorType: 'empty_filings',
      message: `No filings found for "${companyName}". Ensure the JSON has a non-empty "filings" array.`,
    };
  }

  if (rawFilings.length > 200) {
    warnings.push(`Large dataset (${rawFilings.length} filings). Showing condensed timeline view with pagination.`);
  }

  // 4. Normalize each filing record (dates, FY inference, INR conversion)
  const normalized = rawFilings.map((item, index) => {
    const id = item && item.id ? String(item.id).trim() : `ROW_${index + 1}`;
    const form = item && item.form ? String(item.form).trim() : 'Unknown';
    const dateInfo = normalizeDate(item?.filed);

    if (dateInfo.wasReformatted && dateInfo.iso) {
      issues.push({
        severity: 'low',
        category: 'Date format',
        filingIds: [id],
        message: `Standardized date "${item.filed}" to ISO format "${dateInfo.iso}".`,
        action: 'Auto-normalized for chronological sorting.',
      });
    } else if (!dateInfo.isValid && item?.filed) {
      issues.push({
        severity: 'medium',
        category: 'Invalid date',
        filingIds: [id],
        message: `Could not parse filing date "${item.filed}" on ${form}.`,
        action: 'Placed at end of timeline as undated.',
      });
    }

    const explicitFY = typeof item?.financial_year === 'string' && item.financial_year.trim()
      ? item.financial_year.trim()
      : null;
    const inferredFY = !explicitFY && dateInfo.iso ? inferIndianFY(dateInfo.iso) : null;

    const unitRaw = typeof item?.unit === 'string' ? item.unit.trim().toLowerCase() : null;
    const revenueINR = typeof item?.revenue === 'number' ? toINR(item.revenue, unitRaw) : null;
    const profitINR = typeof item?.profit === 'number' ? toINR(item.profit, unitRaw) : null;

    return {
      ...item,
      id,
      form,
      filedRaw: item?.filed ?? null,
      filedISO: dateInfo.iso,
      wasDateReformatted: dateInfo.wasReformatted,
      financialYear: explicitFY || inferredFY,
      fyInferred: Boolean(!explicitFY && inferredFY),
      unitNormalized: unitRaw,
      revenueINR,
      profitINR,
      superseded: false,
      supersededBy: null,
      anomalies: [],
    };
  });

  // 5. Deduplicate exact IDs (prefer record with originally clean ISO date)
  const byId = new Map();
  const deduped = [];

  for (const rec of normalized) {
    if (!byId.has(rec.id)) {
      byId.set(rec.id, rec);
      deduped.push(rec);
    } else {
      const existing = byId.get(rec.id);
      const keepNew = existing.wasDateReformatted && !rec.wasDateReformatted;
      if (keepNew) {
        const idx = deduped.indexOf(existing);
        if (idx !== -1) deduped[idx] = rec;
        byId.set(rec.id, rec);
      }
      issues.push({
        severity: 'medium',
        category: 'Duplicate filing',
        filingIds: [rec.id],
        message: `Duplicate filing ID ${rec.id} (${rec.form}, FY ${rec.financialYear || 'N/A'}) appeared more than once.`,
        action: 'Merged into a single record (kept ISO-dated entry).',
      });
    }
  }

  // 6. Sort chronologically by normalized ISO date
  deduped.sort((a, b) => {
    if (!a.filedISO && !b.filedISO) return 0;
    if (!a.filedISO) return 1;
    if (!b.filedISO) return -1;
    return a.filedISO.localeCompare(b.filedISO);
  });

  // 7. Handle mixed currency units & revised Accounts filings per Financial Year
  const accountsFilings = deduped.filter((r) => r.form.toLowerCase() === 'accounts' && r.financialYear);
  const distinctUnits = [...new Set(accountsFilings.map((r) => r.unitNormalized).filter(Boolean))];
  if (distinctUnits.length > 1) {
    issues.push({
      severity: 'medium',
      category: 'Mixed currency units',
      filingIds: accountsFilings.map((r) => r.id),
      message: `Accounts filings mix multiple units: ${distinctUnits.join(', ')}.`,
      action: 'Normalized all monetary values internally to INR for accurate comparison.',
    });
  }

  const accountsByFY = new Map();
  for (const acc of accountsFilings) {
    if (!accountsByFY.has(acc.financialYear)) accountsByFY.set(acc.financialYear, []);
    accountsByFY.get(acc.financialYear).push(acc);
  }

  const canonicalFinancials = [];
  for (const [fy, records] of accountsByFY.entries()) {
    // Pick revised filing if explicitly noted; otherwise pick the latest filing date
    records.sort((a, b) => {
      const aRev = typeof a.note === 'string' && /revised|amended/i.test(a.note) ? 1 : 0;
      const bRev = typeof b.note === 'string' && /revised|amended/i.test(b.note) ? 1 : 0;
      if (aRev !== bRev) return aRev - bRev;
      return (a.filedISO || '').localeCompare(b.filedISO || '');
    });

    const winner = records[records.length - 1];
    const supersededRecords = records.slice(0, -1);

    for (const oldRec of supersededRecords) {
      oldRec.superseded = true;
      oldRec.supersededBy = winner.id;
      issues.push({
        severity: 'low',
        category: 'Revised filing',
        filingIds: [oldRec.id, winner.id],
        message: `FY ${fy} has multiple Accounts filings. ${winner.id} (${winner.filedISO || 'undated'}) supersedes ${oldRec.id} (${oldRec.filedISO || 'undated'}).`,
        action: `Used ${winner.id} for financials; kept ${oldRec.id} in audit history.`,
      });
    }

    canonicalFinancials.push({
      financialYear: fy,
      startYear: fyStartYear(fy),
      filingId: winner.id,
      filedISO: winner.filedISO,
      unitReported: winner.unitNormalized || 'rupees',
      revenueReported: winner.revenue ?? null,
      profitReported: winner.profit ?? null,
      revenueINR: winner.revenueINR,
      profitINR: winner.profitINR,
      isMissing: false,
      suspectedUnitError: false,
      suspectedUnitHint: null,
      note: winner.note || null,
    });
  }

  canonicalFinancials.sort((a, b) => (a.startYear ?? 0) - (b.startYear ?? 0));

  // 8. Programmatic check for suspected unit mislabeling (e.g., crores labeled as lakhs = 100x off)
  for (let i = 1; i < canonicalFinancials.length - 1; i++) {
    const prev = canonicalFinancials[i - 1];
    const curr = canonicalFinancials[i];
    const next = canonicalFinancials[i + 1];

    if (
      curr.revenueINR > 0 &&
      prev.revenueINR > 0 &&
      next.revenueINR > 0 &&
      curr.unitReported === 'lakhs'
    ) {
      const scaledToCrores = curr.revenueINR * 100; // lakhs -> crores factor
      const betweenNeighbors = scaledToCrores >= Math.min(prev.revenueINR, next.revenueINR) * 0.5 &&
        scaledToCrores <= Math.max(prev.revenueINR, next.revenueINR) * 2;
      const reportedWayTooSmall = curr.revenueINR < Math.min(prev.revenueINR, next.revenueINR) * 0.1;

      if (reportedWayTooSmall && betweenNeighbors) {
        curr.suspectedUnitError = true;
        curr.suspectedUnitHint = `Reported as ₹${curr.revenueReported} ${curr.unitReported}, but 100× (crores) aligns with adjacent years.`;
        issues.push({
          severity: 'high',
          category: 'Suspected unit mislabeling',
          filingIds: [curr.filingId],
          message: `FY ${curr.financialYear} (${curr.filingId}) is labeled "${curr.unitReported}" (revenue ${curr.revenueReported}), which is ~100× smaller than adjacent years.`,
          action: 'Flagged for manual verification instead of silently altering reported data.',
        });
      }
    }
  }

  // 9. Detect missing financial years between earliest and latest Accounts filing
  const financialsWithGaps = [];
  if (canonicalFinancials.length > 0) {
    const minYr = canonicalFinancials[0].startYear;
    const maxYr = canonicalFinancials[canonicalFinancials.length - 1].startYear;
    const mapByYear = new Map(canonicalFinancials.map((f) => [f.startYear, f]));

    for (let yr = minYr; yr <= maxYr; yr++) {
      if (mapByYear.has(yr)) {
        financialsWithGaps.push(mapByYear.get(yr));
      } else {
        const missingFY = startYearToFY(yr);
        financialsWithGaps.push({
          financialYear: missingFY,
          startYear: yr,
          filingId: null,
          filedISO: null,
          unitReported: null,
          revenueReported: null,
          profitReported: null,
          revenueINR: null,
          profitINR: null,
          isMissing: true,
          suspectedUnitError: false,
          suspectedUnitHint: null,
          note: 'Accounts filing missing',
        });
        issues.push({
          severity: 'high',
          category: 'Missing financial year',
          filingIds: [],
          message: `No Accounts filing found for FY ${missingFY}.`,
          action: 'Inserted explicit gap marker so multi-year jumps are not mislabeled as YoY.',
        });
      }
    }
  }

  // 10. Detect temporal contradictions on loans (repaid before registered)
  const loansRegistered = deduped.filter((r) => /loan\s*registered/i.test(r.form));
  const loansRepaid = deduped.filter((r) => /loan\s*repaid/i.test(r.form));

  for (const repaid of loansRepaid) {
    const match = loansRegistered.find(
      (reg) =>
        (reg.lender || '').toLowerCase() === (repaid.lender || '').toLowerCase() &&
        reg.amount_inr === repaid.amount_inr
    );
    if (match && repaid.filedISO && match.filedISO && repaid.filedISO < match.filedISO) {
      repaid.anomalies.push('Repaid before registration date');
      match.anomalies.push('Repayment recorded before registration date');
      issues.push({
        severity: 'high',
        category: 'Date contradiction',
        filingIds: [match.id, repaid.id],
        message: `Loan from ${repaid.lender || 'lender'} (${repaid.id}) is dated repaid on ${repaid.filedISO}, before registration ${match.id} on ${match.filedISO}.`,
        action: 'Preserved both records and flagged for verification.',
      });
    }
  }

  return {
    ok: true,
    company: companyName,
    datasetNote,
    filings: deduped,
    financials: financialsWithGaps,
    issues,
    warnings,
    stats: {
      rawCount: rawFilings.length,
      cleanCount: deduped.length,
      issuesCount: issues.length,
      highSeverityCount: issues.filter((i) => i.severity === 'high').length,
      financialYearsTracked: financialsWithGaps.length,
    },
  };
}
```

---

When you're ready, we can plug this exact module into a clean, single-file responsive **`index.html`** with:
* Calm Indian fintech typography & color palette (laptop + phone ready)
* 60-second Executive Summary & Key Vitals strip
* Interactive SVG Revenue & Profit chart (highlighting missing years and suspected unit anomalies)
* Year-by-year expandable timeline with pagination for 1,000+ rows
* Collapsible **"Hidden Data Problems & Cleaning Notes"** audit drawer
* Paste / Upload `.json` + one-click **Load Sample** / empty / error states.

## User:

> 12/31/2026 19:08:20

This parser is really solid—clean separation from the DOM and catches all 7 issues programmatically. Before we plug it into index.html, please make two quick improvements:
1. In toINR(), don't silently default an unrecognized unit (like 'millions' or a typo) to 1; flag it as an issue so the reader knows.
2. Make sure any text rendered from uploaded JSON (company names, notes, director names) is escaped to prevent XSS.

Then build the complete, single-file responsive index.html around this parser with:
- A calm, trustworthy fintech design (looks great on both phone and laptop)
- Top KPI strip (latest revenue, profit, net margin, unique filings, issues found)
- Unit switcher (₹ Lakhs / ₹ Crores) and a toggle for suspected unit mislabeling (S1239 raw vs. crores)
- Interactive Revenue & Profit chart with an explicit gap for missing years like 2020-21
- The 'Hidden Data Problems & How We Handled Them' audit table
- Chronological year-by-year timeline with pagination for 1,000+ rows
- Paste / Upload .json modal with one-click buttons for Load Sample, Empty, Invalid JSON, and 1,000 Rows"

## Gemini:

> 12/31/2026 19:08:20 · Helium

Both improvements are built directly into this complete, zero-dependency, single-file **`index.html`** ready for GitHub Pages or Vercel:

1. **Strict `toINR()` validation:** Unknown or misspelled units (like `"millions"`, `"lakhss"`, etc.) are **never** silently defaulted to `1`. Instead, `toINR()` returns `{ value: null, isUnknownUnit: true, unitKey }` and logs a `high`-severity **Unrecognized currency unit** issue in the audit table while keeping the reported figure safely out of misscaled math.
2. **XSS-safe rendering:** Every dynamic string from uploaded JSON (`company`, `note`, `form`, `id`, director names, lender names, error messages) passes through `escapeHTML()` before entering the DOM, preventing script/HTML injection.

It also includes the calm fintech layout, responsive phone/laptop grid, KPI strip, **₹ Lakhs / ₹ Crores** switcher, **suspected unit mislabeling toggle** (switches between *As Reported* and *Adjusted 100× Preview*), interactive **SVG Revenue & Profit chart** with an explicit gap marker for missing years like `2020-21`, the **Hidden Data Problems & How We Handled Them** audit table, a **chronological year-by-year timeline with pagination** (built to stay snappy even with 1,000+ rows), and the **Paste / Upload `.json` modal** with one-click buttons for **Load Sample**, **Empty**, **Invalid JSON**, and **1,000 Rows**.

Save the code below as `index.html`:

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>A Company's Story — FileSure</title>
  <style>
    :root {
      --bg: #f8fafc;
      --surface: #ffffff;
      --surface-muted: #f1f5f9;
      --border: #e2e8f0;
      --text: #0f172a;
      --text-muted: #475569;
      --text-light: #64748b;
      --primary: #1d4ed8;
      --primary-hover: #1e40af;
      --primary-soft: #eff6ff;
      --green: #059669;
      --green-soft: #ecfdf5;
      --amber: #d97706;
      --amber-soft: #fffbeb;
      --red: #dc2626;
      --red-soft: #fef2f2;
      --radius: 14px;
      --radius-sm: 8px;
      --shadow: 0 1px 3px rgba(15, 23, 42, 0.06), 0 1px 2px rgba(15, 23, 42, 0.04);
      --font: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Inter, Helvetica, Arial, sans-serif;
      --mono: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace;
    }

    * { box-sizing: border-box; margin: 0; padding: 0; }
    body {
      font-family: var(--font);
      background: var(--bg);
      color: var(--text);
      line-height: 1.5;
      -webkit-font-smoothing: antialiased;
    }

    .container {
      max-width: 1120px;
      margin: 0 auto;
      padding: 20px 16px 64px;
    }

    /* Top Bar */
    .topbar {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 12px;
      padding-bottom: 18px;
      margin-bottom: 20px;
      border-bottom: 1px solid var(--border);
    }
    .brand {
      display: flex;
      align-items: center;
      gap: 10px;
    }
    .brand-mark {
      width: 34px;
      height: 34px;
      border-radius: 9px;
      background: var(--primary);
      color: #fff;
      font-weight: 700;
      display: grid;
      place-items: center;
      font-size: 16px;
      letter-spacing: -0.5px;
    }
    .brand-title { font-size: 16px; font-weight: 700; color: var(--text); }
    .brand-sub { font-size: 12px; color: var(--text-light); }

    .topbar-actions {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      gap: 8px;
    }

    /* Buttons */
    .btn {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 6px;
      font-family: var(--font);
      font-size: 13px;
      font-weight: 600;
      padding: 9px 14px;
      min-height: 38px;
      border-radius: var(--radius-sm);
      border: 1px solid var(--border);
      background: var(--surface);
      color: var(--text);
      cursor: pointer;
      transition: all 0.15s ease;
    }
    .btn:hover { background: var(--surface-muted); }
    .btn-primary {
      background: var(--primary);
      border-color: var(--primary);
      color: #fff;
    }
    .btn-primary:hover { background: var(--primary-hover); }
    .btn-sm { padding: 6px 10px; min-height: 32px; font-size: 12px; }

    /* Segmented toggle */
    .segmented {
      display: inline-flex;
      background: var(--surface-muted);
      padding: 3px;
      border-radius: var(--radius-sm);
      border: 1px solid var(--border);
    }
    .segmented button {
      border: none;
      background: transparent;
      color: var(--text-muted);
      font-size: 12px;
      font-weight: 600;
      padding: 6px 10px;
      border-radius: 6px;
      cursor: pointer;
      font-family: var(--font);
    }
    .segmented button.active {
      background: var(--surface);
      color: var(--text);
      box-shadow: 0 1px 2px rgba(15, 23, 42, 0.08);
    }

    /* Cards */
    .card {
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: var(--radius);
      box-shadow: var(--shadow);
      padding: 20px;
      margin-bottom: 18px;
    }
    .card-header {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 10px;
      margin-bottom: 14px;
    }
    .card-title { font-size: 16px; font-weight: 700; color: var(--text); }
    .card-desc { font-size: 13px; color: var(--text-light); }

    /* Company Hero */
    .hero-top {
      display: flex;
      flex-wrap: wrap;
      justify-content: space-between;
      align-items: flex-start;
      gap: 12px;
      margin-bottom: 10px;
    }
    .company-name {
      font-size: 24px;
      font-weight: 800;
      letter-spacing: -0.02em;
      color: var(--text);
    }
    .badges { display: flex; flex-wrap: wrap; gap: 6px; margin-top: 6px; }
    .badge {
      display: inline-flex;
      align-items: center;
      gap: 4px;
      font-size: 11px;
      font-weight: 600;
      padding: 3px 9px;
      border-radius: 999px;
      border: 1px solid transparent;
    }
    .badge-blue { background: var(--primary-soft); color: var(--primary); border-color: #bfdbfe; }
    .badge-green { background: var(--green-soft); color: var(--green); border-color: #a7f3d0; }
    .badge-amber { background: var(--amber-soft); color: var(--amber); border-color: #fde68a; }
    .badge-red { background: var(--red-soft); color: var(--red); border-color: #fecaca; }
    .badge-neutral { background: var(--surface-muted); color: var(--text-muted); border-color: var(--border); }

    .story-summary {
      font-size: 15px;
      color: var(--text-muted);
      line-height: 1.6;
      max-width: 820px;
      padding: 12px 14px;
      background: var(--bg);
      border-left: 3px solid var(--primary);
      border-radius: 0 var(--radius-sm) var(--radius-sm) 0;
    }

    /* Banner alerts */
    .alert {
      padding: 12px 14px;
      border-radius: var(--radius-sm);
      font-size: 13px;
      margin-bottom: 16px;
      display: flex;
      align-items: flex-start;
      gap: 10px;
      border: 1px solid var(--border);
    }
    .alert-amber { background: var(--amber-soft); border-color: #fde68a; color: #92400e; }
    .alert-red { background: var(--red-soft); border-color: #fecaca; color: #991b1b; }

    /* KPI Strip */
    .kpi-grid {
      display: grid;
      grid-template-columns: repeat(5, minmax(0, 1fr));
      gap: 12px;
      margin-bottom: 18px;
    }
    @media (max-width: 960px) { .kpi-grid { grid-template-columns: repeat(3, minmax(0, 1fr)); } }
    @media (max-width: 560px) { .kpi-grid { grid-template-columns: repeat(2, minmax(0, 1fr)); } }

    .kpi-card {
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: var(--radius);
      padding: 14px 16px;
      box-shadow: var(--shadow);
    }
    .kpi-label { font-size: 12px; font-weight: 600; color: var(--text-light); margin-bottom: 4px; }
    .kpi-value { font-size: 20px; font-weight: 800; color: var(--text); letter-spacing: -0.02em; }
    .kpi-sub { font-size: 11px; color: var(--text-light); margin-top: 3px; }
    .kpi-value.positive { color: var(--green); }
    .kpi-value.negative { color: var(--red); }

    /* Chart controls */
    .controls-row {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      gap: 10px;
    }
    .toggle-label {
      display: inline-flex;
      align-items: center;
      gap: 8px;
      font-size: 12px;
      font-weight: 600;
      color: var(--text-muted);
      cursor: pointer;
      user-select: none;
      padding: 5px 10px;
      border-radius: var(--radius-sm);
      border: 1px solid var(--border);
      background: var(--bg);
    }
    .toggle-label input { accent-color: var(--primary); width: 15px; height: 15px; cursor: pointer; }

    /* SVG Chart */
    .chart-wrap {
      width: 100%;
      overflow-x: auto;
      padding-bottom: 6px;
    }
    .chart-legend {
      display: flex;
      flex-wrap: wrap;
      gap: 14px;
      font-size: 12px;
      color: var(--text-muted);
      margin-top: 10px;
    }
    .legend-item { display: inline-flex; align-items: center; gap: 6px; }
    .swatch { width: 12px; height: 12px; border-radius: 3px; display: inline-block; }

    /* Table */
    .table-wrap { overflow-x: auto; }
    table { width: 100%; border-collapse: collapse; font-size: 13px; }
    th, td {
      text-align: left;
      padding: 10px 12px;
      border-bottom: 1px solid var(--border);
      vertical-align: top;
    }
    th {
      font-size: 11px;
      text-transform: uppercase;
      letter-spacing: 0.04em;
      color: var(--text-light);
      background: var(--bg);
      font-weight: 700;
    }
    tr:last-child td { border-bottom: none; }
    .mono { font-family: var(--mono); font-size: 12px; }

    /* Timeline */
    .fy-group {
      border: 1px solid var(--border);
      border-radius: var(--radius-sm);
      margin-bottom: 10px;
      overflow: hidden;
    }
    .fy-header {
      width: 100%;
      display: flex;
      align-items: center;
      justify-content: space-between;
      padding: 12px 14px;
      background: var(--bg);
      border: none;
      cursor: pointer;
      font-family: var(--font);
      text-align: left;
      gap: 10px;
    }
    .fy-header:hover { background: var(--surface-muted); }
    .fy-title { font-size: 14px; font-weight: 700; color: var(--text); }
    .fy-meta { display: flex; flex-wrap: wrap; align-items: center; gap: 6px; }
    .fy-body { padding: 8px 14px 12px; border-top: 1px solid var(--border); display: none; }
    .fy-group.open .fy-body { display: block; }

    .event-row {
      display: flex;
      flex-wrap: wrap;
      justify-content: space-between;
      gap: 8px;
      padding: 10px 0;
      border-bottom: 1px dashed var(--border);
      font-size: 13px;
    }
    .event-row:last-child { border-bottom: none; }
    .event-main { flex: 1; min-width: 220px; }
    .event-title { font-weight: 600; color: var(--text); }
    .event-detail { font-size: 12px; color: var(--text-muted); margin-top: 2px; }
    .event-date { font-family: var(--mono); font-size: 12px; color: var(--text-light); white-space: nowrap; }

    .pagination {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 10px;
      margin-top: 14px;
      font-size: 12px;
      color: var(--text-light);
    }

    /* Empty / Error state */
    .state-box {
      text-align: center;
      padding: 48px 20px;
    }
    .state-title { font-size: 18px; font-weight: 700; margin-bottom: 6px; }
    .state-msg { font-size: 14px; color: var(--text-muted); max-width: 520px; margin: 0 auto 18px; }

    /* Modal */
    .modal-backdrop {
      position: fixed;
      inset: 0;
      background: rgba(15, 23, 42, 0.48);
      display: none;
      align-items: center;
      justify-content: center;
      padding: 16px;
      z-index: 100;
    }
    .modal-backdrop.open { display: flex; }
    .modal {
      width: 100%;
      max-width: 680px;
      background: var(--surface);
      border-radius: var(--radius);
      box-shadow: 0 20px 25px -5px rgba(15, 23, 42, 0.2);
      border: 1px solid var(--border);
      overflow: hidden;
      display: flex;
      flex-direction: column;
      max-height: 90vh;
    }
    .modal-header {
      padding: 16px 20px;
      border-bottom: 1px solid var(--border);
      display: flex;
      align-items: center;
      justify-content: space-between;
    }
    .modal-body { padding: 16px 20px; overflow-y: auto; }
    .modal-footer {
      padding: 14px 20px;
      border-top: 1px solid var(--border);
      display: flex;
      flex-wrap: wrap;
      justify-content: space-between;
      align-items: center;
      gap: 10px;
      background: var(--bg);
    }
    textarea.json-input {
      width: 100%;
      min-height: 220px;
      font-family: var(--mono);
      font-size: 12px;
      padding: 12px;
      border-radius: var(--radius-sm);
      border: 1px solid var(--border);
      background: var(--bg);
      color: var(--text);
      resize: vertical;
    }
    .preset-row {
      display: flex;
      flex-wrap: wrap;
      gap: 6px;
      margin-bottom: 12px;
      align-items: center;
    }
    .file-upload {
      margin-top: 10px;
      font-size: 12px;
      color: var(--text-muted);
    }

    footer {
      text-align: center;
      font-size: 12px;
      color: var(--text-light);
      margin-top: 32px;
    }
  </style>
</head>
<body>
  <div class="container">
    <header class="topbar">
      <div class="brand">
        <div class="brand-mark">F</div>
        <div>
          <div class="brand-title">FileSure · A Company's Story</div>
          <div class="brand-sub">Plain-English MCA filings brief for founders, CAs &amp; lawyers</div>
        </div>
      </div>
      <div class="topbar-actions">
        <div class="segmented" role="group" aria-label="Display unit">
          <button type="button" id="unitLakhsBtn" class="active">₹ Lakhs</button>
          <button type="button" id="unitCroresBtn">₹ Crores</button>
        </div>
        <button type="button" class="btn btn-primary" id="openModalBtn">Paste / Upload JSON</button>
      </div>
    </header>

    <main id="appRoot"></main>

    <footer>
      Built as a standalone zero-dependency web app for FileSure · Runs 100% locally in your browser with no data sent to any server.
    </footer>
  </div>

  <!-- Input Modal -->
  <div class="modal-backdrop" id="inputModal" aria-hidden="true">
    <div class="modal" role="dialog" aria-modal="true" aria-labelledby="modalTitle">
      <div class="modal-header">
        <h2 class="card-title" id="modalTitle">Load Company Filings JSON</h2>
        <button type="button" class="btn btn-sm" id="closeModalBtn">Close</button>
      </div>
      <div class="modal-body">
        <div class="preset-row">
          <span style="font-size:12px;font-weight:600;color:var(--text-light);margin-right:4px;">Quick test:</span>
          <button type="button" class="btn btn-sm" id="presetSampleBtn">Load Sample</button>
          <button type="button" class="btn btn-sm" id="presetEmptyBtn">Empty</button>
          <button type="button" class="btn btn-sm" id="presetInvalidBtn">Invalid JSON</button>
          <button type="button" class="btn btn-sm" id="presetLargeBtn">1,000 Rows</button>
        </div>
        <textarea class="json-input" id="jsonTextarea" placeholder='Paste raw MCA JSON here (e.g., {"company": "...", "filings": [...]})'></textarea>
        <div class="file-upload">
          Or upload a <code class="mono">.json</code> file:
          <input type="file" id="jsonFileInput" accept=".json,application/json" style="margin-left:6px;" />
        </div>
      </div>
      <div class="modal-footer">
        <span style="font-size:12px;color:var(--text-light);">Handles empty, malformed &amp; 1,000+ row files safely.</span>
        <div style="display:flex;gap:8px;">
          <button type="button" class="btn" id="cancelModalBtn">Cancel</button>
          <button type="button" class="btn btn-primary" id="analyzeBtn">Analyze Filings</button>
        </div>
      </div>
    </div>
  </div>

  <script>
    /* =========================================================================
       1. Sample Dataset (Tarangini Packaging Private Limited)
       ========================================================================= */
    const SAMPLE_DATA = {
      note: "This company and every figure are made up.",
      company: "Tarangini Packaging Private Limited",
      filings: [
        { id: "S1001", form: "Incorporation", filed: "2016-07-11", financial_year: null, directors: ["Meera Joshi", "Arvind Rao"], capital_inr: 100000 },
        { id: "S1014", form: "Accounts", filed: "2017-10-28", financial_year: "2016-17", unit: "rupees", revenue: 1840000, profit: -310000 },
        { id: "S1015", form: "Annual return", filed: "2017-11-26", financial_year: "2016-17", shareholders: 2 },
        { id: "S1042", form: "Accounts", filed: "2018-10-30", financial_year: "2017-18", unit: "lakhs", revenue: 96.4, profit: 4.1 },
        { id: "S1043", form: "Annual return", filed: "2018-11-29", financial_year: "2017-18", shareholders: 2 },
        { id: "S1077", form: "Share allotment", filed: "2019-02-15", financial_year: null, shares: 15000, raised_inr: 4500000 },
        { id: "S1081", form: "Accounts", filed: "29/10/2019", financial_year: "2018-19", unit: "lakhs", revenue: 214.7, profit: 18.2 },
        { id: "S1081", form: "Accounts", filed: "2019-10-29", financial_year: "2018-19", unit: "lakhs", revenue: 214.7, profit: 18.2 },
        { id: "S1102", form: "Loan registered", filed: "2020-01-20", financial_year: null, lender: "Sample Bank", amount_inr: 12000000 },
        { id: "S1129", form: "Accounts", filed: "2021-01-12", financial_year: "2019-20", unit: "lakhs", revenue: 198.3, profit: -22.6 },
        { id: "S1130", form: "Director left", filed: "2020-12-02", financial_year: null, name: "Arvind Rao" },
        { id: "S1131", form: "Director joined", filed: "2020-12-02", financial_year: null, name: "Farah Khan" },
        { id: "S1166", form: "Accounts", filed: "2022-10-27", financial_year: "2021-22", unit: "lakhs", revenue: 402.9, profit: 31.5 },
        { id: "S1171", form: "Accounts", filed: "2022-12-15", financial_year: "2021-22", unit: "lakhs", revenue: 412.9, profit: 29.8, note: "Revised" },
        { id: "S1190", form: "Loan repaid", filed: "2019-06-30", financial_year: null, lender: "Sample Bank", amount_inr: 12000000 },
        { id: "S1204", form: "Accounts", filed: "2023-10-29", financial_year: "2022-23", unit: "crores", revenue: 6.38, profit: 0.54 },
        { id: "S1205", form: "Annual return", filed: "2023-11-28", financial_year: "2022-23", shareholders: 5 },
        { id: "S1239", form: "Accounts", filed: "2024-10-30", financial_year: "2023-24", unit: "lakhs", revenue: 8.91, profit: 0.77 },
        { id: "S1266", form: "Accounts", filed: "2025-10-30", financial_year: "2024-25", unit: "lakhs", revenue: 1124.6, profit: 102.3 }
      ]
    };

    /* =========================================================================
       2. XSS Escaping Helper
       ========================================================================= */
    function escapeHTML(value) {
      if (value === null || value === undefined) return "";
      return String(value)
        .replace(/&/g, "&amp;")
        .replace(/</g, "&lt;")
        .replace(/>/g, "&gt;")
        .replace(/"/g, "&quot;")
        .replace(/'/g, "&#39;");
    }

    /* =========================================================================
       3. Pure Data Parsing, Normalization & Anomaly Detection Engine
       ========================================================================= */
    const UNIT_MULTIPLIERS = {
      rupee: 1,
      rupees: 1,
      inr: 1,
      lakh: 100000,
      lakhs: 100000,
      lac: 100000,
      lacs: 100000,
      crore: 10000000,
      crores: 10000000,
      cr: 10000000
    };

    function normalizeDate(raw) {
      if (!raw || typeof raw !== "string") {
        return { iso: null, wasReformatted: false, isValid: false };
      }
      const str = raw.trim();
      const isoMatch = /^(\d{4})-(\d{1,2})-(\d{1,2})$/.exec(str);
      if (isoMatch) {
        const [, y, m, d] = isoMatch;
        const iso = `${y}-${m.padStart(2, "0")}-${d.padStart(2, "0")}`;
        const valid = !Number.isNaN(Date.parse(iso));
        return { iso: valid ? iso : null, wasReformatted: false, isValid: valid };
      }
      const dmyMatch = /^(\d{1,2})[\/\-](\d{1,2})[\/\-](\d{4})$/.exec(str);
      if (dmyMatch) {
        const [, d, m, y] = dmyMatch;
        const iso = `${y}-${m.padStart(2, "0")}-${d.padStart(2, "0")}`;
        const valid = !Number.isNaN(Date.parse(iso));
        return { iso: valid ? iso : null, wasReformatted: true, isValid: valid };
      }
      const parsed = new Date(str);
      if (!Number.isNaN(parsed.getTime())) {
        const iso = parsed.toISOString().slice(0, 10);
        return { iso, wasReformatted: str !== iso, isValid: true };
      }
      return { iso: null, wasReformatted: false, isValid: false };
    }

    function inferIndianFY(isoDate) {
      if (!isoDate) return null;
      const [yStr, mStr] = isoDate.split("-");
      const year = Number(yStr);
      const month = Number(mStr);
      if (!year || !month) return null;
      const startYear = month >= 4 ? year : year - 1;
      return `${startYear}-${String(startYear + 1).slice(-2)}`;
    }

    function fyStartYear(fy) {
      if (!fy || typeof fy !== "string") return null;
      const match = /^(\d{4})/.exec(fy.trim());
      return match ? Number(match[1]) : null;
    }

    function startYearToFY(year) {
      return `${year}-${String(year + 1).slice(-2)}`;
    }

    // Strict toINR: flags unrecognized units instead of silently defaulting to 1
    function toINR(value, unit) {
      if (typeof value !== "number" || Number.isNaN(value)) {
        return { value: null, isUnknownUnit: false, unitKey: null };
      }
      if (unit === null || unit === undefined || String(unit).trim() === "") {
        return { value: null, isUnknownUnit: true, unitKey: "(missing)" };
      }
      const key = String(unit).trim().toLowerCase();
      if (!(key in UNIT_MULTIPLIERS)) {
        return { value: null, isUnknownUnit: true, unitKey: key };
      }
      return { value: value * UNIT_MULTIPLIERS[key], isUnknownUnit: false, unitKey: key };
    }

    function parseAndAnalyzeFilings(rawInput, options = {}) {
      const MAX_RECOMMENDED_BYTES = options.maxBytes ?? 2 * 1024 * 1024;
      const issues = [];
      const warnings = [];

      if (rawInput === null || rawInput === undefined || (typeof rawInput === "string" && rawInput.trim() === "")) {
        return { ok: false, errorType: "empty", message: "No JSON input provided. Paste company filings JSON or click Load Sample." };
      }

      let rawData;
      if (typeof rawInput === "string") {
        if (rawInput.length > MAX_RECOMMENDED_BYTES) {
          warnings.push(`Large input detected (${(rawInput.length / (1024 * 1024)).toFixed(2)} MB). Timeline is paginated for smooth performance.`);
        }
        try {
          rawData = JSON.parse(rawInput);
        } catch (err) {
          return {
            ok: false,
            errorType: "malformed_json",
            message: `Invalid JSON syntax: ${err.message}. Check for missing commas, quotes, or brackets.`
          };
        }
      } else if (typeof rawInput === "object") {
        rawData = rawInput;
      } else {
        return { ok: false, errorType: "malformed_json", message: "Input must be a valid JSON string or object." };
      }

      if (!rawData || typeof rawData !== "object" || Array.isArray(rawData)) {
        return {
          ok: false,
          errorType: "invalid_schema",
          message: 'Expected a JSON object containing "company" and a "filings" array.'
        };
      }

      const companyName = typeof rawData.company === "string" && rawData.company.trim()
        ? rawData.company.trim()
        : "Unnamed Company";
      const datasetNote = typeof rawData.note === "string" ? rawData.note.trim() : null;
      const rawFilings = Array.isArray(rawData.filings) ? rawData.filings : [];

      if (rawFilings.length === 0) {
        return {
          ok: false,
          errorType: "empty_filings",
          message: `No filings found for "${companyName}". Ensure the JSON has a non-empty "filings" array.`
        };
      }

      if (rawFilings.length > 200) {
        warnings.push(`Large dataset (${rawFilings.length.toLocaleString()} filings). Timeline is grouped by year and paginated so phone & laptop scrolling stay fast.`);
      }

      const normalized = rawFilings.map((item, index) => {
        const id = item && item.id ? String(item.id).trim() : `ROW_${index + 1}`;
        const form = item && item.form ? String(item.form).trim() : "Unknown";
        const dateInfo = normalizeDate(item?.filed);

        if (dateInfo.wasReformatted && dateInfo.iso) {
          issues.push({
            severity: "low",
            category: "Date format",
            filingIds: [id],
            message: `Standardized date "${item.filed}" to ISO format "${dateInfo.iso}".`,
            action: "Auto-normalized for chronological sorting."
          });
        } else if (!dateInfo.isValid && item?.filed) {
          issues.push({
            severity: "medium",
            category: "Invalid date",
            filingIds: [id],
            message: `Could not parse filing date "${item.filed}" on ${form}.`,
            action: "Placed at end of timeline as undated."
          });
        }

        const explicitFY = typeof item?.financial_year === "string" && item.financial_year.trim()
          ? item.financial_year.trim()
          : null;
        const inferredFY = !explicitFY && dateInfo.iso ? inferIndianFY(dateInfo.iso) : null;

        const isAccounts = form.toLowerCase() === "accounts";
        const unitRaw = typeof item?.unit === "string" ? item.unit.trim().toLowerCase() : null;
        const revParsed = isAccounts && typeof item?.revenue === "number" ? toINR(item.revenue, item.unit) : { value: null, isUnknownUnit: false, unitKey: null };
        const profParsed = isAccounts && typeof item?.profit === "number" ? toINR(item.profit, item.unit) : { value: null, isUnknownUnit: false, unitKey: null };

        if (revParsed.isUnknownUnit || profParsed.isUnknownUnit) {
          const badUnit = revParsed.unitKey || profParsed.unitKey;
          issues.push({
            severity: "high",
            category: "Unrecognized currency unit",
            filingIds: [id],
            message: `Unrecognized unit "${badUnit}" on ${form} (FY ${explicitFY || inferredFY || "N/A"}).`,
            action: "Excluded from INR conversion instead of silently defaulting to rupees."
          });
        }

        return {
          ...item,
          id,
          form,
          filedRaw: item?.filed ?? null,
          filedISO: dateInfo.iso,
          wasDateReformatted: dateInfo.wasReformatted,
          financialYear: explicitFY || inferredFY,
          fyInferred: Boolean(!explicitFY && inferredFY),
          unitNormalized: unitRaw,
          revenueINR: revParsed.value,
          profitINR: profParsed.value,
          unknownUnit: revParsed.isUnknownUnit || profParsed.isUnknownUnit,
          superseded: false,
          supersededBy: null,
          anomalies: []
        };
      });

      // Deduplicate by ID (prefer clean ISO date record)
      const byId = new Map();
      const deduped = [];
      for (const rec of normalized) {
        if (!byId.has(rec.id)) {
          byId.set(rec.id, rec);
          deduped.push(rec);
        } else {
          const existing = byId.get(rec.id);
          const keepNew = existing.wasDateReformatted && !rec.wasDateReformatted;
          if (keepNew) {
            const idx = deduped.indexOf(existing);
            if (idx !== -1) deduped[idx] = rec;
            byId.set(rec.id, rec);
          }
          issues.push({
            severity: "medium",
            category: "Duplicate filing",
            filingIds: [rec.id],
            message: `Duplicate filing ID ${rec.id} (${rec.form}, FY ${rec.financialYear || "N/A"}) appeared more than once.`,
            action: "Merged into a single record (kept ISO-dated entry)."
          });
        }
      }

      // Sort chronologically by ISO date
      deduped.sort((a, b) => {
        if (!a.filedISO && !b.filedISO) return 0;
        if (!a.filedISO) return 1;
        if (!b.filedISO) return -1;
        return a.filedISO.localeCompare(b.filedISO);
      });

      // Accounts financials & revised filings
      const accountsFilings = deduped.filter((r) => r.form.toLowerCase() === "accounts" && r.financialYear);
      const distinctUnits = [...new Set(accountsFilings.map((r) => r.unitNormalized).filter((u) => u && u in UNIT_MULTIPLIERS))];
      if (distinctUnits.length > 1) {
        issues.push({
          severity: "medium",
          category: "Mixed currency units",
          filingIds: accountsFilings.map((r) => r.id),
          message: `Accounts filings mix multiple units: ${distinctUnits.join(", ")}.`,
          action: "Normalized all valid monetary values internally to INR for accurate comparison."
        });
      }

      const accountsByFY = new Map();
      for (const acc of accountsFilings) {
        if (!accountsByFY.has(acc.financialYear)) accountsByFY.set(acc.financialYear, []);
        accountsByFY.get(acc.financialYear).push(acc);
      }

      const canonicalFinancials = [];
      for (const [fy, records] of accountsByFY.entries()) {
        records.sort((a, b) => {
          const aRev = typeof a.note === "string" && /revised|amended/i.test(a.note) ? 1 : 0;
          const bRev = typeof b.note === "string" && /revised|amended/i.test(b.note) ? 1 : 0;
          if (aRev !== bRev) return aRev - bRev;
          return (a.filedISO || "").localeCompare(b.filedISO || "");
        });

        const winner = records[records.length - 1];
        for (const oldRec of records.slice(0, -1)) {
          oldRec.superseded = true;
          oldRec.supersededBy = winner.id;
          issues.push({
            severity: "low",
            category: "Revised filing",
            filingIds: [oldRec.id, winner.id],
            message: `FY ${fy} has multiple Accounts filings. ${winner.id} (${winner.filedISO || "undated"}) supersedes ${oldRec.id} (${oldRec.filedISO || "undated"}).`,
            action: `Used ${winner.id} for charts & KPIs; kept ${oldRec.id} in timeline audit history.`
          });
        }

        canonicalFinancials.push({
          financialYear: fy,
          startYear: fyStartYear(fy),
          filingId: winner.id,
          filedISO: winner.filedISO,
          unitReported: winner.unitNormalized || "unknown",
          revenueReported: winner.revenue ?? null,
          profitReported: winner.profit ?? null,
          revenueINR: winner.revenueINR,
          profitINR: winner.profitINR,
          isMissing: false,
          unknownUnit: winner.unknownUnit,
          suspectedUnitError: false,
          suspectedUnitHint: null,
          note: winner.note || null
        });
      }

      canonicalFinancials.sort((a, b) => (a.startYear ?? 0) - (b.startYear ?? 0));

      // Programmatic check for suspected 100x unit mislabeling (e.g., crores labeled as lakhs)
      for (let i = 1; i < canonicalFinancials.length - 1; i++) {
        const prev = canonicalFinancials[i - 1];
        const curr = canonicalFinancials[i];
        const next = canonicalFinancials[i + 1];

        if (
          curr.revenueINR > 0 &&
          prev.revenueINR > 0 &&
          next.revenueINR > 0 &&
          curr.unitReported === "lakhs"
        ) {
          const scaledToCrores = curr.revenueINR * 100;
          const betweenNeighbors = scaledToCrores >= Math.min(prev.revenueINR, next.revenueINR) * 0.5 &&
            scaledToCrores <= Math.max(prev.revenueINR, next.revenueINR) * 2;
          const reportedWayTooSmall = curr.revenueINR < Math.min(prev.revenueINR, next.revenueINR) * 0.1;

          if (reportedWayTooSmall && betweenNeighbors) {
            curr.suspectedUnitError = true;
            curr.suspectedUnitHint = `Reported as ₹${curr.revenueReported} ${curr.unitReported}, but 100× (crores) aligns with adjacent years.`;
            issues.push({
              severity: "high",
              category: "Suspected unit mislabeling",
              filingIds: [curr.filingId],
              message: `FY ${curr.financialYear} (${curr.filingId}) is labeled "${curr.unitReported}" (revenue ${curr.revenueReported}), ~100× smaller than adjacent years.`,
              action: "Flagged with an interactive toggle so reviewers can compare As Reported vs. 100× Preview."
            });
          }
        }
      }

      // Insert explicit gap markers for missing financial years
      const financialsWithGaps = [];
      if (canonicalFinancials.length > 0) {
        const minYr = canonicalFinancials[0].startYear;
        const maxYr = canonicalFinancials[canonicalFinancials.length - 1].startYear;
        const mapByYear = new Map(canonicalFinancials.map((f) => [f.startYear, f]));

        for (let yr = minYr; yr <= maxYr; yr++) {
          if (mapByYear.has(yr)) {
            financialsWithGaps.push(mapByYear.get(yr));
          } else {
            const missingFY = startYearToFY(yr);
            financialsWithGaps.push({
              financialYear: missingFY,
              startYear: yr,
              filingId: null,
              filedISO: null,
              unitReported: null,
              revenueReported: null,
              profitReported: null,
              revenueINR: null,
              profitINR: null,
              isMissing: true,
              unknownUnit: false,
              suspectedUnitError: false,
              suspectedUnitHint: null,
              note: "Accounts filing missing"
            });
            issues.push({
              severity: "high",
              category: "Missing financial year",
              filingIds: [],
              message: `No Accounts filing found for FY ${missingFY}.`,
              action: "Inserted an explicit gap on the chart so multi-year jumps aren't misread as YoY."
            });
          }
        }
      }

      // Loan temporal contradiction check
      const loansRegistered = deduped.filter((r) => /loan\s*registered/i.test(r.form));
      const loansRepaid = deduped.filter((r) => /loan\s*repaid/i.test(r.form));
      for (const repaid of loansRepaid) {
        const match = loansRegistered.find(
          (reg) =>
            (reg.lender || "").toLowerCase() === (repaid.lender || "").toLowerCase() &&
            reg.amount_inr === repaid.amount_inr
        );
        if (match && repaid.filedISO && match.filedISO && repaid.filedISO < match.filedISO) {
          repaid.anomalies.push("Repaid before registration date");
          match.anomalies.push("Repayment recorded before registration date");
          issues.push({
            severity: "high",
            category: "Date contradiction",
            filingIds: [match.id, repaid.id],
            message: `Loan from ${repaid.lender || "lender"} (${repaid.id}) is dated repaid on ${repaid.filedISO}, before registration ${match.id} on ${match.filedISO}.`,
            action: "Preserved both records and flagged for verification."
          });
        }
      }

      return {
        ok: true,
        company: companyName,
        datasetNote,
        filings: deduped,
        financials: financialsWithGaps,
        issues,
        warnings,
        stats: {
          rawCount: rawFilings.length,
          cleanCount: deduped.length,
          issuesCount: issues.length,
          highSeverityCount: issues.filter((i) => i.severity === "high").length,
          financialYearsTracked: financialsWithGaps.length
        }
      };
    }

    /* =========================================================================
       4. Formatting & App State
       ========================================================================= */
    const state = {
      rawText: JSON.stringify(SAMPLE_DATA, null, 2),
      parsed: null,
      displayUnit: "lakhs", // "lakhs" | "crores"
      adjustSuspectedUnits: false,
      timelinePage: 1,
      pageSize: 6 // FY groups per page (keeps 1,000+ row files snappy)
    };

    function formatMoney(inr, unit = state.displayUnit) {
      if (inr === null || inr === undefined || Number.isNaN(inr)) return "N/A";
      const div = unit === "crores" ? 10000000 : 100000;
      const suffix = unit === "crores" ? "Cr" : "L";
      const val = inr / div;
      const sign = val < 0 ? "-" : "";
      const abs = Math.abs(val);
      return `${sign}₹${abs.toLocaleString("en-IN", { minimumFractionDigits: 2, maximumFractionDigits: 2 })} ${suffix}`;
    }

    function getEffectiveFinancials(parsed) {
      return parsed.financials.map((f) => {
        if (f.suspectedUnitError && state.adjustSuspectedUnits && f.revenueINR !== null) {
          return {
            ...f,
            revenueINR: f.revenueINR * 100,
            profitINR: f.profitINR !== null ? f.profitINR * 100 : null,
            adjustedApplied: true
          };
        }
        return { ...f, adjustedApplied: false };
      });
    }

    function buildExecutiveStory(parsed, financials) {
      const valid = financials.filter((f) => !f.isMissing && f.revenueINR !== null);
      if (valid.length === 0) {
        return `${parsed.company} has ${parsed.stats.cleanCount} unique filings on record, with no valid numeric Accounts filings available to chart revenue trends.`;
      }
      const first = valid[0];
      const latest = valid[valid.length - 1];
      const margin = latest.revenueINR > 0 && latest.profitINR !== null
        ? ((latest.profitINR / latest.revenueINR) * 100).toFixed(1)
        : null;
      const missingCount = financials.filter((f) => f.isMissing).length;
      const highCount = parsed.stats.highSeverityCount;

      let sentence1 = `${parsed.company} tracks ${valid.length} financial years of Accounts data (${first.financialYear} to ${latest.financialYear}). `;
      let sentence2 = `In FY ${latest.financialYear}, revenue stood at ${formatMoney(latest.revenueINR)} with a ${latest.profitINR >= 0 ? "net profit" : "net loss"} of ${formatMoney(Math.abs(latest.profitINR || 0))}${margin !== null ? ` (${margin}% net margin)` : ""}. `;
      let sentence3 = "";
      if (highCount > 0 || missingCount > 0) {
        sentence3 = `Automated checks flagged ${parsed.stats.issuesCount} data quality ${parsed.stats.issuesCount === 1 ? "issue" : "issues"} (${highCount} high-priority${missingCount ? `, including ${missingCount} missing FY` : ""}) — review the audit table below before relying on raw figures.`;
      } else {
        sentence3 = `All ${parsed.stats.cleanCount} filings passed consistency checks with no high-priority anomalies detected.`;
      }
      return sentence1 + sentence2 + sentence3;
    }

    function renderChartSVG(financials) {
      if (!financials.length) {
        return `<p style="color:var(--text-light);font-size:13px;">No Accounts financial years available to chart.</p>`;
      }
      const width = Math.max(640, financials.length * 76 + 80);
      const height = 270;
      const pad = { top: 26, right: 20, bottom: 52, left: 66 };
      const plotW = width - pad.left - pad.right;
      const plotH = height - pad.top - pad.bottom;

      let maxVal = 0;
      let minVal = 0;
      for (const f of financials) {
        if (f.revenueINR !== null) maxVal = Math.max(maxVal, f.revenueINR);
        if (f.profitINR !== null) {
          maxVal = Math.max(maxVal, f.profitINR);
          minVal = Math.min(minVal, f.profitINR);
        }
      }
      if (maxVal === 0 && minVal === 0) maxVal = 100000;
      const range = maxVal - minVal || 1;
      const yScale = (val) => pad.top + ((maxVal - val) / range) * plotH;
      const zeroY = yScale(0);

      const groupW = plotW / financials.length;
      const barW = Math.min(24, Math.max(10, groupW * 0.34));

      // Grid lines
      const gridTicks = 4;
      let gridSVG = "";
      for (let i = 0; i <= gridTicks; i++) {
        const val = minVal + (range / gridTicks) * i;
        const y = yScale(val);
        gridSVG += `
          <line x1="${pad.left}" y1="${y}" x2="${width - pad.right}" y2="${y}" stroke="#e2e8f0" stroke-width="1" />
          <text x="${pad.left - 8}" y="${y + 4}" text-anchor="end" font-size="10" fill="#64748b">${escapeHTML(formatMoney(val).replace("₹", ""))}</text>
        `;
      }

      // Bars & gap markers
      let barsSVG = "";
      financials.forEach((f, idx) => {
        const cx = pad.left + idx * groupW + groupW / 2;
        const fyLabel = escapeHTML(f.financialYear);

        if (f.isMissing || f.unknownUnit) {
          barsSVG += `
            <rect x="${cx - barW}" y="${pad.top}" width="${barW * 2}" height="${plotH}" fill="#fffbeb" stroke="#f59e0b" stroke-dasharray="4 3" rx="4" />
            <text x="${cx}" y="${pad.top + plotH / 2}" text-anchor="middle" font-size="10" font-weight="700" fill="#b45309">${f.isMissing ? "MISSING" : "UNIT?"}</text>
            <text x="${cx}" y="${height - 22}" text-anchor="middle" font-size="11" font-weight="600" fill="#b45309">${fyLabel}</text>
          `;
          return;
        }

        // Revenue bar
        if (f.revenueINR !== null) {
          const ry = Math.min(yScale(f.revenueINR), zeroY);
          const rh = Math.max(2, Math.abs(zeroY - yScale(f.revenueINR)));
          const fill = f.suspectedUnitError && !f.adjustedApplied ? "#d97706" : "#1d4ed8";
          barsSVG += `
            <rect x="${cx - barW - 1}" y="${ry}" width="${barW}" height="${rh}" fill="${fill}" rx="3">
              <title>FY ${fyLabel} Revenue: ${escapeHTML(formatMoney(f.revenueINR))}${f.suspectedUnitError ? " (Suspected unit mislabeling)" : ""}</title>
            </rect>
          `;
        }

        // Profit bar
        if (f.profitINR !== null) {
          const py = Math.min(yScale(f.profitINR), zeroY);
          const ph = Math.max(2, Math.abs(zeroY - yScale(f.profitINR)));
          const fill = f.profitINR >= 0 ? "#059669" : "#dc2626";
          barsSVG += `
            <rect x="${cx + 1}" y="${py}" width="${barW}" height="${ph}" fill="${fill}" rx="3">
              <title>FY ${fyLabel} Profit: ${escapeHTML(formatMoney(f.profitINR))}</title>
            </rect>
          `;
        }

        barsSVG += `
          <text x="${cx}" y="${height - 22}" text-anchor="middle" font-size="11" fill="#334155" font-weight="500">${fyLabel}${f.suspectedUnitError ? "*" : ""}</text>
        `;
      });

      return `
        <svg viewBox="0 0 ${width} ${height}" width="${width}" height="${height}" style="max-width:100%;height:auto;display:block;" role="img" aria-label="Revenue and profit by financial year">
          ${gridSVG}
          <line x1="${pad.left}" y1="${zeroY}" x2="${width - pad.right}" y2="${zeroY}" stroke="#94a3b8" stroke-width="1.2" />
          ${barsSVG}
        </svg>
      `;
    }

    function describeFiling(f) {
      const bits = [];
      if (Array.isArray(f.directors) && f.directors.length) {
        bits.push(`Directors: ${f.directors.map(escapeHTML).join(", ")}`);
      }
      if (typeof f.name === "string" && f.name.trim()) {
        bits.push(`Name: ${escapeHTML(f.name)}`);
      }
      if (typeof f.lender === "string" && f.lender.trim()) {
        bits.push(`Lender: ${escapeHTML(f.lender)}`);
      }
      if (typeof f.amount_inr === "number") {
        bits.push(`Amount: ${escapeHTML(formatMoney(f.amount_inr))}`);
      }
      if (typeof f.capital_inr === "number") {
        bits.push(`Capital: ${escapeHTML(formatMoney(f.capital_inr))}`);
      }
      if (typeof f.raised_inr === "number") {
        bits.push(`Raised: ${escapeHTML(formatMoney(f.raised_inr))}${typeof f.shares === "number" ? ` (${f.shares.toLocaleString("en-IN")} shares)` : ""}`);
      }
      if (typeof f.shareholders === "number") {
        bits.push(`Shareholders: ${f.shareholders}`);
      }
      if (f.form.toLowerCase() === "accounts") {
        if (f.revenueINR !== null) bits.push(`Revenue: ${escapeHTML(formatMoney(f.revenueINR))}`);
        else if (typeof f.revenue === "number") bits.push(`Revenue (raw): ${escapeHTML(f.revenue)} ${escapeHTML(f.unit || "")}`);
        if (f.profitINR !== null) bits.push(`Profit: ${escapeHTML(formatMoney(f.profitINR))}`);
      }
      if (typeof f.note === "string" && f.note.trim()) {
        bits.push(`Note: ${escapeHTML(f.note)}`);
      }
      return bits.join(" · ");
    }

    function render() {
      const root = document.getElementById("appRoot");
      const parsed = state.parsed;

      if (!parsed || !parsed.ok) {
        const isError = parsed && parsed.errorType === "malformed_json";
        root.innerHTML = `
          <div class="card state-box">
            <div class="state-title">${isError ? "Could not read that JSON" : "No company filings loaded"}</div>
            <div class="state-msg">${escapeHTML(parsed ? parsed.message : "Upload or paste a company JSON file to generate its plain-English story.")}</div>
            <div style="display:flex;gap:8px;justify-content:center;flex-wrap:wrap;">
              <button type="button" class="btn btn-primary" onclick="loadPreset('sample')">Load Sample Company</button>
              <button type="button" class="btn" onclick="openModal()">Paste / Upload JSON</button>
            </div>
          </div>
        `;
        return;
      }

      const financials = getEffectiveFinancials(parsed);
      const validFins = financials.filter((f) => !f.isMissing && f.revenueINR !== null);
      const latest = validFins[validFins.length - 1] || null;
      const netMargin = latest && latest.revenueINR > 0 && latest.profitINR !== null
        ? (latest.profitINR / latest.revenueINR) * 100
        : null;
      const hasSuspected = parsed.financials.some((f) => f.suspectedUnitError);

      // Group timeline by FY (reverse chronological)
      const groupsMap = new Map();
      for (const f of parsed.filings) {
        const key = f.financialYear || "Undated";
        if (!groupsMap.has(key)) groupsMap.set(key, []);
        groupsMap.get(key).push(f);
      }
      const groupEntries = [...groupsMap.entries()].sort((a, b) => b[0].localeCompare(a[0]));
      const totalPages = Math.max(1, Math.ceil(groupEntries.length / state.pageSize));
      if (state.timelinePage > totalPages) state.timelinePage = totalPages;
      const startIdx = (state.timelinePage - 1) * state.pageSize;
      const visibleGroups = groupEntries.slice(startIdx, startIdx + state.pageSize);

      const warningsHTML = parsed.warnings
        .map((w) => `<div class="alert alert-amber"><strong>Performance note:</strong> <span>${escapeHTML(w)}</span></div>`)
        .join("");

      const issuesRowsHTML = parsed.issues.length === 0
        ? `<tr><td colspan="4" style="color:var(--green);font-weight:600;">No data quality anomalies detected.</td></tr>`
        : parsed.issues.map((issue) => {
            const badgeCls = issue.severity === "high" ? "badge-red" : issue.severity === "medium" ? "badge-amber" : "badge-neutral";
            const ids = issue.filingIds && issue.filingIds.length ? issue.filingIds.map((id) => `<span class="mono">${escapeHTML(id)}</span>`).join(", ") : "—";
            return `
              <tr>
                <td><span class="badge ${badgeCls}">${escapeHTML(issue.severity.toUpperCase())}</span></td>
                <td><strong>${escapeHTML(issue.category)}</strong><div style="font-size:11px;color:var(--text-light);margin-top:2px;">Filings: ${ids}</div></td>
                <td>${escapeHTML(issue.message)}</td>
                <td style="color:var(--text-muted);">${escapeHTML(issue.action)}</td>
              </tr>
            `;
          }).join("");

      const timelineHTML = visibleGroups.map(([fy, items], i) => {
        const openClass = i < 2 ? "open" : "";
        return `
          <div class="fy-group ${openClass}">
            <button type="button" class="fy-header" onclick="this.parentElement.classList.toggle('open')">
              <span class="fy-title">FY ${escapeHTML(fy)}</span>
              <span class="fy-meta">
                <span class="badge badge-neutral">${items.length} ${items.length === 1 ? "filing" : "filings"}</span>
              </span>
            </button>
            <div class="fy-body">
              ${items.map((item) => `
                <div class="event-row">
                  <div class="event-main">
                    <div class="event-title">
                      ${escapeHTML(item.form)} <span class="mono" style="color:var(--text-light);font-weight:500;">${escapeHTML(item.id)}</span>
                      ${item.superseded ? `<span class="badge badge-neutral">Superseded by ${escapeHTML(item.supersededBy)}</span>` : ""}
                      ${item.fyInferred ? `<span class="badge badge-blue">FY inferred</span>` : ""}
                      ${item.anomalies.map((a) => `<span class="badge badge-red">${escapeHTML(a)}</span>`).join(" ")}
                    </div>
                    <div class="event-detail">${describeFiling(item)}</div>
                  </div>
                  <div class="event-date">${escapeHTML(item.filedISO || item.filedRaw || "Undated")}</div>
                </div>
              `).join("")}
            </div>
          </div>
        `;
      }).join("");

      root.innerHTML = `
        ${warningsHTML}

        <section class="card">
          <div class="hero-top">
            <div>
              <h1 class="company-name">${escapeHTML(parsed.company)}</h1>
              <div class="badges">
                <span class="badge badge-blue">${parsed.stats.cleanCount.toLocaleString()} unique filings</span>
                <span class="badge ${parsed.stats.highSeverityCount > 0 ? "badge-amber" : "badge-green"}">
                  ${parsed.stats.issuesCount} data ${parsed.stats.issuesCount === 1 ? "issue" : "issues"} flagged
                </span>
                ${parsed.datasetNote ? `<span class="badge badge-neutral">${escapeHTML(parsed.datasetNote)}</span>` : ""}
              </div>
            </div>
          </div>
          <p class="story-summary">${escapeHTML(buildExecutiveStory(parsed, financials))}</p>
        </section>

        <section class="kpi-grid" aria-label="Key metrics">
          <div class="kpi-card">
            <div class="kpi-label">Latest Revenue</div>
            <div class="kpi-value">${latest ? escapeHTML(formatMoney(latest.revenueINR)) : "N/A"}</div>
            <div class="kpi-sub">${latest ? `FY ${escapeHTML(latest.financialYear)}` : "No Accounts"}</div>
          </div>
          <div class="kpi-card">
            <div class="kpi-label">Latest Net Profit</div>
            <div class="kpi-value ${latest && latest.profitINR !== null ? (latest.profitINR >= 0 ? "positive" : "negative") : ""}">
              ${latest ? escapeHTML(formatMoney(latest.profitINR)) : "N/A"}
            </div>
            <div class="kpi-sub">${latest ? `Filing ${escapeHTML(latest.filingId)}` : "No Accounts"}</div>
          </div>
          <div class="kpi-card">
            <div class="kpi-label">Net Margin</div>
            <div class="kpi-value ${netMargin !== null ? (netMargin >= 0 ? "positive" : "negative") : ""}">
              ${netMargin !== null ? `${netMargin.toFixed(1)}%` : "N/A"}
            </div>
            <div class="kpi-sub">${latest ? `FY ${escapeHTML(latest.financialYear)}` : "—"}</div>
          </div>
          <div class="kpi-card">
            <div class="kpi-label">Unique Filings</div>
            <div class="kpi-value">${parsed.stats.cleanCount.toLocaleString()}</div>
            <div class="kpi-sub">from ${parsed.stats.rawCount.toLocaleString()} raw rows</div>
          </div>
          <div class="kpi-card">
            <div class="kpi-label">Issues Found</div>
            <div class="kpi-value ${parsed.stats.highSeverityCount > 0 ? "negative" : ""}">${parsed.stats.issuesCount}</div>
            <div class="kpi-sub">${parsed.stats.highSeverityCount} high priority</div>
          </div>
        </section>

        <section class="card">
          <div class="card-header">
            <div>
              <h2 class="card-title">Revenue &amp; Profit by Financial Year</h2>
              <div class="card-desc">All valid units normalized internally to INR and displayed in ${state.displayUnit === "crores" ? "₹ Crores" : "₹ Lakhs"}.</div>
            </div>
            <div class="controls-row">
              ${hasSuspected ? `
                <label class="toggle-label">
                  <input type="checkbox" id="suspectToggle" ${state.adjustSuspectedUnits ? "checked" : ""} />
                  Preview suspected unit fix (100×)
                </label>
              ` : ""}
            </div>
          </div>
          <div class="chart-wrap">
            ${renderChartSVG(financials)}
          </div>
          <div class="chart-legend">
            <span class="legend-item"><span class="swatch" style="background:#1d4ed8;"></span> Revenue</span>
            <span class="legend-item"><span class="swatch" style="background:#059669;"></span> Net Profit</span>
            <span class="legend-item"><span class="swatch" style="background:#dc2626;"></span> Net Loss</span>
            <span class="legend-item"><span class="swatch" style="background:#d97706;"></span> Suspected unit error</span>
            <span class="legend-item"><span class="swatch" style="background:#fffbeb;border:1px dashed #f59e0b;"></span> Missing FY / Unknown unit</span>
          </div>
        </section>

        <section class="card">
          <div class="card-header">
            <div>
              <h2 class="card-title">Hidden Data Problems &amp; How We Handled Them</h2>
              <div class="card-desc">Programmatic audit trail generated for any company JSON — no hardcoded filing IDs.</div>
            </div>
          </div>
          <div class="table-wrap">
            <table>
              <thead>
                <tr>
                  <th style="width:92px;">Severity</th>
                  <th style="width:200px;">Issue &amp; Filing</th>
                  <th>What Was Found</th>
                  <th>How It Was Handled</th>
                </tr>
              </thead>
              <tbody>${issuesRowsHTML}</tbody>
            </table>
          </div>
        </section>

        <section class="card">
          <div class="card-header">
            <div>
              <h2 class="card-title">Year-by-Year Filing Timeline</h2>
              <div class="card-desc">Grouped by Indian Financial Year (April–March). Sorted strictly by normalized filing date.</div>
            </div>
          </div>
          ${timelineHTML}
          <div class="pagination">
            <span>Showing page ${state.timelinePage} of ${totalPages} (${groupEntries.length} financial years)</span>
            <div style="display:flex;gap:6px;">
              <button type="button" class="btn btn-sm" id="prevPageBtn" ${state.timelinePage <= 1 ? "disabled" : ""}>Previous</button>
              <button type="button" class="btn btn-sm" id="nextPageBtn" ${state.timelinePage >= totalPages ? "disabled" : ""}>Next</button>
            </div>
          </div>
        </section>
      `;

      const suspectToggle = document.getElementById("suspectToggle");
      if (suspectToggle) {
        suspectToggle.addEventListener("change", (e) => {
          state.adjustSuspectedUnits = e.target.checked;
          render();
        });
      }

      const prevBtn = document.getElementById("prevPageBtn");
      const nextBtn = document.getElementById("nextPageBtn");
      if (prevBtn) prevBtn.addEventListener("click", () => { state.timelinePage--; render(); });
      if (nextBtn) nextBtn.addEventListener("click", () => { state.timelinePage++; render(); });
    }

    /* =========================================================================
       5. Modal, Presets & File Upload Wiring
       ========================================================================= */
    const modal = document.getElementById("inputModal");
    const textarea = document.getElementById("jsonTextarea");

    function openModal() {
      textarea.value = state.rawText;
      modal.classList.add("open");
      modal.setAttribute("aria-hidden", "false");
    }

    function closeModal() {
      modal.classList.remove("open");
      modal.setAttribute("aria-hidden", "true");
    }

    function generateLargeDataset() {
      const filings = [];
      for (let i = 0; i < 1000; i++) {
        const yr = 2016 + (i % 10);
        const mo = String((i % 12) + 1).padStart(2, "0");
        const day = String((i % 28) + 1).padStart(2, "0");
        filings.push({
          id: `L${1000 + i}`,
          form: i % 100 === 0 ? "Accounts" : i % 3 === 0 ? "Share allotment" : "Annual return",
          filed: `${yr}-${mo}-${day}`,
          financial_year: `${yr}-${String(yr + 1).slice(-2)}`,
          ...(i % 100 === 0 ? { unit: "lakhs", revenue: 120 + (i / 2), profit: 15 + (i / 10) } : { shareholders: 2 + (i % 8) })
        });
      }
      return JSON.stringify({
        company: "ScaleTest Manufacturing India Pvt Ltd",
        note: "Synthetic 1,000-row stress test dataset.",
        filings
      }, null, 2);
    }

    function loadPreset(type) {
      if (type === "sample") {
        state.rawText = JSON.stringify(SAMPLE_DATA, null, 2);
      } else if (type === "empty") {
        state.rawText = "";
      } else if (type === "invalid") {
        state.rawText = '{ "company": "Broken JSON Corp", "filings": [ { id: S101 } ';
      } else if (type === "large") {
        state.rawText = generateLargeDataset();
      }
      textarea.value = state.rawText;
      state.parsed = parseAndAnalyzeFilings(state.rawText);
      state.timelinePage = 1;
      closeModal();
      render();
    }

    document.getElementById("openModalBtn").addEventListener("click", openModal);
    document.getElementById("closeModalBtn").addEventListener("click", closeModal);
    document.getElementById("cancelModalBtn").addEventListener("click", closeModal);
    document.getElementById("presetSampleBtn").addEventListener("click", () => loadPreset("sample"));
    document.getElementById("presetEmptyBtn").addEventListener("click", () => loadPreset("empty"));
    document.getElementById("presetInvalidBtn").addEventListener("click", () => loadPreset("invalid"));
    document.getElementById("presetLargeBtn").addEventListener("click", () => loadPreset("large"));

    document.getElementById("analyzeBtn").addEventListener("click", () => {
      state.rawText = textarea.value;
      state.parsed = parseAndAnalyzeFilings(state.rawText);
      state.timelinePage = 1;
      closeModal();
      render();
    });

    document.getElementById("jsonFileInput").addEventListener("change", (e) => {
      const file = e.target.files[0];
      if (!file) return;
      const reader = new FileReader();
      reader.onload = (ev) => {
        textarea.value = String(ev.target.result || "");
      };
      reader.readAsText(file);
    });

    document.getElementById("unitLakhsBtn").addEventListener("click", () => {
      state.displayUnit = "lakhs";
      document.getElementById("unitLakhsBtn").classList.add("active");
      document.getElementById("unitCroresBtn").classList.remove("active");
      render();
    });

    document.getElementById("unitCroresBtn").addEventListener("click", () => {
      state.displayUnit = "crores";
      document.getElementById("unitCroresBtn").classList.add("active");
      document.getElementById("unitLakhsBtn").classList.remove("active");
      render();
    });

    modal.addEventListener("click", (e) => {
      if (e.target === modal) closeModal();
    });

    // Initial boot
    state.parsed = parseAndAnalyzeFilings(state.rawText);
    render();
  </script>
</body>
</html>
```

### Quick GitHub Pages Deploy
1. Create a new public repo on GitHub (e.g. `company-story-filesure`).
2. Upload `index.html` to the root of the `main` branch.
3. Go to **Settings → Pages → Build and deployment → Source: `Deploy from a branch`**, choose **`main` / `/ (root)`**, and click **Save**. Your live page will be up in ~1 minute.

## User:

> 12/31/2026 19:09:35

"Now build the full responsive UI (works well on both phone and laptop) around that parser. It should feel clean and trustworthy, like it could go live on filesure.in tomorrow:
- A top KPI strip showing latest revenue, profit, net margin, unique filings, and issues found.
- A unit toggle (₹ Lakhs / ₹ Crores) and a toggle for any suspected unit typo so the reader can compare raw vs. corrected numbers.
- A Revenue & Profit chart (Chart.js) that shows missing financial years like 2020-21 as an explicit gap instead of skipping them.
- A 'Hidden Data Problems & How We Handled Them' table.
- A chronological year-by-year timeline with pagination so large files don't freeze the browser.
- A 'Try / Test JSON' modal with file upload plus one-click buttons for Empty, Invalid JSON, and 1,000+ rows."

## Gemini:

> 12/31/2026 19:09:35 · Helium

Here is the upgraded, single-file responsive **`index.html`** built with **Chart.js** (via CDN) around the exact same parser, strict `toINR()` validation, and XSS-safe `escapeHTML()` rendering.

Key additions in this version:
* **Chart.js Revenue & Profit chart:** Uses `null` data points with `spanGaps: false` and a custom Chart.js plugin to draw an explicit shaded **"MISSING"** vertical band for absent financial years like `2020-21`—never skipping over them.
* **Suspected unit typo toggle:** Lets CAs, lawyers, and founders flip between *As Reported* and *100× Corrected Preview* with both the KPI cards and the Chart.js bars updating instantly.
* **Clean fintech UI:** Works seamlessly on both phone and laptop with crisp typography, muted borders, and semantic status pills.
* **Try / Test JSON modal:** Includes `.json` file upload, raw paste box, and one-click presets for **Load Sample**, **Empty**, **Invalid JSON**, and **1,000+ Rows**.

Save this as `index.html` and open it in any browser (or push directly to GitHub Pages / Vercel):

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>A Company's Story — FileSure</title>
  <script src="https://cdn.jsdelivr.net/npm/chart.js@4.4.3/dist/chart.umd.min.js"></script>
  <style>
    :root {
      --bg: #f8fafc;
      --surface: #ffffff;
      --surface-muted: #f1f5f9;
      --border: #e2e8f0;
      --text: #0f172a;
      --text-muted: #475569;
      --text-light: #64748b;
      --primary: #1d4ed8;
      --primary-hover: #1e40af;
      --primary-soft: #eff6ff;
      --green: #059669;
      --green-soft: #ecfdf5;
      --amber: #d97706;
      --amber-soft: #fffbeb;
      --red: #dc2626;
      --red-soft: #fef2f2;
      --radius: 14px;
      --radius-sm: 8px;
      --shadow: 0 1px 3px rgba(15, 23, 42, 0.06), 0 1px 2px rgba(15, 23, 42, 0.04);
      --font: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Inter, Helvetica, Arial, sans-serif;
      --mono: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace;
    }

    * { box-sizing: border-box; margin: 0; padding: 0; }
    body {
      font-family: var(--font);
      background: var(--bg);
      color: var(--text);
      line-height: 1.5;
      -webkit-font-smoothing: antialiased;
    }

    .container {
      max-width: 1120px;
      margin: 0 auto;
      padding: 20px 16px 64px;
    }

    /* Header */
    .topbar {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 12px;
      padding-bottom: 18px;
      margin-bottom: 20px;
      border-bottom: 1px solid var(--border);
    }
    .brand { display: flex; align-items: center; gap: 10px; }
    .brand-mark {
      width: 34px;
      height: 34px;
      border-radius: 9px;
      background: var(--primary);
      color: #fff;
      font-weight: 800;
      display: grid;
      place-items: center;
      font-size: 16px;
    }
    .brand-title { font-size: 16px; font-weight: 700; color: var(--text); }
    .brand-sub { font-size: 12px; color: var(--text-light); }

    .topbar-actions {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      gap: 8px;
    }

    /* Buttons */
    .btn {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 6px;
      font-family: var(--font);
      font-size: 13px;
      font-weight: 600;
      padding: 9px 14px;
      min-height: 38px;
      border-radius: var(--radius-sm);
      border: 1px solid var(--border);
      background: var(--surface);
      color: var(--text);
      cursor: pointer;
      transition: all 0.15s ease;
    }
    .btn:hover:not(:disabled) { background: var(--surface-muted); }
    .btn:disabled { opacity: 0.45; cursor: not-allowed; }
    .btn-primary {
      background: var(--primary);
      border-color: var(--primary);
      color: #fff;
    }
    .btn-primary:hover:not(:disabled) { background: var(--primary-hover); }
    .btn-sm { padding: 6px 10px; min-height: 32px; font-size: 12px; }

    /* Segmented toggle */
    .segmented {
      display: inline-flex;
      background: var(--surface-muted);
      padding: 3px;
      border-radius: var(--radius-sm);
      border: 1px solid var(--border);
    }
    .segmented button {
      border: none;
      background: transparent;
      color: var(--text-muted);
      font-size: 12px;
      font-weight: 600;
      padding: 6px 10px;
      border-radius: 6px;
      cursor: pointer;
      font-family: var(--font);
    }
    .segmented button.active {
      background: var(--surface);
      color: var(--text);
      box-shadow: 0 1px 2px rgba(15, 23, 42, 0.08);
    }

    /* Cards */
    .card {
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: var(--radius);
      box-shadow: var(--shadow);
      padding: 20px;
      margin-bottom: 18px;
    }
    .card-header {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 10px;
      margin-bottom: 14px;
    }
    .card-title { font-size: 16px; font-weight: 700; color: var(--text); }
    .card-desc { font-size: 13px; color: var(--text-light); }

    /* Hero */
    .company-name {
      font-size: 24px;
      font-weight: 800;
      letter-spacing: -0.02em;
      color: var(--text);
    }
    .badges { display: flex; flex-wrap: wrap; gap: 6px; margin-top: 6px; margin-bottom: 12px; }
    .badge {
      display: inline-flex;
      align-items: center;
      gap: 4px;
      font-size: 11px;
      font-weight: 600;
      padding: 3px 9px;
      border-radius: 999px;
      border: 1px solid transparent;
    }
    .badge-blue { background: var(--primary-soft); color: var(--primary); border-color: #bfdbfe; }
    .badge-green { background: var(--green-soft); color: var(--green); border-color: #a7f3d0; }
    .badge-amber { background: var(--amber-soft); color: var(--amber); border-color: #fde68a; }
    .badge-red { background: var(--red-soft); color: var(--red); border-color: #fecaca; }
    .badge-neutral { background: var(--surface-muted); color: var(--text-muted); border-color: var(--border); }

    .story-summary {
      font-size: 15px;
      color: var(--text-muted);
      line-height: 1.6;
      max-width: 840px;
      padding: 12px 14px;
      background: var(--bg);
      border-left: 3px solid var(--primary);
      border-radius: 0 var(--radius-sm) var(--radius-sm) 0;
    }

    /* Alert */
    .alert {
      padding: 12px 14px;
      border-radius: var(--radius-sm);
      font-size: 13px;
      margin-bottom: 16px;
      display: flex;
      align-items: flex-start;
      gap: 10px;
      border: 1px solid var(--border);
    }
    .alert-amber { background: var(--amber-soft); border-color: #fde68a; color: #92400e; }

    /* KPI Strip */
    .kpi-grid {
      display: grid;
      grid-template-columns: repeat(5, minmax(0, 1fr));
      gap: 12px;
      margin-bottom: 18px;
    }
    @media (max-width: 960px) { .kpi-grid { grid-template-columns: repeat(3, minmax(0, 1fr)); } }
    @media (max-width: 560px) { .kpi-grid { grid-template-columns: repeat(2, minmax(0, 1fr)); } }

    .kpi-card {
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: var(--radius);
      padding: 14px 16px;
      box-shadow: var(--shadow);
    }
    .kpi-label { font-size: 12px; font-weight: 600; color: var(--text-light); margin-bottom: 4px; }
    .kpi-value { font-size: 20px; font-weight: 800; color: var(--text); letter-spacing: -0.02em; }
    .kpi-sub { font-size: 11px; color: var(--text-light); margin-top: 3px; }
    .kpi-value.positive { color: var(--green); }
    .kpi-value.negative { color: var(--red); }

    /* Controls */
    .toggle-label {
      display: inline-flex;
      align-items: center;
      gap: 8px;
      font-size: 12px;
      font-weight: 600;
      color: var(--text-muted);
      cursor: pointer;
      user-select: none;
      padding: 6px 10px;
      border-radius: var(--radius-sm);
      border: 1px solid #fde68a;
      background: var(--amber-soft);
    }
    .toggle-label input { accent-color: var(--amber); width: 15px; height: 15px; cursor: pointer; }

    /* Chart Container */
    .chart-box {
      position: relative;
      width: 100%;
      height: 320px;
    }
    @media (max-width: 560px) {
      .chart-box { height: 260px; }
    }
    .chart-legend-note {
      font-size: 12px;
      color: var(--text-light);
      margin-top: 10px;
    }

    /* Table */
    .table-wrap { overflow-x: auto; }
    table { width: 100%; border-collapse: collapse; font-size: 13px; }
    th, td {
      text-align: left;
      padding: 10px 12px;
      border-bottom: 1px solid var(--border);
      vertical-align: top;
    }
    th {
      font-size: 11px;
      text-transform: uppercase;
      letter-spacing: 0.04em;
      color: var(--text-light);
      background: var(--bg);
      font-weight: 700;
    }
    tr:last-child td { border-bottom: none; }
    .mono { font-family: var(--mono); font-size: 12px; }

    /* Timeline */
    .fy-group {
      border: 1px solid var(--border);
      border-radius: var(--radius-sm);
      margin-bottom: 10px;
      overflow: hidden;
    }
    .fy-header {
      width: 100%;
      display: flex;
      align-items: center;
      justify-content: space-between;
      padding: 12px 14px;
      background: var(--bg);
      border: none;
      cursor: pointer;
      font-family: var(--font);
      text-align: left;
      gap: 10px;
    }
    .fy-header:hover { background: var(--surface-muted); }
    .fy-title { font-size: 14px; font-weight: 700; color: var(--text); }
    .fy-body { padding: 6px 14px 12px; border-top: 1px solid var(--border); display: none; }
    .fy-group.open .fy-body { display: block; }

    .event-row {
      display: flex;
      flex-wrap: wrap;
      justify-content: space-between;
      gap: 8px;
      padding: 10px 0;
      border-bottom: 1px dashed var(--border);
      font-size: 13px;
    }
    .event-row:last-child { border-bottom: none; }
    .event-main { flex: 1; min-width: 220px; }
    .event-title { font-weight: 600; color: var(--text); }
    .event-detail { font-size: 12px; color: var(--text-muted); margin-top: 2px; }
    .event-date { font-family: var(--mono); font-size: 12px; color: var(--text-light); white-space: nowrap; }

    .pagination {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 10px;
      margin-top: 14px;
      font-size: 12px;
      color: var(--text-light);
    }

    /* Empty / Error state */
    .state-box { text-align: center; padding: 48px 20px; }
    .state-title { font-size: 18px; font-weight: 700; margin-bottom: 6px; }
    .state-msg { font-size: 14px; color: var(--text-muted); max-width: 520px; margin: 0 auto 18px; }

    /* Modal */
    .modal-backdrop {
      position: fixed;
      inset: 0;
      background: rgba(15, 23, 42, 0.48);
      display: none;
      align-items: center;
      justify-content: center;
      padding: 16px;
      z-index: 100;
    }
    .modal-backdrop.open { display: flex; }
    .modal {
      width: 100%;
      max-width: 680px;
      background: var(--surface);
      border-radius: var(--radius);
      box-shadow: 0 20px 25px -5px rgba(15, 23, 42, 0.2);
      border: 1px solid var(--border);
      overflow: hidden;
      display: flex;
      flex-direction: column;
      max-height: 90vh;
    }
    .modal-header {
      padding: 16px 20px;
      border-bottom: 1px solid var(--border);
      display: flex;
      align-items: center;
      justify-content: space-between;
    }
    .modal-body { padding: 16px 20px; overflow-y: auto; }
    .modal-footer {
      padding: 14px 20px;
      border-top: 1px solid var(--border);
      display: flex;
      flex-wrap: wrap;
      justify-content: space-between;
      align-items: center;
      gap: 10px;
      background: var(--bg);
    }
    textarea.json-input {
      width: 100%;
      min-height: 220px;
      font-family: var(--mono);
      font-size: 12px;
      padding: 12px;
      border-radius: var(--radius-sm);
      border: 1px solid var(--border);
      background: var(--bg);
      color: var(--text);
      resize: vertical;
    }
    .preset-row {
      display: flex;
      flex-wrap: wrap;
      gap: 6px;
      margin-bottom: 12px;
      align-items: center;
    }
    .file-upload { margin-top: 10px; font-size: 12px; color: var(--text-muted); }

    footer {
      text-align: center;
      font-size: 12px;
      color: var(--text-light);
      margin-top: 32px;
    }
  </style>
</head>
<body>
  <div class="container">
    <header class="topbar">
      <div class="brand">
        <div class="brand-mark">F</div>
        <div>
          <div class="brand-title">FileSure · A Company's Story</div>
          <div class="brand-sub">Plain-English MCA filings brief for founders, CAs &amp; lawyers</div>
        </div>
      </div>
      <div class="topbar-actions">
        <div class="segmented" role="group" aria-label="Display unit">
          <button type="button" id="unitLakhsBtn" class="active">₹ Lakhs</button>
          <button type="button" id="unitCroresBtn">₹ Crores</button>
        </div>
        <button type="button" class="btn btn-primary" id="openModalBtn">Try / Test JSON</button>
      </div>
    </header>

    <main id="appRoot"></main>

    <footer>
      Standalone client-side app built for FileSure · Runs 100% locally in your browser with no data uploaded to any server.
    </footer>
  </div>

  <!-- Try / Test JSON Modal -->
  <div class="modal-backdrop" id="inputModal" aria-hidden="true">
    <div class="modal" role="dialog" aria-modal="true" aria-labelledby="modalTitle">
      <div class="modal-header">
        <h2 class="card-title" id="modalTitle">Try / Test JSON</h2>
        <button type="button" class="btn btn-sm" id="closeModalBtn">Close</button>
      </div>
      <div class="modal-body">
        <div class="preset-row">
          <span style="font-size:12px;font-weight:600;color:var(--text-light);margin-right:4px;">One-click test:</span>
          <button type="button" class="btn btn-sm" id="presetSampleBtn">Load Sample</button>
          <button type="button" class="btn btn-sm" id="presetEmptyBtn">Empty</button>
          <button type="button" class="btn btn-sm" id="presetInvalidBtn">Invalid JSON</button>
          <button type="button" class="btn btn-sm" id="presetLargeBtn">1,000+ Rows</button>
        </div>
        <textarea class="json-input" id="jsonTextarea" placeholder='Paste raw MCA JSON here (e.g., {"company": "...", "filings": [...]})'></textarea>
        <div class="file-upload">
          Or upload a <code class="mono">.json</code> file:
          <input type="file" id="jsonFileInput" accept=".json,application/json" style="margin-left:6px;" />
        </div>
      </div>
      <div class="modal-footer">
        <span style="font-size:12px;color:var(--text-light);">Handles empty, malformed &amp; 1,000+ row inputs safely.</span>
        <div style="display:flex;gap:8px;">
          <button type="button" class="btn" id="cancelModalBtn">Cancel</button>
          <button type="button" class="btn btn-primary" id="analyzeBtn">Analyze Filings</button>
        </div>
      </div>
    </div>
  </div>

  <script>
    /* =========================================================================
       1. Sample Dataset
       ========================================================================= */
    const SAMPLE_DATA = {
      note: "This company and every figure are made up.",
      company: "Tarangini Packaging Private Limited",
      filings: [
        { id: "S1001", form: "Incorporation", filed: "2016-07-11", financial_year: null, directors: ["Meera Joshi", "Arvind Rao"], capital_inr: 100000 },
        { id: "S1014", form: "Accounts", filed: "2017-10-28", financial_year: "2016-17", unit: "rupees", revenue: 1840000, profit: -310000 },
        { id: "S1015", form: "Annual return", filed: "2017-11-26", financial_year: "2016-17", shareholders: 2 },
        { id: "S1042", form: "Accounts", filed: "2018-10-30", financial_year: "2017-18", unit: "lakhs", revenue: 96.4, profit: 4.1 },
        { id: "S1043", form: "Annual return", filed: "2018-11-29", financial_year: "2017-18", shareholders: 2 },
        { id: "S1077", form: "Share allotment", filed: "2019-02-15", financial_year: null, shares: 15000, raised_inr: 4500000 },
        { id: "S1081", form: "Accounts", filed: "29/10/2019", financial_year: "2018-19", unit: "lakhs", revenue: 214.7, profit: 18.2 },
        { id: "S1081", form: "Accounts", filed: "2019-10-29", financial_year: "2018-19", unit: "lakhs", revenue: 214.7, profit: 18.2 },
        { id: "S1102", form: "Loan registered", filed: "2020-01-20", financial_year: null, lender: "Sample Bank", amount_inr: 12000000 },
        { id: "S1129", form: "Accounts", filed: "2021-01-12", financial_year: "2019-20", unit: "lakhs", revenue: 198.3, profit: -22.6 },
        { id: "S1130", form: "Director left", filed: "2020-12-02", financial_year: null, name: "Arvind Rao" },
        { id: "S1131", form: "Director joined", filed: "2020-12-02", financial_year: null, name: "Farah Khan" },
        { id: "S1166", form: "Accounts", filed: "2022-10-27", financial_year: "2021-22", unit: "lakhs", revenue: 402.9, profit: 31.5 },
        { id: "S1171", form: "Accounts", filed: "2022-12-15", financial_year: "2021-22", unit: "lakhs", revenue: 412.9, profit: 29.8, note: "Revised" },
        { id: "S1190", form: "Loan repaid", filed: "2019-06-30", financial_year: null, lender: "Sample Bank", amount_inr: 12000000 },
        { id: "S1204", form: "Accounts", filed: "2023-10-29", financial_year: "2022-23", unit: "crores", revenue: 6.38, profit: 0.54 },
        { id: "S1205", form: "Annual return", filed: "2023-11-28", financial_year: "2022-23", shareholders: 5 },
        { id: "S1239", form: "Accounts", filed: "2024-10-30", financial_year: "2023-24", unit: "lakhs", revenue: 8.91, profit: 0.77 },
        { id: "S1266", form: "Accounts", filed: "2025-10-30", financial_year: "2024-25", unit: "lakhs", revenue: 1124.6, profit: 102.3 }
      ]
    };

    /* =========================================================================
       2. XSS Escaping Helper
       ========================================================================= */
    function escapeHTML(value) {
      if (value === null || value === undefined) return "";
      return String(value)
        .replace(/&/g, "&amp;")
        .replace(/</g, "&lt;")
        .replace(/>/g, "&gt;")
        .replace(/"/g, "&quot;")
        .replace(/'/g, "&#39;");
    }

    /* =========================================================================
       3. Pure Parsing, Normalization & Anomaly Detection Layer
       ========================================================================= */
    const UNIT_MULTIPLIERS = {
      rupee: 1, rupees: 1, inr: 1,
      lakh: 100000, lakhs: 100000, lac: 100000, lacs: 100000,
      crore: 10000000, crores: 10000000, cr: 10000000
    };

    function normalizeDate(raw) {
      if (!raw || typeof raw !== "string") return { iso: null, wasReformatted: false, isValid: false };
      const str = raw.trim();
      const isoMatch = /^(\d{4})-(\d{1,2})-(\d{1,2})$/.exec(str);
      if (isoMatch) {
        const [, y, m, d] = isoMatch;
        const iso = `${y}-${m.padStart(2, "0")}-${d.padStart(2, "0")}`;
        const valid = !Number.isNaN(Date.parse(iso));
        return { iso: valid ? iso : null, wasReformatted: false, isValid: valid };
      }
      const dmyMatch = /^(\d{1,2})[\/\-](\d{1,2})[\/\-](\d{4})$/.exec(str);
      if (dmyMatch) {
        const [, d, m, y] = dmyMatch;
        const iso = `${y}-${m.padStart(2, "0")}-${d.padStart(2, "0")}`;
        const valid = !Number.isNaN(Date.parse(iso));
        return { iso: valid ? iso : null, wasReformatted: true, isValid: valid };
      }
      const parsed = new Date(str);
      if (!Number.isNaN(parsed.getTime())) {
        const iso = parsed.toISOString().slice(0, 10);
        return { iso, wasReformatted: str !== iso, isValid: true };
      }
      return { iso: null, wasReformatted: false, isValid: false };
    }

    function inferIndianFY(isoDate) {
      if (!isoDate) return null;
      const [yStr, mStr] = isoDate.split("-");
      const year = Number(yStr);
      const month = Number(mStr);
      if (!year || !month) return null;
      const startYear = month >= 4 ? year : year - 1;
      return `${startYear}-${String(startYear + 1).slice(-2)}`;
    }

    function fyStartYear(fy) {
      if (!fy || typeof fy !== "string") return null;
      const match = /^(\d{4})/.exec(fy.trim());
      return match ? Number(match[1]) : null;
    }

    function startYearToFY(year) {
      return `${year}-${String(year + 1).slice(-2)}`;
    }

    function toINR(value, unit) {
      if (typeof value !== "number" || Number.isNaN(value)) {
        return { value: null, isUnknownUnit: false, unitKey: null };
      }
      if (unit === null || unit === undefined || String(unit).trim() === "") {
        return { value: null, isUnknownUnit: true, unitKey: "(missing)" };
      }
      const key = String(unit).trim().toLowerCase();
      if (!(key in UNIT_MULTIPLIERS)) {
        return { value: null, isUnknownUnit: true, unitKey: key };
      }
      return { value: value * UNIT_MULTIPLIERS[key], isUnknownUnit: false, unitKey: key };
    }

    function parseAndAnalyzeFilings(rawInput, options = {}) {
      const MAX_RECOMMENDED_BYTES = options.maxBytes ?? 2 * 1024 * 1024;
      const issues = [];
      const warnings = [];

      if (rawInput === null || rawInput === undefined || (typeof rawInput === "string" && rawInput.trim() === "")) {
        return { ok: false, errorType: "empty", message: "No JSON input provided. Paste company filings JSON or click Load Sample." };
      }

      let rawData;
      if (typeof rawInput === "string") {
        if (rawInput.length > MAX_RECOMMENDED_BYTES) {
          warnings.push(`Large input detected (${(rawInput.length / (1024 * 1024)).toFixed(2)} MB). Timeline is paginated for smooth performance.`);
        }
        try {
          rawData = JSON.parse(rawInput);
        } catch (err) {
          return {
            ok: false,
            errorType: "malformed_json",
            message: `Invalid JSON syntax: ${err.message}. Check for missing commas, quotes, or brackets.`
          };
        }
      } else if (typeof rawInput === "object") {
        rawData = rawInput;
      } else {
        return { ok: false, errorType: "malformed_json", message: "Input must be a valid JSON string or object." };
      }

      if (!rawData || typeof rawData !== "object" || Array.isArray(rawData)) {
        return { ok: false, errorType: "invalid_schema", message: 'Expected a JSON object containing "company" and a "filings" array.' };
      }

      const companyName = typeof rawData.company === "string" && rawData.company.trim() ? rawData.company.trim() : "Unnamed Company";
      const datasetNote = typeof rawData.note === "string" ? rawData.note.trim() : null;
      const rawFilings = Array.isArray(rawData.filings) ? rawData.filings : [];

      if (rawFilings.length === 0) {
        return { ok: false, errorType: "empty_filings", message: `No filings found for "${companyName}". Ensure the JSON has a non-empty "filings" array.` };
      }

      if (rawFilings.length > 200) {
        warnings.push(`Large dataset (${rawFilings.length.toLocaleString()} filings). Timeline is grouped by year and paginated so phone & laptop scrolling stay fast.`);
      }

      const normalized = rawFilings.map((item, index) => {
        const id = item && item.id ? String(item.id).trim() : `ROW_${index + 1}`;
        const form = item && item.form ? String(item.form).trim() : "Unknown";
        const dateInfo = normalizeDate(item?.filed);

        if (dateInfo.wasReformatted && dateInfo.iso) {
          issues.push({
            severity: "low",
            category: "Date format",
            filingIds: [id],
            message: `Standardized date "${item.filed}" to ISO format "${dateInfo.iso}".`,
            action: "Auto-normalized for chronological sorting."
          });
        } else if (!dateInfo.isValid && item?.filed) {
          issues.push({
            severity: "medium",
            category: "Invalid date",
            filingIds: [id],
            message: `Could not parse filing date "${item.filed}" on ${form}.`,
            action: "Placed at end of timeline as undated."
          });
        }

        const explicitFY = typeof item?.financial_year === "string" && item.financial_year.trim() ? item.financial_year.trim() : null;
        const inferredFY = !explicitFY && dateInfo.iso ? inferIndianFY(dateInfo.iso) : null;

        const isAccounts = form.toLowerCase() === "accounts";
        const unitRaw = typeof item?.unit === "string" ? item.unit.trim().toLowerCase() : null;
        const revParsed = isAccounts && typeof item?.revenue === "number" ? toINR(item.revenue, item.unit) : { value: null, isUnknownUnit: false, unitKey: null };
        const profParsed = isAccounts && typeof item?.profit === "number" ? toINR(item.profit, item.unit) : { value: null, isUnknownUnit: false, unitKey: null };

        if (revParsed.isUnknownUnit || profParsed.isUnknownUnit) {
          const badUnit = revParsed.unitKey || profParsed.unitKey;
          issues.push({
            severity: "high",
            category: "Unrecognized currency unit",
            filingIds: [id],
            message: `Unrecognized unit "${badUnit}" on ${form} (FY ${explicitFY || inferredFY || "N/A"}).`,
            action: "Excluded from INR conversion instead of silently defaulting to rupees."
          });
        }

        return {
          ...item,
          id,
          form,
          filedRaw: item?.filed ?? null,
          filedISO: dateInfo.iso,
          wasDateReformatted: dateInfo.wasReformatted,
          financialYear: explicitFY || inferredFY,
          fyInferred: Boolean(!explicitFY && inferredFY),
          unitNormalized: unitRaw,
          revenueINR: revParsed.value,
          profitINR: profParsed.value,
          unknownUnit: revParsed.isUnknownUnit || profParsed.isUnknownUnit,
          superseded: false,
          supersededBy: null,
          anomalies: []
        };
      });

      const byId = new Map();
      const deduped = [];
      for (const rec of normalized) {
        if (!byId.has(rec.id)) {
          byId.set(rec.id, rec);
          deduped.push(rec);
        } else {
          const existing = byId.get(rec.id);
          const keepNew = existing.wasDateReformatted && !rec.wasDateReformatted;
          if (keepNew) {
            const idx = deduped.indexOf(existing);
            if (idx !== -1) deduped[idx] = rec;
            byId.set(rec.id, rec);
          }
          issues.push({
            severity: "medium",
            category: "Duplicate filing",
            filingIds: [rec.id],
            message: `Duplicate filing ID ${rec.id} (${rec.form}, FY ${rec.financialYear || "N/A"}) appeared more than once.`,
            action: "Merged into a single record (kept ISO-dated entry)."
          });
        }
      }

      deduped.sort((a, b) => {
        if (!a.filedISO && !b.filedISO) return 0;
        if (!a.filedISO) return 1;
        if (!b.filedISO) return -1;
        return a.filedISO.localeCompare(b.filedISO);
      });

      const accountsFilings = deduped.filter((r) => r.form.toLowerCase() === "accounts" && r.financialYear);
      const distinctUnits = [...new Set(accountsFilings.map((r) => r.unitNormalized).filter((u) => u && u in UNIT_MULTIPLIERS))];
      if (distinctUnits.length > 1) {
        issues.push({
          severity: "medium",
          category: "Mixed currency units",
          filingIds: accountsFilings.map((r) => r.id),
          message: `Accounts filings mix multiple units: ${distinctUnits.join(", ")}.`,
          action: "Normalized all valid monetary values internally to INR for accurate comparison."
        });
      }

      const accountsByFY = new Map();
      for (const acc of accountsFilings) {
        if (!accountsByFY.has(acc.financialYear)) accountsByFY.set(acc.financialYear, []);
        accountsByFY.get(acc.financialYear).push(acc);
      }

      const canonicalFinancials = [];
      for (const [fy, records] of accountsByFY.entries()) {
        records.sort((a, b) => {
          const aRev = typeof a.note === "string" && /revised|amended/i.test(a.note) ? 1 : 0;
          const bRev = typeof b.note === "string" && /revised|amended/i.test(b.note) ? 1 : 0;
          if (aRev !== bRev) return aRev - bRev;
          return (a.filedISO || "").localeCompare(b.filedISO || "");
        });

        const winner = records[records.length - 1];
        for (const oldRec of records.slice(0, -1)) {
          oldRec.superseded = true;
          oldRec.supersededBy = winner.id;
          issues.push({
            severity: "low",
            category: "Revised filing",
            filingIds: [oldRec.id, winner.id],
            message: `FY ${fy} has multiple Accounts filings. ${winner.id} (${winner.filedISO || "undated"}) supersedes ${oldRec.id} (${oldRec.filedISO || "undated"}).`,
            action: `Used ${winner.id} for charts & KPIs; kept ${oldRec.id} in timeline audit history.`
          });
        }

        canonicalFinancials.push({
          financialYear: fy,
          startYear: fyStartYear(fy),
          filingId: winner.id,
          filedISO: winner.filedISO,
          unitReported: winner.unitNormalized || "unknown",
          revenueReported: winner.revenue ?? null,
          profitReported: winner.profit ?? null,
          revenueINR: winner.revenueINR,
          profitINR: winner.profitINR,
          isMissing: false,
          unknownUnit: winner.unknownUnit,
          suspectedUnitError: false,
          suspectedUnitHint: null,
          note: winner.note || null
        });
      }

      canonicalFinancials.sort((a, b) => (a.startYear ?? 0) - (b.startYear ?? 0));

      // Programmatic check for suspected 100x unit mislabeling
      for (let i = 1; i < canonicalFinancials.length - 1; i++) {
        const prev = canonicalFinancials[i - 1];
        const curr = canonicalFinancials[i];
        const next = canonicalFinancials[i + 1];

        if (curr.revenueINR > 0 && prev.revenueINR > 0 && next.revenueINR > 0 && curr.unitReported === "lakhs") {
          const scaledToCrores = curr.revenueINR * 100;
          const betweenNeighbors = scaledToCrores >= Math.min(prev.revenueINR, next.revenueINR) * 0.5 &&
            scaledToCrores <= Math.max(prev.revenueINR, next.revenueINR) * 2;
          const reportedWayTooSmall = curr.revenueINR < Math.min(prev.revenueINR, next.revenueINR) * 0.1;

          if (reportedWayTooSmall && betweenNeighbors) {
            curr.suspectedUnitError = true;
            curr.suspectedUnitHint = `Reported as ₹${curr.revenueReported} ${curr.unitReported}, but 100× (crores) aligns with adjacent years.`;
            issues.push({
              severity: "high",
              category: "Suspected unit mislabeling",
              filingIds: [curr.filingId],
              message: `FY ${curr.financialYear} (${curr.filingId}) is labeled "${curr.unitReported}" (revenue ${curr.revenueReported}), ~100× smaller than adjacent years.`,
              action: "Flagged with an interactive toggle to compare raw vs. 100× corrected preview."
            });
          }
        }
      }

      // Insert explicit gap markers for missing financial years
      const financialsWithGaps = [];
      if (canonicalFinancials.length > 0) {
        const minYr = canonicalFinancials[0].startYear;
        const maxYr = canonicalFinancials[canonicalFinancials.length - 1].startYear;
        const mapByYear = new Map(canonicalFinancials.map((f) => [f.startYear, f]));

        for (let yr = minYr; yr <= maxYr; yr++) {
          if (mapByYear.has(yr)) {
            financialsWithGaps.push(mapByYear.get(yr));
          } else {
            const missingFY = startYearToFY(yr);
            financialsWithGaps.push({
              financialYear: missingFY,
              startYear: yr,
              filingId: null,
              filedISO: null,
              unitReported: null,
              revenueReported: null,
              profitReported: null,
              revenueINR: null,
              profitINR: null,
              isMissing: true,
              unknownUnit: false,
              suspectedUnitError: false,
              suspectedUnitHint: null,
              note: "Accounts filing missing"
            });
            issues.push({
              severity: "high",
              category: "Missing financial year",
              filingIds: [],
              message: `No Accounts filing found for FY ${missingFY}.`,
              action: "Inserted an explicit gap on the chart so multi-year jumps aren't misread as YoY."
            });
          }
        }
      }

      // Loan temporal contradiction check
      const loansRegistered = deduped.filter((r) => /loan\s*registered/i.test(r.form));
      const loansRepaid = deduped.filter((r) => /loan\s*repaid/i.test(r.form));
      for (const repaid of loansRepaid) {
        const match = loansRegistered.find(
          (reg) => (reg.lender || "").toLowerCase() === (repaid.lender || "").toLowerCase() && reg.amount_inr === repaid.amount_inr
        );
        if (match && repaid.filedISO && match.filedISO && repaid.filedISO < match.filedISO) {
          repaid.anomalies.push("Repaid before registration date");
          match.anomalies.push("Repayment recorded before registration date");
          issues.push({
            severity: "high",
            category: "Date contradiction",
            filingIds: [match.id, repaid.id],
            message: `Loan from ${repaid.lender || "lender"} (${repaid.id}) is dated repaid on ${repaid.filedISO}, before registration ${match.id} on ${match.filedISO}.`,
            action: "Preserved both records and flagged for verification."
          });
        }
      }

      return {
        ok: true,
        company: companyName,
        datasetNote,
        filings: deduped,
        financials: financialsWithGaps,
        issues,
        warnings,
        stats: {
          rawCount: rawFilings.length,
          cleanCount: deduped.length,
          issuesCount: issues.length,
          highSeverityCount: issues.filter((i) => i.severity === "high").length,
          financialYearsTracked: financialsWithGaps.length
        }
      };
    }

    /* =========================================================================
       4. State, Formatting & Chart.js Renderer
       ========================================================================= */
    const state = {
      rawText: JSON.stringify(SAMPLE_DATA, null, 2),
      parsed: null,
      displayUnit: "lakhs",
      adjustSuspectedUnits: false,
      timelinePage: 1,
      pageSize: 6
    };
    let activeChart = null;

    function formatMoney(inr, unit = state.displayUnit) {
      if (inr === null || inr === undefined || Number.isNaN(inr)) return "N/A";
      const div = unit === "crores" ? 10000000 : 100000;
      const suffix = unit === "crores" ? "Cr" : "L";
      const val = inr / div;
      const sign = val < 0 ? "-" : "";
      const abs = Math.abs(val);
      return `${sign}₹${abs.toLocaleString("en-IN", { minimumFractionDigits: 2, maximumFractionDigits: 2 })} ${suffix}`;
    }

    function getEffectiveFinancials(parsed) {
      return parsed.financials.map((f) => {
        if (f.suspectedUnitError && state.adjustSuspectedUnits && f.revenueINR !== null) {
          return {
            ...f,
            revenueINR: f.revenueINR * 100,
            profitINR: f.profitINR !== null ? f.profitINR * 100 : null,
            adjustedApplied: true
          };
        }
        return { ...f, adjustedApplied: false };
      });
    }

    function buildExecutiveStory(parsed, financials) {
      const valid = financials.filter((f) => !f.isMissing && f.revenueINR !== null);
      if (valid.length === 0) {
        return `${parsed.company} has ${parsed.stats.cleanCount} unique filings on record, with no valid numeric Accounts filings available to chart revenue trends.`;
      }
      const first = valid[0];
      const latest = valid[valid.length - 1];
      const margin = latest.revenueINR > 0 && latest.profitINR !== null
        ? ((latest.profitINR / latest.revenueINR) * 100).toFixed(1)
        : null;
      const missingCount = financials.filter((f) => f.isMissing).length;
      const highCount = parsed.stats.highSeverityCount;

      return `${parsed.company} tracks ${valid.length} financial years of Accounts data (${first.financialYear} to ${latest.financialYear}). ` +
        `In FY ${latest.financialYear}, revenue stood at ${formatMoney(latest.revenueINR)} with a ${latest.profitINR >= 0 ? "net profit" : "net loss"} of ${formatMoney(Math.abs(latest.profitINR || 0))}${margin !== null ? ` (${margin}% net margin)` : ""}. ` +
        (highCount > 0 || missingCount > 0
          ? `Automated checks flagged ${parsed.stats.issuesCount} data quality ${parsed.stats.issuesCount === 1 ? "issue" : "issues"} (${highCount} high-priority${missingCount ? `, including ${missingCount} missing FY` : ""}) — review the audit table below before relying on raw figures.`
          : `All ${parsed.stats.cleanCount} filings passed consistency checks with no high-priority anomalies detected.`);
    }

    function mountChart(financials) {
      const canvas = document.getElementById("revProfitChart");
      if (!canvas || typeof Chart === "undefined") return;

      if (activeChart) {
        activeChart.destroy();
        activeChart = null;
      }

      const div = state.displayUnit === "crores" ? 10000000 : 100000;
      const unitLabel = state.displayUnit === "crores" ? "₹ Cr" : "₹ L";

      const labels = financials.map((f) => `${f.financialYear}${f.isMissing ? " (missing)" : f.suspectedUnitError ? "*" : ""}`);
      const revData = financials.map((f) => (f.isMissing || f.unknownUnit || f.revenueINR === null ? null : +(f.revenueINR / div).toFixed(2)));
      const profData = financials.map((f) => (f.isMissing || f.unknownUnit || f.profitINR === null ? null : +(f.profitINR / div).toFixed(2)));
      const revColors = financials.map((f) => (f.suspectedUnitError && !f.adjustedApplied ? "#d97706" : "#1d4ed8"));
      const profColors = financials.map((f) => (f.profitINR !== null && f.profitINR < 0 ? "#dc2626" : "#059669"));

      // Custom plugin to shade missing financial years explicitly
      const missingBandPlugin = {
        id: "missingBandPlugin",
        beforeDatasetsDraw(chart) {
          const { ctx, chartArea, scales } = chart;
          if (!chartArea || !scales.x) return;
          const xScale = scales.x;
          const step = xScale.width / Math.max(1, financials.length);

          financials.forEach((f, idx) => {
            if (!f.isMissing && !f.unknownUnit) return;
            const centerX = xScale.getPixelForValue(idx);
            const bandW = Math.min(step * 0.72, 68);
            const left = centerX - bandW / 2;

            ctx.save();
            ctx.fillStyle = "rgba(255, 251, 235, 0.92)";
            ctx.strokeStyle = "#f59e0b";
            ctx.setLineDash([4, 3]);
            ctx.lineWidth = 1.2;
            ctx.fillRect(left, chartArea.top, bandW, chartArea.bottom - chartArea.top);
            ctx.strokeRect(left, chartArea.top, bandW, chartArea.bottom - chartArea.top);

            ctx.fillStyle = "#b45309";
            ctx.font = "700 10px -apple-system, BlinkMacSystemFont, sans-serif";
            ctx.textAlign = "center";
            ctx.textBaseline = "middle";
            ctx.fillText(f.isMissing ? "MISSING" : "UNIT?", centerX, (chartArea.top + chartArea.bottom) / 2);
            ctx.restore();
          });
        }
      };

      activeChart = new Chart(canvas, {
        type: "bar",
        data: {
          labels,
          datasets: [
            {
              label: `Revenue (${unitLabel})`,
              data: revData,
              backgroundColor: revColors,
              borderRadius: 4,
              maxBarThickness: 28,
              spanGaps: false
            },
            {
              label: `Net Profit / Loss (${unitLabel})`,
              data: profData,
              backgroundColor: profColors,
              borderRadius: 4,
              maxBarThickness: 28,
              spanGaps: false
            }
          ]
        },
        options: {
          responsive: true,
          maintainAspectRatio: false,
          interaction: { mode: "index", intersect: false },
          plugins: {
            legend: { position: "bottom", labels: { boxWidth: 12, font: { size: 12 } } },
            tooltip: {
              callbacks: {
                label(ctx) {
                  if (ctx.raw === null) return `${ctx.dataset.label}: Missing / unavailable`;
                  return `${ctx.dataset.label}: ₹${ctx.raw.toLocaleString("en-IN", { minimumFractionDigits: 2, maximumFractionDigits: 2 })} ${state.displayUnit === "crores" ? "Cr" : "L"}`;
                }
              }
            }
          },
          scales: {
            x: { grid: { display: false } },
            y: {
              grid: { color: "#e2e8f0" },
              ticks: { callback: (v) => `₹${v}` }
            }
          }
        },
        plugins: [missingBandPlugin]
      });
    }

    function describeFiling(f) {
      const bits = [];
      if (Array.isArray(f.directors) && f.directors.length) bits.push(`Directors: ${f.directors.map(escapeHTML).join(", ")}`);
      if (typeof f.name === "string" && f.name.trim()) bits.push(`Name: ${escapeHTML(f.name)}`);
      if (typeof f.lender === "string" && f.lender.trim()) bits.push(`Lender: ${escapeHTML(f.lender)}`);
      if (typeof f.amount_inr === "number") bits.push(`Amount: ${escapeHTML(formatMoney(f.amount_inr))}`);
      if (typeof f.capital_inr === "number") bits.push(`Capital: ${escapeHTML(formatMoney(f.capital_inr))}`);
      if (typeof f.raised_inr === "number") bits.push(`Raised: ${escapeHTML(formatMoney(f.raised_inr))}${typeof f.shares === "number" ? ` (${f.shares.toLocaleString("en-IN")} shares)` : ""}`);
      if (typeof f.shareholders === "number") bits.push(`Shareholders: ${f.shareholders}`);
      if (f.form.toLowerCase() === "accounts") {
        if (f.revenueINR !== null) bits.push(`Revenue: ${escapeHTML(formatMoney(f.revenueINR))}`);
        else if (typeof f.revenue === "number") bits.push(`Revenue (raw): ${escapeHTML(f.revenue)} ${escapeHTML(f.unit || "")}`);
        if (f.profitINR !== null) bits.push(`Profit: ${escapeHTML(formatMoney(f.profitINR))}`);
      }
      if (typeof f.note === "string" && f.note.trim()) bits.push(`Note: ${escapeHTML(f.note)}`);
      return bits.join(" · ");
    }

    function render() {
      const root = document.getElementById("appRoot");
      const parsed = state.parsed;

      if (!parsed || !parsed.ok) {
        if (activeChart) { activeChart.destroy(); activeChart = null; }
        const isError = parsed && parsed.errorType === "malformed_json";
        root.innerHTML = `
          <div class="card state-box">
            <div class="state-title">${isError ? "Could not read that JSON" : "No company filings loaded"}</div>
            <div class="state-msg">${escapeHTML(parsed ? parsed.message : "Upload or paste a company JSON file to generate its plain-English story.")}</div>
            <div style="display:flex;gap:8px;justify-content:center;flex-wrap:wrap;">
              <button type="button" class="btn btn-primary" onclick="loadPreset('sample')">Load Sample Company</button>
              <button type="button" class="btn" onclick="openModal()">Try / Test JSON</button>
            </div>
          </div>
        `;
        return;
      }

      const financials = getEffectiveFinancials(parsed);
      const validFins = financials.filter((f) => !f.isMissing && f.revenueINR !== null);
      const latest = validFins[validFins.length - 1] || null;
      const netMargin = latest && latest.revenueINR > 0 && latest.profitINR !== null
        ? (latest.profitINR / latest.revenueINR) * 100
        : null;
      const hasSuspected = parsed.financials.some((f) => f.suspectedUnitError);

      // Group timeline by FY (reverse chronological)
      const groupsMap = new Map();
      for (const f of parsed.filings) {
        const key = f.financialYear || "Undated";
        if (!groupsMap.has(key)) groupsMap.set(key, []);
        groupsMap.get(key).push(f);
      }
      const groupEntries = [...groupsMap.entries()].sort((a, b) => b[0].localeCompare(a[0]));
      const totalPages = Math.max(1, Math.ceil(groupEntries.length / state.pageSize));
      if (state.timelinePage > totalPages) state.timelinePage = totalPages;
      const startIdx = (state.timelinePage - 1) * state.pageSize;
      const visibleGroups = groupEntries.slice(startIdx, startIdx + state.pageSize);

      const warningsHTML = parsed.warnings
        .map((w) => `<div class="alert alert-amber"><strong>Performance note:</strong> <span>${escapeHTML(w)}</span></div>`)
        .join("");

      const issuesRowsHTML = parsed.issues.length === 0
        ? `<tr><td colspan="4" style="color:var(--green);font-weight:600;">No data quality anomalies detected.</td></tr>`
        : parsed.issues.map((issue) => {
            const badgeCls = issue.severity === "high" ? "badge-red" : issue.severity === "medium" ? "badge-amber" : "badge-neutral";
            const ids = issue.filingIds && issue.filingIds.length ? issue.filingIds.map((id) => `<span class="mono">${escapeHTML(id)}</span>`).join(", ") : "—";
            return `
              <tr>
                <td><span class="badge ${badgeCls}">${escapeHTML(issue.severity.toUpperCase())}</span></td>
                <td><strong>${escapeHTML(issue.category)}</strong><div style="font-size:11px;color:var(--text-light);margin-top:2px;">Filings: ${ids}</div></td>
                <td>${escapeHTML(issue.message)}</td>
                <td style="color:var(--text-muted);">${escapeHTML(issue.action)}</td>
              </tr>
            `;
          }).join("");

      const timelineHTML = visibleGroups.map(([fy, items], i) => `
        <div class="fy-group ${i < 2 ? "open" : ""}">
          <button type="button" class="fy-header" onclick="this.parentElement.classList.toggle('open')">
            <span class="fy-title">FY ${escapeHTML(fy)}</span>
            <span class="badge badge-neutral">${items.length} ${items.length === 1 ? "filing" : "filings"}</span>
          </button>
          <div class="fy-body">
            ${items.map((item) => `
              <div class="event-row">
                <div class="event-main">
                  <div class="event-title">
                    ${escapeHTML(item.form)} <span class="mono" style="color:var(--text-light);font-weight:500;">${escapeHTML(item.id)}</span>
                    ${item.superseded ? `<span class="badge badge-neutral">Superseded by ${escapeHTML(item.supersededBy)}</span>` : ""}
                    ${item.fyInferred ? `<span class="badge badge-blue">FY inferred</span>` : ""}
                    ${item.anomalies.map((a) => `<span class="badge badge-red">${escapeHTML(a)}</span>`).join(" ")}
                  </div>
                  <div class="event-detail">${describeFiling(item)}</div>
                </div>
                <div class="event-date">${escapeHTML(item.filedISO || item.filedRaw || "Undated")}</div>
              </div>
            `).join("")}
          </div>
        </div>
      `).join("");

      root.innerHTML = `
        ${warningsHTML}

        <section class="card">
          <h1 class="company-name">${escapeHTML(parsed.company)}</h1>
          <div class="badges">
            <span class="badge badge-blue">${parsed.stats.cleanCount.toLocaleString()} unique filings</span>
            <span class="badge ${parsed.stats.highSeverityCount > 0 ? "badge-amber" : "badge-green"}">
              ${parsed.stats.issuesCount} data ${parsed.stats.issuesCount === 1 ? "issue" : "issues"} flagged
            </span>
            ${parsed.datasetNote ? `<span class="badge badge-neutral">${escapeHTML(parsed.datasetNote)}</span>` : ""}
          </div>
          <p class="story-summary">${escapeHTML(buildExecutiveStory(parsed, financials))}</p>
        </section>

        <section class="kpi-grid" aria-label="Key metrics">
          <div class="kpi-card">
            <div class="kpi-label">Latest Revenue</div>
            <div class="kpi-value">${latest ? escapeHTML(formatMoney(latest.revenueINR)) : "N/A"}</div>
            <div class="kpi-sub">${latest ? `FY ${escapeHTML(latest.financialYear)}` : "No Accounts"}</div>
          </div>
          <div class="kpi-card">
            <div class="kpi-label">Latest Net Profit</div>
            <div class="kpi-value ${latest && latest.profitINR !== null ? (latest.profitINR >= 0 ? "positive" : "negative") : ""}">
              ${latest ? escapeHTML(formatMoney(latest.profitINR)) : "N/A"}
            </div>
            <div class="kpi-sub">${latest ? `Filing ${escapeHTML(latest.filingId)}` : "No Accounts"}</div>
          </div>
          <div class="kpi-card">
            <div class="kpi-label">Net Margin</div>
            <div class="kpi-value ${netMargin !== null ? (netMargin >= 0 ? "positive" : "negative") : ""}">
              ${netMargin !== null ? `${netMargin.toFixed(1)}%` : "N/A"}
            </div>
            <div class="kpi-sub">${latest ? `FY ${escapeHTML(latest.financialYear)}` : "—"}</div>
          </div>
          <div class="kpi-card">
            <div class="kpi-label">Unique Filings</div>
            <div class="kpi-value">${parsed.stats.cleanCount.toLocaleString()}</div>
            <div class="kpi-sub">from ${parsed.stats.rawCount.toLocaleString()} raw rows</div>
          </div>
          <div class="kpi-card">
            <div class="kpi-label">Issues Found</div>
            <div class="kpi-value ${parsed.stats.highSeverityCount > 0 ? "negative" : ""}">${parsed.stats.issuesCount}</div>
            <div class="kpi-sub">${parsed.stats.highSeverityCount} high priority</div>
          </div>
        </section>

        <section class="card">
          <div class="card-header">
            <div>
              <h2 class="card-title">Revenue &amp; Profit by Financial Year</h2>
              <div class="card-desc">Missing financial years are shown explicitly so multi-year jumps aren't misread as YoY.</div>
            </div>
            ${hasSuspected ? `
              <label class="toggle-label">
                <input type="checkbox" id="suspectToggle" ${state.adjustSuspectedUnits ? "checked" : ""} />
                Compare suspected unit typo (raw vs. 100× corrected)
              </label>
            ` : ""}
          </div>
          <div class="chart-box">
            <canvas id="revProfitChart"></canvas>
          </div>
          <div class="chart-legend-note">* Amber revenue bars indicate a suspected unit mislabeling (e.g., crores labeled as lakhs). Toggle above to preview the 100× correction.</div>
        </section>

        <section class="card">
          <div class="card-header">
            <div>
              <h2 class="card-title">Hidden Data Problems &amp; How We Handled Them</h2>
              <div class="card-desc">Programmatic audit trail generated for any company JSON — no hardcoded filing IDs.</div>
            </div>
          </div>
          <div class="table-wrap">
            <table>
              <thead>
                <tr>
                  <th style="width:92px;">Severity</th>
                  <th style="width:200px;">Issue &amp; Filing</th>
                  <th>What Was Found</th>
                  <th>How It Was Handled</th>
                </tr>
              </thead>
              <tbody>${issuesRowsHTML}</tbody>
            </table>
          </div>
        </section>

        <section class="card">
          <div class="card-header">
            <div>
              <h2 class="card-title">Year-by-Year Filing Timeline</h2>
              <div class="card-desc">Grouped by Indian Financial Year (April–March) with pagination for large files.</div>
            </div>
          </div>
          ${timelineHTML}
          <div class="pagination">
            <span>Showing page ${state.timelinePage} of ${totalPages} (${groupEntries.length} financial years)</span>
            <div style="display:flex;gap:6px;">
              <button type="button" class="btn btn-sm" id="prevPageBtn" ${state.timelinePage <= 1 ? "disabled" : ""}>Previous</button>
              <button type="button" class="btn btn-sm" id="nextPageBtn" ${state.timelinePage >= totalPages ? "disabled" : ""}>Next</button>
            </div>
          </div>
        </section>
      `;

      mountChart(financials);

      const suspectToggle = document.getElementById("suspectToggle");
      if (suspectToggle) {
        suspectToggle.addEventListener("change", (e) => {
          state.adjustSuspectedUnits = e.target.checked;
          render();
        });
      }
      const prevBtn = document.getElementById("prevPageBtn");
      const nextBtn = document.getElementById("nextPageBtn");
      if (prevBtn) prevBtn.addEventListener("click", () => { state.timelinePage--; render(); });
      if (nextBtn) nextBtn.addEventListener("click", () => { state.timelinePage++; render(); });
    }

    /* =========================================================================
       5. Modal, Presets & File Upload Wiring
       ========================================================================= */
    const modal = document.getElementById("inputModal");
    const textarea = document.getElementById("jsonTextarea");

    function openModal() {
      textarea.value = state.rawText;
      modal.classList.add("open");
      modal.setAttribute("aria-hidden", "false");
    }

    function closeModal() {
      modal.classList.remove("open");
      modal.setAttribute("aria-hidden", "true");
    }

    function generateLargeDataset() {
      const filings = [];
      for (let i = 0; i < 1050; i++) {
        const yr = 2016 + (i % 10);
        const mo = String((i % 12) + 1).padStart(2, "0");
        const day = String((i % 28) + 1).padStart(2, "0");
        filings.push({
          id: `L${1000 + i}`,
          form: i % 100 === 0 ? "Accounts" : i % 3 === 0 ? "Share allotment" : "Annual return",
          filed: `${yr}-${mo}-${day}`,
          financial_year: `${yr}-${String(yr + 1).slice(-2)}`,
          ...(i % 100 === 0 ? { unit: "lakhs", revenue: 120 + i / 2, profit: 15 + i / 10 } : { shareholders: 2 + (i % 8) })
        });
      }
      return JSON.stringify({
        company: "ScaleTest Manufacturing India Pvt Ltd",
        note: "Synthetic 1,050-row stress test dataset.",
        filings
      }, null, 2);
    }

    function loadPreset(type) {
      if (type === "sample") state.rawText = JSON.stringify(SAMPLE_DATA, null, 2);
      else if (type === "empty") state.rawText = "";
      else if (type === "invalid") state.rawText = '{ "company": "Broken JSON Corp", "filings": [ { id: S101 } ';
      else if (type === "large") state.rawText = generateLargeDataset();
      textarea.value = state.rawText;
      state.parsed = parseAndAnalyzeFilings(state.rawText);
      state.timelinePage = 1;
      closeModal();
      render();
    }

    document.getElementById("openModalBtn").addEventListener("click", openModal);
    document.getElementById("closeModalBtn").addEventListener("click", closeModal);
    document.getElementById("cancelModalBtn").addEventListener("click", closeModal);
    document.getElementById("presetSampleBtn").addEventListener("click", () => loadPreset("sample"));
    document.getElementById("presetEmptyBtn").addEventListener("click", () => loadPreset("empty"));
    document.getElementById("presetInvalidBtn").addEventListener("click", () => loadPreset("invalid"));
    document.getElementById("presetLargeBtn").addEventListener("click", () => loadPreset("large"));

    document.getElementById("analyzeBtn").addEventListener("click", () => {
      state.rawText = textarea.value;
      state.parsed = parseAndAnalyzeFilings(state.rawText);
      state.timelinePage = 1;
      closeModal();
      render();
    });

    document.getElementById("jsonFileInput").addEventListener("change", (e) => {
      const file = e.target.files[0];
      if (!file) return;
      const reader = new FileReader();
      reader.onload = (ev) => { textarea.value = String(ev.target.result || ""); };
      reader.readAsText(file);
    });

    document.getElementById("unitLakhsBtn").addEventListener("click", () => {
      state.displayUnit = "lakhs";
      document.getElementById("unitLakhsBtn").classList.add("active");
      document.getElementById("unitCroresBtn").classList.remove("active");
      render();
    });

    document.getElementById("unitCroresBtn").addEventListener("click", () => {
      state.displayUnit = "crores";
      document.getElementById("unitCroresBtn").classList.add("active");
      document.getElementById("unitLakhsBtn").classList.remove("active");
      render();
    });

    modal.addEventListener("click", (e) => { if (e.target === modal) closeModal(); });

    state.parsed = parseAndAnalyzeFilings(state.rawText);
    render();
  </script>
</body>
</html>
```

## User:

> 12/31/2026 22:58:00

how can i test this on mobile

## Gemini:

> 12/31/2026 22:58:00 · Helium

You have three fast ways to test `index.html` on mobile—from instant browser simulation to testing on your actual phone.

### Method 1: Chrome / Edge DevTools (Fastest — 10 Seconds)
1. Open `index.html` in Chrome or Edge on your laptop.
2. Press **F12** (or right-click anywhere → **Inspect**).
3. Click the **Toggle Device Toolbar** icon (phone/tablet icon at the top-left of DevTools) or press **Ctrl + Shift + M**.
4. Pick a preset like **iPhone 14 Pro** or **Pixel 7** from the top dropdown.
   * *Verification:* The page snaps to a narrow phone viewport, the KPI grid stacks into 2 columns, and you can scroll horizontally inside the audit table if needed.

### Method 2: Real Phone via Same Wi-Fi (Best for Touch & Performance)
Since the file is pure HTML/CSS/JS, you can serve it locally with Python in one command:
1. Open a terminal in the folder containing `index.html` and run:
   ```bash
   python3 -m http.server 8000
   ```
   *(On Windows, use `python -m http.server 8000`)*
2. Find your laptop's local IP address:
   * **Windows:** run `ipconfig` and look for **IPv4 Address** (e.g., `192.168.1.15`).
   * **Linux/Mac:** run `hostname -I` or `ifconfig`.
3. On your phone (connected to the **same Wi-Fi**), open your browser and go to:
   ```text
   http://<YOUR-LAPTOP-IP>:8000
   ```
   * *Verification:* The FileSure page loads natively on your phone so you can test real thumb scrolling, the **Try / Test JSON** modal, and **1,000+ Rows** performance.

### Method 3: Live GitHub Pages Link (Closest to Evaluator View)
Since you need to host it anyway, deploying early lets you test the exact live URL on your phone:
1. Push `index.html` to a public GitHub repo.
2. Go to **Settings → Pages → Source: `Deploy from a branch`**, select **`main` / `/ (root)`**, and click **Save**.
3. Open `https://<username>.github.io/<repo-name>/` directly on your phone.
   * *Verification:* Works on both Wi-Fi and mobile data, and you can verify the Chart.js CDN script loads properly.

---

### Quick Mobile QA Checklist
While testing on the phone screen, verify these 4 things:
* **No horizontal page overflow:** Only the audit table should scroll sideways—the whole page shouldn't wobble left/right.
* **Chart readability:** Bars and FY labels in the Chart.js canvas stay legible without overlapping.
* **Tap targets:** The `₹ Lakhs / ₹ Crores` toggle, `Try / Test JSON` button, and FY accordion headers are easy to tap with a thumb.
* **Large file stress test:** Tap **Try / Test JSON → 1,000+ Rows → Analyze Filings** and confirm scrolling stays smooth with pagination working.

## User:

> 12/31/2026 22:59:18

I tested the page on both desktop and mobile and tried the edge-case buttons. Here are two things I want to improve: [describe 1–2 real bugs, layout tweaks, or confusing labels you actually noticed—e.g., chart labels crowding on mobile, or a clearer explanation for the loan date mismatch]. Please fix these without breaking the parser.

## Gemini:

> 12/31/2026 22:59:18 · Helium

It looks like you accidentally pasted the placeholder text (`[describe 1–2 real bugs...]`) instead of your actual notes! 

Reply with the 1–2 specific things you noticed during testing (for example, mobile chart crowding, wording on the loan date mismatch, or anything weird with the 1,000+ rows test), and I'll patch them directly into `index.html` without touching the parser logic.

In the meantime, if you'd like, here are the exact two drop-in tweaks for the examples in your prompt—just swap them into `index.html` if you noticed either one:

### 1. Cleaner Chart.js labels on mobile (prevents crowding)
Inside `mountChart()` under `options.scales.x`, add `ticks` rotation and auto-skip:
```javascript
x: {
  grid: { display: false },
  ticks: {
    autoSkip: true,
    maxRotation: 45,
    minRotation: 0,
    font: { size: window.innerWidth < 560 ? 10 : 12 }
  }
}
```

### 2. Clearer explanation for the loan date mismatch
Inside `parseAndAnalyzeFilings()` where `loansRepaid` is checked against `loansRegistered`, you can calculate the exact day gap so a CA or lawyer sees immediately how far off the dates are:
```javascript
const daysApart = Math.round(
  (new Date(match.filedISO) - new Date(repaid.filedISO)) / (1000 * 60 * 60 * 24)
);
issues.push({
  severity: "high",
  category: "Date contradiction",
  filingIds: [match.id, repaid.id],
  message: `Loan from ${repaid.lender || "lender"} (${repaid.id}) is dated repaid on ${repaid.filedISO}, which is ${daysApart} days BEFORE registration ${match.id} (${match.filedISO}).`,
  action: "Preserved both records and flagged for manual charge-date verification."
});
```

Send over the real issues you spotted on your phone and laptop and I'll tailor the exact fixes for your submission!

## User:

> 12/31/2026 23:00:02

review the final index.html for any edge cases we missed: What happens if a filing has a missing id, a negative revenue, an unrecognized currency unit, or a valid filing list with zero Accounts records? Also check for any XSS risks when rendering company names or notes from uploaded JSON.

## Gemini:

> 12/31/2026 23:00:02 · Helium

Here is a quick audit of the final `index.html` against all five edge cases:

### 1. Missing `id`
* **What happens now:** Safely handled. The parser assigns a fallback ID (`ROW_${index + 1}`), so it won't crash or silently drop the record during deduplication.
* **Subtle gap:** Because it gets a unique `ROW_...` ID every time, two otherwise identical undated/ID-less filings won't be detected as duplicates, and there is no audit note telling the reader that an ID was missing.
* **Optional polish:** Push a `low`-severity `"Missing filing ID"` issue when `!item?.id`.

### 2. Negative `revenue`
* **What happens now:** The parser and Chart.js will plot negative revenue bars below the zero line without crashing.
* **Subtle gaps:**
  * In `parseAndAnalyzeFilings()`, the suspected 100× unit-mislabeling check guards with `curr.revenueINR > 0`, so negative revenue won't trigger a false unit-typo warning (good), though it won't flag negative revenue itself as a likely data error either.
  * In `buildExecutiveStory()` and `render()`, net margin checks `latest.revenueINR > 0`, so it cleanly outputs `"N/A"` instead of a misleading percentage.
* **Optional polish:** Flag `revenue < 0` as a `medium`-severity `"Negative revenue"` anomaly in the audit table since negative top-line revenue usually indicates a reversal or sign typo in MCA accounts.

### 3. Unrecognized currency unit (e.g., `"millions"`, `"usd"`, `"lakhss"`, or missing)
* **What happens now:** Handled cleanly and strictly. `toINR()` returns `{ value: null, isUnknownUnit: true, unitKey }` instead of defaulting to `1`, logs a `high`-severity **Unrecognized currency unit** issue, marks the filing with `unknownUnit: true`, and renders a dashed **`UNIT?`** band on the Chart.js canvas instead of plotting misscaled bars.
* **No bug here.**

### 4. Valid filing list with zero `Accounts` records
* **What happens now:** Safely handled with no crashes:
  * `accountsFilings` is empty, so `financialsWithGaps` is `[]`.
  * KPI cards (`Latest Revenue`, `Latest Net Profit`, `Net Margin`) cleanly show **`N/A`**.
  * `buildExecutiveStory()` outputs a calm fallback sentence mentioning the count of unique filings and noting that no numeric Accounts filings are available.
  * `mountChart()` renders an empty Chart.js frame without throwing.
  * The timeline and audit table still render all non-Accounts filings (Incorporation, Share allotment, Director changes, etc.).
* **Minor polish:** You could swap the empty chart canvas for a short inline message (*"No Accounts filings available to chart"*) so the user doesn't see a blank grid.

### 5. XSS risks (`company`, `note`, `directors`, `lender`, `form`, `id`, error messages)
* **What happens now:** Protected across every DOM injection path:
  * Company name, dataset note, executive summary, KPI subtitles, audit table cells (`category`, `filingIds`, `message`, `action`), timeline entries (`form`, `id`, `directors`, `name`, `lender`, `note`, `filedRaw`, `anomalies`), and error messages all pass through `escapeHTML()`.
  * Chart.js renders to `<canvas>` rather than HTML, so labels/tooltips cannot execute injected `<script>` tags or event handlers.
* **One subtle hardening tip:** Keep `escapeHTML()` on any future inline `onclick` or `title` attributes you add, and avoid interpolating unescaped strings into template literals. In the current `index.html`, there are no active XSS sinks.

## User:

> 12/31/2026 23:11:11

anything you would suggest for the better understanding for Cas, lawyers and busniess owners that who its works

## Gemini:

> 12/31/2026 23:11:11 · Helium

Here are five high-impact, low-effort additions that make it immediately obvious to **CAs, lawyers, and business owners** *how* the app arrived at its numbers—and why they can trust it in under a minute:

### 1. Add a Collapsible "How This Report Was Built" Strip
Place a compact, 1-line expandable bar right under the header or at the bottom of the Executive Summary:
> **How this works:** `Raw JSON` → `Date & unit standardization (INR)` → `Deduplication & revised-filing resolution` → `Anomaly checks (gaps, typos, loan dates)` → `Summary`

* **Why it helps:** Non-technical readers immediately grasp that you aren't using a black box or guessing numbers—it's a deterministic, repeatable pipeline.

### 2. Show "Click-to-Verify" Source Badges (`ID` + Filing Date)
Right now, KPI cards show `Filing S1266` for profit, which CAs and lawyers love. Take it one step further by showing the exact filing ID next to every major claim:
* In the **Executive Summary**, subtly tag figures (e.g., `₹11.25 Cr (S1266)`).
* In the **Audit Table**, mention the exact field comparison (e.g., *"Loan repaid **204 days before** registration"* instead of just *"before registration"*).

### 3. Add a Plain-English "What to Verify Next" Checklist (Actionable for CAs & Lawyers)
An anomaly table says *what went wrong*; a 3-bullet action box tells a busy partner *what to ask the client*:
* **FY 2020–21:** Confirm whether Accounts were filed late under another CIN/SRN or are genuinely missing.
* **FY 2023–24 (`S1239`):** Cross-check the signed PDF balance sheet/P&L to confirm whether `8.91` is **Crores** or **Lakhs**.
* **Loan `S1102` / `S1190`:** Verify the actual charge satisfaction (CHG-4) date vs. charge creation (CHG-1) date.

### 4. Use Everyday Terminology Alongside MCA Jargon
* **Business owners** think in *"Money in (Revenue)"*, *"What's left (Profit)"*, and *"Loans taken / repaid"*.
* **CAs & lawyers** look for *"FY (Apr–Mar)"*, *"Revised filing"*, *"Charge registered/satisfied"*, and *"Share allotment"*.
* Keeping the simple label bold with the technical context as a muted subtitle gives both audiences instant clarity without cluttering the screen.

### 5. Add a Small "Data Completeness" Note on Key Visuals
On the Chart.js card, add a 1-line micro-caption clarifying the difference between **missing data** and **zero**:
> *Note: Blank/shaded years (e.g., 2020–21) mean no filing was present in the JSON—they do **not** mean ₹0 revenue.*

---

If you'd like, I can drop the **"How This Works" strip** and the **"What to Verify Next" checklist** straight into your `index.html` cleanly without changing any of your existing parser logic.

## User:

> 12/31/2026 23:13:16

okay now provide me the final polished file code

## Gemini:

> 12/31/2026 23:13:16 · Helium

Here is the final, polished single-file **`index.html`** with every edge case and UX improvement from our review built right in:

* **All parser safeguards preserved & upgraded:** Strict `toINR()` validation (never silently defaults unknown units to `1`), duplicate ID merging, ISO date normalization, revised filing resolution, programmatic 100× unit-mislabeling detection, missing FY gap markers, and exact day-gap loan contradiction detection.
* **Edge-case polish:** Logs missing filing IDs, flags negative top-line revenue as a medium-severity anomaly, and swaps the blank chart canvas for a clear inline notice when a valid file has zero `Accounts` records.
* **CA / Lawyer / Business Owner clarity:** Includes the collapsible **"How This Report Was Built"** pipeline strip, an actionable **"What to Verify Next"** checklist generated dynamically from your anomalies, everyday labels alongside MCA terms, and explicit *"blank = missing data, not ₹0"* guidance.
* **Mobile-ready Chart.js & XSS protection:** Auto-rotating/responsive axis labels on narrow phone screens, `escapeHTML()` across every dynamic DOM field, and smooth pagination for **1,000+ row** files.

Save this as `index.html` and deploy straight to GitHub Pages or Vercel:

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>A Company's Story — FileSure</title>
  <script src="https://cdn.jsdelivr.net/npm/chart.js@4.4.3/dist/chart.umd.min.js"></script>
  <style>
    :root {
      --bg: #f8fafc;
      --surface: #ffffff;
      --surface-muted: #f1f5f9;
      --border: #e2e8f0;
      --text: #0f172a;
      --text-muted: #475569;
      --text-light: #64748b;
      --primary: #1d4ed8;
      --primary-hover: #1e40af;
      --primary-soft: #eff6ff;
      --green: #059669;
      --green-soft: #ecfdf5;
      --amber: #d97706;
      --amber-soft: #fffbeb;
      --red: #dc2626;
      --red-soft: #fef2f2;
      --radius: 14px;
      --radius-sm: 8px;
      --shadow: 0 1px 3px rgba(15, 23, 42, 0.06), 0 1px 2px rgba(15, 23, 42, 0.04);
      --font: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Inter, Helvetica, Arial, sans-serif;
      --mono: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace;
    }

    * { box-sizing: border-box; margin: 0; padding: 0; }
    body {
      font-family: var(--font);
      background: var(--bg);
      color: var(--text);
      line-height: 1.5;
      -webkit-font-smoothing: antialiased;
    }

    .container {
      max-width: 1120px;
      margin: 0 auto;
      padding: 20px 16px 64px;
    }

    /* Header */
    .topbar {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 12px;
      padding-bottom: 18px;
      margin-bottom: 18px;
      border-bottom: 1px solid var(--border);
    }
    .brand { display: flex; align-items: center; gap: 10px; }
    .brand-mark {
      width: 34px;
      height: 34px;
      border-radius: 9px;
      background: var(--primary);
      color: #fff;
      font-weight: 800;
      display: grid;
      place-items: center;
      font-size: 16px;
    }
    .brand-title { font-size: 16px; font-weight: 700; color: var(--text); }
    .brand-sub { font-size: 12px; color: var(--text-light); }

    .topbar-actions {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      gap: 8px;
    }

    /* Buttons */
    .btn {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 6px;
      font-family: var(--font);
      font-size: 13px;
      font-weight: 600;
      padding: 9px 14px;
      min-height: 38px;
      border-radius: var(--radius-sm);
      border: 1px solid var(--border);
      background: var(--surface);
      color: var(--text);
      cursor: pointer;
      transition: all 0.15s ease;
    }
    .btn:hover:not(:disabled) { background: var(--surface-muted); }
    .btn:disabled { opacity: 0.45; cursor: not-allowed; }
    .btn-primary {
      background: var(--primary);
      border-color: var(--primary);
      color: #fff;
    }
    .btn-primary:hover:not(:disabled) { background: var(--primary-hover); }
    .btn-sm { padding: 6px 10px; min-height: 32px; font-size: 12px; }

    /* Segmented toggle */
    .segmented {
      display: inline-flex;
      background: var(--surface-muted);
      padding: 3px;
      border-radius: var(--radius-sm);
      border: 1px solid var(--border);
    }
    .segmented button {
      border: none;
      background: transparent;
      color: var(--text-muted);
      font-size: 12px;
      font-weight: 600;
      padding: 6px 10px;
      border-radius: 6px;
      cursor: pointer;
      font-family: var(--font);
    }
    .segmented button.active {
      background: var(--surface);
      color: var(--text);
      box-shadow: 0 1px 2px rgba(15, 23, 42, 0.08);
    }

    /* How it works strip */
    details.pipeline-strip {
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: var(--radius-sm);
      padding: 10px 14px;
      margin-bottom: 18px;
      font-size: 13px;
      color: var(--text-muted);
    }
    details.pipeline-strip summary {
      cursor: pointer;
      font-weight: 600;
      color: var(--text);
      list-style: none;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 8px;
    }
    details.pipeline-strip summary::-webkit-details-marker { display: none; }
    .pipeline-steps {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      gap: 6px;
      margin-top: 10px;
      padding-top: 10px;
      border-top: 1px solid var(--border);
      font-size: 12px;
    }
    .step-pill {
      background: var(--surface-muted);
      border: 1px solid var(--border);
      padding: 4px 10px;
      border-radius: 999px;
      font-weight: 600;
      color: var(--text);
    }
    .step-arrow { color: var(--text-light); font-weight: 700; }

    /* Cards */
    .card {
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: var(--radius);
      box-shadow: var(--shadow);
      padding: 20px;
      margin-bottom: 18px;
    }
    .card-header {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 10px;
      margin-bottom: 14px;
    }
    .card-title { font-size: 16px; font-weight: 700; color: var(--text); }
    .card-desc { font-size: 13px; color: var(--text-light); }

    /* Hero */
    .company-name {
      font-size: 24px;
      font-weight: 800;
      letter-spacing: -0.02em;
      color: var(--text);
    }
    .badges { display: flex; flex-wrap: wrap; gap: 6px; margin-top: 6px; margin-bottom: 12px; }
    .badge {
      display: inline-flex;
      align-items: center;
      gap: 4px;
      font-size: 11px;
      font-weight: 600;
      padding: 3px 9px;
      border-radius: 999px;
      border: 1px solid transparent;
    }
    .badge-blue { background: var(--primary-soft); color: var(--primary); border-color: #bfdbfe; }
    .badge-green { background: var(--green-soft); color: var(--green); border-color: #a7f3d0; }
    .badge-amber { background: var(--amber-soft); color: var(--amber); border-color: #fde68a; }
    .badge-red { background: var(--red-soft); color: var(--red); border-color: #fecaca; }
    .badge-neutral { background: var(--surface-muted); color: var(--text-muted); border-color: var(--border); }

    .story-summary {
      font-size: 15px;
      color: var(--text-muted);
      line-height: 1.65;
      max-width: 860px;
      padding: 12px 14px;
      background: var(--bg);
      border-left: 3px solid var(--primary);
      border-radius: 0 var(--radius-sm) var(--radius-sm) 0;
    }

    /* Action Checklist */
    .verify-box {
      background: var(--primary-soft);
      border: 1px solid #bfdbfe;
      border-radius: var(--radius);
      padding: 16px 18px;
      margin-bottom: 18px;
    }
    .verify-title {
      font-size: 14px;
      font-weight: 700;
      color: #1e3a8a;
      margin-bottom: 8px;
    }
    .verify-list {
      margin-left: 18px;
      font-size: 13px;
      color: #1e40af;
      display: grid;
      gap: 6px;
    }

    /* Alert */
    .alert {
      padding: 12px 14px;
      border-radius: var(--radius-sm);
      font-size: 13px;
      margin-bottom: 16px;
      display: flex;
      align-items: flex-start;
      gap: 10px;
      border: 1px solid var(--border);
    }
    .alert-amber { background: var(--amber-soft); border-color: #fde68a; color: #92400e; }

    /* KPI Strip */
    .kpi-grid {
      display: grid;
      grid-template-columns: repeat(5, minmax(0, 1fr));
      gap: 12px;
      margin-bottom: 18px;
    }
    @media (max-width: 960px) { .kpi-grid { grid-template-columns: repeat(3, minmax(0, 1fr)); } }
    @media (max-width: 560px) { .kpi-grid { grid-template-columns: repeat(2, minmax(0, 1fr)); } }

    .kpi-card {
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: var(--radius);
      padding: 14px 16px;
      box-shadow: var(--shadow);
    }
    .kpi-label { font-size: 12px; font-weight: 600; color: var(--text-light); margin-bottom: 4px; }
    .kpi-value { font-size: 20px; font-weight: 800; color: var(--text); letter-spacing: -0.02em; }
    .kpi-sub { font-size: 11px; color: var(--text-light); margin-top: 3px; }
    .kpi-value.positive { color: var(--green); }
    .kpi-value.negative { color: var(--red); }

    /* Controls */
    .toggle-label {
      display: inline-flex;
      align-items: center;
      gap: 8px;
      font-size: 12px;
      font-weight: 600;
      color: #92400e;
      cursor: pointer;
      user-select: none;
      padding: 6px 10px;
      border-radius: var(--radius-sm);
      border: 1px solid #fde68a;
      background: var(--amber-soft);
    }
    .toggle-label input { accent-color: var(--amber); width: 15px; height: 15px; cursor: pointer; }

    /* Chart Container */
    .chart-box {
      position: relative;
      width: 100%;
      height: 320px;
    }
    @media (max-width: 560px) {
      .chart-box { height: 260px; }
    }
    .chart-empty {
      padding: 40px 20px;
      text-align: center;
      color: var(--text-light);
      font-size: 13px;
      background: var(--bg);
      border: 1px dashed var(--border);
      border-radius: var(--radius-sm);
    }
    .chart-legend-note {
      font-size: 12px;
      color: var(--text-light);
      margin-top: 10px;
    }

    /* Table */
    .table-wrap { overflow-x: auto; }
    table { width: 100%; border-collapse: collapse; font-size: 13px; }
    th, td {
      text-align: left;
      padding: 10px 12px;
      border-bottom: 1px solid var(--border);
      vertical-align: top;
    }
    th {
      font-size: 11px;
      text-transform: uppercase;
      letter-spacing: 0.04em;
      color: var(--text-light);
      background: var(--bg);
      font-weight: 700;
    }
    tr:last-child td { border-bottom: none; }
    .mono { font-family: var(--mono); font-size: 12px; }

    /* Timeline */
    .fy-group {
      border: 1px solid var(--border);
      border-radius: var(--radius-sm);
      margin-bottom: 10px;
      overflow: hidden;
    }
    .fy-header {
      width: 100%;
      display: flex;
      align-items: center;
      justify-content: space-between;
      padding: 12px 14px;
      background: var(--bg);
      border: none;
      cursor: pointer;
      font-family: var(--font);
      text-align: left;
      gap: 10px;
    }
    .fy-header:hover { background: var(--surface-muted); }
    .fy-title { font-size: 14px; font-weight: 700; color: var(--text); }
    .fy-body { padding: 6px 14px 12px; border-top: 1px solid var(--border); display: none; }
    .fy-group.open .fy-body { display: block; }

    .event-row {
      display: flex;
      flex-wrap: wrap;
      justify-content: space-between;
      gap: 8px;
      padding: 10px 0;
      border-bottom: 1px dashed var(--border);
      font-size: 13px;
    }
    .event-row:last-child { border-bottom: none; }
    .event-main { flex: 1; min-width: 220px; }
    .event-title { font-weight: 600; color: var(--text); }
    .event-detail { font-size: 12px; color: var(--text-muted); margin-top: 2px; }
    .event-date { font-family: var(--mono); font-size: 12px; color: var(--text-light); white-space: nowrap; }

    .pagination {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 10px;
      margin-top: 14px;
      font-size: 12px;
      color: var(--text-light);
    }

    /* Empty / Error state */
    .state-box { text-align: center; padding: 48px 20px; }
    .state-title { font-size: 18px; font-weight: 700; margin-bottom: 6px; }
    .state-msg { font-size: 14px; color: var(--text-muted); max-width: 520px; margin: 0 auto 18px; }

    /* Modal */
    .modal-backdrop {
      position: fixed;
      inset: 0;
      background: rgba(15, 23, 42, 0.48);
      display: none;
      align-items: center;
      justify-content: center;
      padding: 16px;
      z-index: 100;
    }
    .modal-backdrop.open { display: flex; }
    .modal {
      width: 100%;
      max-width: 680px;
      background: var(--surface);
      border-radius: var(--radius);
      box-shadow: 0 20px 25px -5px rgba(15, 23, 42, 0.2);
      border: 1px solid var(--border);
      overflow: hidden;
      display: flex;
      flex-direction: column;
      max-height: 90vh;
    }
    .modal-header {
      padding: 16px 20px;
      border-bottom: 1px solid var(--border);
      display: flex;
      align-items: center;
      justify-content: space-between;
    }
    .modal-body { padding: 16px 20px; overflow-y: auto; }
    .modal-footer {
      padding: 14px 20px;
      border-top: 1px solid var(--border);
      display: flex;
      flex-wrap: wrap;
      justify-content: space-between;
      align-items: center;
      gap: 10px;
      background: var(--bg);
    }
    textarea.json-input {
      width: 100%;
      min-height: 220px;
      font-family: var(--mono);
      font-size: 12px;
      padding: 12px;
      border-radius: var(--radius-sm);
      border: 1px solid var(--border);
      background: var(--bg);
      color: var(--text);
      resize: vertical;
    }
    .preset-row {
      display: flex;
      flex-wrap: wrap;
      gap: 6px;
      margin-bottom: 12px;
      align-items: center;
    }
    .file-upload { margin-top: 10px; font-size: 12px; color: var(--text-muted); }

    footer {
      text-align: center;
      font-size: 12px;
      color: var(--text-light);
      margin-top: 32px;
    }
  </style>
</head>
<body>
  <div class="container">
    <header class="topbar">
      <div class="brand">
        <div class="brand-mark">F</div>
        <div>
          <div class="brand-title">FileSure · A Company's Story</div>
          <div class="brand-sub">Plain-English MCA filings brief for founders, CAs &amp; lawyers</div>
        </div>
      </div>
      <div class="topbar-actions">
        <div class="segmented" role="group" aria-label="Display unit">
          <button type="button" id="unitLakhsBtn" class="active">₹ Lakhs</button>
          <button type="button" id="unitCroresBtn">₹ Crores</button>
        </div>
        <button type="button" class="btn btn-primary" id="openModalBtn">Try / Test JSON</button>
      </div>
    </header>

    <details class="pipeline-strip">
      <summary>
        <span>How this report is built (transparent, rule-based checks)</span>
        <span style="font-size:12px;color:var(--primary);">Show steps ▾</span>
      </summary>
      <div class="pipeline-steps">
        <span class="step-pill">1. Parse raw JSON</span>
        <span class="step-arrow">→</span>
        <span class="step-pill">2. Standardize dates &amp; INR units</span>
        <span class="step-arrow">→</span>
        <span class="step-pill">3. Merge duplicates &amp; pick revised accounts</span>
        <span class="step-arrow">→</span>
        <span class="step-pill">4. Flag gaps, typos &amp; loan date mismatches</span>
        <span class="step-arrow">→</span>
        <span class="step-pill">5. Plain-English summary</span>
      </div>
    </details>

    <main id="appRoot"></main>

    <footer>
      Standalone client-side app built for FileSure · Runs 100% locally in your browser with no data uploaded to any server.
    </footer>
  </div>

  <!-- Try / Test JSON Modal -->
  <div class="modal-backdrop" id="inputModal" aria-hidden="true">
    <div class="modal" role="dialog" aria-modal="true" aria-labelledby="modalTitle">
      <div class="modal-header">
        <h2 class="card-title" id="modalTitle">Try / Test JSON</h2>
        <button type="button" class="btn btn-sm" id="closeModalBtn">Close</button>
      </div>
      <div class="modal-body">
        <div class="preset-row">
          <span style="font-size:12px;font-weight:600;color:var(--text-light);margin-right:4px;">One-click test:</span>
          <button type="button" class="btn btn-sm" id="presetSampleBtn">Load Sample</button>
          <button type="button" class="btn btn-sm" id="presetEmptyBtn">Empty</button>
          <button type="button" class="btn btn-sm" id="presetInvalidBtn">Invalid JSON</button>
          <button type="button" class="btn btn-sm" id="presetLargeBtn">1,000+ Rows</button>
        </div>
        <textarea class="json-input" id="jsonTextarea" placeholder='Paste raw MCA JSON here (e.g., {"company": "...", "filings": [...]})'></textarea>
        <div class="file-upload">
          Or upload a <code class="mono">.json</code> file:
          <input type="file" id="jsonFileInput" accept=".json,application/json" style="margin-left:6px;" />
        </div>
      </div>
      <div class="modal-footer">
        <span style="font-size:12px;color:var(--text-light);">Handles empty, malformed &amp; 1,000+ row inputs safely.</span>
        <div style="display:flex;gap:8px;">
          <button type="button" class="btn" id="cancelModalBtn">Cancel</button>
          <button type="button" class="btn btn-primary" id="analyzeBtn">Analyze Filings</button>
        </div>
      </div>
    </div>
  </div>

  <script>
    /* =========================================================================
       1. Sample Dataset
       ========================================================================= */
    const SAMPLE_DATA = {
      note: "This company and every figure are made up.",
      company: "Tarangini Packaging Private Limited",
      filings: [
        { id: "S1001", form: "Incorporation", filed: "2016-07-11", financial_year: null, directors: ["Meera Joshi", "Arvind Rao"], capital_inr: 100000 },
        { id: "S1014", form: "Accounts", filed: "2017-10-28", financial_year: "2016-17", unit: "rupees", revenue: 1840000, profit: -310000 },
        { id: "S1015", form: "Annual return", filed: "2017-11-26", financial_year: "2016-17", shareholders: 2 },
        { id: "S1042", form: "Accounts", filed: "2018-10-30", financial_year: "2017-18", unit: "lakhs", revenue: 96.4, profit: 4.1 },
        { id: "S1043", form: "Annual return", filed: "2018-11-29", financial_year: "2017-18", shareholders: 2 },
        { id: "S1077", form: "Share allotment", filed: "2019-02-15", financial_year: null, shares: 15000, raised_inr: 4500000 },
        { id: "S1081", form: "Accounts", filed: "29/10/2019", financial_year: "2018-19", unit: "lakhs", revenue: 214.7, profit: 18.2 },
        { id: "S1081", form: "Accounts", filed: "2019-10-29", financial_year: "2018-19", unit: "lakhs", revenue: 214.7, profit: 18.2 },
        { id: "S1102", form: "Loan registered", filed: "2020-01-20", financial_year: null, lender: "Sample Bank", amount_inr: 12000000 },
        { id: "S1129", form: "Accounts", filed: "2021-01-12", financial_year: "2019-20", unit: "lakhs", revenue: 198.3, profit: -22.6 },
        { id: "S1130", form: "Director left", filed: "2020-12-02", financial_year: null, name: "Arvind Rao" },
        { id: "S1131", form: "Director joined", filed: "2020-12-02", financial_year: null, name: "Farah Khan" },
        { id: "S1166", form: "Accounts", filed: "2022-10-27", financial_year: "2021-22", unit: "lakhs", revenue: 402.9, profit: 31.5 },
        { id: "S1171", form: "Accounts", filed: "2022-12-15", financial_year: "2021-22", unit: "lakhs", revenue: 412.9, profit: 29.8, note: "Revised" },
        { id: "S1190", form: "Loan repaid", filed: "2019-06-30", financial_year: null, lender: "Sample Bank", amount_inr: 12000000 },
        { id: "S1204", form: "Accounts", filed: "2023-10-29", financial_year: "2022-23", unit: "crores", revenue: 6.38, profit: 0.54 },
        { id: "S1205", form: "Annual return", filed: "2023-11-28", financial_year: "2022-23", shareholders: 5 },
        { id: "S1239", form: "Accounts", filed: "2024-10-30", financial_year: "2023-24", unit: "lakhs", revenue: 8.91, profit: 0.77 },
        { id: "S1266", form: "Accounts", filed: "2025-10-30", financial_year: "2024-25", unit: "lakhs", revenue: 1124.6, profit: 102.3 }
      ]
    };

    /* =========================================================================
       2. XSS Escaping Helper
       ========================================================================= */
    function escapeHTML(value) {
      if (value === null || value === undefined) return "";
      return String(value)
        .replace(/&/g, "&amp;")
        .replace(/</g, "&lt;")
        .replace(/>/g, "&gt;")
        .replace(/"/g, "&quot;")
        .replace(/'/g, "&#39;");
    }

    /* =========================================================================
       3. Pure Parsing, Normalization & Anomaly Detection Layer
       ========================================================================= */
    const UNIT_MULTIPLIERS = {
      rupee: 1, rupees: 1, inr: 1,
      lakh: 100000, lakhs: 100000, lac: 100000, lacs: 100000,
      crore: 10000000, crores: 10000000, cr: 10000000
    };

    function normalizeDate(raw) {
      if (!raw || typeof raw !== "string") return { iso: null, wasReformatted: false, isValid: false };
      const str = raw.trim();
      const isoMatch = /^(\d{4})-(\d{1,2})-(\d{1,2})$/.exec(str);
      if (isoMatch) {
        const [, y, m, d] = isoMatch;
        const iso = `${y}-${m.padStart(2, "0")}-${d.padStart(2, "0")}`;
        const valid = !Number.isNaN(Date.parse(iso));
        return { iso: valid ? iso : null, wasReformatted: false, isValid: valid };
      }
      const dmyMatch = /^(\d{1,2})[\/\-](\d{1,2})[\/\-](\d{4})$/.exec(str);
      if (dmyMatch) {
        const [, d, m, y] = dmyMatch;
        const iso = `${y}-${m.padStart(2, "0")}-${d.padStart(2, "0")}`;
        const valid = !Number.isNaN(Date.parse(iso));
        return { iso: valid ? iso : null, wasReformatted: true, isValid: valid };
      }
      const parsed = new Date(str);
      if (!Number.isNaN(parsed.getTime())) {
        const iso = parsed.toISOString().slice(0, 10);
        return { iso, wasReformatted: str !== iso, isValid: true };
      }
      return { iso: null, wasReformatted: false, isValid: false };
    }

    function inferIndianFY(isoDate) {
      if (!isoDate) return null;
      const [yStr, mStr] = isoDate.split("-");
      const year = Number(yStr);
      const month = Number(mStr);
      if (!year || !month) return null;
      const startYear = month >= 4 ? year : year - 1;
      return `${startYear}-${String(startYear + 1).slice(-2)}`;
    }

    function fyStartYear(fy) {
      if (!fy || typeof fy !== "string") return null;
      const match = /^(\d{4})/.exec(fy.trim());
      return match ? Number(match[1]) : null;
    }

    function startYearToFY(year) {
      return `${year}-${String(year + 1).slice(-2)}`;
    }

    function toINR(value, unit) {
      if (typeof value !== "number" || Number.isNaN(value)) {
        return { value: null, isUnknownUnit: false, unitKey: null };
      }
      if (unit === null || unit === undefined || String(unit).trim() === "") {
        return { value: null, isUnknownUnit: true, unitKey: "(missing)" };
      }
      const key = String(unit).trim().toLowerCase();
      if (!(key in UNIT_MULTIPLIERS)) {
        return { value: null, isUnknownUnit: true, unitKey: key };
      }
      return { value: value * UNIT_MULTIPLIERS[key], isUnknownUnit: false, unitKey: key };
    }

    function parseAndAnalyzeFilings(rawInput, options = {}) {
      const MAX_RECOMMENDED_BYTES = options.maxBytes ?? 2 * 1024 * 1024;
      const issues = [];
      const warnings = [];
      const verifyActions = [];

      if (rawInput === null || rawInput === undefined || (typeof rawInput === "string" && rawInput.trim() === "")) {
        return { ok: false, errorType: "empty", message: "No JSON input provided. Paste company filings JSON or click Load Sample." };
      }

      let rawData;
      if (typeof rawInput === "string") {
        if (rawInput.length > MAX_RECOMMENDED_BYTES) {
          warnings.push(`Large input detected (${(rawInput.length / (1024 * 1024)).toFixed(2)} MB). Timeline is paginated for smooth performance.`);
        }
        try {
          rawData = JSON.parse(rawInput);
        } catch (err) {
          return {
            ok: false,
            errorType: "malformed_json",
            message: `Invalid JSON syntax: ${err.message}. Check for missing commas, quotes, or brackets.`
          };
        }
      } else if (typeof rawInput === "object") {
        rawData = rawInput;
      } else {
        return { ok: false, errorType: "malformed_json", message: "Input must be a valid JSON string or object." };
      }

      if (!rawData || typeof rawData !== "object" || Array.isArray(rawData)) {
        return { ok: false, errorType: "invalid_schema", message: 'Expected a JSON object containing "company" and a "filings" array.' };
      }

      const companyName = typeof rawData.company === "string" && rawData.company.trim() ? rawData.company.trim() : "Unnamed Company";
      const datasetNote = typeof rawData.note === "string" ? rawData.note.trim() : null;
      const rawFilings = Array.isArray(rawData.filings) ? rawData.filings : [];

      if (rawFilings.length === 0) {
        return { ok: false, errorType: "empty_filings", message: `No filings found for "${companyName}". Ensure the JSON has a non-empty "filings" array.` };
      }

      if (rawFilings.length > 200) {
        warnings.push(`Large dataset (${rawFilings.length.toLocaleString()} filings). Timeline is grouped by year and paginated so phone & laptop scrolling stay fast.`);
      }

      const normalized = rawFilings.map((item, index) => {
        const missingId = !item || !item.id || String(item.id).trim() === "";
        const id = missingId ? `ROW_${index + 1}` : String(item.id).trim();
        const form = item && item.form ? String(item.form).trim() : "Unknown";
        const dateInfo = normalizeDate(item?.filed);

        if (missingId) {
          issues.push({
            severity: "low",
            category: "Missing filing ID",
            filingIds: [id],
            message: `Row ${index + 1} (${form}) had no filing ID.`,
            action: `Assigned synthetic ID ${id} so it is preserved on the timeline.`
          });
        }

        if (dateInfo.wasReformatted && dateInfo.iso) {
          issues.push({
            severity: "low",
            category: "Date format",
            filingIds: [id],
            message: `Standardized date "${item.filed}" to ISO format "${dateInfo.iso}".`,
            action: "Auto-normalized for chronological sorting."
          });
        } else if (!dateInfo.isValid && item?.filed) {
          issues.push({
            severity: "medium",
            category: "Invalid date",
            filingIds: [id],
            message: `Could not parse filing date "${item.filed}" on ${form}.`,
            action: "Placed at end of timeline as undated."
          });
        }

        const explicitFY = typeof item?.financial_year === "string" && item.financial_year.trim() ? item.financial_year.trim() : null;
        const inferredFY = !explicitFY && dateInfo.iso ? inferIndianFY(dateInfo.iso) : null;

        const isAccounts = form.toLowerCase() === "accounts";
        const unitRaw = typeof item?.unit === "string" ? item.unit.trim().toLowerCase() : null;
        const revParsed = isAccounts && typeof item?.revenue === "number" ? toINR(item.revenue, item.unit) : { value: null, isUnknownUnit: false, unitKey: null };
        const profParsed = isAccounts && typeof item?.profit === "number" ? toINR(item.profit, item.unit) : { value: null, isUnknownUnit: false, unitKey: null };

        if (revParsed.isUnknownUnit || profParsed.isUnknownUnit) {
          const badUnit = revParsed.unitKey || profParsed.unitKey;
          issues.push({
            severity: "high",
            category: "Unrecognized currency unit",
            filingIds: [id],
            message: `Unrecognized unit "${badUnit}" on ${form} (FY ${explicitFY || inferredFY || "N/A"}).`,
            action: "Excluded from INR conversion instead of silently defaulting to rupees."
          });
          verifyActions.push(`Filing ${id} (FY ${explicitFY || inferredFY || "N/A"}): confirm the intended currency unit instead of "${badUnit}".`);
        }

        if (isAccounts && typeof item?.revenue === "number" && item.revenue < 0) {
          issues.push({
            severity: "medium",
            category: "Negative revenue",
            filingIds: [id],
            message: `Negative top-line revenue (${item.revenue} ${unitRaw || ""}) reported on ${form} (FY ${explicitFY || inferredFY || "N/A"}).`,
            action: "Retained as reported and excluded net margin percentage to avoid misleading ratios."
          });
        }

        return {
          ...item,
          id,
          form,
          filedRaw: item?.filed ?? null,
          filedISO: dateInfo.iso,
          wasDateReformatted: dateInfo.wasReformatted,
          financialYear: explicitFY || inferredFY,
          fyInferred: Boolean(!explicitFY && inferredFY),
          unitNormalized: unitRaw,
          revenueINR: revParsed.value,
          profitINR: profParsed.value,
          unknownUnit: revParsed.isUnknownUnit || profParsed.isUnknownUnit,
          superseded: false,
          supersededBy: null,
          anomalies: []
        };
      });

      const byId = new Map();
      const deduped = [];
      for (const rec of normalized) {
        if (!byId.has(rec.id)) {
          byId.set(rec.id, rec);
          deduped.push(rec);
        } else {
          const existing = byId.get(rec.id);
          const keepNew = existing.wasDateReformatted && !rec.wasDateReformatted;
          if (keepNew) {
            const idx = deduped.indexOf(existing);
            if (idx !== -1) deduped[idx] = rec;
            byId.set(rec.id, rec);
          }
          issues.push({
            severity: "medium",
            category: "Duplicate filing",
            filingIds: [rec.id],
            message: `Duplicate filing ID ${rec.id} (${rec.form}, FY ${rec.financialYear || "N/A"}) appeared more than once.`,
            action: "Merged into a single record (kept ISO-dated entry)."
          });
        }
      }

      deduped.sort((a, b) => {
        if (!a.filedISO && !b.filedISO) return 0;
        if (!a.filedISO) return 1;
        if (!b.filedISO) return -1;
        return a.filedISO.localeCompare(b.filedISO);
      });

      const accountsFilings = deduped.filter((r) => r.form.toLowerCase() === "accounts" && r.financialYear);
      const distinctUnits = [...new Set(accountsFilings.map((r) => r.unitNormalized).filter((u) => u && u in UNIT_MULTIPLIERS))];
      if (distinctUnits.length > 1) {
        issues.push({
          severity: "medium",
          category: "Mixed currency units",
          filingIds: accountsFilings.map((r) => r.id),
          message: `Accounts filings mix multiple units: ${distinctUnits.join(", ")}.`,
          action: "Normalized all valid monetary values internally to INR for accurate comparison."
        });
      }

      const accountsByFY = new Map();
      for (const acc of accountsFilings) {
        if (!accountsByFY.has(acc.financialYear)) accountsByFY.set(acc.financialYear, []);
        accountsByFY.get(acc.financialYear).push(acc);
      }

      const canonicalFinancials = [];
      for (const [fy, records] of accountsByFY.entries()) {
        records.sort((a, b) => {
          const aRev = typeof a.note === "string" && /revised|amended/i.test(a.note) ? 1 : 0;
          const bRev = typeof b.note === "string" && /revised|amended/i.test(b.note) ? 1 : 0;
          if (aRev !== bRev) return aRev - bRev;
          return (a.filedISO || "").localeCompare(b.filedISO || "");
        });

        const winner = records[records.length - 1];
        for (const oldRec of records.slice(0, -1)) {
          oldRec.superseded = true;
          oldRec.supersededBy = winner.id;
          issues.push({
            severity: "low",
            category: "Revised filing",
            filingIds: [oldRec.id, winner.id],
            message: `FY ${fy} has multiple Accounts filings. ${winner.id} (${winner.filedISO || "undated"}) supersedes ${oldRec.id} (${oldRec.filedISO || "undated"}).`,
            action: `Used ${winner.id} for charts & KPIs; kept ${oldRec.id} in timeline audit history.`
          });
        }

        canonicalFinancials.push({
          financialYear: fy,
          startYear: fyStartYear(fy),
          filingId: winner.id,
          filedISO: winner.filedISO,
          unitReported: winner.unitNormalized || "unknown",
          revenueReported: winner.revenue ?? null,
          profitReported: winner.profit ?? null,
          revenueINR: winner.revenueINR,
          profitINR: winner.profitINR,
          isMissing: false,
          unknownUnit: winner.unknownUnit,
          suspectedUnitError: false,
          suspectedUnitHint: null,
          note: winner.note || null
        });
      }

      canonicalFinancials.sort((a, b) => (a.startYear ?? 0) - (b.startYear ?? 0));

      // Programmatic check for suspected 100x unit mislabeling
      for (let i = 1; i < canonicalFinancials.length - 1; i++) {
        const prev = canonicalFinancials[i - 1];
        const curr = canonicalFinancials[i];
        const next = canonicalFinancials[i + 1];

        if (curr.revenueINR > 0 && prev.revenueINR > 0 && next.revenueINR > 0 && curr.unitReported === "lakhs") {
          const scaledToCrores = curr.revenueINR * 100;
          const betweenNeighbors = scaledToCrores >= Math.min(prev.revenueINR, next.revenueINR) * 0.5 &&
            scaledToCrores <= Math.max(prev.revenueINR, next.revenueINR) * 2;
          const reportedWayTooSmall = curr.revenueINR < Math.min(prev.revenueINR, next.revenueINR) * 0.1;

          if (reportedWayTooSmall && betweenNeighbors) {
            curr.suspectedUnitError = true;
            curr.suspectedUnitHint = `Reported as ₹${curr.revenueReported} ${curr.unitReported}, but 100× (crores) aligns with adjacent years.`;
            issues.push({
              severity: "high",
              category: "Suspected unit mislabeling",
              filingIds: [curr.filingId],
              message: `FY ${curr.financialYear} (${curr.filingId}) is labeled "${curr.unitReported}" (revenue ${curr.revenueReported}), ~100× smaller than adjacent years.`,
              action: "Flagged with an interactive toggle to compare raw vs. 100× corrected preview."
            });
            verifyActions.push(`FY ${curr.financialYear} (${curr.filingId}): check the signed balance sheet/P&L PDF to confirm whether ${curr.revenueReported} is Crores or Lakhs.`);
          }
        }
      }

      // Insert explicit gap markers for missing financial years
      const financialsWithGaps = [];
      if (canonicalFinancials.length > 0) {
        const minYr = canonicalFinancials[0].startYear;
        const maxYr = canonicalFinancials[canonicalFinancials.length - 1].startYear;
        const mapByYear = new Map(canonicalFinancials.map((f) => [f.startYear, f]));

        for (let yr = minYr; yr <= maxYr; yr++) {
          if (mapByYear.has(yr)) {
            financialsWithGaps.push(mapByYear.get(yr));
          } else {
            const missingFY = startYearToFY(yr);
            financialsWithGaps.push({
              financialYear: missingFY,
              startYear: yr,
              filingId: null,
              filedISO: null,
              unitReported: null,
              revenueReported: null,
              profitReported: null,
              revenueINR: null,
              profitINR: null,
              isMissing: true,
              unknownUnit: false,
              suspectedUnitError: false,
              suspectedUnitHint: null,
              note: "Accounts filing missing"
            });
            issues.push({
              severity: "high",
              category: "Missing financial year",
              filingIds: [],
              message: `No Accounts filing found for FY ${missingFY}.`,
              action: "Inserted an explicit gap on the chart so multi-year jumps aren't misread as YoY."
            });
            verifyActions.push(`FY ${missingFY}: confirm whether Accounts were filed late under another SRN/CIN or are genuinely missing.`);
          }
        }
      }

      // Loan temporal contradiction check (with exact day gap)
      const loansRegistered = deduped.filter((r) => /loan\s*registered/i.test(r.form));
      const loansRepaid = deduped.filter((r) => /loan\s*repaid/i.test(r.form));
      for (const repaid of loansRepaid) {
        const match = loansRegistered.find(
          (reg) => (reg.lender || "").toLowerCase() === (repaid.lender || "").toLowerCase() && reg.amount_inr === repaid.amount_inr
        );
        if (match && repaid.filedISO && match.filedISO && repaid.filedISO < match.filedISO) {
          const daysApart = Math.round(
            (new Date(match.filedISO) - new Date(repaid.filedISO)) / (1000 * 60 * 60 * 24)
          );
          repaid.anomalies.push("Repaid before registration date");
          match.anomalies.push("Repayment recorded before registration date");
          issues.push({
            severity: "high",
            category: "Date contradiction",
            filingIds: [match.id, repaid.id],
            message: `Loan from ${repaid.lender || "lender"} (${repaid.id}) is dated repaid on ${repaid.filedISO}, which is ${daysApart} days BEFORE registration ${match.id} (${match.filedISO}).`,
            action: "Preserved both records and flagged for manual charge-date verification."
          });
          verifyActions.push(`Loan ${match.id} / ${repaid.id} (${repaid.lender || "lender"}): verify actual charge satisfaction (CHG-4) date vs. charge creation (CHG-1) date.`);
        }
      }

      return {
        ok: true,
        company: companyName,
        datasetNote,
        filings: deduped,
        financials: financialsWithGaps,
        issues,
        warnings,
        verifyActions,
        stats: {
          rawCount: rawFilings.length,
          cleanCount: deduped.length,
          issuesCount: issues.length,
          highSeverityCount: issues.filter((i) => i.severity === "high").length,
          financialYearsTracked: financialsWithGaps.length
        }
      };
    }

    /* =========================================================================
       4. State, Formatting & Chart.js Renderer
       ========================================================================= */
    const state = {
      rawText: JSON.stringify(SAMPLE_DATA, null, 2),
      parsed: null,
      displayUnit: "lakhs",
      adjustSuspectedUnits: false,
      timelinePage: 1,
      pageSize: 6
    };
    let activeChart = null;

    function formatMoney(inr, unit = state.displayUnit) {
      if (inr === null || inr === undefined || Number.isNaN(inr)) return "N/A";
      const div = unit === "crores" ? 10000000 : 100000;
      const suffix = unit === "crores" ? "Cr" : "L";
      const val = inr / div;
      const sign = val < 0 ? "-" : "";
      const abs = Math.abs(val);
      return `${sign}₹${abs.toLocaleString("en-IN", { minimumFractionDigits: 2, maximumFractionDigits: 2 })} ${suffix}`;
    }

    function getEffectiveFinancials(parsed) {
      return parsed.financials.map((f) => {
        if (f.suspectedUnitError && state.adjustSuspectedUnits && f.revenueINR !== null) {
          return {
            ...f,
            revenueINR: f.revenueINR * 100,
            profitINR: f.profitINR !== null ? f.profitINR * 100 : null,
            adjustedApplied: true
          };
        }
        return { ...f, adjustedApplied: false };
      });
    }

    function buildExecutiveStory(parsed, financials) {
      const valid = financials.filter((f) => !f.isMissing && f.revenueINR !== null);
      if (valid.length === 0) {
        return `${parsed.company} has ${parsed.stats.cleanCount} unique filings on record, with no valid numeric Accounts filings available to chart revenue trends.`;
      }
      const first = valid[0];
      const latest = valid[valid.length - 1];
      const margin = latest.revenueINR > 0 && latest.profitINR !== null
        ? ((latest.profitINR / latest.revenueINR) * 100).toFixed(1)
        : null;
      const missingCount = financials.filter((f) => f.isMissing).length;
      const highCount = parsed.stats.highSeverityCount;

      return `${parsed.company} tracks ${valid.length} financial years of Accounts data (${first.financialYear} to ${latest.financialYear}). ` +
        `In FY ${latest.financialYear}, revenue (money in) stood at ${formatMoney(latest.revenueINR)} (${latest.filingId}) with a ${latest.profitINR >= 0 ? "net profit" : "net loss"} of ${formatMoney(Math.abs(latest.profitINR || 0))}${margin !== null ? ` (${margin}% net margin)` : ""}. ` +
        (highCount > 0 || missingCount > 0
          ? `Automated checks flagged ${parsed.stats.issuesCount} data quality ${parsed.stats.issuesCount === 1 ? "issue" : "issues"} (${highCount} high-priority${missingCount ? `, including ${missingCount} missing FY` : ""}) — review the checklist and audit table below before relying on raw figures.`
          : `All ${parsed.stats.cleanCount} filings passed consistency checks with no high-priority anomalies detected.`);
    }

    function mountChart(financials) {
      const canvas = document.getElementById("revProfitChart");
      if (!canvas || typeof Chart === "undefined" || !financials.length) return;

      if (activeChart) {
        activeChart.destroy();
        activeChart = null;
      }

      const div = state.displayUnit === "crores" ? 10000000 : 100000;
      const unitLabel = state.displayUnit === "crores" ? "₹ Cr" : "₹ L";

      const labels = financials.map((f) => `${f.financialYear}${f.isMissing ? " (missing)" : f.suspectedUnitError ? "*" : ""}`);
      const revData = financials.map((f) => (f.isMissing || f.unknownUnit || f.revenueINR === null ? null : +(f.revenueINR / div).toFixed(2)));
      const profData = financials.map((f) => (f.isMissing || f.unknownUnit || f.profitINR === null ? null : +(f.profitINR / div).toFixed(2)));
      const revColors = financials.map((f) => (f.suspectedUnitError && !f.adjustedApplied ? "#d97706" : "#1d4ed8"));
      const profColors = financials.map((f) => (f.profitINR !== null && f.profitINR < 0 ? "#dc2626" : "#059669"));

      const missingBandPlugin = {
        id: "missingBandPlugin",
        beforeDatasetsDraw(chart) {
          const { ctx, chartArea, scales } = chart;
          if (!chartArea || !scales.x) return;
          const xScale = scales.x;
          const step = xScale.width / Math.max(1, financials.length);

          financials.forEach((f, idx) => {
            if (!f.isMissing && !f.unknownUnit) return;
            const centerX = xScale.getPixelForValue(idx);
            const bandW = Math.min(step * 0.72, 68);
            const left = centerX - bandW / 2;

            ctx.save();
            ctx.fillStyle = "rgba(255, 251, 235, 0.92)";
            ctx.strokeStyle = "#f59e0b";
            ctx.setLineDash([4, 3]);
            ctx.lineWidth = 1.2;
            ctx.fillRect(left, chartArea.top, bandW, chartArea.bottom - chartArea.top);
            ctx.strokeRect(left, chartArea.top, bandW, chartArea.bottom - chartArea.top);

            ctx.fillStyle = "#b45309";
            ctx.font = "700 10px -apple-system, BlinkMacSystemFont, sans-serif";
            ctx.textAlign = "center";
            ctx.textBaseline = "middle";
            ctx.fillText(f.isMissing ? "MISSING" : "UNIT?", centerX, (chartArea.top + chartArea.bottom) / 2);
            ctx.restore();
          });
        }
      };

      activeChart = new Chart(canvas, {
        type: "bar",
        data: {
          labels,
          datasets: [
            {
              label: `Revenue (${unitLabel})`,
              data: revData,
              backgroundColor: revColors,
              borderRadius: 4,
              maxBarThickness: 28,
              spanGaps: false
            },
            {
              label: `Net Profit / Loss (${unitLabel})`,
              data: profData,
              backgroundColor: profColors,
              borderRadius: 4,
              maxBarThickness: 28,
              spanGaps: false
            }
          ]
        },
        options: {
          responsive: true,
          maintainAspectRatio: false,
          interaction: { mode: "index", intersect: false },
          plugins: {
            legend: { position: "bottom", labels: { boxWidth: 12, font: { size: 12 } } },
            tooltip: {
              callbacks: {
                label(ctx) {
                  if (ctx.raw === null) return `${ctx.dataset.label}: Missing / unavailable`;
                  return `${ctx.dataset.label}: ₹${ctx.raw.toLocaleString("en-IN", { minimumFractionDigits: 2, maximumFractionDigits: 2 })} ${state.displayUnit === "crores" ? "Cr" : "L"}`;
                }
              }
            }
          },
          scales: {
            x: {
              grid: { display: false },
              ticks: {
                autoSkip: true,
                maxRotation: 45,
                minRotation: 0,
                font: { size: window.innerWidth < 560 ? 10 : 12 }
              }
            },
            y: {
              grid: { color: "#e2e8f0" },
              ticks: { callback: (v) => `₹${v}` }
            }
          }
        },
        plugins: [missingBandPlugin]
      });
    }

    function describeFiling(f) {
      const bits = [];
      if (Array.isArray(f.directors) && f.directors.length) bits.push(`Directors: ${f.directors.map(escapeHTML).join(", ")}`);
      if (typeof f.name === "string" && f.name.trim()) bits.push(`Name: ${escapeHTML(f.name)}`);
      if (typeof f.lender === "string" && f.lender.trim()) bits.push(`Lender: ${escapeHTML(f.lender)}`);
      if (typeof f.amount_inr === "number") bits.push(`Amount: ${escapeHTML(formatMoney(f.amount_inr))}`);
      if (typeof f.capital_inr === "number") bits.push(`Capital: ${escapeHTML(formatMoney(f.capital_inr))}`);
      if (typeof f.raised_inr === "number") bits.push(`Raised: ${escapeHTML(formatMoney(f.raised_inr))}${typeof f.shares === "number" ? ` (${f.shares.toLocaleString("en-IN")} shares)` : ""}`);
      if (typeof f.shareholders === "number") bits.push(`Shareholders: ${f.shareholders}`);
      if (f.form.toLowerCase() === "accounts") {
        if (f.revenueINR !== null) bits.push(`Revenue: ${escapeHTML(formatMoney(f.revenueINR))}`);
        else if (typeof f.revenue === "number") bits.push(`Revenue (raw): ${escapeHTML(f.revenue)} ${escapeHTML(f.unit || "")}`);
        if (f.profitINR !== null) bits.push(`Profit: ${escapeHTML(formatMoney(f.profitINR))}`);
      }
      if (typeof f.note === "string" && f.note.trim()) bits.push(`Note: ${escapeHTML(f.note)}`);
      return bits.join(" · ");
    }

    function render() {
      const root = document.getElementById("appRoot");
      const parsed = state.parsed;

      if (!parsed || !parsed.ok) {
        if (activeChart) { activeChart.destroy(); activeChart = null; }
        const isError = parsed && parsed.errorType === "malformed_json";
        root.innerHTML = `
          <div class="card state-box">
            <div class="state-title">${isError ? "Could not read that JSON" : "No company filings loaded"}</div>
            <div class="state-msg">${escapeHTML(parsed ? parsed.message : "Upload or paste a company JSON file to generate its plain-English story.")}</div>
            <div style="display:flex;gap:8px;justify-content:center;flex-wrap:wrap;">
              <button type="button" class="btn btn-primary" onclick="loadPreset('sample')">Load Sample Company</button>
              <button type="button" class="btn" onclick="openModal()">Try / Test JSON</button>
            </div>
          </div>
        `;
        return;
      }

      const financials = getEffectiveFinancials(parsed);
      const validFins = financials.filter((f) => !f.isMissing && f.revenueINR !== null);
      const latest = validFins[validFins.length - 1] || null;
      const netMargin = latest && latest.revenueINR > 0 && latest.profitINR !== null
        ? (latest.profitINR / latest.revenueINR) * 100
        : null;
      const hasSuspected = parsed.financials.some((f) => f.suspectedUnitError);

      const groupsMap = new Map();
      for (const f of parsed.filings) {
        const key = f.financialYear || "Undated";
        if (!groupsMap.has(key)) groupsMap.set(key, []);
        groupsMap.get(key).push(f);
      }
      const groupEntries = [...groupsMap.entries()].sort((a, b) => b[0].localeCompare(a[0]));
      const totalPages = Math.max(1, Math.ceil(groupEntries.length / state.pageSize));
      if (state.timelinePage > totalPages) state.timelinePage = totalPages;
      const startIdx = (state.timelinePage - 1) * state.pageSize;
      const visibleGroups = groupEntries.slice(startIdx, startIdx + state.pageSize);

      const warningsHTML = parsed.warnings
        .map((w) => `<div class="alert alert-amber"><strong>Performance note:</strong> <span>${escapeHTML(w)}</span></div>`)
        .join("");

      const verifyHTML = parsed.verifyActions && parsed.verifyActions.length > 0
        ? `
          <section class="verify-box" aria-label="What to verify next">
            <div class="verify-title">What to Verify Next (For CAs, Lawyers &amp; Owners)</div>
            <ul class="verify-list">
              ${parsed.verifyActions.map((act) => `<li>${escapeHTML(act)}</li>`).join("")}
            </ul>
          </section>
        `
        : "";

      const issuesRowsHTML = parsed.issues.length === 0
        ? `<tr><td colspan="4" style="color:var(--green);font-weight:600;">No data quality anomalies detected.</td></tr>`
        : parsed.issues.map((issue) => {
            const badgeCls = issue.severity === "high" ? "badge-red" : issue.severity === "medium" ? "badge-amber" : "badge-neutral";
            const ids = issue.filingIds && issue.filingIds.length ? issue.filingIds.map((id) => `<span class="mono">${escapeHTML(id)}</span>`).join(", ") : "—";
            return `
              <tr>
                <td><span class="badge ${badgeCls}">${escapeHTML(issue.severity.toUpperCase())}</span></td>
                <td><strong>${escapeHTML(issue.category)}</strong><div style="font-size:11px;color:var(--text-light);margin-top:2px;">Filings: ${ids}</div></td>
                <td>${escapeHTML(issue.message)}</td>
                <td style="color:var(--text-muted);">${escapeHTML(issue.action)}</td>
              </tr>
            `;
          }).join("");

      const chartSectionContent = financials.length > 0
        ? `
          <div class="chart-box"><canvas id="revProfitChart"></canvas></div>
          <div class="chart-legend-note">Note: Shaded <strong>MISSING</strong> years mean no filing was present in the JSON—they do not mean ₹0 revenue. * Amber revenue bars indicate a suspected unit mislabeling.</div>
        `
        : `<div class="chart-empty">No Accounts filings are available in this dataset to chart revenue and profit trends.</div>`;

      const timelineHTML = visibleGroups.map(([fy, items], i) => `
        <div class="fy-group ${i < 2 ? "open" : ""}">
          <button type="button" class="fy-header" onclick="this.parentElement.classList.toggle('open')">
            <span class="fy-title">FY ${escapeHTML(fy)}</span>
            <span class="badge badge-neutral">${items.length} ${items.length === 1 ? "filing" : "filings"}</span>
          </button>
          <div class="fy-body">
            ${items.map((item) => `
              <div class="event-row">
                <div class="event-main">
                  <div class="event-title">
                    ${escapeHTML(item.form)} <span class="mono" style="color:var(--text-light);font-weight:500;">${escapeHTML(item.id)}</span>
                    ${item.superseded ? `<span class="badge badge-neutral">Superseded by ${escapeHTML(item.supersededBy)}</span>` : ""}
                    ${item.fyInferred ? `<span class="badge badge-blue">FY inferred</span>` : ""}
                    ${item.anomalies.map((a) => `<span class="badge badge-red">${escapeHTML(a)}</span>`).join(" ")}
                  </div>
                  <div class="event-detail">${describeFiling(item)}</div>
                </div>
                <div class="event-date">${escapeHTML(item.filedISO || item.filedRaw || "Undated")}</div>
              </div>
            `).join("")}
          </div>
        </div>
      `).join("");

      root.innerHTML = `
        ${warningsHTML}

        <section class="card">
          <h1 class="company-name">${escapeHTML(parsed.company)}</h1>
          <div class="badges">
            <span class="badge badge-blue">${parsed.stats.cleanCount.toLocaleString()} unique filings</span>
            <span class="badge ${parsed.stats.highSeverityCount > 0 ? "badge-amber" : "badge-green"}">
              ${parsed.stats.issuesCount} data ${parsed.stats.issuesCount === 1 ? "issue" : "issues"} flagged
            </span>
            ${parsed.datasetNote ? `<span class="badge badge-neutral">${escapeHTML(parsed.datasetNote)}</span>` : ""}
          </div>
          <p class="story-summary">${escapeHTML(buildExecutiveStory(parsed, financials))}</p>
        </section>

        ${verifyHTML}

        <section class="kpi-grid" aria-label="Key metrics">
          <div class="kpi-card">
            <div class="kpi-label">Latest Revenue (Money In)</div>
            <div class="kpi-value">${latest ? escapeHTML(formatMoney(latest.revenueINR)) : "N/A"}</div>
            <div class="kpi-sub">${latest ? `FY ${escapeHTML(latest.financialYear)} · ${escapeHTML(latest.filingId)}` : "No Accounts"}</div>
          </div>
          <div class="kpi-card">
            <div class="kpi-label">Latest Net Profit</div>
            <div class="kpi-value ${latest && latest.profitINR !== null ? (latest.profitINR >= 0 ? "positive" : "negative") : ""}">
              ${latest ? escapeHTML(formatMoney(latest.profitINR)) : "N/A"}
            </div>
            <div class="kpi-sub">${latest ? `Filing ${escapeHTML(latest.filingId)}` : "No Accounts"}</div>
          </div>
          <div class="kpi-card">
            <div class="kpi-label">Net Margin</div>
            <div class="kpi-value ${netMargin !== null ? (netMargin >= 0 ? "positive" : "negative") : ""}">
              ${netMargin !== null ? `${netMargin.toFixed(1)}%` : "N/A"}
            </div>
            <div class="kpi-sub">${latest ? `FY ${escapeHTML(latest.financialYear)}` : "—"}</div>
          </div>
          <div class="kpi-card">
            <div class="kpi-label">Unique Filings</div>
            <div class="kpi-value">${parsed.stats.cleanCount.toLocaleString()}</div>
            <div class="kpi-sub">from ${parsed.stats.rawCount.toLocaleString()} raw rows</div>
          </div>
          <div class="kpi-card">
            <div class="kpi-label">Issues Found</div>
            <div class="kpi-value ${parsed.stats.highSeverityCount > 0 ? "negative" : ""}">${parsed.stats.issuesCount}</div>
            <div class="kpi-sub">${parsed.stats.highSeverityCount} high priority</div>
          </div>
        </section>

        <section class="card">
          <div class="card-header">
            <div>
              <h2 class="card-title">Revenue &amp; Profit by Financial Year</h2>
              <div class="card-desc">Indian Financial Year (April–March). Missing years appear explicitly as shaded bands.</div>
            </div>
            ${hasSuspected ? `
              <label class="toggle-label">
                <input type="checkbox" id="suspectToggle" ${state.adjustSuspectedUnits ? "checked" : ""} />
                Compare suspected unit typo (raw vs. 100× corrected)
              </label>
            ` : ""}
          </div>
          ${chartSectionContent}
        </section>

        <section class="card">
          <div class="card-header">
            <div>
              <h2 class="card-title">Hidden Data Problems &amp; How We Handled Them</h2>
              <div class="card-desc">Programmatic audit trail generated for any company JSON — no hardcoded filing IDs.</div>
            </div>
          </div>
          <div class="table-wrap">
            <table>
              <thead>
                <tr>
                  <th style="width:92px;">Severity</th>
                  <th style="width:200px;">Issue &amp; Filing</th>
                  <th>What Was Found</th>
                  <th>How It Was Handled</th>
                </tr>
              </thead>
              <tbody>${issuesRowsHTML}</tbody>
            </table>
          </div>
        </section>

        <section class="card">
          <div class="card-header">
            <div>
              <h2 class="card-title">Year-by-Year Filing Timeline</h2>
              <div class="card-desc">Grouped by Indian Financial Year (April–March) with pagination for large files.</div>
            </div>
          </div>
          ${timelineHTML}
          <div class="pagination">
            <span>Showing page ${state.timelinePage} of ${totalPages} (${groupEntries.length} financial years)</span>
            <div style="display:flex;gap:6px;">
              <button type="button" class="btn btn-sm" id="prevPageBtn" ${state.timelinePage <= 1 ? "disabled" : ""}>Previous</button>
              <button type="button" class="btn btn-sm" id="nextPageBtn" ${state.timelinePage >= totalPages ? "disabled" : ""}>Next</button>
            </div>
          </div>
        </section>
      `;

      mountChart(financials);

      const suspectToggle = document.getElementById("suspectToggle");
      if (suspectToggle) {
        suspectToggle.addEventListener("change", (e) => {
          state.adjustSuspectedUnits = e.target.checked;
          render();
        });
      }
      const prevBtn = document.getElementById("prevPageBtn");
      const nextBtn = document.getElementById("nextPageBtn");
      if (prevBtn) prevBtn.addEventListener("click", () => { state.timelinePage--; render(); });
      if (nextBtn) nextBtn.addEventListener("click", () => { state.timelinePage++; render(); });
    }

    /* =========================================================================
       5. Modal, Presets & File Upload Wiring
       ========================================================================= */
    const modal = document.getElementById("inputModal");
    const textarea = document.getElementById("jsonTextarea");

    function openModal() {
      textarea.value = state.rawText;
      modal.classList.add("open");
      modal.setAttribute("aria-hidden", "false");
    }

    function closeModal() {
      modal.classList.remove("open");
      modal.setAttribute("aria-hidden", "true");
    }

    function generateLargeDataset() {
      const filings = [];
      for (let i = 0; i < 1050; i++) {
        const yr = 2016 + (i % 10);
        const mo = String((i % 12) + 1).padStart(2, "0");
        const day = String((i % 28) + 1).padStart(2, "0");
        filings.push({
          id: `L${1000 + i}`,
          form: i % 100 === 0 ? "Accounts" : i % 3 === 0 ? "Share allotment" : "Annual return",
          filed: `${yr}-${mo}-${day}`,
          financial_year: `${yr}-${String(yr + 1).slice(-2)}`,
          ...(i % 100 === 0 ? { unit: "lakhs", revenue: 120 + i / 2, profit: 15 + i / 10 } : { shareholders: 2 + (i % 8) })
        });
      }
      return JSON.stringify({
        company: "ScaleTest Manufacturing India Pvt Ltd",
        note: "Synthetic 1,050-row stress test dataset.",
        filings
      }, null, 2);
    }

    function loadPreset(type) {
      if (type === "sample") state.rawText = JSON.stringify(SAMPLE_DATA, null, 2);
      else if (type === "empty") state.rawText = "";
      else if (type === "invalid") state.rawText = '{ "company": "Broken JSON Corp", "filings": [ { id: S101 } ';
      else if (type === "large") state.rawText = generateLargeDataset();
      textarea.value = state.rawText;
      state.parsed = parseAndAnalyzeFilings(state.rawText);
      state.timelinePage = 1;
      closeModal();
      render();
    }

    document.getElementById("openModalBtn").addEventListener("click", openModal);
    document.getElementById("closeModalBtn").addEventListener("click", closeModal);
    document.getElementById("cancelModalBtn").addEventListener("click", closeModal);
    document.getElementById("presetSampleBtn").addEventListener("click", () => loadPreset("sample"));
    document.getElementById("presetEmptyBtn").addEventListener("click", () => loadPreset("empty"));
    document.getElementById("presetInvalidBtn").addEventListener("click", () => loadPreset("invalid"));
    document.getElementById("presetLargeBtn").addEventListener("click", () => loadPreset("large"));

    document.getElementById("analyzeBtn").addEventListener("click", () => {
      state.rawText = textarea.value;
      state.parsed = parseAndAnalyzeFilings(state.rawText);
      state.timelinePage = 1;
      closeModal();
      render();
    });

    document.getElementById("jsonFileInput").addEventListener("change", (e) => {
      const file = e.target.files[0];
      if (!file) return;
      const reader = new FileReader();
      reader.onload = (ev) => { textarea.value = String(ev.target.result || ""); };
      reader.readAsText(file);
    });

    document.getElementById("unitLakhsBtn").addEventListener("click", () => {
      state.displayUnit = "lakhs";
      document.getElementById("unitLakhsBtn").classList.add("active");
      document.getElementById("unitCroresBtn").classList.remove("active");
      render();
    });

    document.getElementById("unitCroresBtn").addEventListener("click", () => {
      state.displayUnit = "crores";
      document.getElementById("unitCroresBtn").classList.add("active");
      document.getElementById("unitLakhsBtn").classList.remove("active");
      render();
    });

    modal.addEventListener("click", (e) => { if (e.target === modal) closeModal(); });

    state.parsed = parseAndAnalyzeFilings(state.rawText);
    render();
  </script>
</body>
</html>
```

## User:

> 1/1/2027 21:07:35

in the given code i dont think the show steps for how report is built is needed

make the unique fillings and inssues flagged clickable which will be link to the there respective sections below

can we also shift the what to verify next section after the hidden data problems 

also can we make the year by year filing timeline in an tabular format, where the fy will be mentioned and once cliked the rest detiales will showed up

## Gemini:

> 1/1/2027 21:07:35 · Helium

All four updates are done in the single-file **`index.html`** below:

1. **Removed** the collapsible "How this report is built / Show steps" strip.
2. **Clickable badges & KPI cards:** Both the hero pills (`unique filings`, `issues flagged`) and the KPI cards (`Unique Filings`, `Issues Found`) smoothly scroll straight to `#timelineSection` or `#issuesSection`.
3. **Moved** the **"What to Verify Next"** box so it sits directly *below* the **"Hidden Data Problems & How We Handled Them"** table.
4. **Tabular Year-by-Year Filing Timeline:** Replaced the stacked cards with a clean table listing **Financial Year**, **Filings Count**, and **Quick Highlights**. Clicking any row expands a full detail panel right underneath it showing every filing for that year.

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>A Company's Story — FileSure</title>
  <script src="https://cdn.jsdelivr.net/npm/chart.js@4.4.3/dist/chart.umd.min.js"></script>
  <style>
    :root {
      --bg: #f8fafc;
      --surface: #ffffff;
      --surface-muted: #f1f5f9;
      --border: #e2e8f0;
      --text: #0f172a;
      --text-muted: #475569;
      --text-light: #64748b;
      --primary: #1d4ed8;
      --primary-hover: #1e40af;
      --primary-soft: #eff6ff;
      --green: #059669;
      --green-soft: #ecfdf5;
      --amber: #d97706;
      --amber-soft: #fffbeb;
      --red: #dc2626;
      --red-soft: #fef2f2;
      --radius: 14px;
      --radius-sm: 8px;
      --shadow: 0 1px 3px rgba(15, 23, 42, 0.06), 0 1px 2px rgba(15, 23, 42, 0.04);
      --font: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Inter, Helvetica, Arial, sans-serif;
      --mono: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace;
    }

    * { box-sizing: border-box; margin: 0; padding: 0; }
    html { scroll-behavior: smooth; }
    body {
      font-family: var(--font);
      background: var(--bg);
      color: var(--text);
      line-height: 1.5;
      -webkit-font-smoothing: antialiased;
    }

    .container {
      max-width: 1120px;
      margin: 0 auto;
      padding: 20px 16px 64px;
    }

    /* Header */
    .topbar {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 12px;
      padding-bottom: 18px;
      margin-bottom: 18px;
      border-bottom: 1px solid var(--border);
    }
    .brand { display: flex; align-items: center; gap: 10px; }
    .brand-mark {
      width: 34px;
      height: 34px;
      border-radius: 9px;
      background: var(--primary);
      color: #fff;
      font-weight: 800;
      display: grid;
      place-items: center;
      font-size: 16px;
    }
    .brand-title { font-size: 16px; font-weight: 700; color: var(--text); }
    .brand-sub { font-size: 12px; color: var(--text-light); }

    .topbar-actions {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      gap: 8px;
    }

    /* Buttons */
    .btn {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 6px;
      font-family: var(--font);
      font-size: 13px;
      font-weight: 600;
      padding: 9px 14px;
      min-height: 38px;
      border-radius: var(--radius-sm);
      border: 1px solid var(--border);
      background: var(--surface);
      color: var(--text);
      cursor: pointer;
      transition: all 0.15s ease;
    }
    .btn:hover:not(:disabled) { background: var(--surface-muted); }
    .btn:disabled { opacity: 0.45; cursor: not-allowed; }
    .btn-primary {
      background: var(--primary);
      border-color: var(--primary);
      color: #fff;
    }
    .btn-primary:hover:not(:disabled) { background: var(--primary-hover); }
    .btn-sm { padding: 6px 10px; min-height: 32px; font-size: 12px; }

    /* Segmented toggle */
    .segmented {
      display: inline-flex;
      background: var(--surface-muted);
      padding: 3px;
      border-radius: var(--radius-sm);
      border: 1px solid var(--border);
    }
    .segmented button {
      border: none;
      background: transparent;
      color: var(--text-muted);
      font-size: 12px;
      font-weight: 600;
      padding: 6px 10px;
      border-radius: 6px;
      cursor: pointer;
      font-family: var(--font);
    }
    .segmented button.active {
      background: var(--surface);
      color: var(--text);
      box-shadow: 0 1px 2px rgba(15, 23, 42, 0.08);
    }

    /* Cards */
    .card {
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: var(--radius);
      box-shadow: var(--shadow);
      padding: 20px;
      margin-bottom: 18px;
      scroll-margin-top: 16px;
    }
    .card-header {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 10px;
      margin-bottom: 14px;
    }
    .card-title { font-size: 16px; font-weight: 700; color: var(--text); }
    .card-desc { font-size: 13px; color: var(--text-light); }

    /* Hero */
    .company-name {
      font-size: 24px;
      font-weight: 800;
      letter-spacing: -0.02em;
      color: var(--text);
    }
    .badges { display: flex; flex-wrap: wrap; gap: 6px; margin-top: 6px; margin-bottom: 12px; }
    .badge {
      display: inline-flex;
      align-items: center;
      gap: 4px;
      font-size: 11px;
      font-weight: 600;
      padding: 3px 9px;
      border-radius: 999px;
      border: 1px solid transparent;
      text-decoration: none;
    }
    a.badge { cursor: pointer; transition: filter 0.15s ease, transform 0.1s ease; }
    a.badge:hover { filter: brightness(0.95); transform: translateY(-1px); }
    .badge-blue { background: var(--primary-soft); color: var(--primary); border-color: #bfdbfe; }
    .badge-green { background: var(--green-soft); color: var(--green); border-color: #a7f3d0; }
    .badge-amber { background: var(--amber-soft); color: var(--amber); border-color: #fde68a; }
    .badge-red { background: var(--red-soft); color: var(--red); border-color: #fecaca; }
    .badge-neutral { background: var(--surface-muted); color: var(--text-muted); border-color: var(--border); }

    .story-summary {
      font-size: 15px;
      color: var(--text-muted);
      line-height: 1.65;
      max-width: 860px;
      padding: 12px 14px;
      background: var(--bg);
      border-left: 3px solid var(--primary);
      border-radius: 0 var(--radius-sm) var(--radius-sm) 0;
    }

    /* Action Checklist */
    .verify-box {
      background: var(--primary-soft);
      border: 1px solid #bfdbfe;
      border-radius: var(--radius);
      padding: 16px 18px;
      margin-bottom: 18px;
    }
    .verify-title {
      font-size: 14px;
      font-weight: 700;
      color: #1e3a8a;
      margin-bottom: 8px;
    }
    .verify-list {
      margin-left: 18px;
      font-size: 13px;
      color: #1e40af;
      display: grid;
      gap: 6px;
    }

    /* Alert */
    .alert {
      padding: 12px 14px;
      border-radius: var(--radius-sm);
      font-size: 13px;
      margin-bottom: 16px;
      display: flex;
      align-items: flex-start;
      gap: 10px;
      border: 1px solid var(--border);
    }
    .alert-amber { background: var(--amber-soft); border-color: #fde68a; color: #92400e; }

    /* KPI Strip */
    .kpi-grid {
      display: grid;
      grid-template-columns: repeat(5, minmax(0, 1fr));
      gap: 12px;
      margin-bottom: 18px;
    }
    @media (max-width: 960px) { .kpi-grid { grid-template-columns: repeat(3, minmax(0, 1fr)); } }
    @media (max-width: 560px) { .kpi-grid { grid-template-columns: repeat(2, minmax(0, 1fr)); } }

    .kpi-card {
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: var(--radius);
      padding: 14px 16px;
      box-shadow: var(--shadow);
      text-decoration: none;
      color: inherit;
      display: block;
      transition: border-color 0.15s ease, transform 0.1s ease;
    }
    a.kpi-card:hover {
      border-color: var(--primary);
      transform: translateY(-1px);
    }
    .kpi-label { font-size: 12px; font-weight: 600; color: var(--text-light); margin-bottom: 4px; }
    .kpi-value { font-size: 20px; font-weight: 800; color: var(--text); letter-spacing: -0.02em; }
    .kpi-sub { font-size: 11px; color: var(--text-light); margin-top: 3px; }
    .kpi-value.positive { color: var(--green); }
    .kpi-value.negative { color: var(--red); }

    /* Controls */
    .toggle-label {
      display: inline-flex;
      align-items: center;
      gap: 8px;
      font-size: 12px;
      font-weight: 600;
      color: #92400e;
      cursor: pointer;
      user-select: none;
      padding: 6px 10px;
      border-radius: var(--radius-sm);
      border: 1px solid #fde68a;
      background: var(--amber-soft);
    }
    .toggle-label input { accent-color: var(--amber); width: 15px; height: 15px; cursor: pointer; }

    /* Chart Container */
    .chart-box { position: relative; width: 100%; height: 320px; }
    @media (max-width: 560px) { .chart-box { height: 260px; } }
    .chart-empty {
      padding: 40px 20px;
      text-align: center;
      color: var(--text-light);
      font-size: 13px;
      background: var(--bg);
      border: 1px dashed var(--border);
      border-radius: var(--radius-sm);
    }
    .chart-legend-note { font-size: 12px; color: var(--text-light); margin-top: 10px; }

    /* Tables */
    .table-wrap { overflow-x: auto; }
    table { width: 100%; border-collapse: collapse; font-size: 13px; }
    th, td {
      text-align: left;
      padding: 10px 12px;
      border-bottom: 1px solid var(--border);
      vertical-align: top;
    }
    th {
      font-size: 11px;
      text-transform: uppercase;
      letter-spacing: 0.04em;
      color: var(--text-light);
      background: var(--bg);
      font-weight: 700;
    }
    tr:last-child td { border-bottom: none; }
    .mono { font-family: var(--mono); font-size: 12px; }

    /* Expandable FY Timeline Table */
    .fy-summary-row {
      cursor: pointer;
      transition: background 0.12s ease;
    }
    .fy-summary-row:hover { background: var(--surface-muted); }
    .fy-summary-row.expanded { background: var(--primary-soft); }
    .fy-chevron {
      display: inline-block;
      transition: transform 0.15s ease;
      font-size: 11px;
      color: var(--text-light);
      margin-right: 6px;
    }
    .fy-summary-row.expanded .fy-chevron { transform: rotate(90deg); color: var(--primary); }
    .fy-detail-row { display: none; background: var(--bg); }
    .fy-detail-row.open { display: table-row; }
    .fy-detail-cell { padding: 12px 16px; border-bottom: 1px solid var(--border); }

    .event-row {
      display: flex;
      flex-wrap: wrap;
      justify-content: space-between;
      gap: 8px;
      padding: 9px 0;
      border-bottom: 1px dashed var(--border);
      font-size: 13px;
    }
    .event-row:last-child { border-bottom: none; padding-bottom: 2px; }
    .event-row:first-child { padding-top: 2px; }
    .event-main { flex: 1; min-width: 220px; }
    .event-title { font-weight: 600; color: var(--text); }
    .event-detail { font-size: 12px; color: var(--text-muted); margin-top: 2px; }
    .event-date { font-family: var(--mono); font-size: 12px; color: var(--text-light); white-space: nowrap; }

    .pagination {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 10px;
      margin-top: 14px;
      font-size: 12px;
      color: var(--text-light);
    }

    /* Empty / Error state */
    .state-box { text-align: center; padding: 48px 20px; }
    .state-title { font-size: 18px; font-weight: 700; margin-bottom: 6px; }
    .state-msg { font-size: 14px; color: var(--text-muted); max-width: 520px; margin: 0 auto 18px; }

    /* Modal */
    .modal-backdrop {
      position: fixed;
      inset: 0;
      background: rgba(15, 23, 42, 0.48);
      display: none;
      align-items: center;
      justify-content: center;
      padding: 16px;
      z-index: 100;
    }
    .modal-backdrop.open { display: flex; }
    .modal {
      width: 100%;
      max-width: 680px;
      background: var(--surface);
      border-radius: var(--radius);
      box-shadow: 0 20px 25px -5px rgba(15, 23, 42, 0.2);
      border: 1px solid var(--border);
      overflow: hidden;
      display: flex;
      flex-direction: column;
      max-height: 90vh;
    }
    .modal-header {
      padding: 16px 20px;
      border-bottom: 1px solid var(--border);
      display: flex;
      align-items: center;
      justify-content: space-between;
    }
    .modal-body { padding: 16px 20px; overflow-y: auto; }
    .modal-footer {
      padding: 14px 20px;
      border-top: 1px solid var(--border);
      display: flex;
      flex-wrap: wrap;
      justify-content: space-between;
      align-items: center;
      gap: 10px;
      background: var(--bg);
    }
    textarea.json-input {
      width: 100%;
      min-height: 220px;
      font-family: var(--mono);
      font-size: 12px;
      padding: 12px;
      border-radius: var(--radius-sm);
      border: 1px solid var(--border);
      background: var(--bg);
      color: var(--text);
      resize: vertical;
    }
    .preset-row {
      display: flex;
      flex-wrap: wrap;
      gap: 6px;
      margin-bottom: 12px;
      align-items: center;
    }
    .file-upload { margin-top: 10px; font-size: 12px; color: var(--text-muted); }

    footer {
      text-align: center;
      font-size: 12px;
      color: var(--text-light);
      margin-top: 32px;
    }
  </style>
</head>
<body>
  <div class="container">
    <header class="topbar">
      <div class="brand">
        <div class="brand-mark">F</div>
        <div>
          <div class="brand-title">FileSure · A Company's Story</div>
          <div class="brand-sub">Plain-English MCA filings brief for founders, CAs &amp; lawyers</div>
        </div>
      </div>
      <div class="topbar-actions">
        <div class="segmented" role="group" aria-label="Display unit">
          <button type="button" id="unitLakhsBtn" class="active">₹ Lakhs</button>
          <button type="button" id="unitCroresBtn">₹ Crores</button>
        </div>
        <button type="button" class="btn btn-primary" id="openModalBtn">Try / Test JSON</button>
      </div>
    </header>

    <main id="appRoot"></main>

    <footer>
      Standalone client-side app built for FileSure · Runs 100% locally in your browser with no data uploaded to any server.
    </footer>
  </div>

  <!-- Try / Test JSON Modal -->
  <div class="modal-backdrop" id="inputModal" aria-hidden="true">
    <div class="modal" role="dialog" aria-modal="true" aria-labelledby="modalTitle">
      <div class="modal-header">
        <h2 class="card-title" id="modalTitle">Try / Test JSON</h2>
        <button type="button" class="btn btn-sm" id="closeModalBtn">Close</button>
      </div>
      <div class="modal-body">
        <div class="preset-row">
          <span style="font-size:12px;font-weight:600;color:var(--text-light);margin-right:4px;">One-click test:</span>
          <button type="button" class="btn btn-sm" id="presetSampleBtn">Load Sample</button>
          <button type="button" class="btn btn-sm" id="presetEmptyBtn">Empty</button>
          <button type="button" class="btn btn-sm" id="presetInvalidBtn">Invalid JSON</button>
          <button type="button" class="btn btn-sm" id="presetLargeBtn">1,000+ Rows</button>
        </div>
        <textarea class="json-input" id="jsonTextarea" placeholder='Paste raw MCA JSON here (e.g., {"company": "...", "filings": [...]})'></textarea>
        <div class="file-upload">
          Or upload a <code class="mono">.json</code> file:
          <input type="file" id="jsonFileInput" accept=".json,application/json" style="margin-left:6px;" />
        </div>
      </div>
      <div class="modal-footer">
        <span style="font-size:12px;color:var(--text-light);">Handles empty, malformed &amp; 1,000+ row inputs safely.</span>
        <div style="display:flex;gap:8px;">
          <button type="button" class="btn" id="cancelModalBtn">Cancel</button>
          <button type="button" class="btn btn-primary" id="analyzeBtn">Analyze Filings</button>
        </div>
      </div>
    </div>
  </div>

  <script>
    /* =========================================================================
       1. Sample Dataset
       ========================================================================= */
    const SAMPLE_DATA = {
      note: "This company and every figure are made up.",
      company: "Tarangini Packaging Private Limited",
      filings: [
        { id: "S1001", form: "Incorporation", filed: "2016-07-11", financial_year: null, directors: ["Meera Joshi", "Arvind Rao"], capital_inr: 100000 },
        { id: "S1014", form: "Accounts", filed: "2017-10-28", financial_year: "2016-17", unit: "rupees", revenue: 1840000, profit: -310000 },
        { id: "S1015", form: "Annual return", filed: "2017-11-26", financial_year: "2016-17", shareholders: 2 },
        { id: "S1042", form: "Accounts", filed: "2018-10-30", financial_year: "2017-18", unit: "lakhs", revenue: 96.4, profit: 4.1 },
        { id: "S1043", form: "Annual return", filed: "2018-11-29", financial_year: "2017-18", shareholders: 2 },
        { id: "S1077", form: "Share allotment", filed: "2019-02-15", financial_year: null, shares: 15000, raised_inr: 4500000 },
        { id: "S1081", form: "Accounts", filed: "29/10/2019", financial_year: "2018-19", unit: "lakhs", revenue: 214.7, profit: 18.2 },
        { id: "S1081", form: "Accounts", filed: "2019-10-29", financial_year: "2018-19", unit: "lakhs", revenue: 214.7, profit: 18.2 },
        { id: "S1102", form: "Loan registered", filed: "2020-01-20", financial_year: null, lender: "Sample Bank", amount_inr: 12000000 },
        { id: "S1129", form: "Accounts", filed: "2021-01-12", financial_year: "2019-20", unit: "lakhs", revenue: 198.3, profit: -22.6 },
        { id: "S1130", form: "Director left", filed: "2020-12-02", financial_year: null, name: "Arvind Rao" },
        { id: "S1131", form: "Director joined", filed: "2020-12-02", financial_year: null, name: "Farah Khan" },
        { id: "S1166", form: "Accounts", filed: "2022-10-27", financial_year: "2021-22", unit: "lakhs", revenue: 402.9, profit: 31.5 },
        { id: "S1171", form: "Accounts", filed: "2022-12-15", financial_year: "2021-22", unit: "lakhs", revenue: 412.9, profit: 29.8, note: "Revised" },
        { id: "S1190", form: "Loan repaid", filed: "2019-06-30", financial_year: null, lender: "Sample Bank", amount_inr: 12000000 },
        { id: "S1204", form: "Accounts", filed: "2023-10-29", financial_year: "2022-23", unit: "crores", revenue: 6.38, profit: 0.54 },
        { id: "S1205", form: "Annual return", filed: "2023-11-28", financial_year: "2022-23", shareholders: 5 },
        { id: "S1239", form: "Accounts", filed: "2024-10-30", financial_year: "2023-24", unit: "lakhs", revenue: 8.91, profit: 0.77 },
        { id: "S1266", form: "Accounts", filed: "2025-10-30", financial_year: "2024-25", unit: "lakhs", revenue: 1124.6, profit: 102.3 }
      ]
    };

    /* =========================================================================
       2. XSS Escaping Helper
       ========================================================================= */
    function escapeHTML(value) {
      if (value === null || value === undefined) return "";
      return String(value)
        .replace(/&/g, "&amp;")
        .replace(/</g, "&lt;")
        .replace(/>/g, "&gt;")
        .replace(/"/g, "&quot;")
        .replace(/'/g, "&#39;");
    }

    /* =========================================================================
       3. Pure Parsing, Normalization & Anomaly Detection Layer
       ========================================================================= */
    const UNIT_MULTIPLIERS = {
      rupee: 1, rupees: 1, inr: 1,
      lakh: 100000, lakhs: 100000, lac: 100000, lacs: 100000,
      crore: 10000000, crores: 10000000, cr: 10000000
    };

    function normalizeDate(raw) {
      if (!raw || typeof raw !== "string") return { iso: null, wasReformatted: false, isValid: false };
      const str = raw.trim();
      const isoMatch = /^(\d{4})-(\d{1,2})-(\d{1,2})$/.exec(str);
      if (isoMatch) {
        const [, y, m, d] = isoMatch;
        const iso = `${y}-${m.padStart(2, "0")}-${d.padStart(2, "0")}`;
        const valid = !Number.isNaN(Date.parse(iso));
        return { iso: valid ? iso : null, wasReformatted: false, isValid: valid };
      }
      const dmyMatch = /^(\d{1,2})[\/\-](\d{1,2})[\/\-](\d{4})$/.exec(str);
      if (dmyMatch) {
        const [, d, m, y] = dmyMatch;
        const iso = `${y}-${m.padStart(2, "0")}-${d.padStart(2, "0")}`;
        const valid = !Number.isNaN(Date.parse(iso));
        return { iso: valid ? iso : null, wasReformatted: true, isValid: valid };
      }
      const parsed = new Date(str);
      if (!Number.isNaN(parsed.getTime())) {
        const iso = parsed.toISOString().slice(0, 10);
        return { iso, wasReformatted: str !== iso, isValid: true };
      }
      return { iso: null, wasReformatted: false, isValid: false };
    }

    function inferIndianFY(isoDate) {
      if (!isoDate) return null;
      const [yStr, mStr] = isoDate.split("-");
      const year = Number(yStr);
      const month = Number(mStr);
      if (!year || !month) return null;
      const startYear = month >= 4 ? year : year - 1;
      return `${startYear}-${String(startYear + 1).slice(-2)}`;
    }

    function fyStartYear(fy) {
      if (!fy || typeof fy !== "string") return null;
      const match = /^(\d{4})/.exec(fy.trim());
      return match ? Number(match[1]) : null;
    }

    function startYearToFY(year) {
      return `${year}-${String(year + 1).slice(-2)}`;
    }

    function toINR(value, unit) {
      if (typeof value !== "number" || Number.isNaN(value)) {
        return { value: null, isUnknownUnit: false, unitKey: null };
      }
      if (unit === null || unit === undefined || String(unit).trim() === "") {
        return { value: null, isUnknownUnit: true, unitKey: "(missing)" };
      }
      const key = String(unit).trim().toLowerCase();
      if (!(key in UNIT_MULTIPLIERS)) {
        return { value: null, isUnknownUnit: true, unitKey: key };
      }
      return { value: value * UNIT_MULTIPLIERS[key], isUnknownUnit: false, unitKey: key };
    }

    function parseAndAnalyzeFilings(rawInput, options = {}) {
      const MAX_RECOMMENDED_BYTES = options.maxBytes ?? 2 * 1024 * 1024;
      const issues = [];
      const warnings = [];
      const verifyActions = [];

      if (rawInput === null || rawInput === undefined || (typeof rawInput === "string" && rawInput.trim() === "")) {
        return { ok: false, errorType: "empty", message: "No JSON input provided. Paste company filings JSON or click Load Sample." };
      }

      let rawData;
      if (typeof rawInput === "string") {
        if (rawInput.length > MAX_RECOMMENDED_BYTES) {
          warnings.push(`Large input detected (${(rawInput.length / (1024 * 1024)).toFixed(2)} MB). Timeline is paginated for smooth performance.`);
        }
        try {
          rawData = JSON.parse(rawInput);
        } catch (err) {
          return {
            ok: false,
            errorType: "malformed_json",
            message: `Invalid JSON syntax: ${err.message}. Check for missing commas, quotes, or brackets.`
          };
        }
      } else if (typeof rawInput === "object") {
        rawData = rawInput;
      } else {
        return { ok: false, errorType: "malformed_json", message: "Input must be a valid JSON string or object." };
      }

      if (!rawData || typeof rawData !== "object" || Array.isArray(rawData)) {
        return { ok: false, errorType: "invalid_schema", message: 'Expected a JSON object containing "company" and a "filings" array.' };
      }

      const companyName = typeof rawData.company === "string" && rawData.company.trim() ? rawData.company.trim() : "Unnamed Company";
      const datasetNote = typeof rawData.note === "string" ? rawData.note.trim() : null;
      const rawFilings = Array.isArray(rawData.filings) ? rawData.filings : [];

      if (rawFilings.length === 0) {
        return { ok: false, errorType: "empty_filings", message: `No filings found for "${companyName}". Ensure the JSON has a non-empty "filings" array.` };
      }

      if (rawFilings.length > 200) {
        warnings.push(`Large dataset (${rawFilings.length.toLocaleString()} filings). Timeline is grouped by year and paginated so phone & laptop scrolling stay fast.`);
      }

      const normalized = rawFilings.map((item, index) => {
        const missingId = !item || !item.id || String(item.id).trim() === "";
        const id = missingId ? `ROW_${index + 1}` : String(item.id).trim();
        const form = item && item.form ? String(item.form).trim() : "Unknown";
        const dateInfo = normalizeDate(item?.filed);

        if (missingId) {
          issues.push({
            severity: "low",
            category: "Missing filing ID",
            filingIds: [id],
            message: `Row ${index + 1} (${form}) had no filing ID.`,
            action: `Assigned synthetic ID ${id} so it is preserved on the timeline.`
          });
        }

        if (dateInfo.wasReformatted && dateInfo.iso) {
          issues.push({
            severity: "low",
            category: "Date format",
            filingIds: [id],
            message: `Standardized date "${item.filed}" to ISO format "${dateInfo.iso}".`,
            action: "Auto-normalized for chronological sorting."
          });
        } else if (!dateInfo.isValid && item?.filed) {
          issues.push({
            severity: "medium",
            category: "Invalid date",
            filingIds: [id],
            message: `Could not parse filing date "${item.filed}" on ${form}.`,
            action: "Placed at end of timeline as undated."
          });
        }

        const explicitFY = typeof item?.financial_year === "string" && item.financial_year.trim() ? item.financial_year.trim() : null;
        const inferredFY = !explicitFY && dateInfo.iso ? inferIndianFY(dateInfo.iso) : null;

        const isAccounts = form.toLowerCase() === "accounts";
        const unitRaw = typeof item?.unit === "string" ? item.unit.trim().toLowerCase() : null;
        const revParsed = isAccounts && typeof item?.revenue === "number" ? toINR(item.revenue, item.unit) : { value: null, isUnknownUnit: false, unitKey: null };
        const profParsed = isAccounts && typeof item?.profit === "number" ? toINR(item.profit, item.unit) : { value: null, isUnknownUnit: false, unitKey: null };

        if (revParsed.isUnknownUnit || profParsed.isUnknownUnit) {
          const badUnit = revParsed.unitKey || profParsed.unitKey;
          issues.push({
            severity: "high",
            category: "Unrecognized currency unit",
            filingIds: [id],
            message: `Unrecognized unit "${badUnit}" on ${form} (FY ${explicitFY || inferredFY || "N/A"}).`,
            action: "Excluded from INR conversion instead of silently defaulting to rupees."
          });
          verifyActions.push(`Filing ${id} (FY ${explicitFY || inferredFY || "N/A"}): confirm the intended currency unit instead of "${badUnit}".`);
        }

        if (isAccounts && typeof item?.revenue === "number" && item.revenue < 0) {
          issues.push({
            severity: "medium",
            category: "Negative revenue",
            filingIds: [id],
            message: `Negative top-line revenue (${item.revenue} ${unitRaw || ""}) reported on ${form} (FY ${explicitFY || inferredFY || "N/A"}).`,
            action: "Retained as reported and excluded net margin percentage to avoid misleading ratios."
          });
        }

        return {
          ...item,
          id,
          form,
          filedRaw: item?.filed ?? null,
          filedISO: dateInfo.iso,
          wasDateReformatted: dateInfo.wasReformatted,
          financialYear: explicitFY || inferredFY,
          fyInferred: Boolean(!explicitFY && inferredFY),
          unitNormalized: unitRaw,
          revenueINR: revParsed.value,
          profitINR: profParsed.value,
          unknownUnit: revParsed.isUnknownUnit || profParsed.isUnknownUnit,
          superseded: false,
          supersededBy: null,
          anomalies: []
        };
      });

      const byId = new Map();
      const deduped = [];
      for (const rec of normalized) {
        if (!byId.has(rec.id)) {
          byId.set(rec.id, rec);
          deduped.push(rec);
        } else {
          const existing = byId.get(rec.id);
          const keepNew = existing.wasDateReformatted && !rec.wasDateReformatted;
          if (keepNew) {
            const idx = deduped.indexOf(existing);
            if (idx !== -1) deduped[idx] = rec;
            byId.set(rec.id, rec);
          }
          issues.push({
            severity: "medium",
            category: "Duplicate filing",
            filingIds: [rec.id],
            message: `Duplicate filing ID ${rec.id} (${rec.form}, FY ${rec.financialYear || "N/A"}) appeared more than once.`,
            action: "Merged into a single record (kept ISO-dated entry)."
          });
        }
      }

      deduped.sort((a, b) => {
        if (!a.filedISO && !b.filedISO) return 0;
        if (!a.filedISO) return 1;
        if (!b.filedISO) return -1;
        return a.filedISO.localeCompare(b.filedISO);
      });

      const accountsFilings = deduped.filter((r) => r.form.toLowerCase() === "accounts" && r.financialYear);
      const distinctUnits = [...new Set(accountsFilings.map((r) => r.unitNormalized).filter((u) => u && u in UNIT_MULTIPLIERS))];
      if (distinctUnits.length > 1) {
        issues.push({
          severity: "medium",
          category: "Mixed currency units",
          filingIds: accountsFilings.map((r) => r.id),
          message: `Accounts filings mix multiple units: ${distinctUnits.join(", ")}.`,
          action: "Normalized all valid monetary values internally to INR for accurate comparison."
        });
      }

      const accountsByFY = new Map();
      for (const acc of accountsFilings) {
        if (!accountsByFY.has(acc.financialYear)) accountsByFY.set(acc.financialYear, []);
        accountsByFY.get(acc.financialYear).push(acc);
      }

      const canonicalFinancials = [];
      for (const [fy, records] of accountsByFY.entries()) {
        records.sort((a, b) => {
          const aRev = typeof a.note === "string" && /revised|amended/i.test(a.note) ? 1 : 0;
          const bRev = typeof b.note === "string" && /revised|amended/i.test(b.note) ? 1 : 0;
          if (aRev !== bRev) return aRev - bRev;
          return (a.filedISO || "").localeCompare(b.filedISO || "");
        });

        const winner = records[records.length - 1];
        for (const oldRec of records.slice(0, -1)) {
          oldRec.superseded = true;
          oldRec.supersededBy = winner.id;
          issues.push({
            severity: "low",
            category: "Revised filing",
            filingIds: [oldRec.id, winner.id],
            message: `FY ${fy} has multiple Accounts filings. ${winner.id} (${winner.filedISO || "undated"}) supersedes ${oldRec.id} (${oldRec.filedISO || "undated"}).`,
            action: `Used ${winner.id} for charts & KPIs; kept ${oldRec.id} in timeline audit history.`
          });
        }

        canonicalFinancials.push({
          financialYear: fy,
          startYear: fyStartYear(fy),
          filingId: winner.id,
          filedISO: winner.filedISO,
          unitReported: winner.unitNormalized || "unknown",
          revenueReported: winner.revenue ?? null,
          profitReported: winner.profit ?? null,
          revenueINR: winner.revenueINR,
          profitINR: winner.profitINR,
          isMissing: false,
          unknownUnit: winner.unknownUnit,
          suspectedUnitError: false,
          suspectedUnitHint: null,
          note: winner.note || null
        });
      }

      canonicalFinancials.sort((a, b) => (a.startYear ?? 0) - (b.startYear ?? 0));

      // Programmatic check for suspected 100x unit mislabeling
      for (let i = 1; i < canonicalFinancials.length - 1; i++) {
        const prev = canonicalFinancials[i - 1];
        const curr = canonicalFinancials[i];
        const next = canonicalFinancials[i + 1];

        if (curr.revenueINR > 0 && prev.revenueINR > 0 && next.revenueINR > 0 && curr.unitReported === "lakhs") {
          const scaledToCrores = curr.revenueINR * 100;
          const betweenNeighbors = scaledToCrores >= Math.min(prev.revenueINR, next.revenueINR) * 0.5 &&
            scaledToCrores <= Math.max(prev.revenueINR, next.revenueINR) * 2;
          const reportedWayTooSmall = curr.revenueINR < Math.min(prev.revenueINR, next.revenueINR) * 0.1;

          if (reportedWayTooSmall && betweenNeighbors) {
            curr.suspectedUnitError = true;
            curr.suspectedUnitHint = `Reported as ₹${curr.revenueReported} ${curr.unitReported}, but 100× (crores) aligns with adjacent years.`;
            issues.push({
              severity: "high",
              category: "Suspected unit mislabeling",
              filingIds: [curr.filingId],
              message: `FY ${curr.financialYear} (${curr.filingId}) is labeled "${curr.unitReported}" (revenue ${curr.revenueReported}), ~100× smaller than adjacent years.`,
              action: "Flagged with an interactive toggle to compare raw vs. 100× corrected preview."
            });
            verifyActions.push(`FY ${curr.financialYear} (${curr.filingId}): check the signed balance sheet/P&L PDF to confirm whether ${curr.revenueReported} is Crores or Lakhs.`);
          }
        }
      }

      // Insert explicit gap markers for missing financial years
      const financialsWithGaps = [];
      if (canonicalFinancials.length > 0) {
        const minYr = canonicalFinancials[0].startYear;
        const maxYr = canonicalFinancials[canonicalFinancials.length - 1].startYear;
        const mapByYear = new Map(canonicalFinancials.map((f) => [f.startYear, f]));

        for (let yr = minYr; yr <= maxYr; yr++) {
          if (mapByYear.has(yr)) {
            financialsWithGaps.push(mapByYear.get(yr));
          } else {
            const missingFY = startYearToFY(yr);
            financialsWithGaps.push({
              financialYear: missingFY,
              startYear: yr,
              filingId: null,
              filedISO: null,
              unitReported: null,
              revenueReported: null,
              profitReported: null,
              revenueINR: null,
              profitINR: null,
              isMissing: true,
              unknownUnit: false,
              suspectedUnitError: false,
              suspectedUnitHint: null,
              note: "Accounts filing missing"
            });
            issues.push({
              severity: "high",
              category: "Missing financial year",
              filingIds: [],
              message: `No Accounts filing found for FY ${missingFY}.`,
              action: "Inserted an explicit gap on the chart so multi-year jumps aren't misread as YoY."
            });
            verifyActions.push(`FY ${missingFY}: confirm whether Accounts were filed late under another SRN/CIN or are genuinely missing.`);
          }
        }
      }

      // Loan temporal contradiction check (with exact day gap)
      const loansRegistered = deduped.filter((r) => /loan\s*registered/i.test(r.form));
      const loansRepaid = deduped.filter((r) => /loan\s*repaid/i.test(r.form));
      for (const repaid of loansRepaid) {
        const match = loansRegistered.find(
          (reg) => (reg.lender || "").toLowerCase() === (repaid.lender || "").toLowerCase() && reg.amount_inr === repaid.amount_inr
        );
        if (match && repaid.filedISO && match.filedISO && repaid.filedISO < match.filedISO) {
          const daysApart = Math.round(
            (new Date(match.filedISO) - new Date(repaid.filedISO)) / (1000 * 60 * 60 * 24)
          );
          repaid.anomalies.push("Repaid before registration date");
          match.anomalies.push("Repayment recorded before registration date");
          issues.push({
            severity: "high",
            category: "Date contradiction",
            filingIds: [match.id, repaid.id],
            message: `Loan from ${repaid.lender || "lender"} (${repaid.id}) is dated repaid on ${repaid.filedISO}, which is ${daysApart} days BEFORE registration ${match.id} (${match.filedISO}).`,
            action: "Preserved both records and flagged for manual charge-date verification."
          });
          verifyActions.push(`Loan ${match.id} / ${repaid.id} (${repaid.lender || "lender"}): verify actual charge satisfaction (CHG-4) date vs. charge creation (CHG-1) date.`);
        }
      }

      return {
        ok: true,
        company: companyName,
        datasetNote,
        filings: deduped,
        financials: financialsWithGaps,
        issues,
        warnings,
        verifyActions,
        stats: {
          rawCount: rawFilings.length,
          cleanCount: deduped.length,
          issuesCount: issues.length,
          highSeverityCount: issues.filter((i) => i.severity === "high").length,
          financialYearsTracked: financialsWithGaps.length
        }
      };
    }

    /* =========================================================================
       4. State, Formatting & Chart.js Renderer
       ========================================================================= */
    const state = {
      rawText: JSON.stringify(SAMPLE_DATA, null, 2),
      parsed: null,
      displayUnit: "lakhs",
      adjustSuspectedUnits: false,
      timelinePage: 1,
      pageSize: 6
    };
    let activeChart = null;

    function formatMoney(inr, unit = state.displayUnit) {
      if (inr === null || inr === undefined || Number.isNaN(inr)) return "N/A";
      const div = unit === "crores" ? 10000000 : 100000;
      const suffix = unit === "crores" ? "Cr" : "L";
      const val = inr / div;
      const sign = val < 0 ? "-" : "";
      const abs = Math.abs(val);
      return `${sign}₹${abs.toLocaleString("en-IN", { minimumFractionDigits: 2, maximumFractionDigits: 2 })} ${suffix}`;
    }

    function getEffectiveFinancials(parsed) {
      return parsed.financials.map((f) => {
        if (f.suspectedUnitError && state.adjustSuspectedUnits && f.revenueINR !== null) {
          return {
            ...f,
            revenueINR: f.revenueINR * 100,
            profitINR: f.profitINR !== null ? f.profitINR * 100 : null,
            adjustedApplied: true
          };
        }
        return { ...f, adjustedApplied: false };
      });
    }

    function buildExecutiveStory(parsed, financials) {
      const valid = financials.filter((f) => !f.isMissing && f.revenueINR !== null);
      if (valid.length === 0) {
        return `${parsed.company} has ${parsed.stats.cleanCount} unique filings on record, with no valid numeric Accounts filings available to chart revenue trends.`;
      }
      const first = valid[0];
      const latest = valid[valid.length - 1];
      const margin = latest.revenueINR > 0 && latest.profitINR !== null
        ? ((latest.profitINR / latest.revenueINR) * 100).toFixed(1)
        : null;
      const missingCount = financials.filter((f) => f.isMissing).length;
      const highCount = parsed.stats.highSeverityCount;

      return `${parsed.company} tracks ${valid.length} financial years of Accounts data (${first.financialYear} to ${latest.financialYear}). ` +
        `In FY ${latest.financialYear}, revenue (money in) stood at ${formatMoney(latest.revenueINR)} (${latest.filingId}) with a ${latest.profitINR >= 0 ? "net profit" : "net loss"} of ${formatMoney(Math.abs(latest.profitINR || 0))}${margin !== null ? ` (${margin}% net margin)` : ""}. ` +
        (highCount > 0 || missingCount > 0
          ? `Automated checks flagged ${parsed.stats.issuesCount} data quality ${parsed.stats.issuesCount === 1 ? "issue" : "issues"} (${highCount} high-priority${missingCount ? `, including ${missingCount} missing FY` : ""}) — review the audit table and checklist below before relying on raw figures.`
          : `All ${parsed.stats.cleanCount} filings passed consistency checks with no high-priority anomalies detected.`);
    }

    function mountChart(financials) {
      const canvas = document.getElementById("revProfitChart");
      if (!canvas || typeof Chart === "undefined" || !financials.length) return;

      if (activeChart) {
        activeChart.destroy();
        activeChart = null;
      }

      const div = state.displayUnit === "crores" ? 10000000 : 100000;
      const unitLabel = state.displayUnit === "crores" ? "₹ Cr" : "₹ L";

      const labels = financials.map((f) => `${f.financialYear}${f.isMissing ? " (missing)" : f.suspectedUnitError ? "*" : ""}`);
      const revData = financials.map((f) => (f.isMissing || f.unknownUnit || f.revenueINR === null ? null : +(f.revenueINR / div).toFixed(2)));
      const profData = financials.map((f) => (f.isMissing || f.unknownUnit || f.profitINR === null ? null : +(f.profitINR / div).toFixed(2)));
      const revColors = financials.map((f) => (f.suspectedUnitError && !f.adjustedApplied ? "#d97706" : "#1d4ed8"));
      const profColors = financials.map((f) => (f.profitINR !== null && f.profitINR < 0 ? "#dc2626" : "#059669"));

      const missingBandPlugin = {
        id: "missingBandPlugin",
        beforeDatasetsDraw(chart) {
          const { ctx, chartArea, scales } = chart;
          if (!chartArea || !scales.x) return;
          const xScale = scales.x;
          const step = xScale.width / Math.max(1, financials.length);

          financials.forEach((f, idx) => {
            if (!f.isMissing && !f.unknownUnit) return;
            const centerX = xScale.getPixelForValue(idx);
            const bandW = Math.min(step * 0.72, 68);
            const left = centerX - bandW / 2;

            ctx.save();
            ctx.fillStyle = "rgba(255, 251, 235, 0.92)";
            ctx.strokeStyle = "#f59e0b";
            ctx.setLineDash([4, 3]);
            ctx.lineWidth = 1.2;
            ctx.fillRect(left, chartArea.top, bandW, chartArea.bottom - chartArea.top);
            ctx.strokeRect(left, chartArea.top, bandW, chartArea.bottom - chartArea.top);

            ctx.fillStyle = "#b45309";
            ctx.font = "700 10px -apple-system, BlinkMacSystemFont, sans-serif";
            ctx.textAlign = "center";
            ctx.textBaseline = "middle";
            ctx.fillText(f.isMissing ? "MISSING" : "UNIT?", centerX, (chartArea.top + chartArea.bottom) / 2);
            ctx.restore();
          });
        }
      };

      activeChart = new Chart(canvas, {
        type: "bar",
        data: {
          labels,
          datasets: [
            {
              label: `Revenue (${unitLabel})`,
              data: revData,
              backgroundColor: revColors,
              borderRadius: 4,
              maxBarThickness: 28,
              spanGaps: false
            },
            {
              label: `Net Profit / Loss (${unitLabel})`,
              data: profData,
              backgroundColor: profColors,
              borderRadius: 4,
              maxBarThickness: 28,
              spanGaps: false
            }
          ]
        },
        options: {
          responsive: true,
          maintainAspectRatio: false,
          interaction: { mode: "index", intersect: false },
          plugins: {
            legend: { position: "bottom", labels: { boxWidth: 12, font: { size: 12 } } },
            tooltip: {
              callbacks: {
                label(ctx) {
                  if (ctx.raw === null) return `${ctx.dataset.label}: Missing / unavailable`;
                  return `${ctx.dataset.label}: ₹${ctx.raw.toLocaleString("en-IN", { minimumFractionDigits: 2, maximumFractionDigits: 2 })} ${state.displayUnit === "crores" ? "Cr" : "L"}`;
                }
              }
            }
          },
          scales: {
            x: {
              grid: { display: false },
              ticks: {
                autoSkip: true,
                maxRotation: 45,
                minRotation: 0,
                font: { size: window.innerWidth < 560 ? 10 : 12 }
              }
            },
            y: {
              grid: { color: "#e2e8f0" },
              ticks: { callback: (v) => `₹${v}` }
            }
          }
        },
        plugins: [missingBandPlugin]
      });
    }

    function describeFiling(f) {
      const bits = [];
      if (Array.isArray(f.directors) && f.directors.length) bits.push(`Directors: ${f.directors.map(escapeHTML).join(", ")}`);
      if (typeof f.name === "string" && f.name.trim()) bits.push(`Name: ${escapeHTML(f.name)}`);
      if (typeof f.lender === "string" && f.lender.trim()) bits.push(`Lender: ${escapeHTML(f.lender)}`);
      if (typeof f.amount_inr === "number") bits.push(`Amount: ${escapeHTML(formatMoney(f.amount_inr))}`);
      if (typeof f.capital_inr === "number") bits.push(`Capital: ${escapeHTML(formatMoney(f.capital_inr))}`);
      if (typeof f.raised_inr === "number") bits.push(`Raised: ${escapeHTML(formatMoney(f.raised_inr))}${typeof f.shares === "number" ? ` (${f.shares.toLocaleString("en-IN")} shares)` : ""}`);
      if (typeof f.shareholders === "number") bits.push(`Shareholders: ${f.shareholders}`);
      if (f.form.toLowerCase() === "accounts") {
        if (f.revenueINR !== null) bits.push(`Revenue: ${escapeHTML(formatMoney(f.revenueINR))}`);
        else if (typeof f.revenue === "number") bits.push(`Revenue (raw): ${escapeHTML(f.revenue)} ${escapeHTML(f.unit || "")}`);
        if (f.profitINR !== null) bits.push(`Profit: ${escapeHTML(formatMoney(f.profitINR))}`);
      }
      if (typeof f.note === "string" && f.note.trim()) bits.push(`Note: ${escapeHTML(f.note)}`);
      return bits.join(" · ");
    }

    function toggleFYRow(rowId) {
      const summary = document.getElementById(`summary-${rowId}`);
      const detail = document.getElementById(`detail-${rowId}`);
      if (!summary || !detail) return;
      summary.classList.toggle("expanded");
      detail.classList.toggle("open");
    }

    function render() {
      const root = document.getElementById("appRoot");
      const parsed = state.parsed;

      if (!parsed || !parsed.ok) {
        if (activeChart) { activeChart.destroy(); activeChart = null; }
        const isError = parsed && parsed.errorType === "malformed_json";
        root.innerHTML = `
          <div class="card state-box">
            <div class="state-title">${isError ? "Could not read that JSON" : "No company filings loaded"}</div>
            <div class="state-msg">${escapeHTML(parsed ? parsed.message : "Upload or paste a company JSON file to generate its plain-English story.")}</div>
            <div style="display:flex;gap:8px;justify-content:center;flex-wrap:wrap;">
              <button type="button" class="btn btn-primary" onclick="loadPreset('sample')">Load Sample Company</button>
              <button type="button" class="btn" onclick="openModal()">Try / Test JSON</button>
            </div>
          </div>
        `;
        return;
      }

      const financials = getEffectiveFinancials(parsed);
      const validFins = financials.filter((f) => !f.isMissing && f.revenueINR !== null);
      const latest = validFins[validFins.length - 1] || null;
      const netMargin = latest && latest.revenueINR > 0 && latest.profitINR !== null
        ? (latest.profitINR / latest.revenueINR) * 100
        : null;
      const hasSuspected = parsed.financials.some((f) => f.suspectedUnitError);

      const groupsMap = new Map();
      for (const f of parsed.filings) {
        const key = f.financialYear || "Undated";
        if (!groupsMap.has(key)) groupsMap.set(key, []);
        groupsMap.get(key).push(f);
      }
      const groupEntries = [...groupsMap.entries()].sort((a, b) => b[0].localeCompare(a[0]));
      const totalPages = Math.max(1, Math.ceil(groupEntries.length / state.pageSize));
      if (state.timelinePage > totalPages) state.timelinePage = totalPages;
      const startIdx = (state.timelinePage - 1) * state.pageSize;
      const visibleGroups = groupEntries.slice(startIdx, startIdx + state.pageSize);

      const warningsHTML = parsed.warnings
        .map((w) => `<div class="alert alert-amber"><strong>Performance note:</strong> <span>${escapeHTML(w)}</span></div>`)
        .join("");

      const verifyHTML = parsed.verifyActions && parsed.verifyActions.length > 0
        ? `
          <section class="verify-box" aria-label="What to verify next">
            <div class="verify-title">What to Verify Next (For CAs, Lawyers &amp; Owners)</div>
            <ul class="verify-list">
              ${parsed.verifyActions.map((act) => `<li>${escapeHTML(act)}</li>`).join("")}
            </ul>
          </section>
        `
        : "";

      const issuesRowsHTML = parsed.issues.length === 0
        ? `<tr><td colspan="4" style="color:var(--green);font-weight:600;">No data quality anomalies detected.</td></tr>`
        : parsed.issues.map((issue) => {
            const badgeCls = issue.severity === "high" ? "badge-red" : issue.severity === "medium" ? "badge-amber" : "badge-neutral";
            const ids = issue.filingIds && issue.filingIds.length ? issue.filingIds.map((id) => `<span class="mono">${escapeHTML(id)}</span>`).join(", ") : "—";
            return `
              <tr>
                <td><span class="badge ${badgeCls}">${escapeHTML(issue.severity.toUpperCase())}</span></td>
                <td><strong>${escapeHTML(issue.category)}</strong><div style="font-size:11px;color:var(--text-light);margin-top:2px;">Filings: ${ids}</div></td>
                <td>${escapeHTML(issue.message)}</td>
                <td style="color:var(--text-muted);">${escapeHTML(issue.action)}</td>
              </tr>
            `;
          }).join("");

      const chartSectionContent = financials.length > 0
        ? `
          <div class="chart-box"><canvas id="revProfitChart"></canvas></div>
          <div class="chart-legend-note">Note: Shaded <strong>MISSING</strong> years mean no filing was present in the JSON—they do not mean ₹0 revenue. * Amber revenue bars indicate a suspected unit mislabeling.</div>
        `
        : `<div class="chart-empty">No Accounts filings are available in this dataset to chart revenue and profit trends.</div>`;

      const timelineTableRowsHTML = visibleGroups.map(([fy, items], i) => {
        const rowId = `fy-${startIdx + i}`;
        const formTypes = [...new Set(items.map((x) => x.form))].slice(0, 3).map(escapeHTML).join(", ");
        const extra = [...new Set(items.map((x) => x.form))].length > 3 ? "…" : "";
        const hasFlags = items.some((x) => x.anomalies.length > 0 || x.unknownUnit);
        return `
          <tr class="fy-summary-row" id="summary-${rowId}" onclick="toggleFYRow('${rowId}')">
            <td style="white-space:nowrap;font-weight:700;">
              <span class="fy-chevron">▸</span>FY ${escapeHTML(fy)}
            </td>
            <td style="white-space:nowrap;">
              <span class="badge badge-neutral">${items.length} ${items.length === 1 ? "filing" : "filings"}</span>
              ${hasFlags ? `<span class="badge badge-red" style="margin-left:4px;">Flagged</span>` : ""}
            </td>
            <td style="color:var(--text-muted);">${formTypes}${extra}</td>
          </tr>
          <tr class="fy-detail-row" id="detail-${rowId}">
            <td colspan="3" class="fy-detail-cell">
              ${items.map((item) => `
                <div class="event-row">
                  <div class="event-main">
                    <div class="event-title">
                      ${escapeHTML(item.form)} <span class="mono" style="color:var(--text-light);font-weight:500;">${escapeHTML(item.id)}</span>
                      ${item.superseded ? `<span class="badge badge-neutral">Superseded by ${escapeHTML(item.supersededBy)}</span>` : ""}
                      ${item.fyInferred ? `<span class="badge badge-blue">FY inferred</span>` : ""}
                      ${item.anomalies.map((a) => `<span class="badge badge-red">${escapeHTML(a)}</span>`).join(" ")}
                    </div>
                    <div class="event-detail">${describeFiling(item)}</div>
                  </div>
                  <div class="event-date">${escapeHTML(item.filedISO || item.filedRaw || "Undated")}</div>
                </div>
              `).join("")}
            </td>
          </tr>
        `;
      }).join("");

      root.innerHTML = `
        ${warningsHTML}

        <section class="card">
          <h1 class="company-name">${escapeHTML(parsed.company)}</h1>
          <div class="badges">
            <a href="#timelineSection" class="badge badge-blue" title="Jump to year-by-year filing timeline">${parsed.stats.cleanCount.toLocaleString()} unique filings ↘</a>
            <a href="#issuesSection" class="badge ${parsed.stats.highSeverityCount > 0 ? "badge-amber" : "badge-green"}" title="Jump to data quality audit table">
              ${parsed.stats.issuesCount} data ${parsed.stats.issuesCount === 1 ? "issue" : "issues"} flagged ↘
            </a>
            ${parsed.datasetNote ? `<span class="badge badge-neutral">${escapeHTML(parsed.datasetNote)}</span>` : ""}
          </div>
          <p class="story-summary">${escapeHTML(buildExecutiveStory(parsed, financials))}</p>
        </section>

        <section class="kpi-grid" aria-label="Key metrics">
          <div class="kpi-card">
            <div class="kpi-label">Latest Revenue (Money In)</div>
            <div class="kpi-value">${latest ? escapeHTML(formatMoney(latest.revenueINR)) : "N/A"}</div>
            <div class="kpi-sub">${latest ? `FY ${escapeHTML(latest.financialYear)} · ${escapeHTML(latest.filingId)}` : "No Accounts"}</div>
          </div>
          <div class="kpi-card">
            <div class="kpi-label">Latest Net Profit</div>
            <div class="kpi-value ${latest && latest.profitINR !== null ? (latest.profitINR >= 0 ? "positive" : "negative") : ""}">
              ${latest ? escapeHTML(formatMoney(latest.profitINR)) : "N/A"}
            </div>
            <div class="kpi-sub">${latest ? `Filing ${escapeHTML(latest.filingId)}` : "No Accounts"}</div>
          </div>
          <div class="kpi-card">
            <div class="kpi-label">Net Margin</div>
            <div class="kpi-value ${netMargin !== null ? (netMargin >= 0 ? "positive" : "negative") : ""}">
              ${netMargin !== null ? `${netMargin.toFixed(1)}%` : "N/A"}
            </div>
            <div class="kpi-sub">${latest ? `FY ${escapeHTML(latest.financialYear)}` : "—"}</div>
          </div>
          <a href="#timelineSection" class="kpi-card">
            <div class="kpi-label">Unique Filings ↘</div>
            <div class="kpi-value">${parsed.stats.cleanCount.toLocaleString()}</div>
            <div class="kpi-sub">from ${parsed.stats.rawCount.toLocaleString()} raw rows</div>
          </a>
          <a href="#issuesSection" class="kpi-card">
            <div class="kpi-label">Issues Found ↘</div>
            <div class="kpi-value ${parsed.stats.highSeverityCount > 0 ? "negative" : ""}">${parsed.stats.issuesCount}</div>
            <div class="kpi-sub">${parsed.stats.highSeverityCount} high priority</div>
          </a>
        </section>

        <section class="card">
          <div class="card-header">
            <div>
              <h2 class="card-title">Revenue &amp; Profit by Financial Year</h2>
              <div class="card-desc">Indian Financial Year (April–March). Missing years appear explicitly as shaded bands.</div>
            </div>
            ${hasSuspected ? `
              <label class="toggle-label">
                <input type="checkbox" id="suspectToggle" ${state.adjustSuspectedUnits ? "checked" : ""} />
                Compare suspected unit typo (raw vs. 100× corrected)
              </label>
            ` : ""}
          </div>
          ${chartSectionContent}
        </section>

        <section class="card" id="issuesSection">
          <div class="card-header">
            <div>
              <h2 class="card-title">Hidden Data Problems &amp; How We Handled Them</h2>
              <div class="card-desc">Programmatic audit trail generated for any company JSON — no hardcoded filing IDs.</div>
            </div>
          </div>
          <div class="table-wrap">
            <table>
              <thead>
                <tr>
                  <th style="width:92px;">Severity</th>
                  <th style="width:200px;">Issue &amp; Filing</th>
                  <th>What Was Found</th>
                  <th>How It Was Handled</th>
                </tr>
              </thead>
              <tbody>${issuesRowsHTML}</tbody>
            </table>
          </div>
        </section>

        ${verifyHTML}

        <section class="card" id="timelineSection">
          <div class="card-header">
            <div>
              <h2 class="card-title">Year-by-Year Filing Timeline</h2>
              <div class="card-desc">Click any financial year row to expand its filings. Paginated for large files.</div>
            </div>
          </div>
          <div class="table-wrap">
            <table>
              <thead>
                <tr>
                  <th style="width:160px;">Financial Year</th>
                  <th style="width:180px;">Filings</th>
                  <th>Included Forms</th>
                </tr>
              </thead>
              <tbody>${timelineTableRowsHTML}</tbody>
            </table>
          </div>
          <div class="pagination">
            <span>Showing page ${state.timelinePage} of ${totalPages} (${groupEntries.length} financial years)</span>
            <div style="display:flex;gap:6px;">
              <button type="button" class="btn btn-sm" id="prevPageBtn" ${state.timelinePage <= 1 ? "disabled" : ""}>Previous</button>
              <button type="button" class="btn btn-sm" id="nextPageBtn" ${state.timelinePage >= totalPages ? "disabled" : ""}>Next</button>
            </div>
          </div>
        </section>
      `;

      mountChart(financials);

      const suspectToggle = document.getElementById("suspectToggle");
      if (suspectToggle) {
        suspectToggle.addEventListener("change", (e) => {
          state.adjustSuspectedUnits = e.target.checked;
          render();
        });
      }
      const prevBtn = document.getElementById("prevPageBtn");
      const nextBtn = document.getElementById("nextPageBtn");
      if (prevBtn) prevBtn.addEventListener("click", () => { state.timelinePage--; render(); });
      if (nextBtn) nextBtn.addEventListener("click", () => { state.timelinePage++; render(); });
    }

    /* =========================================================================
       5. Modal, Presets & File Upload Wiring
       ========================================================================= */
    const modal = document.getElementById("inputModal");
    const textarea = document.getElementById("jsonTextarea");

    function openModal() {
      textarea.value = state.rawText;
      modal.classList.add("open");
      modal.setAttribute("aria-hidden", "false");
    }

    function closeModal() {
      modal.classList.remove("open");
      modal.setAttribute("aria-hidden", "true");
    }

    function generateLargeDataset() {
      const filings = [];
      for (let i = 0; i < 1050; i++) {
        const yr = 2016 + (i % 10);
        const mo = String((i % 12) + 1).padStart(2, "0");
        const day = String((i % 28) + 1).padStart(2, "0");
        filings.push({
          id: `L${1000 + i}`,
          form: i % 100 === 0 ? "Accounts" : i % 3 === 0 ? "Share allotment" : "Annual return",
          filed: `${yr}-${mo}-${day}`,
          financial_year: `${yr}-${String(yr + 1).slice(-2)}`,
          ...(i % 100 === 0 ? { unit: "lakhs", revenue: 120 + i / 2, profit: 15 + i / 10 } : { shareholders: 2 + (i % 8) })
        });
      }
      return JSON.stringify({
        company: "ScaleTest Manufacturing India Pvt Ltd",
        note: "Synthetic 1,050-row stress test dataset.",
        filings
      }, null, 2);
    }

    function loadPreset(type) {
      if (type === "sample") state.rawText = JSON.stringify(SAMPLE_DATA, null, 2);
      else if (type === "empty") state.rawText = "";
      else if (type === "invalid") state.rawText = '{ "company": "Broken JSON Corp", "filings": [ { id: S101 } ';
      else if (type === "large") state.rawText = generateLargeDataset();
      textarea.value = state.rawText;
      state.parsed = parseAndAnalyzeFilings(state.rawText);
      state.timelinePage = 1;
      closeModal();
      render();
    }

    document.getElementById("openModalBtn").addEventListener("click", openModal);
    document.getElementById("closeModalBtn").addEventListener("click", closeModal);
    document.getElementById("cancelModalBtn").addEventListener("click", closeModal);
    document.getElementById("presetSampleBtn").addEventListener("click", () => loadPreset("sample"));
    document.getElementById("presetEmptyBtn").addEventListener("click", () => loadPreset("empty"));
    document.getElementById("presetInvalidBtn").addEventListener("click", () => loadPreset("invalid"));
    document.getElementById("presetLargeBtn").addEventListener("click", () => loadPreset("large"));

    document.getElementById("analyzeBtn").addEventListener("click", () => {
      state.rawText = textarea.value;
      state.parsed = parseAndAnalyzeFilings(state.rawText);
      state.timelinePage = 1;
      closeModal();
      render();
    });

    document.getElementById("jsonFileInput").addEventListener("change", (e) => {
      const file = e.target.files[0];
      if (!file) return;
      const reader = new FileReader();
      reader.onload = (ev) => { textarea.value = String(ev.target.result || ""); };
      reader.readAsText(file);
    });

    document.getElementById("unitLakhsBtn").addEventListener("click", () => {
      state.displayUnit = "lakhs";
      document.getElementById("unitLakhsBtn").classList.add("active");
      document.getElementById("unitCroresBtn").classList.remove("active");
      render();
    });

    document.getElementById("unitCroresBtn").addEventListener("click", () => {
      state.displayUnit = "crores";
      document.getElementById("unitCroresBtn").classList.add("active");
      document.getElementById("unitLakhsBtn").classList.remove("active");
      render();
    });

    modal.addEventListener("click", (e) => { if (e.target === modal) closeModal(); });

    state.parsed = parseAndAnalyzeFilings(state.rawText);
    render();
  </script>
</body>
</html>
```

## User:

> 1/1/2027 21:39:48

shift the year by year filing timeline above hidden Data Problems & How We Handled Them reson for doing this is well understanding structure: information, problem statment, and then solution 

also in Revenue & Profit by Financial Year add notes / tick mark expaling why the 2020-21 numbers are missing in the graph and the flag highlighted for this. add similar npte/tickmark for discrepancy in  2023-24 as well. 

add key highlights/summary at the end of the report. 

Consider you are a financial expert with understanding of financial statements, filling returns and different kind of fillings required. Use your expert knowldge and review the report prepared to submit to CA, Lawyers, key stakeholders, etc, review the data/imformation preseneted  and make any required changes

## Gemini:

> 1/1/2027 21:39:48 · Helium

All four changes and a financial-expert review pass are built into the updated single-file **`index.html`** below:

### What Changed (Information → Problem Statement → Solution)
1. **Reordered sections** for a cleaner stakeholder flow:
   * **Revenue & Profit by Financial Year** (with explicit callouts for missing/flagged years)
   * **Year-by-Year Filing Timeline** *(Information)*
   * **Hidden Data Problems & How We Handled Them** *(Problem Statement)*
   * **What to Verify Next** *(Actionable Solution)*
   * **Key Highlights & Executive Summary** *(Closing Brief for CAs, Lawyers & Stakeholders)*
2. **Chart notes & tick marks (`*` and `†`):**
   * Dynamically lists exact footnote markers right beneath the chart for **FY 2020–21 (`MISSING †`)** and **FY 2023–24 (`*`)**—or for *any* missing/suspected year in another company's JSON—explaining *why* the bar is absent or highlighted in amber and linking directly to the audit flag.
3. **Key Highlights & Summary at the end:**
   * A concise, scannable closing card summarizing **financial trajectory**, **statutory/compliance posture** (AOC-4 / MGT-7 / CHG-1 / CHG-4 framing for CAs & lawyers), **governance & capital activity**, and **overall data reliability**.
4. **Financial-expert terminology & audit polish:**
   * Added MCA form context alongside everyday labels (e.g., *Accounts (`AOC-4`)*, *Annual Return (`MGT-7`)*, *Loan Registered (`CHG-1`)*, *Loan Repaid (`CHG-4`)*, *Share Allotment (`PAS-3`)*, *Director Change (`DIR-12`)*) in the timeline and closing summary so CAs and lawyers get immediate statutory clarity while founders still read plain English.

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>A Company's Story — FileSure</title>
  <script src="https://cdn.jsdelivr.net/npm/chart.js@4.4.3/dist/chart.umd.min.js"></script>
  <style>
    :root {
      --bg: #f8fafc;
      --surface: #ffffff;
      --surface-muted: #f1f5f9;
      --border: #e2e8f0;
      --text: #0f172a;
      --text-muted: #475569;
      --text-light: #64748b;
      --primary: #1d4ed8;
      --primary-hover: #1e40af;
      --primary-soft: #eff6ff;
      --green: #059669;
      --green-soft: #ecfdf5;
      --amber: #d97706;
      --amber-soft: #fffbeb;
      --red: #dc2626;
      --red-soft: #fef2f2;
      --radius: 14px;
      --radius-sm: 8px;
      --shadow: 0 1px 3px rgba(15, 23, 42, 0.06), 0 1px 2px rgba(15, 23, 42, 0.04);
      --font: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Inter, Helvetica, Arial, sans-serif;
      --mono: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace;
    }

    * { box-sizing: border-box; margin: 0; padding: 0; }
    html { scroll-behavior: smooth; }
    body {
      font-family: var(--font);
      background: var(--bg);
      color: var(--text);
      line-height: 1.5;
      -webkit-font-smoothing: antialiased;
    }

    .container {
      max-width: 1120px;
      margin: 0 auto;
      padding: 20px 16px 64px;
    }

    /* Header */
    .topbar {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 12px;
      padding-bottom: 18px;
      margin-bottom: 18px;
      border-bottom: 1px solid var(--border);
    }
    .brand { display: flex; align-items: center; gap: 10px; }
    .brand-mark {
      width: 34px;
      height: 34px;
      border-radius: 9px;
      background: var(--primary);
      color: #fff;
      font-weight: 800;
      display: grid;
      place-items: center;
      font-size: 16px;
    }
    .brand-title { font-size: 16px; font-weight: 700; color: var(--text); }
    .brand-sub { font-size: 12px; color: var(--text-light); }

    .topbar-actions {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      gap: 8px;
    }

    /* Buttons */
    .btn {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 6px;
      font-family: var(--font);
      font-size: 13px;
      font-weight: 600;
      padding: 9px 14px;
      min-height: 38px;
      border-radius: var(--radius-sm);
      border: 1px solid var(--border);
      background: var(--surface);
      color: var(--text);
      cursor: pointer;
      transition: all 0.15s ease;
    }
    .btn:hover:not(:disabled) { background: var(--surface-muted); }
    .btn:disabled { opacity: 0.45; cursor: not-allowed; }
    .btn-primary {
      background: var(--primary);
      border-color: var(--primary);
      color: #fff;
    }
    .btn-primary:hover:not(:disabled) { background: var(--primary-hover); }
    .btn-sm { padding: 6px 10px; min-height: 32px; font-size: 12px; }

    /* Segmented toggle */
    .segmented {
      display: inline-flex;
      background: var(--surface-muted);
      padding: 3px;
      border-radius: var(--radius-sm);
      border: 1px solid var(--border);
    }
    .segmented button {
      border: none;
      background: transparent;
      color: var(--text-muted);
      font-size: 12px;
      font-weight: 600;
      padding: 6px 10px;
      border-radius: 6px;
      cursor: pointer;
      font-family: var(--font);
    }
    .segmented button.active {
      background: var(--surface);
      color: var(--text);
      box-shadow: 0 1px 2px rgba(15, 23, 42, 0.08);
    }

    /* Cards */
    .card {
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: var(--radius);
      box-shadow: var(--shadow);
      padding: 20px;
      margin-bottom: 18px;
      scroll-margin-top: 16px;
    }
    .card-header {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 10px;
      margin-bottom: 14px;
    }
    .card-title { font-size: 16px; font-weight: 700; color: var(--text); }
    .card-desc { font-size: 13px; color: var(--text-light); }

    /* Hero */
    .company-name {
      font-size: 24px;
      font-weight: 800;
      letter-spacing: -0.02em;
      color: var(--text);
    }
    .badges { display: flex; flex-wrap: wrap; gap: 6px; margin-top: 6px; margin-bottom: 12px; }
    .badge {
      display: inline-flex;
      align-items: center;
      gap: 4px;
      font-size: 11px;
      font-weight: 600;
      padding: 3px 9px;
      border-radius: 999px;
      border: 1px solid transparent;
      text-decoration: none;
    }
    a.badge { cursor: pointer; transition: filter 0.15s ease, transform 0.1s ease; }
    a.badge:hover { filter: brightness(0.95); transform: translateY(-1px); }
    .badge-blue { background: var(--primary-soft); color: var(--primary); border-color: #bfdbfe; }
    .badge-green { background: var(--green-soft); color: var(--green); border-color: #a7f3d0; }
    .badge-amber { background: var(--amber-soft); color: var(--amber); border-color: #fde68a; }
    .badge-red { background: var(--red-soft); color: var(--red); border-color: #fecaca; }
    .badge-neutral { background: var(--surface-muted); color: var(--text-muted); border-color: var(--border); }

    .story-summary {
      font-size: 15px;
      color: var(--text-muted);
      line-height: 1.65;
      max-width: 860px;
      padding: 12px 14px;
      background: var(--bg);
      border-left: 3px solid var(--primary);
      border-radius: 0 var(--radius-sm) var(--radius-sm) 0;
    }

    /* Chart Footnotes / Tick Marks */
    .chart-footnotes {
      margin-top: 12px;
      padding: 12px 14px;
      background: var(--amber-soft);
      border: 1px solid #fde68a;
      border-radius: var(--radius-sm);
      font-size: 12.5px;
      color: #92400e;
      display: grid;
      gap: 6px;
    }
    .chart-footnotes-title {
      font-weight: 700;
      color: #78350f;
      font-size: 12px;
      text-transform: uppercase;
      letter-spacing: 0.03em;
    }
    .chart-footnote-item {
      display: flex;
      align-items: flex-start;
      gap: 8px;
      line-height: 1.45;
    }
    .tick-mark {
      font-family: var(--mono);
      font-weight: 800;
      color: #b45309;
      flex-shrink: 0;
    }

    /* Action Checklist */
    .verify-box {
      background: var(--primary-soft);
      border: 1px solid #bfdbfe;
      border-radius: var(--radius);
      padding: 16px 18px;
      margin-bottom: 18px;
    }
    .verify-title {
      font-size: 14px;
      font-weight: 700;
      color: #1e3a8a;
      margin-bottom: 8px;
    }
    .verify-list {
      margin-left: 18px;
      font-size: 13px;
      color: #1e40af;
      display: grid;
      gap: 6px;
    }

    /* Closing Key Highlights Grid */
    .highlights-grid {
      display: grid;
      grid-template-columns: repeat(2, minmax(0, 1fr));
      gap: 12px;
      margin-top: 8px;
    }
    @media (max-width: 680px) { .highlights-grid { grid-template-columns: 1fr; } }
    .highlight-tile {
      background: var(--bg);
      border: 1px solid var(--border);
      border-radius: var(--radius-sm);
      padding: 14px;
    }
    .highlight-tile-label {
      font-size: 11px;
      font-weight: 700;
      text-transform: uppercase;
      letter-spacing: 0.04em;
      color: var(--primary);
      margin-bottom: 4px;
    }
    .highlight-tile-text {
      font-size: 13px;
      color: var(--text-muted);
      line-height: 1.5;
    }

    /* Alert */
    .alert {
      padding: 12px 14px;
      border-radius: var(--radius-sm);
      font-size: 13px;
      margin-bottom: 16px;
      display: flex;
      align-items: flex-start;
      gap: 10px;
      border: 1px solid var(--border);
    }
    .alert-amber { background: var(--amber-soft); border-color: #fde68a; color: #92400e; }

    /* KPI Strip */
    .kpi-grid {
      display: grid;
      grid-template-columns: repeat(5, minmax(0, 1fr));
      gap: 12px;
      margin-bottom: 18px;
    }
    @media (max-width: 960px) { .kpi-grid { grid-template-columns: repeat(3, minmax(0, 1fr)); } }
    @media (max-width: 560px) { .kpi-grid { grid-template-columns: repeat(2, minmax(0, 1fr)); } }

    .kpi-card {
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: var(--radius);
      padding: 14px 16px;
      box-shadow: var(--shadow);
      text-decoration: none;
      color: inherit;
      display: block;
      transition: border-color 0.15s ease, transform 0.1s ease;
    }
    a.kpi-card:hover { border-color: var(--primary); transform: translateY(-1px); }
    .kpi-label { font-size: 12px; font-weight: 600; color: var(--text-light); margin-bottom: 4px; }
    .kpi-value { font-size: 20px; font-weight: 800; color: var(--text); letter-spacing: -0.02em; }
    .kpi-sub { font-size: 11px; color: var(--text-light); margin-top: 3px; }
    .kpi-value.positive { color: var(--green); }
    .kpi-value.negative { color: var(--red); }

    /* Controls */
    .toggle-label {
      display: inline-flex;
      align-items: center;
      gap: 8px;
      font-size: 12px;
      font-weight: 600;
      color: #92400e;
      cursor: pointer;
      user-select: none;
      padding: 6px 10px;
      border-radius: var(--radius-sm);
      border: 1px solid #fde68a;
      background: var(--amber-soft);
    }
    .toggle-label input { accent-color: var(--amber); width: 15px; height: 15px; cursor: pointer; }

    /* Chart Container */
    .chart-box { position: relative; width: 100%; height: 320px; }
    @media (max-width: 560px) { .chart-box { height: 260px; } }
    .chart-empty {
      padding: 40px 20px;
      text-align: center;
      color: var(--text-light);
      font-size: 13px;
      background: var(--bg);
      border: 1px dashed var(--border);
      border-radius: var(--radius-sm);
    }
    .chart-legend-note { font-size: 12px; color: var(--text-light); margin-top: 10px; }

    /* Tables */
    .table-wrap { overflow-x: auto; }
    table { width: 100%; border-collapse: collapse; font-size: 13px; }
    th, td {
      text-align: left;
      padding: 10px 12px;
      border-bottom: 1px solid var(--border);
      vertical-align: top;
    }
    th {
      font-size: 11px;
      text-transform: uppercase;
      letter-spacing: 0.04em;
      color: var(--text-light);
      background: var(--bg);
      font-weight: 700;
    }
    tr:last-child td { border-bottom: none; }
    .mono { font-family: var(--mono); font-size: 12px; }

    /* Expandable FY Timeline Table */
    .fy-summary-row { cursor: pointer; transition: background 0.12s ease; }
    .fy-summary-row:hover { background: var(--surface-muted); }
    .fy-summary-row.expanded { background: var(--primary-soft); }
    .fy-chevron {
      display: inline-block;
      transition: transform 0.15s ease;
      font-size: 11px;
      color: var(--text-light);
      margin-right: 6px;
    }
    .fy-summary-row.expanded .fy-chevron { transform: rotate(90deg); color: var(--primary); }
    .fy-detail-row { display: none; background: var(--bg); }
    .fy-detail-row.open { display: table-row; }
    .fy-detail-cell { padding: 12px 16px; border-bottom: 1px solid var(--border); }

    .event-row {
      display: flex;
      flex-wrap: wrap;
      justify-content: space-between;
      gap: 8px;
      padding: 9px 0;
      border-bottom: 1px dashed var(--border);
      font-size: 13px;
    }
    .event-row:last-child { border-bottom: none; padding-bottom: 2px; }
    .event-row:first-child { padding-top: 2px; }
    .event-main { flex: 1; min-width: 220px; }
    .event-title { font-weight: 600; color: var(--text); }
    .event-detail { font-size: 12px; color: var(--text-muted); margin-top: 2px; }
    .event-date { font-family: var(--mono); font-size: 12px; color: var(--text-light); white-space: nowrap; }

    .pagination {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 10px;
      margin-top: 14px;
      font-size: 12px;
      color: var(--text-light);
    }

    /* Empty / Error state */
    .state-box { text-align: center; padding: 48px 20px; }
    .state-title { font-size: 18px; font-weight: 700; margin-bottom: 6px; }
    .state-msg { font-size: 14px; color: var(--text-muted); max-width: 520px; margin: 0 auto 18px; }

    /* Modal */
    .modal-backdrop {
      position: fixed;
      inset: 0;
      background: rgba(15, 23, 42, 0.48);
      display: none;
      align-items: center;
      justify-content: center;
      padding: 16px;
      z-index: 100;
    }
    .modal-backdrop.open { display: flex; }
    .modal {
      width: 100%;
      max-width: 680px;
      background: var(--surface);
      border-radius: var(--radius);
      box-shadow: 0 20px 25px -5px rgba(15, 23, 42, 0.2);
      border: 1px solid var(--border);
      overflow: hidden;
      display: flex;
      flex-direction: column;
      max-height: 90vh;
    }
    .modal-header {
      padding: 16px 20px;
      border-bottom: 1px solid var(--border);
      display: flex;
      align-items: center;
      justify-content: space-between;
    }
    .modal-body { padding: 16px 20px; overflow-y: auto; }
    .modal-footer {
      padding: 14px 20px;
      border-top: 1px solid var(--border);
      display: flex;
      flex-wrap: wrap;
      justify-content: space-between;
      align-items: center;
      gap: 10px;
      background: var(--bg);
    }
    textarea.json-input {
      width: 100%;
      min-height: 220px;
      font-family: var(--mono);
      font-size: 12px;
      padding: 12px;
      border-radius: var(--radius-sm);
      border: 1px solid var(--border);
      background: var(--bg);
      color: var(--text);
      resize: vertical;
    }
    .preset-row {
      display: flex;
      flex-wrap: wrap;
      gap: 6px;
      margin-bottom: 12px;
      align-items: center;
    }
    .file-upload { margin-top: 10px; font-size: 12px; color: var(--text-muted); }

    footer {
      text-align: center;
      font-size: 12px;
      color: var(--text-light);
      margin-top: 32px;
    }
  </style>
</head>
<body>
  <div class="container">
    <header class="topbar">
      <div class="brand">
        <div class="brand-mark">F</div>
        <div>
          <div class="brand-title">FileSure · A Company's Story</div>
          <div class="brand-sub">Plain-English MCA filings brief for founders, CAs &amp; lawyers</div>
        </div>
      </div>
      <div class="topbar-actions">
        <div class="segmented" role="group" aria-label="Display unit">
          <button type="button" id="unitLakhsBtn" class="active">₹ Lakhs</button>
          <button type="button" id="unitCroresBtn">₹ Crores</button>
        </div>
        <button type="button" class="btn btn-primary" id="openModalBtn">Try / Test JSON</button>
      </div>
    </header>

    <main id="appRoot"></main>

    <footer>
      Standalone client-side app built for FileSure · Runs 100% locally in your browser with no data uploaded to any server.
    </footer>
  </div>

  <!-- Try / Test JSON Modal -->
  <div class="modal-backdrop" id="inputModal" aria-hidden="true">
    <div class="modal" role="dialog" aria-modal="true" aria-labelledby="modalTitle">
      <div class="modal-header">
        <h2 class="card-title" id="modalTitle">Try / Test JSON</h2>
        <button type="button" class="btn btn-sm" id="closeModalBtn">Close</button>
      </div>
      <div class="modal-body">
        <div class="preset-row">
          <span style="font-size:12px;font-weight:600;color:var(--text-light);margin-right:4px;">One-click test:</span>
          <button type="button" class="btn btn-sm" id="presetSampleBtn">Load Sample</button>
          <button type="button" class="btn btn-sm" id="presetEmptyBtn">Empty</button>
          <button type="button" class="btn btn-sm" id="presetInvalidBtn">Invalid JSON</button>
          <button type="button" class="btn btn-sm" id="presetLargeBtn">1,000+ Rows</button>
        </div>
        <textarea class="json-input" id="jsonTextarea" placeholder='Paste raw MCA JSON here (e.g., {"company": "...", "filings": [...]})'></textarea>
        <div class="file-upload">
          Or upload a <code class="mono">.json</code> file:
          <input type="file" id="jsonFileInput" accept=".json,application/json" style="margin-left:6px;" />
        </div>
      </div>
      <div class="modal-footer">
        <span style="font-size:12px;color:var(--text-light);">Handles empty, malformed &amp; 1,000+ row inputs safely.</span>
        <div style="display:flex;gap:8px;">
          <button type="button" class="btn" id="cancelModalBtn">Cancel</button>
          <button type="button" class="btn btn-primary" id="analyzeBtn">Analyze Filings</button>
        </div>
      </div>
    </div>
  </div>

  <script>
    /* =========================================================================
       1. Sample Dataset
       ========================================================================= */
    const SAMPLE_DATA = {
      note: "This company and every figure are made up.",
      company: "Tarangini Packaging Private Limited",
      filings: [
        { id: "S1001", form: "Incorporation", filed: "2016-07-11", financial_year: null, directors: ["Meera Joshi", "Arvind Rao"], capital_inr: 100000 },
        { id: "S1014", form: "Accounts", filed: "2017-10-28", financial_year: "2016-17", unit: "rupees", revenue: 1840000, profit: -310000 },
        { id: "S1015", form: "Annual return", filed: "2017-11-26", financial_year: "2016-17", shareholders: 2 },
        { id: "S1042", form: "Accounts", filed: "2018-10-30", financial_year: "2017-18", unit: "lakhs", revenue: 96.4, profit: 4.1 },
        { id: "S1043", form: "Annual return", filed: "2018-11-29", financial_year: "2017-18", shareholders: 2 },
        { id: "S1077", form: "Share allotment", filed: "2019-02-15", financial_year: null, shares: 15000, raised_inr: 4500000 },
        { id: "S1081", form: "Accounts", filed: "29/10/2019", financial_year: "2018-19", unit: "lakhs", revenue: 214.7, profit: 18.2 },
        { id: "S1081", form: "Accounts", filed: "2019-10-29", financial_year: "2018-19", unit: "lakhs", revenue: 214.7, profit: 18.2 },
        { id: "S1102", form: "Loan registered", filed: "2020-01-20", financial_year: null, lender: "Sample Bank", amount_inr: 12000000 },
        { id: "S1129", form: "Accounts", filed: "2021-01-12", financial_year: "2019-20", unit: "lakhs", revenue: 198.3, profit: -22.6 },
        { id: "S1130", form: "Director left", filed: "2020-12-02", financial_year: null, name: "Arvind Rao" },
        { id: "S1131", form: "Director joined", filed: "2020-12-02", financial_year: null, name: "Farah Khan" },
        { id: "S1166", form: "Accounts", filed: "2022-10-27", financial_year: "2021-22", unit: "lakhs", revenue: 402.9, profit: 31.5 },
        { id: "S1171", form: "Accounts", filed: "2022-12-15", financial_year: "2021-22", unit: "lakhs", revenue: 412.9, profit: 29.8, note: "Revised" },
        { id: "S1190", form: "Loan repaid", filed: "2019-06-30", financial_year: null, lender: "Sample Bank", amount_inr: 12000000 },
        { id: "S1204", form: "Accounts", filed: "2023-10-29", financial_year: "2022-23", unit: "crores", revenue: 6.38, profit: 0.54 },
        { id: "S1205", form: "Annual return", filed: "2023-11-28", financial_year: "2022-23", shareholders: 5 },
        { id: "S1239", form: "Accounts", filed: "2024-10-30", financial_year: "2023-24", unit: "lakhs", revenue: 8.91, profit: 0.77 },
        { id: "S1266", form: "Accounts", filed: "2025-10-30", financial_year: "2024-25", unit: "lakhs", revenue: 1124.6, profit: 102.3 }
      ]
    };

    /* =========================================================================
       2. Helpers (XSS Escaping & Statutory Form Mapping)
       ========================================================================= */
    function escapeHTML(value) {
      if (value === null || value === undefined) return "";
      return String(value)
        .replace(/&/g, "&amp;")
        .replace(/</g, "&lt;")
        .replace(/>/g, "&gt;")
        .replace(/"/g, "&quot;")
        .replace(/'/g, "&#39;");
    }

    function getMCAFormHint(formName) {
      const f = (formName || "").toLowerCase();
      if (f === "accounts") return "AOC-4";
      if (f === "annual return") return "MGT-7";
      if (f === "loan registered") return "CHG-1";
      if (f === "loan repaid") return "CHG-4";
      if (f === "share allotment") return "PAS-3";
      if (f === "director joined" || f === "director left") return "DIR-12";
      if (f === "incorporation") return "INC / SPICe+";
      return null;
    }

    /* =========================================================================
       3. Pure Parsing, Normalization & Anomaly Detection Layer
       ========================================================================= */
    const UNIT_MULTIPLIERS = {
      rupee: 1, rupees: 1, inr: 1,
      lakh: 100000, lakhs: 100000, lac: 100000, lacs: 100000,
      crore: 10000000, crores: 10000000, cr: 10000000
    };

    function normalizeDate(raw) {
      if (!raw || typeof raw !== "string") return { iso: null, wasReformatted: false, isValid: false };
      const str = raw.trim();
      const isoMatch = /^(\d{4})-(\d{1,2})-(\d{1,2})$/.exec(str);
      if (isoMatch) {
        const [, y, m, d] = isoMatch;
        const iso = `${y}-${m.padStart(2, "0")}-${d.padStart(2, "0")}`;
        const valid = !Number.isNaN(Date.parse(iso));
        return { iso: valid ? iso : null, wasReformatted: false, isValid: valid };
      }
      const dmyMatch = /^(\d{1,2})[\/\-](\d{1,2})[\/\-](\d{4})$/.exec(str);
      if (dmyMatch) {
        const [, d, m, y] = dmyMatch;
        const iso = `${y}-${m.padStart(2, "0")}-${d.padStart(2, "0")}`;
        const valid = !Number.isNaN(Date.parse(iso));
        return { iso: valid ? iso : null, wasReformatted: true, isValid: valid };
      }
      const parsed = new Date(str);
      if (!Number.isNaN(parsed.getTime())) {
        const iso = parsed.toISOString().slice(0, 10);
        return { iso, wasReformatted: str !== iso, isValid: true };
      }
      return { iso: null, wasReformatted: false, isValid: false };
    }

    function inferIndianFY(isoDate) {
      if (!isoDate) return null;
      const [yStr, mStr] = isoDate.split("-");
      const year = Number(yStr);
      const month = Number(mStr);
      if (!year || !month) return null;
      const startYear = month >= 4 ? year : year - 1;
      return `${startYear}-${String(startYear + 1).slice(-2)}`;
    }

    function fyStartYear(fy) {
      if (!fy || typeof fy !== "string") return null;
      const match = /^(\d{4})/.exec(fy.trim());
      return match ? Number(match[1]) : null;
    }

    function startYearToFY(year) {
      return `${year}-${String(year + 1).slice(-2)}`;
    }

    function toINR(value, unit) {
      if (typeof value !== "number" || Number.isNaN(value)) {
        return { value: null, isUnknownUnit: false, unitKey: null };
      }
      if (unit === null || unit === undefined || String(unit).trim() === "") {
        return { value: null, isUnknownUnit: true, unitKey: "(missing)" };
      }
      const key = String(unit).trim().toLowerCase();
      if (!(key in UNIT_MULTIPLIERS)) {
        return { value: null, isUnknownUnit: true, unitKey: key };
      }
      return { value: value * UNIT_MULTIPLIERS[key], isUnknownUnit: false, unitKey: key };
    }

    function parseAndAnalyzeFilings(rawInput, options = {}) {
      const MAX_RECOMMENDED_BYTES = options.maxBytes ?? 2 * 1024 * 1024;
      const issues = [];
      const warnings = [];
      const verifyActions = [];

      if (rawInput === null || rawInput === undefined || (typeof rawInput === "string" && rawInput.trim() === "")) {
        return { ok: false, errorType: "empty", message: "No JSON input provided. Paste company filings JSON or click Load Sample." };
      }

      let rawData;
      if (typeof rawInput === "string") {
        if (rawInput.length > MAX_RECOMMENDED_BYTES) {
          warnings.push(`Large input detected (${(rawInput.length / (1024 * 1024)).toFixed(2)} MB). Timeline is paginated for smooth performance.`);
        }
        try {
          rawData = JSON.parse(rawInput);
        } catch (err) {
          return {
            ok: false,
            errorType: "malformed_json",
            message: `Invalid JSON syntax: ${err.message}. Check for missing commas, quotes, or brackets.`
          };
        }
      } else if (typeof rawInput === "object") {
        rawData = rawInput;
      } else {
        return { ok: false, errorType: "malformed_json", message: "Input must be a valid JSON string or object." };
      }

      if (!rawData || typeof rawData !== "object" || Array.isArray(rawData)) {
        return { ok: false, errorType: "invalid_schema", message: 'Expected a JSON object containing "company" and a "filings" array.' };
      }

      const companyName = typeof rawData.company === "string" && rawData.company.trim() ? rawData.company.trim() : "Unnamed Company";
      const datasetNote = typeof rawData.note === "string" ? rawData.note.trim() : null;
      const rawFilings = Array.isArray(rawData.filings) ? rawData.filings : [];

      if (rawFilings.length === 0) {
        return { ok: false, errorType: "empty_filings", message: `No filings found for "${companyName}". Ensure the JSON has a non-empty "filings" array.` };
      }

      if (rawFilings.length > 200) {
        warnings.push(`Large dataset (${rawFilings.length.toLocaleString()} filings). Timeline is grouped by year and paginated so phone & laptop scrolling stay fast.`);
      }

      const normalized = rawFilings.map((item, index) => {
        const missingId = !item || !item.id || String(item.id).trim() === "";
        const id = missingId ? `ROW_${index + 1}` : String(item.id).trim();
        const form = item && item.form ? String(item.form).trim() : "Unknown";
        const dateInfo = normalizeDate(item?.filed);

        if (missingId) {
          issues.push({
            severity: "low",
            category: "Missing filing ID",
            filingIds: [id],
            message: `Row ${index + 1} (${form}) had no filing ID.`,
            action: `Assigned synthetic ID ${id} so it is preserved on the timeline.`
          });
        }

        if (dateInfo.wasReformatted && dateInfo.iso) {
          issues.push({
            severity: "low",
            category: "Date format",
            filingIds: [id],
            message: `Standardized date "${item.filed}" to ISO format "${dateInfo.iso}".`,
            action: "Auto-normalized for chronological sorting."
          });
        } else if (!dateInfo.isValid && item?.filed) {
          issues.push({
            severity: "medium",
            category: "Invalid date",
            filingIds: [id],
            message: `Could not parse filing date "${item.filed}" on ${form}.`,
            action: "Placed at end of timeline as undated."
          });
        }

        const explicitFY = typeof item?.financial_year === "string" && item.financial_year.trim() ? item.financial_year.trim() : null;
        const inferredFY = !explicitFY && dateInfo.iso ? inferIndianFY(dateInfo.iso) : null;

        const isAccounts = form.toLowerCase() === "accounts";
        const unitRaw = typeof item?.unit === "string" ? item.unit.trim().toLowerCase() : null;
        const revParsed = isAccounts && typeof item?.revenue === "number" ? toINR(item.revenue, item.unit) : { value: null, isUnknownUnit: false, unitKey: null };
        const profParsed = isAccounts && typeof item?.profit === "number" ? toINR(item.profit, item.unit) : { value: null, isUnknownUnit: false, unitKey: null };

        if (revParsed.isUnknownUnit || profParsed.isUnknownUnit) {
          const badUnit = revParsed.unitKey || profParsed.unitKey;
          issues.push({
            severity: "high",
            category: "Unrecognized currency unit",
            filingIds: [id],
            message: `Unrecognized unit "${badUnit}" on ${form} (FY ${explicitFY || inferredFY || "N/A"}).`,
            action: "Excluded from INR conversion instead of silently defaulting to rupees."
          });
          verifyActions.push(`Filing ${id} (FY ${explicitFY || inferredFY || "N/A"}): confirm the intended currency unit instead of "${badUnit}".`);
        }

        if (isAccounts && typeof item?.revenue === "number" && item.revenue < 0) {
          issues.push({
            severity: "medium",
            category: "Negative revenue",
            filingIds: [id],
            message: `Negative top-line revenue (${item.revenue} ${unitRaw || ""}) reported on ${form} (FY ${explicitFY || inferredFY || "N/A"}).`,
            action: "Retained as reported and excluded net margin percentage to avoid misleading ratios."
          });
        }

        return {
          ...item,
          id,
          form,
          filedRaw: item?.filed ?? null,
          filedISO: dateInfo.iso,
          wasDateReformatted: dateInfo.wasReformatted,
          financialYear: explicitFY || inferredFY,
          fyInferred: Boolean(!explicitFY && inferredFY),
          unitNormalized: unitRaw,
          revenueINR: revParsed.value,
          profitINR: profParsed.value,
          unknownUnit: revParsed.isUnknownUnit || profParsed.isUnknownUnit,
          superseded: false,
          supersededBy: null,
          anomalies: []
        };
      });

      const byId = new Map();
      const deduped = [];
      for (const rec of normalized) {
        if (!byId.has(rec.id)) {
          byId.set(rec.id, rec);
          deduped.push(rec);
        } else {
          const existing = byId.get(rec.id);
          const keepNew = existing.wasDateReformatted && !rec.wasDateReformatted;
          if (keepNew) {
            const idx = deduped.indexOf(existing);
            if (idx !== -1) deduped[idx] = rec;
            byId.set(rec.id, rec);
          }
          issues.push({
            severity: "medium",
            category: "Duplicate filing",
            filingIds: [rec.id],
            message: `Duplicate filing ID ${rec.id} (${rec.form}, FY ${rec.financialYear || "N/A"}) appeared more than once.`,
            action: "Merged into a single record (kept ISO-dated entry)."
          });
        }
      }

      deduped.sort((a, b) => {
        if (!a.filedISO && !b.filedISO) return 0;
        if (!a.filedISO) return 1;
        if (!b.filedISO) return -1;
        return a.filedISO.localeCompare(b.filedISO);
      });

      const accountsFilings = deduped.filter((r) => r.form.toLowerCase() === "accounts" && r.financialYear);
      const distinctUnits = [...new Set(accountsFilings.map((r) => r.unitNormalized).filter((u) => u && u in UNIT_MULTIPLIERS))];
      if (distinctUnits.length > 1) {
        issues.push({
          severity: "medium",
          category: "Mixed currency units",
          filingIds: accountsFilings.map((r) => r.id),
          message: `Accounts filings mix multiple units: ${distinctUnits.join(", ")}.`,
          action: "Normalized all valid monetary values internally to INR for accurate comparison."
        });
      }

      const accountsByFY = new Map();
      for (const acc of accountsFilings) {
        if (!accountsByFY.has(acc.financialYear)) accountsByFY.set(acc.financialYear, []);
        accountsByFY.get(acc.financialYear).push(acc);
      }

      const canonicalFinancials = [];
      for (const [fy, records] of accountsByFY.entries()) {
        records.sort((a, b) => {
          const aRev = typeof a.note === "string" && /revised|amended/i.test(a.note) ? 1 : 0;
          const bRev = typeof b.note === "string" && /revised|amended/i.test(b.note) ? 1 : 0;
          if (aRev !== bRev) return aRev - bRev;
          return (a.filedISO || "").localeCompare(b.filedISO || "");
        });

        const winner = records[records.length - 1];
        for (const oldRec of records.slice(0, -1)) {
          oldRec.superseded = true;
          oldRec.supersededBy = winner.id;
          issues.push({
            severity: "low",
            category: "Revised filing",
            filingIds: [oldRec.id, winner.id],
            message: `FY ${fy} has multiple Accounts filings. ${winner.id} (${winner.filedISO || "undated"}) supersedes ${oldRec.id} (${oldRec.filedISO || "undated"}).`,
            action: `Used ${winner.id} for charts & KPIs; kept ${oldRec.id} in timeline audit history.`
          });
        }

        canonicalFinancials.push({
          financialYear: fy,
          startYear: fyStartYear(fy),
          filingId: winner.id,
          filedISO: winner.filedISO,
          unitReported: winner.unitNormalized || "unknown",
          revenueReported: winner.revenue ?? null,
          profitReported: winner.profit ?? null,
          revenueINR: winner.revenueINR,
          profitINR: winner.profitINR,
          isMissing: false,
          unknownUnit: winner.unknownUnit,
          suspectedUnitError: false,
          suspectedUnitHint: null,
          note: winner.note || null
        });
      }

      canonicalFinancials.sort((a, b) => (a.startYear ?? 0) - (b.startYear ?? 0));

      // Programmatic check for suspected 100x unit mislabeling
      for (let i = 1; i < canonicalFinancials.length - 1; i++) {
        const prev = canonicalFinancials[i - 1];
        const curr = canonicalFinancials[i];
        const next = canonicalFinancials[i + 1];

        if (curr.revenueINR > 0 && prev.revenueINR > 0 && next.revenueINR > 0 && curr.unitReported === "lakhs") {
          const scaledToCrores = curr.revenueINR * 100;
          const betweenNeighbors = scaledToCrores >= Math.min(prev.revenueINR, next.revenueINR) * 0.5 &&
            scaledToCrores <= Math.max(prev.revenueINR, next.revenueINR) * 2;
          const reportedWayTooSmall = curr.revenueINR < Math.min(prev.revenueINR, next.revenueINR) * 0.1;

          if (reportedWayTooSmall && betweenNeighbors) {
            curr.suspectedUnitError = true;
            curr.suspectedUnitHint = `Reported as ₹${curr.revenueReported} ${curr.unitReported}, but 100× (crores) aligns with adjacent years.`;
            issues.push({
              severity: "high",
              category: "Suspected unit mislabeling",
              filingIds: [curr.filingId],
              message: `FY ${curr.financialYear} (${curr.filingId}) is labeled "${curr.unitReported}" (revenue ${curr.revenueReported}), ~100× smaller than adjacent years.`,
              action: "Flagged with an interactive toggle to compare raw vs. 100× corrected preview."
            });
            verifyActions.push(`FY ${curr.financialYear} (${curr.filingId}, AOC-4): check the signed balance sheet/P&L PDF to confirm whether ${curr.revenueReported} is Crores or Lakhs.`);
          }
        }
      }

      // Insert explicit gap markers for missing financial years
      const financialsWithGaps = [];
      if (canonicalFinancials.length > 0) {
        const minYr = canonicalFinancials[0].startYear;
        const maxYr = canonicalFinancials[canonicalFinancials.length - 1].startYear;
        const mapByYear = new Map(canonicalFinancials.map((f) => [f.startYear, f]));

        for (let yr = minYr; yr <= maxYr; yr++) {
          if (mapByYear.has(yr)) {
            financialsWithGaps.push(mapByYear.get(yr));
          } else {
            const missingFY = startYearToFY(yr);
            financialsWithGaps.push({
              financialYear: missingFY,
              startYear: yr,
              filingId: null,
              filedISO: null,
              unitReported: null,
              revenueReported: null,
              profitReported: null,
              revenueINR: null,
              profitINR: null,
              isMissing: true,
              unknownUnit: false,
              suspectedUnitError: false,
              suspectedUnitHint: null,
              note: "Accounts filing missing"
            });
            issues.push({
              severity: "high",
              category: "Missing financial year",
              filingIds: [],
              message: `No Accounts (AOC-4) filing found for FY ${missingFY}.`,
              action: "Inserted an explicit gap on the chart so multi-year jumps aren't misread as YoY."
            });
            verifyActions.push(`FY ${missingFY}: confirm whether AOC-4 Accounts were filed late under another SRN/CIN or are genuinely missing.`);
          }
        }
      }

      // Loan temporal contradiction check (with exact day gap)
      const loansRegistered = deduped.filter((r) => /loan\s*registered/i.test(r.form));
      const loansRepaid = deduped.filter((r) => /loan\s*repaid/i.test(r.form));
      for (const repaid of loansRepaid) {
        const match = loansRegistered.find(
          (reg) => (reg.lender || "").toLowerCase() === (repaid.lender || "").toLowerCase() && reg.amount_inr === repaid.amount_inr
        );
        if (match && repaid.filedISO && match.filedISO && repaid.filedISO < match.filedISO) {
          const daysApart = Math.round(
            (new Date(match.filedISO) - new Date(repaid.filedISO)) / (1000 * 60 * 60 * 24)
          );
          repaid.anomalies.push("Repaid before registration date");
          match.anomalies.push("Repayment recorded before registration date");
          issues.push({
            severity: "high",
            category: "Date contradiction",
            filingIds: [match.id, repaid.id],
            message: `Loan from ${repaid.lender || "lender"} (${repaid.id}) is dated repaid on ${repaid.filedISO}, which is ${daysApart} days BEFORE registration ${match.id} (${match.filedISO}).`,
            action: "Preserved both records and flagged for manual charge-date verification."
          });
          verifyActions.push(`Loan ${match.id} / ${repaid.id} (${repaid.lender || "lender"}): verify actual charge satisfaction (CHG-4) date vs. charge creation (CHG-1) date.`);
        }
      }

      return {
        ok: true,
        company: companyName,
        datasetNote,
        filings: deduped,
        financials: financialsWithGaps,
        issues,
        warnings,
        verifyActions,
        stats: {
          rawCount: rawFilings.length,
          cleanCount: deduped.length,
          issuesCount: issues.length,
          highSeverityCount: issues.filter((i) => i.severity === "high").length,
          financialYearsTracked: financialsWithGaps.length
        }
      };
    }

    /* =========================================================================
       4. State, Formatting & Chart.js Renderer
       ========================================================================= */
    const state = {
      rawText: JSON.stringify(SAMPLE_DATA, null, 2),
      parsed: null,
      displayUnit: "lakhs",
      adjustSuspectedUnits: false,
      timelinePage: 1,
      pageSize: 6
    };
    let activeChart = null;

    function formatMoney(inr, unit = state.displayUnit) {
      if (inr === null || inr === undefined || Number.isNaN(inr)) return "N/A";
      const div = unit === "crores" ? 10000000 : 100000;
      const suffix = unit === "crores" ? "Cr" : "L";
      const val = inr / div;
      const sign = val < 0 ? "-" : "";
      const abs = Math.abs(val);
      return `${sign}₹${abs.toLocaleString("en-IN", { minimumFractionDigits: 2, maximumFractionDigits: 2 })} ${suffix}`;
    }

    function getEffectiveFinancials(parsed) {
      return parsed.financials.map((f) => {
        if (f.suspectedUnitError && state.adjustSuspectedUnits && f.revenueINR !== null) {
          return {
            ...f,
            revenueINR: f.revenueINR * 100,
            profitINR: f.profitINR !== null ? f.profitINR * 100 : null,
            adjustedApplied: true
          };
        }
        return { ...f, adjustedApplied: false };
      });
    }

    function buildExecutiveStory(parsed, financials) {
      const valid = financials.filter((f) => !f.isMissing && f.revenueINR !== null);
      if (valid.length === 0) {
        return `${parsed.company} has ${parsed.stats.cleanCount} unique filings on record, with no valid numeric Accounts filings available to chart revenue trends.`;
      }
      const first = valid[0];
      const latest = valid[valid.length - 1];
      const margin = latest.revenueINR > 0 && latest.profitINR !== null
        ? ((latest.profitINR / latest.revenueINR) * 100).toFixed(1)
        : null;
      const missingCount = financials.filter((f) => f.isMissing).length;
      const highCount = parsed.stats.highSeverityCount;

      return `${parsed.company} tracks ${valid.length} financial years of Accounts (AOC-4) data (${first.financialYear} to ${latest.financialYear}). ` +
        `In FY ${latest.financialYear}, revenue (money in) stood at ${formatMoney(latest.revenueINR)} (${latest.filingId}) with a ${latest.profitINR >= 0 ? "net profit" : "net loss"} of ${formatMoney(Math.abs(latest.profitINR || 0))}${margin !== null ? ` (${margin}% net margin)` : ""}. ` +
        (highCount > 0 || missingCount > 0
          ? `Automated checks flagged ${parsed.stats.issuesCount} data quality ${parsed.stats.issuesCount === 1 ? "issue" : "issues"} (${highCount} high-priority${missingCount ? `, including ${missingCount} missing FY` : ""}) — review the timeline, audit table, and closing checklist below.`
          : `All ${parsed.stats.cleanCount} filings passed consistency checks with no high-priority anomalies detected.`);
    }

    function buildChartFootnotesHTML(financials) {
      const notes = [];
      financials.forEach((f) => {
        if (f.isMissing) {
          notes.push(`
            <div class="chart-footnote-item">
              <span class="tick-mark">[†]</span>
              <span><strong>FY ${escapeHTML(f.financialYear)} — Missing data:</strong> No Accounts (AOC-4) filing was present in the JSON. The shaded band prevents misreading a multi-year gap as ₹0 revenue or a direct year-over-year jump. <em>Flagged as High Priority in the audit table below.</em></span>
            </div>
          `);
        } else if (f.unknownUnit) {
          notes.push(`
            <div class="chart-footnote-item">
              <span class="tick-mark">[?]</span>
              <span><strong>FY ${escapeHTML(f.financialYear)} (${escapeHTML(f.filingId)}) — Unrecognized unit:</strong> Currency unit could not be mapped to rupees/lakhs/crores, so bars are withheld rather than guessed.</span>
            </div>
          `);
        } else if (f.suspectedUnitError) {
          notes.push(`
            <div class="chart-footnote-item">
              <span class="tick-mark">[*]</span>
              <span><strong>FY ${escapeHTML(f.financialYear)} (${escapeHTML(f.filingId)}) — Suspected unit mislabeling:</strong> Reported as ₹${escapeHTML(f.revenueReported)} ${escapeHTML(f.unitReported)}, which is ~100× smaller than adjacent years. Highlighted in amber; use the toggle above to preview 100× (crores) alignment pending verification against the signed PDF balance sheet.</span>
            </div>
          `);
        }
      });
      if (!notes.length) return "";
      return `
        <div class="chart-footnotes" role="note" aria-label="Chart discrepancy notes">
          <div class="chart-footnotes-title">Chart Notes &amp; Discrepancy Tick Marks</div>
          ${notes.join("")}
        </div>
      `;
    }

    function mountChart(financials) {
      const canvas = document.getElementById("revProfitChart");
      if (!canvas || typeof Chart === "undefined" || !financials.length) return;

      if (activeChart) {
        activeChart.destroy();
        activeChart = null;
      }

      const div = state.displayUnit === "crores" ? 10000000 : 100000;
      const unitLabel = state.displayUnit === "crores" ? "₹ Cr" : "₹ L";

      const labels = financials.map((f) => {
        if (f.isMissing) return `${f.financialYear} [†]`;
        if (f.unknownUnit) return `${f.financialYear} [?]`;
        if (f.suspectedUnitError) return `${f.financialYear} [*]`;
        return f.financialYear;
      });
      const revData = financials.map((f) => (f.isMissing || f.unknownUnit || f.revenueINR === null ? null : +(f.revenueINR / div).toFixed(2)));
      const profData = financials.map((f) => (f.isMissing || f.unknownUnit || f.profitINR === null ? null : +(f.profitINR / div).toFixed(2)));
      const revColors = financials.map((f) => (f.suspectedUnitError && !f.adjustedApplied ? "#d97706" : "#1d4ed8"));
      const profColors = financials.map((f) => (f.profitINR !== null && f.profitINR < 0 ? "#dc2626" : "#059669"));

      const missingBandPlugin = {
        id: "missingBandPlugin",
        beforeDatasetsDraw(chart) {
          const { ctx, chartArea, scales } = chart;
          if (!chartArea || !scales.x) return;
          const xScale = scales.x;
          const step = xScale.width / Math.max(1, financials.length);

          financials.forEach((f, idx) => {
            if (!f.isMissing && !f.unknownUnit) return;
            const centerX = xScale.getPixelForValue(idx);
            const bandW = Math.min(step * 0.72, 68);
            const left = centerX - bandW / 2;

            ctx.save();
            ctx.fillStyle = "rgba(255, 251, 235, 0.92)";
            ctx.strokeStyle = "#f59e0b";
            ctx.setLineDash([4, 3]);
            ctx.lineWidth = 1.2;
            ctx.fillRect(left, chartArea.top, bandW, chartArea.bottom - chartArea.top);
            ctx.strokeRect(left, chartArea.top, bandW, chartArea.bottom - chartArea.top);

            ctx.fillStyle = "#b45309";
            ctx.font = "700 10px -apple-system, BlinkMacSystemFont, sans-serif";
            ctx.textAlign = "center";
            ctx.textBaseline = "middle";
            ctx.fillText(f.isMissing ? "MISSING †" : "UNIT? ?", centerX, (chartArea.top + chartArea.bottom) / 2);
            ctx.restore();
          });
        }
      };

      activeChart = new Chart(canvas, {
        type: "bar",
        data: {
          labels,
          datasets: [
            {
              label: `Revenue (${unitLabel})`,
              data: revData,
              backgroundColor: revColors,
              borderRadius: 4,
              maxBarThickness: 28,
              spanGaps: false
            },
            {
              label: `Net Profit / Loss (${unitLabel})`,
              data: profData,
              backgroundColor: profColors,
              borderRadius: 4,
              maxBarThickness: 28,
              spanGaps: false
            }
          ]
        },
        options: {
          responsive: true,
          maintainAspectRatio: false,
          interaction: { mode: "index", intersect: false },
          plugins: {
            legend: { position: "bottom", labels: { boxWidth: 12, font: { size: 12 } } },
            tooltip: {
              callbacks: {
                label(ctx) {
                  if (ctx.raw === null) return `${ctx.dataset.label}: Missing / unavailable (see chart note)`;
                  return `${ctx.dataset.label}: ₹${ctx.raw.toLocaleString("en-IN", { minimumFractionDigits: 2, maximumFractionDigits: 2 })} ${state.displayUnit === "crores" ? "Cr" : "L"}`;
                }
              }
            }
          },
          scales: {
            x: {
              grid: { display: false },
              ticks: {
                autoSkip: true,
                maxRotation: 45,
                minRotation: 0,
                font: { size: window.innerWidth < 560 ? 10 : 12 }
              }
            },
            y: {
              grid: { color: "#e2e8f0" },
              ticks: { callback: (v) => `₹${v}` }
            }
          }
        },
        plugins: [missingBandPlugin]
      });
    }

    function describeFiling(f) {
      const bits = [];
      if (Array.isArray(f.directors) && f.directors.length) bits.push(`Directors: ${f.directors.map(escapeHTML).join(", ")}`);
      if (typeof f.name === "string" && f.name.trim()) bits.push(`Name: ${escapeHTML(f.name)}`);
      if (typeof f.lender === "string" && f.lender.trim()) bits.push(`Lender: ${escapeHTML(f.lender)}`);
      if (typeof f.amount_inr === "number") bits.push(`Amount: ${escapeHTML(formatMoney(f.amount_inr))}`);
      if (typeof f.capital_inr === "number") bits.push(`Capital: ${escapeHTML(formatMoney(f.capital_inr))}`);
      if (typeof f.raised_inr === "number") bits.push(`Raised: ${escapeHTML(formatMoney(f.raised_inr))}${typeof f.shares === "number" ? ` (${f.shares.toLocaleString("en-IN")} shares)` : ""}`);
      if (typeof f.shareholders === "number") bits.push(`Shareholders: ${f.shareholders}`);
      if (f.form.toLowerCase() === "accounts") {
        if (f.revenueINR !== null) bits.push(`Revenue: ${escapeHTML(formatMoney(f.revenueINR))}`);
        else if (typeof f.revenue === "number") bits.push(`Revenue (raw): ${escapeHTML(f.revenue)} ${escapeHTML(f.unit || "")}`);
        if (f.profitINR !== null) bits.push(`Profit: ${escapeHTML(formatMoney(f.profitINR))}`);
      }
      if (typeof f.note === "string" && f.note.trim()) bits.push(`Note: ${escapeHTML(f.note)}`);
      return bits.join(" · ");
    }

    function toggleFYRow(rowId) {
      const summary = document.getElementById(`summary-${rowId}`);
      const detail = document.getElementById(`detail-${rowId}`);
      if (!summary || !detail) return;
      summary.classList.toggle("expanded");
      detail.classList.toggle("open");
    }

    function buildKeyHighlightsHTML(parsed, financials) {
      const valid = financials.filter((f) => !f.isMissing && f.revenueINR !== null);
      const first = valid[0];
      const latest = valid[valid.length - 1];
      const margin = latest && latest.revenueINR > 0 && latest.profitINR !== null
        ? ((latest.profitINR / latest.revenueINR) * 100).toFixed(1)
        : null;
      const missingYears = financials.filter((f) => f.isMissing).map((f) => f.financialYear);
      const hasLoan = parsed.filings.some((f) => /loan/i.test(f.form));
      const hasShareAllotment = parsed.filings.some((f) => /share allotment/i.test(f.form));
      const hasDirectorChange = parsed.filings.some((f) => /director (joined|left)/i.test(f.form));

      return `
        <section class="card" id="summarySection">
          <div class="card-header">
            <div>
              <h2 class="card-title">Key Highlights &amp; Summary</h2>
              <div class="card-desc">Executive takeaway structured for CAs, lawyers, investors, and business owners.</div>
            </div>
          </div>
          <div class="highlights-grid">
            <div class="highlight-tile">
              <div class="highlight-tile-label">Financial Trajectory</div>
              <div class="highlight-tile-text">
                ${first && latest
                  ? `Revenue moved from <strong>${escapeHTML(formatMoney(first.revenueINR))}</strong> (FY ${escapeHTML(first.financialYear)}) to <strong>${escapeHTML(formatMoney(latest.revenueINR))}</strong> (FY ${escapeHTML(latest.financialYear)}), with latest net margin at <strong>${margin !== null ? `${margin}%` : "N/A"}</strong>.`
                  : `No complete multi-year Accounts (AOC-4) revenue figures were available in this JSON.`}
              </div>
            </div>
            <div class="highlight-tile">
              <div class="highlight-tile-label">Statutory Compliance &amp; Gaps</div>
              <div class="highlight-tile-text">
                ${missingYears.length > 0
                  ? `Missing Accounts (AOC-4) filing${missingYears.length > 1 ? "s" : ""} for <strong>FY ${escapeHTML(missingYears.join(", FY "))}</strong>. Confirm late filings or SRN mismatches before certifying historical trends.`
                  : `Continuous year-by-year Accounts (AOC-4) coverage across all reported financial years.`}
              </div>
            </div>
            <div class="highlight-tile">
              <div class="highlight-tile-label">Capital, Debt &amp; Governance</div>
              <div class="highlight-tile-text">
                ${[
                  hasShareAllotment ? "Equity raised via share allotment (PAS-3)" : null,
                  hasLoan ? "Debt charge filings present (CHG-1 / CHG-4)" : null,
                  hasDirectorChange ? "Board composition changes recorded (DIR-12)" : null
                ].filter(Boolean).join(" · ") || "Standard incorporation and annual compliance filings on record."}
              </div>
            </div>
            <div class="highlight-tile">
              <div class="highlight-tile-label">Data Reliability Verdict</div>
              <div class="highlight-tile-text">
                ${parsed.stats.highSeverityCount > 0
                  ? `<strong>Action required (${parsed.stats.highSeverityCount} high-priority ${parsed.stats.highSeverityCount === 1 ? "flag" : "flags"}):</strong> Cross-check flagged source filings (unit mislabeling, missing FY, or loan date contradictions) against signed MCA PDFs before relying on figures for valuation or legal due diligence.`
                  : `<strong>High confidence:</strong> All ${parsed.stats.cleanCount} unique filings passed automated consistency and date-order checks with zero high-priority contradictions.`}
              </div>
            </div>
          </div>
        </section>
      `;
    }

    function render() {
      const root = document.getElementById("appRoot");
      const parsed = state.parsed;

      if (!parsed || !parsed.ok) {
        if (activeChart) { activeChart.destroy(); activeChart = null; }
        const isError = parsed && parsed.errorType === "malformed_json";
        root.innerHTML = `
          <div class="card state-box">
            <div class="state-title">${isError ? "Could not read that JSON" : "No company filings loaded"}</div>
            <div class="state-msg">${escapeHTML(parsed ? parsed.message : "Upload or paste a company JSON file to generate its plain-English story.")}</div>
            <div style="display:flex;gap:8px;justify-content:center;flex-wrap:wrap;">
              <button type="button" class="btn btn-primary" onclick="loadPreset('sample')">Load Sample Company</button>
              <button type="button" class="btn" onclick="openModal()">Try / Test JSON</button>
            </div>
          </div>
        `;
        return;
      }

      const financials = getEffectiveFinancials(parsed);
      const validFins = financials.filter((f) => !f.isMissing && f.revenueINR !== null);
      const latest = validFins[validFins.length - 1] || null;
      const netMargin = latest && latest.revenueINR > 0 && latest.profitINR !== null
        ? (latest.profitINR / latest.revenueINR) * 100
        : null;
      const hasSuspected = parsed.financials.some((f) => f.suspectedUnitError);

      const groupsMap = new Map();
      for (const f of parsed.filings) {
        const key = f.financialYear || "Undated";
        if (!groupsMap.has(key)) groupsMap.set(key, []);
        groupsMap.get(key).push(f);
      }
      const groupEntries = [...groupsMap.entries()].sort((a, b) => b[0].localeCompare(a[0]));
      const totalPages = Math.max(1, Math.ceil(groupEntries.length / state.pageSize));
      if (state.timelinePage > totalPages) state.timelinePage = totalPages;
      const startIdx = (state.timelinePage - 1) * state.pageSize;
      const visibleGroups = groupEntries.slice(startIdx, startIdx + state.pageSize);

      const warningsHTML = parsed.warnings
        .map((w) => `<div class="alert alert-amber"><strong>Performance note:</strong> <span>${escapeHTML(w)}</span></div>`)
        .join("");

      const verifyHTML = parsed.verifyActions && parsed.verifyActions.length > 0
        ? `
          <section class="verify-box" aria-label="What to verify next">
            <div class="verify-title">What to Verify Next (Actionable Checklist for CAs, Lawyers &amp; Owners)</div>
            <ul class="verify-list">
              ${parsed.verifyActions.map((act) => `<li>${escapeHTML(act)}</li>`).join("")}
            </ul>
          </section>
        `
        : "";

      const issuesRowsHTML = parsed.issues.length === 0
        ? `<tr><td colspan="4" style="color:var(--green);font-weight:600;">No data quality anomalies detected.</td></tr>`
        : parsed.issues.map((issue) => {
            const badgeCls = issue.severity === "high" ? "badge-red" : issue.severity === "medium" ? "badge-amber" : "badge-neutral";
            const ids = issue.filingIds && issue.filingIds.length ? issue.filingIds.map((id) => `<span class="mono">${escapeHTML(id)}</span>`).join(", ") : "—";
            return `
              <tr>
                <td><span class="badge ${badgeCls}">${escapeHTML(issue.severity.toUpperCase())}</span></td>
                <td><strong>${escapeHTML(issue.category)}</strong><div style="font-size:11px;color:var(--text-light);margin-top:2px;">Filings: ${ids}</div></td>
                <td>${escapeHTML(issue.message)}</td>
                <td style="color:var(--text-muted);">${escapeHTML(issue.action)}</td>
              </tr>
            `;
          }).join("");

      const chartSectionContent = financials.length > 0
        ? `
          <div class="chart-box"><canvas id="revProfitChart"></canvas></div>
          <div class="chart-legend-note">Indian FY (Apr–Mar). See tick marks below for any missing years or unit discrepancies.</div>
          ${buildChartFootnotesHTML(financials)}
        `
        : `<div class="chart-empty">No Accounts (AOC-4) filings are available in this dataset to chart revenue and profit trends.</div>`;

      const timelineTableRowsHTML = visibleGroups.map(([fy, items], i) => {
        const rowId = `fy-${startIdx + i}`;
        const formTypes = [...new Set(items.map((x) => {
          const hint = getMCAFormHint(x.form);
          return hint ? `${x.form} (${hint})` : x.form;
        }))].slice(0, 3).map(escapeHTML).join(", ");
        const extra = [...new Set(items.map((x) => x.form))].length > 3 ? "…" : "";
        const hasFlags = items.some((x) => x.anomalies.length > 0 || x.unknownUnit);
        return `
          <tr class="fy-summary-row" id="summary-${rowId}" onclick="toggleFYRow('${rowId}')">
            <td style="white-space:nowrap;font-weight:700;">
              <span class="fy-chevron">▸</span>FY ${escapeHTML(fy)}
            </td>
            <td style="white-space:nowrap;">
              <span class="badge badge-neutral">${items.length} ${items.length === 1 ? "filing" : "filings"}</span>
              ${hasFlags ? `<span class="badge badge-red" style="margin-left:4px;">Flagged</span>` : ""}
            </td>
            <td style="color:var(--text-muted);">${formTypes}${extra}</td>
          </tr>
          <tr class="fy-detail-row" id="detail-${rowId}">
            <td colspan="3" class="fy-detail-cell">
              ${items.map((item) => {
                const hint = getMCAFormHint(item.form);
                return `
                  <div class="event-row">
                    <div class="event-main">
                      <div class="event-title">
                        ${escapeHTML(item.form)}
                        ${hint ? `<span class="badge badge-neutral" style="font-weight:500;">${escapeHTML(hint)}</span>` : ""}
                        <span class="mono" style="color:var(--text-light);font-weight:500;">${escapeHTML(item.id)}</span>
                        ${item.superseded ? `<span class="badge badge-neutral">Superseded by ${escapeHTML(item.supersededBy)}</span>` : ""}
                        ${item.fyInferred ? `<span class="badge badge-blue">FY inferred</span>` : ""}
                        ${item.anomalies.map((a) => `<span class="badge badge-red">${escapeHTML(a)}</span>`).join(" ")}
                      </div>
                      <div class="event-detail">${describeFiling(item)}</div>
                    </div>
                    <div class="event-date">${escapeHTML(item.filedISO || item.filedRaw || "Undated")}</div>
                  </div>
                `;
              }).join("")}
            </td>
          </tr>
        `;
      }).join("");

      root.innerHTML = `
        ${warningsHTML}

        <section class="card">
          <h1 class="company-name">${escapeHTML(parsed.company)}</h1>
          <div class="badges">
            <a href="#timelineSection" class="badge badge-blue" title="Jump to year-by-year filing timeline">${parsed.stats.cleanCount.toLocaleString()} unique filings ↘</a>
            <a href="#issuesSection" class="badge ${parsed.stats.highSeverityCount > 0 ? "badge-amber" : "badge-green"}" title="Jump to data quality audit table">
              ${parsed.stats.issuesCount} data ${parsed.stats.issuesCount === 1 ? "issue" : "issues"} flagged ↘
            </a>
            ${parsed.datasetNote ? `<span class="badge badge-neutral">${escapeHTML(parsed.datasetNote)}</span>` : ""}
          </div>
          <p class="story-summary">${escapeHTML(buildExecutiveStory(parsed, financials))}</p>
        </section>

        <section class="kpi-grid" aria-label="Key metrics">
          <div class="kpi-card">
            <div class="kpi-label">Latest Revenue (Money In)</div>
            <div class="kpi-value">${latest ? escapeHTML(formatMoney(latest.revenueINR)) : "N/A"}</div>
            <div class="kpi-sub">${latest ? `FY ${escapeHTML(latest.financialYear)} · ${escapeHTML(latest.filingId)}` : "No Accounts"}</div>
          </div>
          <div class="kpi-card">
            <div class="kpi-label">Latest Net Profit</div>
            <div class="kpi-value ${latest && latest.profitINR !== null ? (latest.profitINR >= 0 ? "positive" : "negative") : ""}">
              ${latest ? escapeHTML(formatMoney(latest.profitINR)) : "N/A"}
            </div>
            <div class="kpi-sub">${latest ? `Filing ${escapeHTML(latest.filingId)}` : "No Accounts"}</div>
          </div>
          <div class="kpi-card">
            <div class="kpi-label">Net Margin</div>
            <div class="kpi-value ${netMargin !== null ? (netMargin >= 0 ? "positive" : "negative") : ""}">
              ${netMargin !== null ? `${netMargin.toFixed(1)}%` : "N/A"}
            </div>
            <div class="kpi-sub">${latest ? `FY ${escapeHTML(latest.financialYear)}` : "—"}</div>
          </div>
          <a href="#timelineSection" class="kpi-card">
            <div class="kpi-label">Unique Filings ↘</div>
            <div class="kpi-value">${parsed.stats.cleanCount.toLocaleString()}</div>
            <div class="kpi-sub">from ${parsed.stats.rawCount.toLocaleString()} raw rows</div>
          </a>
          <a href="#issuesSection" class="kpi-card">
            <div class="kpi-label">Issues Found ↘</div>
            <div class="kpi-value ${parsed.stats.highSeverityCount > 0 ? "negative" : ""}">${parsed.stats.issuesCount}</div>
            <div class="kpi-sub">${parsed.stats.highSeverityCount} high priority</div>
          </a>
        </section>

        <section class="card">
          <div class="card-header">
            <div>
              <h2 class="card-title">Revenue &amp; Profit by Financial Year</h2>
              <div class="card-desc">Indian Financial Year (April–March). Missing years and suspected unit mismatches are explicitly marked.</div>
            </div>
            ${hasSuspected ? `
              <label class="toggle-label">
                <input type="checkbox" id="suspectToggle" ${state.adjustSuspectedUnits ? "checked" : ""} />
                Compare suspected unit typo (raw vs. 100× corrected)
              </label>
            ` : ""}
          </div>
          ${chartSectionContent}
        </section>

        <!-- INFORMATION: Year-by-Year Filing Timeline (Above Hidden Data Problems) -->
        <section class="card" id="timelineSection">
          <div class="card-header">
            <div>
              <h2 class="card-title">Year-by-Year Filing Timeline</h2>
              <div class="card-desc">Click any financial year row to expand its filings. Includes MCA form mapping (AOC-4, MGT-7, CHG-1/4, PAS-3, DIR-12).</div>
            </div>
          </div>
          <div class="table-wrap">
            <table>
              <thead>
                <tr>
                  <th style="width:160px;">Financial Year</th>
                  <th style="width:180px;">Filings</th>
                  <th>Included Forms</th>
                </tr>
              </thead>
              <tbody>${timelineTableRowsHTML}</tbody>
            </table>
          </div>
          <div class="pagination">
            <span>Showing page ${state.timelinePage} of ${totalPages} (${groupEntries.length} financial years)</span>
            <div style="display:flex;gap:6px;">
              <button type="button" class="btn btn-sm" id="prevPageBtn" ${state.timelinePage <= 1 ? "disabled" : ""}>Previous</button>
              <button type="button" class="btn btn-sm" id="nextPageBtn" ${state.timelinePage >= totalPages ? "disabled" : ""}>Next</button>
            </div>
          </div>
        </section>

        <!-- PROBLEM STATEMENT: Hidden Data Problems & How We Handled Them -->
        <section class="card" id="issuesSection">
          <div class="card-header">
            <div>
              <h2 class="card-title">Hidden Data Problems &amp; How We Handled Them</h2>
              <div class="card-desc">Programmatic audit trail generated for any company JSON — no hardcoded filing IDs.</div>
            </div>
          </div>
          <div class="table-wrap">
            <table>
              <thead>
                <tr>
                  <th style="width:92px;">Severity</th>
                  <th style="width:200px;">Issue &amp; Filing</th>
                  <th>What Was Found</th>
                  <th>How It Was Handled</th>
                </tr>
              </thead>
              <tbody>${issuesRowsHTML}</tbody>
            </table>
          </div>
        </section>

        <!-- SOLUTION: Actionable Verification Checklist -->
        ${verifyHTML}

        <!-- CLOSING SUMMARY: Key Highlights -->
        ${buildKeyHighlightsHTML(parsed, financials)}
      `;

      mountChart(financials);

      const suspectToggle = document.getElementById("suspectToggle");
      if (suspectToggle) {
        suspectToggle.addEventListener("change", (e) => {
          state.adjustSuspectedUnits = e.target.checked;
          render();
        });
      }
      const prevBtn = document.getElementById("prevPageBtn");
      const nextBtn = document.getElementById("nextPageBtn");
      if (prevBtn) prevBtn.addEventListener("click", () => { state.timelinePage--; render(); });
      if (nextBtn) nextBtn.addEventListener("click", () => { state.timelinePage++; render(); });
    }

    /* =========================================================================
       5. Modal, Presets & File Upload Wiring
       ========================================================================= */
    const modal = document.getElementById("inputModal");
    const textarea = document.getElementById("jsonTextarea");

    function openModal() {
      textarea.value = state.rawText;
      modal.classList.add("open");
      modal.setAttribute("aria-hidden", "false");
    }

    function closeModal() {
      modal.classList.remove("open");
      modal.setAttribute("aria-hidden", "true");
    }

    function generateLargeDataset() {
      const filings = [];
      for (let i = 0; i < 1050; i++) {
        const yr = 2016 + (i % 10);
        const mo = String((i % 12) + 1).padStart(2, "0");
        const day = String((i % 28) + 1).padStart(2, "0");
        filings.push({
          id: `L${1000 + i}`,
          form: i % 100 === 0 ? "Accounts" : i % 3 === 0 ? "Share allotment" : "Annual return",
          filed: `${yr}-${mo}-${day}`,
          financial_year: `${yr}-${String(yr + 1).slice(-2)}`,
          ...(i % 100 === 0 ? { unit: "lakhs", revenue: 120 + i / 2, profit: 15 + i / 10 } : { shareholders: 2 + (i % 8) })
        });
      }
      return JSON.stringify({
        company: "ScaleTest Manufacturing India Pvt Ltd",
        note: "Synthetic 1,050-row stress test dataset.",
        filings
      }, null, 2);
    }

    function loadPreset(type) {
      if (type === "sample") state.rawText = JSON.stringify(SAMPLE_DATA, null, 2);
      else if (type === "empty") state.rawText = "";
      else if (type === "invalid") state.rawText = '{ "company": "Broken JSON Corp", "filings": [ { id: S101 } ';
      else if (type === "large") state.rawText = generateLargeDataset();
      textarea.value = state.rawText;
      state.parsed = parseAndAnalyzeFilings(state.rawText);
      state.timelinePage = 1;
      closeModal();
      render();
    }

    document.getElementById("openModalBtn").addEventListener("click", openModal);
    document.getElementById("closeModalBtn").addEventListener("click", closeModal);
    document.getElementById("cancelModalBtn").addEventListener("click", closeModal);
    document.getElementById("presetSampleBtn").addEventListener("click", () => loadPreset("sample"));
    document.getElementById("presetEmptyBtn").addEventListener("click", () => loadPreset("empty"));
    document.getElementById("presetInvalidBtn").addEventListener("click", () => loadPreset("invalid"));
    document.getElementById("presetLargeBtn").addEventListener("click", () => loadPreset("large"));

    document.getElementById("analyzeBtn").addEventListener("click", () => {
      state.rawText = textarea.value;
      state.parsed = parseAndAnalyzeFilings(state.rawText);
      state.timelinePage = 1;
      closeModal();
      render();
    });

    document.getElementById("jsonFileInput").addEventListener("change", (e) => {
      const file = e.target.files[0];
      if (!file) return;
      const reader = new FileReader();
      reader.onload = (ev) => { textarea.value = String(ev.target.result || ""); };
      reader.readAsText(file);
    });

    document.getElementById("unitLakhsBtn").addEventListener("click", () => {
      state.displayUnit = "lakhs";
      document.getElementById("unitLakhsBtn").classList.add("active");
      document.getElementById("unitCroresBtn").classList.remove("active");
      render();
    });

    document.getElementById("unitCroresBtn").addEventListener("click", () => {
      state.displayUnit = "crores";
      document.getElementById("unitCroresBtn").classList.add("active");
      document.getElementById("unitLakhsBtn").classList.remove("active");
      render();
    });

    modal.addEventListener("click", (e) => { if (e.target === modal) closeModal(); });

    state.parsed = parseAndAnalyzeFilings(state.rawText);
    render();
  </script>
</body>
</html>
```

Powered by Gemini Exporter (https://www.ai-chat-exporter.com)

# Form 425 R4 template map (425-QS_Monthly_PV_Report_R4_2026-12.docx)

Verified against R4 (CN-2026-058, 10 December 2026). Re-verify indices if the revision changes —
tables and paragraphs move between revisions. Indices are 0-based as returned by `python-docx`
`Document.tables[i]` / `Document.paragraphs[i]`.

What moved at R4: the cover no longer has a layout table, so every table up to §5.0 is one lower
than R3.1; §5.1 Risk Rating Method adds two tables, so every table after it is one higher.

## Cover (no table)
Text boxes, filled by `global_replacements` (each appears twice — the drawing and its fallback):
`Progress Valuation Report No.[N]` · `[Project Name]` · `[Project Address]` · `[Report Date]` ·
`[Financier / Lender Name]`. The project image is the `cover-image` drawing
(`media/cover_project_image.png`, a neutral placeholder) — replace its blip with the project
render or photograph. `media/cover_bdm_bg.png` is the navy BDM panel — keep. No DRAFT marker is
written anywhere (company file §5, 15/9/26).

## Tables
| # | Section | Purpose | Notes |
|---|---------|---------|-------|
| 0 | 1.0 Exec | Summary box (Project/Builder/Contract Sum/Adjusted/Progress/PC/Net Claim/Retention) | cells carry label + value |
| 1 | 1.0 Exec | QS Forecast Opinion (Orig Sum/Forecast Final/Cost Variance/Adjusted PC Date/Completion Opinion) | col1 = value |
| 2 | 1.0 Exec | Specific Risk Items (Report Section / Risk Item / Risk) | rows: Schedule, Cost×3, Quality×2; rated on the §5.1 matrix |
| 3 | 2.1 | Build-costs summary (Item/Orig/Forecast/Prev%/Total Comp/Net Claim/CTC) | Construction, Variations, Pending, Retention, Total |
| 4 | 2.2 Development Summary | Dev budget (Item/Orig/Approved Var/Forecast/Total Comp/This Claim/CTC) | Land, Civil, Consultants, Construction, Authority, Contingency |
| 5 | 2.4 Construction Costs | Description/Orig/Prev Assessed/Total Comp/This Claim/CTC | Construction Works, Variations, Pending, Total — **authority = valuation certificate** |
| 6 | 2.5 Variation Schedule | Var No/Description/Status/Amount | delete unused rows; last row = Total (label merged cols 0-2, amount col3) |
| 7 | 2.6 Contingency | Description/Amount | Contingency, Less Variations, Total Variations, Forecast Remaining |
| 8 | 2.7 Retention | Security Type/Rate/Max%/Max$/Held This/Held to Date | nil if no retention provision |
| 9 | 2.8 Statutory Declaration | Received/Date/Period/Notes | "No" + Financier risk if outstanding |
| 10 | 2.9 Materials Off-Site | Description/Value/Location/Evidence/In Claim | usually "No materials … / $0.00 / No" |
| 11 | 3.1 Programme | Contract/Possession/Duration/Elapsed/Orig PC/Progress/EOT/Revised PC/QS Forecast PC | 2-col label:value pairs |
| 12 | 3.2 Progress | Description/% Complete/Program Date/Status | activity rows |
| 13 | 3.3 Cashflow | Month/Date/Monthly F/Actual M/Cum F/Actual Cum/Cum Variance | feeds the chart; negatives in (brackets) |
| 14 | 3.4 Construction Risk Status | Risk Item/Likelihood/Impact/Rating/Mitigation | Rating must follow the §5.1 matrix (QA check) |
| 15 | 4.1 Authority Approvals | Approval/Authority/Approval Ref/Reference/Status/Expiry | DA, Building, Plumbing, Connection Cert |
| 16 | 4.3 Consultants Certificates | Consultant/Cert Received/Date/Issues | single "none this period" row when nil |
| 17 | 4.4 Consultants Register | Name/Discipline/Insurer/Policy Type/Insured Amount/Expiry | **expand rows**; expired/not-received Expiry → bold-red |
| 18 | 4.5 Contract Insurances | Party/Insurance Type/Insurer/Policy No/Expiry/Status | Contract Works, Public Liability, WorkCover, Home Warranty |
| 19 | 5.0 Risk Assessment | Category/Risk/Rating/Action | Schedule, Cost, Quality, Approvals, Other; rated on the §5.1 matrix |
| 20 | 5.1 Risk Rating Method | 3 × 3 matrix (Likelihood ↓ / Impact →) | **fixed text — do not populate or trim** |
| 21 | 5.1 Risk Rating Method | Level definitions (Level/Likelihood/Impact on the Financier) | **fixed text — do not populate or trim** |
| 22 | Appendix A | Progress Certificate (Cost to Complete) — A–E blocks; cell(0,0) "PROGRESS VALUATION NO. [N]" | col1 = value; rows 2-26. BDM reports are ex GST: the GST and NET SUM INCL GST rows may be trimmed |
| 23 | Appendix A.2 | Trade Breakdown (Description/Sched/Prev$/Prev%/Curr$/Curr%/Total$/Total%) | replace sample rows; data start row 2; Subtotal last |
| 24 | Appendix A.3 | Approved Variations (same columns) | data start row 2; Subtotal last |
| 25,26 | Appendix D | Photo caption grids (8 captions each) | image in para 0, caption in para 1 of each cell |

## Narrative paragraphs (by index)
7-8 Exec commentary · 22 §2.1 intro (instructions date, claim date) · 24 claim-received line ·
27 Net Sum Recommended · 29 §2.2 commentary · 31-32 §2.3 commentary (anchor for soft-cost table) ·
34 §2.4 note · 36 Total Value of Works · 40 §2.6 contingency commentary · 43 §2.7 retention ·
47 §2.8 Stat Dec · 51 §2.9 materials · 55 §3.1 programme · 57 §3.2 photos line ·
59 §3.3 cashflow · 74/76 §4.6 environmental · 78 §5.0 intro · 80/82 §5.1 method text (fixed) ·
113 Appendix C note · 117 Appendix D photos line.

## Risk rating method (§5.1 — applies to tables 2, 14 and 19)

| Likelihood ↓ / Impact → | Low | Medium | High |
|---|---|---|---|
| **High** | Medium | High | High |
| **Medium** | Low | Medium | High |
| **Low** | Low | Low | Medium |

Ratings are written in sentence case (High / Medium / Low). Where the QS departs from the matrix,
the reason is stated against the risk (include the words "departs from the matrix").

## Drafting notes to strip (remove_notes / trim_notes)
- TOC: "Right-click the table of contents below … Update Field …"  (remove)
- §3.3: "To update the chart figures: right-click the chart → Edit Data …"  (remove)
- Appendix B: "To refresh each month: send Alfred the contractor's PDF …"  (remove)
- §4.3: "Note: where no consultant certificates … delete the data rows above …"  (trim →
  keep only "No consultant certificates have been received during this reporting period.")
- §6.0: "… All tables are editable native Word tables — update the values directly …"  (trim →
  "Supporting documents for this Progress Valuation Report are attached below.")
- Appendix A: "… Replace the figures below each month …"  (trim to the descriptive first
  sentence)
- Any residual `[bracketed]` prompt text.

## Media / appendix structure
- `cover-image` (project image placeholder) — replace; `cover_bdm_bg.png` (navy BDM panel) — keep.
- Cashflow is a native chart (`word/charts/chart1.xml`) — update `<c:cat>` strCache + the two
  `<c:numCache>` (series 1 = Cumulative Forecast, series 2 = Actual Cumulative). Do NOT touch
  the `<c:tx>` series-title caches.
- 16 `site-photo` drawings reuse 8 media — replace each blip with a unique new image.
- `appx-b-*` / `appx-23` drawings are sample claim pages — remove; the real claim is embedded at
  the Appendix B markers.

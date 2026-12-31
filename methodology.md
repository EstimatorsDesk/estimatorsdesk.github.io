---
title: "Methodology: Job Autopsy and Permit X-Ray Formulas"
canonical: https://estimatorsdesk.github.io/methodology.html
description: "How EstimatorsDesk calculates job profit, next-bid price, and Permit X-Ray scores. Data sources, honest limits, and Dec 30, 2026 Excel and Google Sheets testing."
updated: 2026-12-31
author: Nick, Preconstruction Manager
---

Methodology

# The math, in the open

Every number EstimatorsDesk shows should be checkable by the contractor reading it. Here are the formulas, the data source, the limits, and how the workbooks were tested. By Nick, Preconstruction Manager. Updated Dec 30, 2026.

## Job Autopsy formulas

The Job Autopsy runs entirely in your browser with numbers you enter. Nothing is sent, saved, or tracked by the page.

FigureFormula

Direct job costMaterials, subs, rentals, permits, and dump fees, plus actual labor hours times your burdened labor rate

Gross profitMoney collected minus direct job cost

Overhead shareMoney collected times your overhead percent. Overhead percent is your yearly overhead divided by yearly revenue

Net profitGross profit minus overhead share

True dollars per hourNet profit divided by actual labor hours plus your unpaid owner hours

Next-bid priceDirect job cost divided by (1 minus overhead percent minus target net percent). This is the price this exact job needed to leave your target after overhead

Biggest leakThe larger of unbilled extras and extra labor hours past estimate times burdened rate, when it is material against your target shortfall. Overhead is a normal business cost, so it is never named the leak

Worked sample, loaded on the page: $15,800 collected, $12,684 direct cost, $3,116 gross, $2,212 overhead at 14 percent, $904 net (5.7 percent margin), $7.66 per hour across 118 hours, next-bid price $16,689 at a 10 percent target. The $889 gap to that price and the $676 shortfall against target at the charged price are two views of the same hole, and the page now says so in plain words.

The calculator math is covered by 35 automated tests, sample job included, all passing as of Dec 30, 2026.

## Permit X-Ray data and scores

The Chicago sample is built from City of Chicago open data, Building Permits dataset ydr8-5enu, pulled Dec 29, 2026. The set is permits issued Oct 1 to Dec 28, 2026, renovation and alteration plus new construction, with applicant-reported cost from $25,000 to $1,000,000: 1,196 permits, split 671 residential, 330 commercial, and 195 mixed or not clear.

- Reported cost is what the applicant wrote on the permit. It ranks and sizes work. It is not a bid, a contract price, or anyone's margin, and it can be understated.

- Residential and commercial are split and labeled: the city fields pulled carry no residential or commercial flag, so each permit is labeled from its own description, in order: mixed-use wording stays Mixed or not clear; an occupancy group decides next (R groups residential; A, B, E, F, H, I, M, S, and U groups commercial; both present stays Mixed); plain keywords decide the rest. No clear signal stays Mixed or not clear, 195 permits, rather than forcing a label. Segment labels were recomputed Dec 30, 2026 from stored 300-character description excerpts, so a signal past character 300 reads as not clear in this frozen sample. Downtown Loop office towers sit in the commercial tables: of the Loop permits in the band, 96 read commercial, 4 residential, 7 mixed.

- Scope mentions are keywords found in the permit description. A mention is a clue, not proof of scope. A porch mention on a large permit usually means the description listed several items. Blank means no tracked keyword matched.

- Contractor names are public record from permit contacts, normalized only for case, punctuation, and legal suffix. Two spellings of one firm can still split into two rows, so counts are a floor.

- Owner names were removed. No phone, email, or contact enrichment. The city does not endorse this report.

### Score formulas, disclosed

ScoreHow it is calculated

Hot Pockets opportunity(log10 of reported dollars in the community area, minus 4) times 25 times (1 minus the top GC share of permits in the area), residential permits only. High score means real money with no entrenched winner. It ranks areas; it is not a probability

Chase List scoreRecency up to 40 points, plus job-size fit up to 30, plus GC repeat activity up to 30. That is why two fresh Dec 28 permits score 100.0 ahead of larger but older work

The chase list on the sample page carries all 312 rows (181 residential, 90 commercial, 41 mixed or not clear), searchable and filterable by segment. A named GC already has that permitted job; the list is who to sell to, partner with, or market around.

## Workbook testing, dated

Claims here are scoped to what was actually run, on the date it was run.

CheckResult

Google Sheets import, Dec 30, 2026Residential Starter, Growth, and Complete imported as native Sheets. Every tab read (13, 17, and 22 tabs), zero formula errors. Typing a new rate in live Sheets recalculated the line ($16,908.71 to $20,000.00), direct cost, and bid price correctly

Formula censusStarter 6,410 formulas, Growth 10,249, Complete 13,094, with zero error cells in the source files

Recalculation checkAll signed-off workbooks recalculated headlessly with zero true formula errors

Not claimedGoogle Sheets for kits outside the three Residential tiers, including Estimate Follow-Up. Those were not Sheets-tested, so no Sheets claim is made for them

Workbook screens on this site are renders of the actual v4.2 files with the built-in sample job loaded. Sample names and numbers in those screens are sample data, labeled SAMPLE in the workbook itself.

## Who is behind this, and how to reach us

EstimatorsDesk is built by Nick, a Preconstruction Manager, for small residential contractors who price their own work. The tools exist because the same three leaks show up on job after job: unbilled extras, hours past estimate, and bids that never carried overhead.

There are no testimonials on this site because we will not invent them. Judge the free autopsy on your own finished job, check the Chicago sample against GCs and neighborhoods you already know, and read the formulas above before you spend a dollar.

Questions about a workbook, before or after buying: message EstimatorsDesk through Etsy, where the workbooks are sold and supported.

Run the free Job AutopsyCompare workbooks

Source: https://estimatorsdesk.github.io/methodology.html

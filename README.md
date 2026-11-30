# CampusFest Growth Center
**Tanmay Sandeep Tekle | RISA Growth APM | Challenge A | Bengaluru**

A small, API-free growth management MVP for a hypothetical next CampusFest. The historical event and its data are synthetic. The product deliberately uses a deterministic analytical copilot, not a trained language model; this partially meets the AI rubric. No subscription or account is required to run the demo.

## 1. Run or deploy
Open `index.html` in a modern browser (if local file storage is restricted, run `python -m http.server 8000` from this folder and open `http://localhost:8000`). For hosted access, follow `DEPLOY.md`. No build, dependencies or API key are needed. The public-demo files contain only aggregate outcomes, daily marketing counts, target history and generalized owner roles. Confirm permission before publishing any source-derived data; the original workbook stays in the private submission. The public URL is pending actual deployment.

## 2. City research and market choice

I select Bengaluru because a concentrated campus-led strategy can be operationalized through college captains, student clubs and group commitments. Specific prospects are CHRIST Central/Kengeri, PES University and RV College of Engineering; they are real institutions, not confirmed partners. Official institution pages and the Government of India's MSME host institution listing support their existence/location:

| Source | What it supports |
|---|---|
| https://christuniversity.in/campuses | CHRIST lists Bangalore Central and Kengeri campuses. |
| https://pes.edu/campuses/ | PES campus presence; potential campus outreach. |
| https://my.msme.gov.in/inc/HIList.aspx | Government host institution listing includes RV College of Engineering and CHRIST Kengeri in Bengaluru Urban. |

These sources were consulted 30 Nov 2026 as prospective planning context, not as 2025 source facts. The analysis did not verify student enrolment, obtain permission from campuses or commission primary market research. Delhi NCR, Mumbai and Hyderabad are plausible alternatives; without comparable cost, event supply, travel and student enrolment evidence, I do not claim Bengaluru is objectively superior. Bengaluru is the choice because the channel hypothesis can be tested at a manageable cluster scale. Validate actual travel time, campus permissions, competing events and host venue availability before commitment. Pilot five campus pairs, contact 20 campus captains, survey club interest and get consented lists to replace assumptions. No claim that those institutions agreed to participate.

### Audience opportunity (assumptions, not city census)

| Segment | Potential opportunities | Base reachable opportunities | Conversion ceiling |
|---|---:|---:|---:|
| College clusters | 20 campuses × 1,000 addressable students = 20,000 | 12,000 | 10% |
| Referral contacts | 1,500 seed participants × 10 contacts = 15,000 | 10,000 | 11% |
| High-intent search | 30,000 relevant search opportunities | 12,000 | 8% |
| Interest communities | 25 groups × 300 members = 7,500 | 5,000 | 9% |

These are channel reach opportunities, not deduplicated unique people. Search opportunities need keyword-volume validation; referral reach depends on sufficient seed registrations and opt-in behavior. Registrations are deduplicated with a 5% base haircut (sensitivity 3–10%). Track IDs/codes and actual audience overlap; if duplication is higher, update assumptions. Prioritize campus partners and peer referrals as high-trust distribution. Maintain high-intent search to capture active demand; communities diversify distribution.

## 3. Source definitions and reconciliation

For data preparation, all eleven workbook sheets were imported as SQLite tables (`read_me`, `field_guide`, `event`, `targets`, `campaigns`, `daily_marketing`, `people`, `interest_and_engagement`, `registrations`, `registration_history`, `check_ins`). Dates become ISO text in event-local time; all numeric fields are preserved. IDs are joins, not names. `latest_registration` uses latest `effective_at` (tie-break `history_id`) per registration. `external_funnel` has one row per external person with registered, latest confirmed and verified admitted flags. Campaign figures use first-touch `first_campaign_id` for all unique people outcomes and daily marketing campaign ID for activity/spend. This is descriptive attribution, not incrementality or last-click attribution. Original check-in rows may repeat across days; count distinct external person IDs with `result='admitted' AND verification='verified'`. 125 direct external attendees have no registration, so they are excluded from matched show-up but included in attendance. Internal participants excluded. Confirmed is a current status, not a strictly nested prerequisite for attendance. Do not add reported reach across dates and call it unique people.

| Metric | Source-derived historical result |
|---|---:|
| Identified external people | 3,625 |
| Registrations (all source rows) | 2,840 |
| External unique registered | 2,800 |
| Latest external confirmed | 2,500 |
| External unique verified visitors | 2,050 |
| Matched registrants who attended | 1,925 |
| Direct / unregistered visitors | 125 |
| Registered non-attendees | 875 |
| Matched show-up | 1,925 / 2,800 = 68.75% |
| Spend | INR 274,000 |
| Reported reach (nonunique) | 668,711 |
| Impressions / clicks | 1,032,918 / 32,188 |
| Sessions / registration starts | 24,736 / 5,574 |
| Blended spend per visitor | INR 133.66 |
| Revised goal | 3,600 identified / 3,200 registrations / 2,200 visitors / INR 300,000 |
| Revised goal gap | +25 identified / −400 registrants / −150 visitors / INR 26,000 unspent |

Target version changed 15 Mar from 3,200 / 2,800 / 1,800 / INR 240k. Before Mar 15 there were 54 active marketing dates, spend INR 189,575 (INR 3,511/active date); on/after Mar 15, 30 active dates, spend INR 84,425 (INR 2,814/active date). The periods differ in duration and this is not a causal effect. Historical ledger includes source adjustments (including negative spend values); the current UI allows signed spend adjustments while other counts must be nonnegative. Original records remain intact.

| Campaign | Spend INR | External registered | Verified attributed visitors | Cost/reg | Cost/visitor |
|---|---:|---:|---:|---:|---:|
| Campus Ambassadors | 42,000 | 520 | 390 | 80.77 | 107.69 |
| College Partnerships | 31,000 | 450 | 385 | 68.89 | 80.52 |
| Student Referrals | 19,000 | 350 | 275 | 54.29 | 69.09 |
| Organic Search | 14,000 | 250 | 195 | 56.00 | 71.79 |
| Community Groups | 16,000 | 200 | 165 | 80.00 | 96.97 |
| Paid Social | 93,000 | 680 | 340 | 136.76 | 273.53 |
| Creator Partners | 59,000 | 350 | 175 | 168.57 | 337.14 |
| Direct | 0 | 0 | 125 | N/A | N/A |

## 4. Growth economics and scenario math

No historical outcome is assumed to recur for free. Budget 300,000 = 100k campus + 65k referral + 55k search + 35k community + 30k retention + 15k reserve. Historical cost per registration informs a conservative marginal CPA assumption: combined campus INR 75.26 -> 85; referral 54.29 -> 65; search 56 -> 65; community 80 -> 90. Channel pre-reminder show-up assumptions 75%, 74%, 74%, 77% are lower than the respective observed 79.90%, 78.57%, 78%, 82.5%, reflecting scaling uncertainty. Reminder uplift is a testable hypothesis (6 percentage points base); it is applied only to net registrants, not direct visitors. Retention budget 30k covers one CRM coordinator, opt-in communications, schedule and group confirmations; staffing cost assumptions are included in each bet's allocation and not an extra line. Reserve is uncommitted; the conservative cost/visitor denominator includes all INR 300k. No walk-ins in future model. Capacity 3,000 unique visitors across two days is assumed, not a safety-approved occupancy; determine simultaneous headcount, venue permits, evacuation, throughput, staffing, accessibility and time slots before scaling. The plan is a 12-week hypothetical festival cycle.

For each channel `gross=floor(min(spend/CPA, reach*registration ceiling))`, `net=floor(gross*(1-overlap))`, `pre=floor(net*show_rate)`, `uplift=floor(net*min(retention_uplift,1-show_rate))`. Sum visitors = pre+uplift. Cap final demand at total unique capacity. Floors are conservative and performed by channel. Budget scaling preserves portfolio mix; CPA/reach/overlap/show changes are scenario inputs. The Python model generated the PDF; the browser port is tested against the same scenario totals.

| Scenario | CPA multiplier | Reach multiplier | Overlap | Show-rate adjustment | Retention uplift | Net registrations | Demand | Final visitors |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| Downside | 1.20 | 0.85 | 10% | −6pp | +2pp | 2,556 | 1,802 | 1,802 |
| Base | 1.00 | 1.00 | 5% | 0pp | +6pp | 3,238 | 2,611 | 2,611 |
| Stretch | 0.88 | 1.15 | 3% | +3pp | +9pp | 3,755 | 3,251 | 3,000 |

Base +561 vs actual (+27.37%). Stretch +950 (+46.34%). Downside −248 (−12.10%). Cost per visitor INR 166.48 / 114.90 / 100.00. With a 20% cut to plan budget or lower capacity, the scenario lab recomputes rather than holding historical visitors constant. Fixed channel weights are a deliberate simplification, not an optimal allocation algorithm; a production version should allow individually editable marginal CPA curves and dynamic mix. The 5% overlap and estimated reach are major sensitivities and should be re-estimated from trackable cohort data.

Base pre-reminder contributions campus 837, referral 703, search 594, communities 283 = 2,417; uplift 194 = 2,611. Compared with 2025 attribution, campus +62, referral +428, search +399, community +118, retention +194, foregone paid/creator −515 and direct −125: net +561. These are accounting comparisons, not causal incremental estimates. The alternative of retaining expensive paid/creator mix was rejected for initial allocation because observed cost per visitor was much higher; they may be revisited with an incremental pilot. No reserve released without evidence. Avoid pretending historic efficiency is marginal efficiency.

## 5. Prioritization and experiment design

ICE = sum of Impact (expected visitor upside and outcome relevance), Confidence (quality of historical evidence and testability), Ease (staffing/time/dependency risk), each subjective 1–10. Campus 9/9/7 = 25 (strong audience access hypothesis and efficient combined channels; effort to coordinate). Referrals 8/8/8 = 24 (efficient and trackable, fraud/saturation uncertain). Retention 8/8/7 = 23 (875 historical non-attendees, uplift unknown, operational dependencies). Search+CRO 7/7/7 = 21 (high intent but scale and landing performance unproven). Communities 6/7/6 = 19 (efficient but club capacity uncertain). These scores are a judgment framework, not measured values. Campus/referrals receive largest budgets; retention protects realized attendance; paid/creator pause. Five bets are distinct: institutional distribution, peer invitation, conversion after registration, intent-driven acquisition, and interest-club distribution. Use registration IDs and consented referral codes to deduplicate, prevent self-referrals and measure overlaps.

Detailed gates are in slide 3 and experiment tracker. For acquisition, run matched campus/club pairs or randomized invitations where feasible. For search, split eligible sessions randomly across landing variants, track completion and registration attribution. Retention randomizes eligible registrants, consented only; measure RSVP intent early, actual verified attendance after event. Set a pilot minimum of seven days and about 100 registrations per arm where feasible; small cohorts are directional only. A 6pp show-up uplift from ~75% to ~81% would require roughly 750 participants per arm for 80% power at two-sided 5% alpha (approximate normal calculation, subject to baseline); do not call a smaller pilot statistically conclusive. Budget gates: review weekly; pause if CPA thresholds breached twice or material fraud/opt-out signal; shift reserve only after successful incremental test and venue gate. Record effect estimate, sample size, cost and uncertainty. Do not scale solely on attributed CPA. The app experiment tracker records decisions; it does not randomize real people or execute live marketing.


## 6. Implementation and limitations
HTML/CSS/JavaScript + browser localStorage. `data.js` stores the prepared snapshot, `engine.js` computes KPIs, forecasts, rankings and supported question intents, and `app.js` implements the UI. The original person-level joins are calculated during preparation and remain fixed; editing daily marketing activity changes spend, activity metrics and efficiency, not actual verified attendance. New campaigns start with zero historical outcomes. Forecast inputs are separate from historical targets. Tasks, experiments, goals and activity changes persist in the same browser; no cross-device synchronization. A reset restores the baseline. Approval creates a local task only; no messages or real advertising are launched. The copilot supports campaign names, ranking, basic pronoun follow-ups, funnel, budgets, revision periods, status and engagement summaries, forecasts and task proposals. It cannot reliably answer arbitrary natural-language or person-level cohort questions and acknowledges unsupported queries. No genuine generative AI or model training. The original dataset is retained privately for evaluator testing and further analysis. No public posting of the source workbook or assignment PDF is necessary.

## 7. Demonstration (3–5 minutes)
1. Open Overview: 2,050 actual visitors, 2,200 goal, 68.75% matched show-up, INR 274,000 spend.
2. Ask “Which campaign should we scale?” then “What is its conversion?” and “What was the weather impact?”. Explain attribution versus causality.
3. Ask “Create a task for Student Referrals”; reject one proposal, approve another and show the execution board. Change its status.
4. Edit a Student Referrals daily spend record by adding INR 71,000. Re-ask the ranking: spend becomes INR 345,000 and Organic Search ranks first; the copilot recommends freezing incremental spend. Reset after testing.
5. Change prospective capacity to 2,000; forecast is capped. Record an experiment decision. Refresh and verify persistence on your actual browser before submission.

## 8. Tools and ownership
Original RISA brief/workbook; Python standard library for XML/ZIP/SQLite data preparation; ReportLab for strategy slides; HTML/CSS/JavaScript, Node.js and Playwright for tests. AI-assisted development and iteration; no paid APIs used. The implementation reuses the validated strategy and forecast from the earlier prototype, but replaces the backend with browser-only logic to keep scope and hosting simple. See `docs/TEST_RESULTS.md`. No claim of production readiness, live deployment or custom LLM training. Candidate should review and rehearse before submitting.


### Hosted MVP update
Campaign editing now includes channel, audience and distinct external-person funnel counts. Daily traffic and expenditure remain in the dated ledger (automatically selected when editing a campaign). Dashboard and analyst working totals preserve unattributed baseline residuals and recalculate from current campaign counts. Historical registration status and engagement snapshots are not rewritten by simulated edits. The analytical copilot now presents findings, metrics, next steps, limitations and data source; it remains deterministic, not an LLM.


### Release 4.2
The original Campaigns sheet includes `target_audience`, retained in the editor. Analyst task drafts are embedded in the conversation. Users can edit title, campaign, owner, deadline and KPI before confirming; the saved task reflects those edits. Rejection saves nothing. The resolved card remains in the current chat session; approved tasks persist in browser storage. Chat history itself is not persisted on refresh.

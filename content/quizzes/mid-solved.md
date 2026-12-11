# Real Midterm (solved) — 31 October 2026

**100 points · 75 minutes · Modules 1–2.** The instructor's solution scheme for the *Hostel Laundry* version, condensed. Three versions were set (same structure, different scenario); all three solution PDFs are linked. The final is described as "quite similar to quizzes", and this paper shows how the confusion-matrix and cost numericals are marked.

<div class="pdf-links">
<a href="pdfs/exams/Midterm-2026-Hostel-Laundry-Solution.pdf">Hostel Laundry (PDF)</a>
<a href="pdfs/exams/Midterm-2026-Campus-Shuttle-Solution.pdf">Campus Shuttle (PDF)</a>
<a href="pdfs/exams/Midterm-2026-Cafeteria-Lunch-Solution.pdf">Cafeteria Lunch (PDF)</a>
<a href="final-guide.html">Final exam guide</a>
</div>

:::orig Hostel Laundry Machine Breakdowns
At 17:00 a facilities officer reviews evening bookings. A **breakdown** = a machine stops for more than 15 consecutive minutes during 18:00–20:00. Only **two technicians**. Data: machine age, maintenance history, sensor tests, electricity reports, reservations, caretaker checklists, resident chat. Vibration sensors freeze as batteries weaken; caretaker checks done before 17:00 are uploaded later; duplicate complaints; occupied machines reported broken, real failures unreported; app use 85% (main hostels) vs 35% (annex). Labels verified from machine-cycle records. Costs: missed breakdown 6 units, false alert 2 units.

| field | event time | available |
|---|---|---|
| A. maintenance history | yesterday | yesterday |
| B. caretaker inspection | 16:52 | **17:12** |
| C. vibration test | 16:43 | 16:46 |
| D. booking list | 16:40 | 16:42 |
| E. power-supply status | 16:50 | 16:54 |
| F. actual interruption | 18:35 | **18:38** |

| method | TP | FN | FP | TN |
|---|---|---|---|---|
| AI alert | 27 | 8 | 17 | 48 |
| current rule | 20 | 15 | 9 | 56 |
:::

:::question (a)(i) [10] Specify unit of analysis, index time, prediction period, verified target, model output, final action.
:::solution Official answer
Unit: **machine × scheduled evening** (2) · index time **17:00** (1) · period **18:00–20:00** (2) · label: verified >15-minute breakdown from independent records (2) · output: machine-specific probability/score (1) · action: notices and **at most two technicians** (2).
:::
:::

:::question (a)(ii–iii) [10] Classification or regression? A non-AI baseline?
:::solution Official answer
**Binary classification** — the target is an event indicator under the >15-minute rule (duration is quantitative, but the target is not). Baseline: the current rule (severe vibration at last inspection or ≥ 2 faults in the past week), applied to the **same** verified machine-evenings using information available at 17:00.
:::
:::

:::question (b) [20] Three data-quality problems; why chat reports are unreliable labels; two cleaning/validation actions.
:::solution Official answer
Problems (issue, mechanism, effect — 3 each): **stale frozen vibration readings**; checklists **uploaded after 17:00** (availability gap, leakage); **duplicate complaints** inflating counts (also: 85% vs 35% app use; occupied ≠ broken). Chat labels: **false positive** (occupied machine called broken) and **false negative** (real breakdown unreported, esp. annex) — complaints ≠ verified downtime. Actions: sensor-age/freshness flags; reconcile cycle records with signed maintenance reports; deduplicate by machine/event; audit missingness by hostel. Blindly dropping annex data risks selection bias.
:::
:::

:::question (c) [20] Which Exhibit 1 fields cannot be used at 17:00? Design the splits. Why does a random split overstate performance? How keep training and live features consistent?
:::solution Official answer
**B** (completed 16:52 but uploaded **17:12**) and **F** (observed 18:35 — a future outcome). Splits: earlier weeks train, later validation, **latest test**; hold out **unseen machines/buildings**; keep shared power-fluctuation evenings in one partition; never tune on test. Random record split puts the same machine and outage evening in train and test → optimistic. Consistency: rebuild training rows **as of 17:00**, same versioned feature code, freshness thresholds and missing-value logic live.
:::
:::

:::question (d) [20] Recall and precision for both methods; weighted cost (6·FN + 2·FP); which merits further testing?
:::solution Official answer
AI: recall $27/35=77.14\%$, precision $27/44=61.36\%$. Rule: recall $20/35=57.14\%$, precision $20/29=68.97\%$. Cost: AI $6(8)+2(17)=82$; rule $6(15)+2(9)=108$; **AI 26 units cheaper**. AI merits further controlled testing (higher recall, lower cost) though it raises more false alerts (17 vs 9) with only two technicians. A choice with no numbers loses marks.
:::
:::

:::question (e) [20] Representativeness risks and a subgroup check; two privacy safeguards; two pass/fail dataset gates; ten flags but two technicians.
:::solution Official answer
Risks: low annex app use under-represents annex failures; frozen sensors degrade data unevenly — compare **verified recall/FNR and stale-sensor rates by building or machine age**. Privacy: minimise/pseudonymise identities and booking histories; role-based access, encryption, retention limits, access logs. Gates: **PASS only if every feature was available by 17:00** (exclude B, F); coverage/quality gate (e.g. ≥ 95% valid timestamps per building). Ten flags: verify top cases, send **at most two** technicians by risk, bookings, safety and travel time; notify and monitor the rest; human confirmation and documented overrides.
:::
:::

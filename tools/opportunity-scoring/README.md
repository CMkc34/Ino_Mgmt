# Opportunity scoring model

| | |
|---|---|
| **Type** | Reusable tool with a worked example |
| **Status** | Reviewed by the project owner: weights, opportunity definitions and business cases on 5 December 2026; all 35 scores on 5 and 13 December 2026. The company profile is still a first draft (see "Open decisions" at the end) |
| **Method** | [Scoring model method v1.0](../../docs/design/scoring-model-method.md), approved before any opportunity was scored |
| **Input** | The shortlist of the [trend scan](../../trend-scans/2026-11_ai-in-industrial-manufacturing.md), applied to a fictional [reference organisation](reference-organisation.md) |
| **Results** | [`scoring_ranking.csv`](../../data/processed/scoring_ranking.csv) and three more tables in [`data/processed/`](../../data/processed/) |

> **Illustrative.** The organisation is fictional and the scores are judgements, drafted by an AI assistant and reviewed one by one by the project owner. This is a method with a worked example, not a finding about any real company.

## Summary

This model ranks opportunities for one organisation on five weighted criteria (value, feasibility, strategic fit, time and risk, each scored 1 to 5) and tests how far the ranking can be trusted. Here it is applied to seven AI opportunities for a **fictional** machine builder. **A digital twin for virtual commissioning** scores 3.60 of 5, ranks first in 999 of 1,000 runs with varied weights, and alone meets the bar for "pursue", but only just: one point less on its estimated value or time would drop it to "explore". **A service copilot for the company's technicians** comes second (3.35), close to "pursue". Predictive maintenance and AI visual inspection (3.25) stay open. Three are parked.

**Recommendation for the example company:** start the digital twin as a measured pilot on one machine type, pilot the copilot alongside it, and firm up the yearly value of the two open ones first.

## 1. How the model works

1. Each opportunity gets a score from 1 to 5 on five criteria, with a justification and evidence ([rubric](rubric.md)).
2. The total is the weighted sum of the scores.
3. The ranking is recomputed 1,000 times with randomly varied weights.
4. Each score that rests on an assumption is moved by one point, to see what changes.
5. A rule fixed in advance sorts each opportunity into **pursue**, **explore** or **park**.
6. For the two top-ranked opportunities, a rough business case gives the payback and the break-even point.

| Class | Rule |
|---|---|
| Pursue | In the top three in at least 70% of runs, **and** a total of at least 3.5, **and** no score of 1 |
| Park | In the top three in fewer than 20% of runs, **or** a total below 2.5 |
| Explore | Everything else |

**Weights.** They were set before scoring (decision OD-5) and not changed afterwards.

| Criterion | Weight | Reasoning (proposed by the AI assistant, accepted by the owner without changes on 5 December 2026) |
|---|---|---|
| Market attractiveness | 0.25 | With a digital budget of about EUR 2 million a year, an opportunity has to be worth enough to matter |
| Technical feasibility | 0.25 | A data team of about ten cannot carry research-stage technology; what cannot be built is worth nothing |
| Strategic fit | 0.20 | Important, but the three goals are broad, so most opportunities fit at least one |
| Time to value | 0.15 | A cautious, family-owned company wants early proof, but not at the price of the larger prize |
| Risk | 0.15 | Matters to cautious owners; kept below value and feasibility because most risks here can be limited by starting small |

## 2. The opportunities

Each is one shortlisted area of the trend scan, turned into a concrete use for the reference organisation ([`opportunities.csv`](reference-case/opportunities.csv)).

| Opportunity | From trend scan area | Use |
|---|---|---|
| Digital twin for virtual commissioning | Digital twins | internal |
| AI visual inspection as a machine option | Visual quality inspection | offering |
| AI-supported 3D printing of spare and tooling parts | Additive manufacturing | internal |
| Service copilot for the company's technicians | Industrial copilots | internal |
| AI-based scheduling in the company's own plants | Production planning and scheduling | internal |
| Energy-optimised operating mode for machines | Energy optimisation | offering |
| Predictive maintenance as a service for the installed base | Predictive maintenance | offering |

## 3. Results

### 3.1 Ranking

Scores in the order market, feasibility, fit, time, risk. All 35 scores with their justification and evidence are in [`scores.csv`](reference-case/scores.csv).

| Rank | Opportunity | Mkt | Feas | Fit | Time | Risk | Total | Top 3, varied weights | Top 3, free weights | Class |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | Digital twin for virtual commissioning | 3 | 4 | 4 | 3 | 4 | **3.60** | 100% | 100% | pursue |
| 2 | Service copilot for the company's technicians | 3 | 3 | 4 | 4 | 3 | **3.35** | 99% | 84% | explore |
| 3 | Predictive maintenance as a service for the installed base | 3 | 3 | 5 | 3 | 2 | **3.25** | 50% | 43% | explore |
| 4 | AI visual inspection as a machine option | 3 | 4 | 3 | 3 | 3 | **3.25** | 47% | 34% | explore |
| 5 | AI-based scheduling in the company's own plants | 3 | 3 | 3 | 3 | 4 | **3.15** | 4% | 38% | park |
| 6 | Energy-optimised operating mode for machines | 2 | 2 | 3 | 2 | 3 | **2.35** | 0% | 0% | park |
| 7 | AI-supported 3D printing of spare and tooling parts | 1 | 2 | 2 | 2 | 4 | **2.05** | 0% | 2% | park |

**Practically tied:** ranks 2 to 5 (totals 3.15 to 3.35). The recommendation does not rest on their exact order. Ranks 3 and 4 have the same total; their order in the table is alphabetical.

![Rank stability](../../outputs/figures/scoring_rank_stability.png)

### 3.2 How far the ranking depends on the weights

- **Rank 1 is stable against the weights.** The digital twin is first in 999 of 1,000 runs with weights varied by up to 50%, and in the top three in all runs with freely drawn weights.
- **Swap point for ranks 1 and 2:** only one criterion can swap them. The service copilot overtakes the digital twin if the weight of time to value rises from 0.15 to 0.33. No change to any other single weight does it ([`scoring_swap_points.csv`](../../data/processed/scoring_swap_points.csv)).
- **Rank 2 is stable, but not strong enough.** The copilot is in the top three in 99% of runs (84% with free weights), but its total of 3.35 is below the bar of 3.5 for "pursue".
- **The rest of the middle group has no stable order.** Predictive maintenance and visual inspection are in the top three in about half of the runs. Scheduling is there in only 4% and is parked, but with freely drawn weights it reaches 38%: which of them comes out ahead is a matter of what the organisation values, not of the scores.

### 3.3 How far the ranking depends on uncertain scores

19 of the 35 scores rest on an assumption, mainly the value estimates and the time estimates. Each was moved one point up and down, one at a time ([`scoring_uncertain_scores.csv`](../../data/processed/scoring_uncertain_scores.csv)).

- **The digital twin's "pursue" rests on two assumptions.** With one point less on its value or its time estimate, its total falls to 3.35 or 3.45. It would still rank first, but would drop to "explore". Measuring the real commissioning hours is therefore part of the first step.
- **The copilot is one point from "pursue".** One point more on its value, time or risk estimate lifts it to 3.50 or more.
- **The rest of the middle group moves with single scores.** One point more on market attractiveness lifts predictive maintenance or visual inspection to 3.50 and into "pursue"; one point less drops either to "park". One point more on value, time or risk brings scheduling back to "explore".

This is the main finding about the middle of the ranking: **the value and time estimates decide it, and they are assumptions.**

### 3.4 What the owner's review changed

The project owner checked all 35 scores against the rubric, one opportunity at a time. Three scores and one definition changed ([`scores.csv`](reference-case/scores.csv), column `review`):

| Opportunity | Change | Why |
|---|---|---|
| Digital twin | Market attractiveness 4 → 3 | EUR 1 million a year is the bottom of the rubric's band for 3; the first draft had scored it too high |
| 3D printing of parts | Market attractiveness 2 → 1 | The first draft counted a one-time reduction of spare-part stock as a yearly value; the yearly value is only the cost of holding that stock |
| Service copilot | Defined as an internal tool instead of a product for customers | The value counted was the company's own technicians' time, so the definition now matches it |
| Service copilot | Risk 2 → 3 | The copilot only advises and a technician decides; several model suppliers exist |

Two of the four were errors in the first draft that a check against the rubric found. Effects: the digital twin fell from 3.85 to 3.60 but stayed first; the copilot rose from rank 4 to rank 2; scheduling moved from "explore" to "park".

### 3.5 Score against time

![Time horizon](../../outputs/figures/scoring_time_horizon.png)

The service copilot is the only opportunity expected to show value within a year. The two parked opportunities are also the slowest.

## 4. Cost-benefit view for two opportunities

> **Illustrative.** Every input is an assumption for a fictional company ([`business-case.csv`](reference-case/business-case.csv)). The break-even column is the part to rely on.

When the cases were chosen, predictive maintenance and visual inspection were tied for second place, and predictive maintenance was taken because its benefit can be tied to a countable driver (service contracts); the owner accepted this choice on 5 December 2026. After the score review, the service copilot is second. Its business case has not been made (see the open decisions at the end).

| | Digital twin | Predictive maintenance service |
|---|---|---|
| Investment (low / base / high) | EUR 0.4 / 0.6 / 0.8 million | EUR 0.6 / 0.9 / 1.2 million |
| Yearly running cost | EUR 0.15 million | EUR 0.25 million |
| Benefit driver | Commissioning hours saved a year: 6,000 / 12,000 / 18,000 at EUR 85 | Service contracts in force: 100 / 200 / 300 at EUR 8,000 contribution |
| Payback, cautious case | 2.2 years | 2.2 years |
| Payback, base case | 0.7 years | 0.7 years |
| Payback, optimistic case | 0.3 years | 0.3 years |
| **Break-even for payback in 3 years** | **4,118 hours a year**, 3.4% of the assumed 120,000 commissioning hours | **69 contracts**, 6.9% of the assumed 1,000 connected machines |

**How to read the break-even row.** The question is not whether payback takes 0.7 years, which nobody can know for a fictional company. It is whether the required level is plausible:

- *Digital twin:* a saving of 3.4% of commissioning hours would be enough. Vendor-reported cases give 25% to 70% shorter commissioning ([ISA InTech, 2020](https://www.isa.org/intech-home/2020/march-april/features/blurring-the-boundaries-between-design-and-automat); Siemens case studies). These are vendor figures, but the gap between 3.4% and 25% leaves a wide margin.
- *Predictive maintenance:* 69 paying contracts would be enough. Whether that is plausible depends on customers granting access to their machine data, which is the risk already scored at 2.

The business case supports "pursue" for the digital twin, and measuring commissioning hours is also the most direct way to settle the assumption its "pursue" rests on. For predictive maintenance it shows that the economics could work and that the open question is customer acceptance, not cost.

## 5. Recommendation

| Class | Opportunity | Next step |
|---|---|---|
| **Pursue** | Digital twin for virtual commissioning | Start with one machine type and measure commissioning hours before and after. The measurement also settles the value estimate on which the "pursue" rests |
| **Explore** | Service copilot for the company's technicians | Run a three-month internal pilot with technicians on existing documentation. It is close to "pursue" and the fastest and cheapest test of the group |
| **Explore** | Predictive maintenance as a service | Ask ten customers with connected machines whether they would share data and pay. This resolves both the value estimate and the main risk |
| **Explore** | AI visual inspection as a machine option | Ask sales how many recent buyers asked for inline inspection, to firm up the take rate |
| **Park** | AI-based scheduling | Revisit once planning data is clean in one plant. With other weights it would be in "explore" |
| **Park** | Energy-optimised operating mode | Revisit if customers start to ask for it or an industrial case outside cement appears |
| **Park** | AI-supported 3D printing of parts | Revisit when AI-based process control is in documented series use and a yearly value above EUR 0.5 million can be shown |

"Explore" means a small, time-limited step that resolves the named uncertainty, not a general "maybe".

**What would change this:** one point more on value, time or risk for the copilot would make it a second "pursue". A firm value estimate above about EUR 3 million a year for predictive maintenance or visual inspection would move either to "pursue". An organisation that weights time to value above 0.33 would put the copilot first. And one point less on the digital twin's value or time estimate would leave no "pursue" at all.

## 6. Limitations

1. **The scores are judgements of two working together**: drafted by an AI assistant, then reviewed one by one by the project owner, who changed three of 35 and redefined one opportunity. In practice a panel would score independently and discuss differences.
2. **The organisation is fictional.** Two of its figures rest on published statistics; the rest are assumptions. The ranking is valid for this profile only.
3. **More than half of the scores rest on assumptions** (19 of 35), and the test in 3.3 shows that they decide the middle of the ranking.
4. **A weighted sum lets strengths offset weaknesses.** The knock-out rule limits this. It applies only to the 3D printing opportunity (a value score of 1), which is parked anyway.
5. **Scores of 1 to 5 are treated as equal steps**, and the criteria are not fully independent.
6. **The business case is a rough range.** Simple payback ignores the time value of money and everything after the payback point.
7. **The input list comes from one signal**, publication trends, with a rough adoption check.
8. **Strategic fit separates the opportunities less than the other criteria** (scores from 2 to 5, most at 3 or 4). The design review flagged this risk.
9. **No criterion rewards being hard to copy.** Several opportunities rest on tools any competitor can buy, such as language models or standard simulation and scheduling software, and the rubric scores them as well as uses built on the company's own data. A next version could add a criterion such as *defensibility: how hard is it for competitors to copy?* It would favour uses that build on the company's own service and fault data. Raised by the project owner during the score review.

## 7. Use the model with your own opportunities

1. Copy [`reference-case/`](reference-case/) or the made-up [`example/`](example/) and give the folder a new name.
2. Fill in `opportunities.csv` and `scores.csv`, and `business-case.csv` if you want the cost-benefit view. The model stops with a clear message if a score is missing, out of range, or has no justification or evidence.
3. In [`config.yaml`](../../config.yaml), set `scoring.input_dir` to your folder, adjust the weights and rules if needed, and change `scoring.data_label`.
4. Run `python -m pipelines run scoring`.

No code changes are needed. The example set is run through the same code by the tests.

| File | Columns |
|---|---|
| `opportunities.csv` | `id`, `name`, `subtopic_id`, `use` (internal or offering), `description` |
| `scores.csv` | `opportunity_id`, `criterion`, `score` (1 to 5), `justification`, `evidence`. Evidence that starts with "assumption" marks the score as uncertain |
| `business-case.csv` | `opportunity_id`, `kind` (investment, running_cost or benefit), `item`, `low`, `base`, `high`, `unit`, `unit_value`, `source`. For a benefit, low/base/high is a quantity per year and `unit_value` is what one unit is worth. The first benefit row of an opportunity is its main driver for the break-even |

## 8. Sources

- Adoption evidence used for the feasibility scores: [`data/manual/adoption.csv`](../../data/manual/adoption.csv)
- Figures behind the reference organisation: [`reference-organisation.md`](reference-organisation.md)
- ISA InTech, 2020, on virtual commissioning at a machine builder: https://www.isa.org/intech-home/2020/march-april/features/blurring-the-boundaries-between-design-and-automat

---

## Open decisions for the project owner

This section is removed once the draft is approved.

1. **The reference organisation.** Rewrite the profile in your own words and adjust it to your engineering experience (design review, decision D-4).
2. **The second business case.** The service copilot is now second, but the business case covers predictive maintenance, chosen when it was tied for second. Keep it as it is, or add a business case for the copilot.

## Review record

| Date | Decision by the project owner |
|---|---|
| 5 December 2026 | The assistant's proposals accepted without changes: the weights and their reasoning, the seven opportunity definitions, and predictive maintenance as the second business case |
| 5 December 2026 | Score review of the digital twin (market attractiveness 4 → 3), predictive maintenance and AI visual inspection (both kept) |
| 13 December 2026 | Score review of the service copilot (redefined as an internal tool; risk 2 → 3), AI-based scheduling and the energy-optimised mode (both kept), and 3D printing of parts (market attractiveness 2 → 1). Limitation 9 added on the owner's suggestion |

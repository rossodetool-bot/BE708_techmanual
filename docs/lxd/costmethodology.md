# Cost and Compensation Methodology

The simulation asks participants to design an employer-sponsored health plan while considering employee needs and the organization's compensation budget.

The cost model is an instructional model. Its values and compensation consequences are configured for the exercise.

## Base Plan Costs

The selected plan establishes the starting annual cost per employee.

| Plan | Plan ID | Base annual cost |
|---|---:|---:|
| PPO | `1` | $9,600 |
| HMO | `2` | $9,000 |
| HDHP | `4` | $8,400 |

Administrators maintain these amounts in `plan_costs.csv`.

## Cumulative Cost Calculation

Each block adds benefit adjustments to the preceding total.

| Block | Calculation |
|---|---|
| 1 — Medical benefits | Base plan cost + visible medical benefit adjustments + applicable slider adjustment |
| 2 — Prescription benefits | Block 1 total + visible prescription benefit adjustments |
| 3 — Additional benefits | Block 2 total + visible additional-benefit adjustments |

The displayed totals are cumulative. 

Benefit adjustments are maintained in `benefit_costs.csv`. Only questions currently present and visible on the block's page contribute to its calculation.

### Default Selections and Special Adjustments

Before a radio question is answered, the calculator uses its configured default choice, which is determined in Qualtrics. 


The HDHP slider adds its configured value to the annual total using the multiplier in `healthplan.json`.

These behaviors should be reviewed whenever costs or question options change.

## Employee Monthly Contribution

The simulation calculates the employee's contribution as:

**Annual plan cost × employee contribution rate ÷ 12**

The current employee contribution rate is **30%**.

For example:

**$9,000 × 0.30 ÷ 12 = $225 per month**

This is the employee's monthly contribution.

## Rounding

- Blocks 1 and 2 retain annual costs to two decimal places.
- Block 3 currently rounds the final annual cost to the nearest whole dollar.
- Employee monthly contributions are rounded to two decimal places.
- Summary displays format monetary amounts with two decimal places.


## Compensation Consequences

The final annual plan cost determines the compensation message shown to participants.

| Final annual cost per employee | Configured consequence |
|---|---|
| Up to $9,000 | One-time bonus plus the standard 2% annual raise |
| Above $9,000 and below $10,000 | Standard 2% annual raise |
| $10,000 through $11,000 | 1% annual raise |
| Above $11,000 | No annual raise |

Administrators maintain these boundaries and messages in `outcomes.csv`.

The implementation uses an inclusive lower boundary and an exclusive upper boundary. Blank boundaries represent no lower or upper limit.

The bands must cover all possible final costs without gaps or overlaps.

## Learning Purpose

The model makes the relationship between benefit generosity and compensation resources visible.

Participants should consider:

- Which benefits employees value most
- How premiums and out-of-pocket costs distribute financial burden
- Whether additional coverage justifies its cost
- How plan spending affects other compensation
- How to explain and defend the final recommendation to HR

A lower-cost plan is not automatically the best plan. The exercise emphasizes priorities, tradeoffs, and a defensible recommendation.

## Updating the Model

| Change | Source |
|---|---|
| Base plan costs | `plan_costs.csv` |
| Radio-choice adjustments | `benefit_costs.csv` |
| Compensation boundaries and messages | `outcomes.csv` |
| Employee contribution rate | Conversion-script settings |
| Slider settings | Conversion-script settings |

After making changes, regenerate `healthplan.json`, upload it to the Qualtrics Files Library, update the preload URL if necessary, and test a fresh response.

See [Configuration and Content Updates](/developers/contentworkflow.md) for the maintenance procedure.
# Configuration and Content Updates

The simulation's costs and compensation messages are maintained in
CSV files and exported to one Qualtrics-hosted file: `healthplan.json`.


## Source Files

| File | What instructors can update |
|---|---|
| `plan_costs.csv` | Base annual costs for PPO, HMO, and HDHP |
| `benefit_costs.csv` | Annual cost adjustments for each benefit choice |
| `outcomes.csv` | Compensation thresholds and final messages |
| Conversion script settings | Employee contribution rate, development mode, and slider settings |

## Updating Plan or Benefit Costs

1. Open the appropriate source spreadsheet.
2. Change the cost values.
3. Keep PlanType, QID, and ChoiceID identifiers unchanged unless the corresponding Qualtrics questions have changed.
4. Save as CSV UTF-8.
5. Run the [R conversion script](/developers/appendix/conversionscript.md).
6. Upload the regenerated `healthplan.json` to the Qualtrics Files Library.
7. Update the file URL in the preload question if it changed.
8. Test a fresh response.
9. Publish any survey changes.

## Updating Compensation Outcomes

1. Open `outcomes.csv`.
2. Edit the lower and upper boundaries or message text.
3. Keep each `OutcomeID` unique.
4. Ensure the bands have no gaps or overlaps.
5. Regenerate and upload `healthplan.json`.
6. Test costs immediately below, at, and above each boundary.


## Updating the Employee Contribution Rate

In the conversion script, update:

`employeeContributionRate`

For example, `0.30` represents a 30% employee contribution.

The calculator uses:

**Employee monthly contribution =
annual plan cost × contribution rate ÷ months per year**

Update any explanatory survey text that states a specific percentage.

Avoid changing costs or outcome rules during an active assignment.
Otherwise, participants may receive different rules or use cached
configuration from an earlier version.

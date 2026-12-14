# Qualtrics Embedded Data Reference

Embedded data stores the selected plan, cumulative costs, and configuration settings within each simulation response.

JavaScript-managed fields use the `__js_` prefix in Survey Flow. Omit the prefix when calling `setJSEmbeddedData()`.

| Location | Example |
|---|---|
| Survey Flow | `__js_block1Total` |
| JavaScript setter | `setJSEmbeddedData("block1Total", value)` |
| Piped text | `${e://Field/__js_block1Total}` |

## Embedded Variables

Define these fields once, at the top of Survey Flow.

| Variable | Initial value | Purpose |
|---|---|---|
| `__js_plan_type` | Blank | Selected plan ID: `1` = PPO, `2` = HMO, `4` = HDHP. Used to retrieve the base annual cost from `healthplan.json`. |
| `__js_block1Total` | `0` | Cumulative annual cost after medical benefit selections. Provides the starting total for Block 2. |
| `__js_block2Total` | `0` | Cumulative annual cost after prescription selections. Includes Block 1 and provides the starting total for Block 3. |
| `__js_block3Total` | `0` | Final annual cost after additional benefits. Used in the final summary and compensation-outcome calculation. |
| `__js_block1permonth` | `0` | Employee monthly contribution after Block 1. |
| `__js_block2permonth` | `0` | Employee monthly contribution after Block 2. |
| `__js_block3permonth` | `0` | Final employee monthly contribution shown in the summary. |
| `__js_DevelopmentMode` | `0` | Indicates whether development mode is enabled: `1` = enabled, `0` = disabled. |
| `__js_HealthPlanConfigVersion` | Blank | Records the version of `healthplan.json` loaded for the response. Useful for troubleshooting and auditing. |

## Calculation Rules

Each block starts from the preceding cumulative total:

- **Block 1:** Selected plan base cost + visible medical benefit adjustments
- **Block 2:** Block 1 total + visible prescription adjustments
- **Block 3:** Block 2 total + visible additional-benefit adjustments

Employee monthly contribution is calculated using the settings in `healthplan.json`:

**Annual total × employee contribution rate ÷ months per year**

Do not add the three block totals together; each already includes the preceding block.

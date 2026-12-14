# Technical Architecture

The employer-sponsored health insurance simulation uses Qualtrics for delivery and response storage. A single JSON configuration file supplies plan costs, benefit adjustments, calculation settings, and compensation messages.

The current implementation uses question-level JavaScript and a configuration-preload question. 

## Platform Components

| Component | Function |
|---|---|
| Qualtrics | Displays questions, applies Display Logic, records answers, and stores embedded data |
| Qualtrics Files Library | Hosts `healthplan.json` |
| CSV source files | Provide editable plan costs, benefit adjustments, and compensation outcomes |
| R conversion script | Validates source data and generates `healthplan.json` |
| Question-level JavaScript | Loads configuration, calculates costs, updates displays, and presents the final outcome |
| Browser `sessionStorage` | Temporarily stores the configuration as `healthPlanConfig` |
| Browser print dialog | Allows participants to print or save their final plan summary as a PDF |

## Source Files

| File | Contents |
|---|---|
| `plan_costs.csv` | Plan IDs, plan names, and base annual costs |
| `benefit_costs.csv` | Block numbers, QIDs, choice IDs, labels, and annual cost adjustments |
| `outcomes.csv` | Compensation outcome IDs, cost boundaries, and message text |
| R conversion script | Contribution rate, development mode, and slider settings |

The conversion script combines these sources into `healthplan.json`.

## Survey Sequence

The simulation follows this structure:

1. Configuration preload
2. Plan-type selection
3. Medical benefit design
4. Prescription benefit design
5. Additional benefits
6. Final plan summary and compensation outcome
7. End of Survey

Page breaks separate plan selection, the three calculation blocks, and the final summary.

All cost-bearing questions within a block must remain on the same page as that block's calculator.

## Configuration Loading

The **Preparing Your Health Plan Simulation** question:

1. Downloads `healthplan.json` from the Files Library.
2. Checks that the required configuration sections exist.
3. Stores the file in browser `sessionStorage`.
4. Saves development mode and configuration version in embedded data.
5. Displays a ready message and permits progression.

If loading fails, the question displays an error and keeps Next hidden.

The configuration URL is maintained in this preload question's JavaScript.

## Final Summary and Compensation Outcome

The final summary uses:

- Piped question answers for selected benefits
- Embedded data for cumulative costs
- Formatting JavaScript for monetary values and empty rows
- A print button for saving the summary as PDF

The compensation script reads `__js_block3Total` and selects the matching record from `outcomes`.

Each possible final cost must match exactly one outcome. Gaps, overlaps, invalid boundaries, or missing messages produce an error.

## Development Mode

Development mode is set in the JSON configuration.

When enabled, the block calculators may display:

- Starting cost
- Visible-question adjustments
- Cumulative annual cost
- Employee monthly contribution
- Technical identifiers

Disable development mode in the production configuration and verify that diagnostic displays are hidden.

## Maintenance Principles

- Keep one calculator per block.
- Preserve QIDs and choice IDs unless the configuration is updated.
- Do not reset cumulative embedded fields between blocks.
- Do not change costs during an active assignment unless correcting an essential error.
- Test a fresh response after uploading a new configuration.

See [Configuration and Content Updates](/developers/contentworkflow.md) for the update procedure and [Embedded Data Reference](/developers/embeddeddataref.md) for field definitions.

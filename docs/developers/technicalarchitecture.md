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

## Configuration Structure

| JSON property | Purpose |
|---|---|
| `version` | Identifies the configuration version |
| `generatedAt` | Records when the file was generated |
| `settings` | Contains development mode, employee contribution rate, and months per year |
| `plansByChoiceID` | Maps plan-selection IDs to names and base annual costs |
| `benefitsByQID` | Maps benefit questions and choices to annual cost adjustments |
| `slidersByQID` | Defines applicable slider inputs, default values, and cost multipliers |
| `outcomes` | Defines compensation cost bands and final messages |


## Survey Sequence

The simulation follows this structure:

1. Configuration preload
2. Plan-type selection
3. Block 1: Medical benefit design
4. Block 2: Prescription benefit design
5. Block 3: Additional benefits
6. Final plan summary and compensation outcome
7. [HR justification or reflection, if included]
8. End of Survey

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

## Plan Selection

The plan-type question stores the selected plan ID in:

`__js_plan_type`

The calculator uses that ID to retrieve the matching base annual cost from `plansByChoiceID`.

The current mapping is:

| Plan ID | Plan |
|---|---|
| `1` | PPO |
| `2` | HMO |
| `4` | HDHP |

These are the configured internal choice IDs. They should not be assumed to match displayed order or recode values after question edits.

## Block Calculators

Each block has one calculator attached to a question that always appears on its page.

| Block | Starting amount | Added adjustments | Saved total |
|---|---|---|---|
| 1 | Selected plan's base annual cost | Visible medical questions and applicable slider | `__js_block1Total` |
| 2 | Saved Block 1 total | Visible prescription questions | `__js_block2Total` |
| 3 | Saved Block 2 total | Visible additional-benefit questions | `__js_block3Total` |

The calculators recalculate from their starting amount rather than repeatedly adding selection changes.

They update all matching top and bottom display spans and save the current results in embedded data.

Only questions currently present and visible contribute to the calculation. Hidden questions do not contribute costs.

## Live Cost Displays

The calculators update these HTML classes:

| Block | Annual total | Employee monthly contribution |
|---|---|---|
| 1 | `.block1Total` | `.block1permonth` |
| 2 | `.block2Total` | `.block2permonth` |
| 3 | `.block3Total` | `.block3permonth` |

`.planBaseTotal` displays the selected plan's base annual cost.

Live spans update within the current page. Embedded-data piped text is resolved when a page loads, so saved totals should be displayed on a subsequent page.

## Final Summary and Compensation Outcome

The final summary uses:

- Piped question answers for selected benefits
- Embedded data for cumulative costs
- Formatting JavaScript for monetary values and empty rows
- A print button for saving the summary as PDF

The compensation script reads `__js_block3Total` and selects the matching record from `outcomes`.

Each possible final cost must match exactly one outcome. Gaps, overlaps, invalid boundaries, or missing messages produce an error.

## Saved Data Versus Browser Cache

Qualtrics stores the authoritative response record:

- Plan selection
- Benefit answers
- Cumulative annual costs
- Employee monthly contributions
- Configuration version

Browser `sessionStorage` stores the configuration temporarily. It is not a substitute for saved survey responses.

Because there is no global fallback loader, resuming after browser storage is cleared can leave a later calculator without configuration. If resume is offered, test it explicitly and provide a configuration-reload mechanism.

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

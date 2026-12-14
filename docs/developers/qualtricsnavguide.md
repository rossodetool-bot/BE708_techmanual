# Qualtrics Navigation Guide

This guide covers routine maintenance of the employer-sponsored health insurance simulation.

After editing the survey, use **Preview** to test changes. Changes to survey questions or JavaScript must be **published** before they appear in the live survey.

## 1. Edit Question Text or Answer Choices

1. Select the question in the Survey editor.
2. Click its text to edit the wording.
3. Select an answer choice to edit its label.
4. Preview the question after saving.

Changing benefit wording does not update its cost automatically. If the cost changes, also update `benefit_costs.csv` and regenerate `healthplan.json`.

Avoid deleting and recreating questions or choices unnecessarily. Their QIDs and internal choice IDs are used by the cost configuration.

## 2. Change Default Choices

1. Select the question.
2. In the left-hand panel, find **Question Behavior**.
3. Select **Default Choices**.
4. Choose the answer that should be selected when the question appears.
5. Preview the initial selection and displayed cost.

### Keep the Calculator Consistent

Two settings govern defaults:

- **Qualtrics Default Choices:** the answer initially selected in the interface.
- **JSON `defaultChoiceID`:** the cost fallback when no answer is selected.

If the intended default changes, review both settings. The current conversion script sets radio-question fallbacks to Choice ID `1`.

Update the conversion script if the fallback must change, then regenerate and upload `healthplan.json`.

## 3. Review Display Logic

1. Select the question.
2. In the left-hand panel, select **Display Logic**.
3. Review the condition controlling when the question appears.
4. Confirm that it references the correct plan selection or other answer.
5. Preview all affected plan types.

The calculator includes only benefit questions currently present and visible on its page.

Do not move cost questions to another page without updating the calculation architecture.

## 4. Open Question JavaScript

1. Select the question.
2. Select **JavaScript** in the question options.
3. Edit the code.
4. Save the JavaScript editor.
5. Test in a fresh Preview response.

The simulation has:

- One configuration-preload script
- A plan-type selection script
- One calculator per benefit block
- Final-summary formatting and print scripts
- A compensation-outcome script

Do not add a second calculator to the same block. Competing scripts can overwrite totals.

## 5. Update `healthplan.json`

First regenerate the file using the approved R conversion script.

Then:

1. Open the Qualtrics **Main Menu**.
2. Select **Library**.
3. Open the health insurance simulation folder in the **Files Library**.
4. Select `healthplan.json`.
5. Select **Edit**.
6. Replace/re-upload the updated file.
7. Save the change.
8. Copy and test the file URL.

If the URL changed:

1. Return to the survey.
2. Select **Preparing Your Health Plan Simulation**.
3. Open its JavaScript.
4. Update the `fileURL` value.
5. Save and publish the survey.

Start a fresh response to verify the new configuration version. Existing browser sessions may still contain an older cached file.

## 6. Review Embedded Data

1. Open **Survey Flow**.
2. Locate the Embedded Data element at the beginning.
3. Confirm the required fields and their spelling.
4. Save the flow.

Initialize cumulative costs once, before the simulation blocks. Do not reset them between blocks.

See [Embedded Data Reference](/developers/embeddeddataref.md).

## 7. Test and Publish

1. Select **Preview**.
2. Start from the beginning so the configuration preload runs.
3. Select a plan and complete all three blocks.
4. Check live costs, the final summary, and compensation outcome.
5. Test Print / Save as PDF.
6. Select **Publish** when the updated survey is ready.

Repeat testing for HMO, PPO, and HDHP when changes affect shared logic.

## 8. Review and Export Responses

1. Open **Data & Analysis**.
2. Locate the response to review.
3. Check its selected benefits and embedded cost fields.
4. Use **Export & Import → Export Data** to download responses.
5. Choose the desired format and review export options.

Keep test responses separate from instructional analysis.

## 9. Recover an Earlier Survey Version

1. Open the Survey editor.
2. Open **Tools**.
3. Locate **Version History**.
4. Review the available versions before restoring one.
5. Preview the restored survey and publish if appropriate.

Restoring a survey version does not necessarily restore the matching JSON file. Verify that the preload URL and configuration version are compatible with the restored JavaScript.

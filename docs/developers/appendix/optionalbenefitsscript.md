# Optional Benefits Block Calculator Script

```
Qualtrics.SurveyEngine.addOnReady(function () {
    var container = this.getQuestionContainer();

    var timer = null;
    var lastSavedTotal = null;
    var debugBox = null;
    var errorBox = null;

    var eventName = "change.healthPlanBlock3";

    try {
        /*
         * Read the configuration loaded at the start
         * of the simulation.
         */
        var cachedJSON = sessionStorage.getItem(
            "healthPlanConfig"
        );

        if (!cachedJSON) {
            throw new Error(
                "The health plan configuration is not loaded."
            );
        }

        var config = JSON.parse(cachedJSON);

        if (!config.settings || !config.benefitsByQID) {
            throw new Error(
                "The configuration is missing settings or benefit costs."
            );
        }

        /*
         * Start with the saved Block 2 total.
         */
        var previousTotal = requiredNumber(
            "${e://Field/__js_block2Total}",
            "Block 2 annual total"
        );

        var contributionRate = requiredNumber(
            config.settings.employeeContributionRate,
            "Employee contribution rate"
        );

        var monthsPerYear = requiredNumber(
            config.settings.monthsPerYear,
            "Months per year"
        );

        if (
            contributionRate < 0 ||
            contributionRate > 1 ||
            monthsPerYear <= 0
        ) {
            throw new Error(
                "The employee contribution settings are invalid."
            );
        }

        /*
         * Select only the benefit questions configured
         * for Block 3.
         */
        var blockQIDs = Object.keys(
            config.benefitsByQID
        ).filter(function (qid) {
            return Number(
                config.benefitsByQID[qid].block
            ) === 3;
        });

        if (!blockQIDs.length) {
            throw new Error(
                "No Block 3 benefit costs were found. " +
                "Regenerate and reload healthplan.json."
            );
        }

        var developmentMode = (
            config.settings.developmentMode === true ||
            String(config.settings.developmentMode)
                .trim()
                .toLowerCase() === "true"
        );

        if (developmentMode) {
            debugBox = document.createElement("div");

            debugBox.setAttribute("role", "status");
            debugBox.style.padding = "12px";
            debugBox.style.marginBottom = "12px";
            debugBox.style.border = "2px solid #00274c";
            debugBox.style.background = "#f4f7f9";
            debugBox.style.whiteSpace = "pre-wrap";

            container.insertBefore(
                debugBox,
                container.firstChild
            );
        }

        /*
         * Recalculate from the saved Block 2 total.
         * Changing an answer does not repeatedly add its cost.
         */
        function calculateTotal() {
            var total = previousTotal;
            var adjustments = [];

            blockQIDs.forEach(function (qid) {
                var benefit = config.benefitsByQID[qid];
                var element = document.getElementById(qid);

                /*
                 * Preserve the original rule:
                 * only currently visible questions contribute.
                 */
                if (
                    !element ||
                    !jQuery(element).is(":visible")
                ) {
                    return;
                }

                var checked = element.querySelector(
                    "input[type='radio']:checked"
                );

                /*
                 * Preserve the original default-choice behavior.
                 */
                var choiceID = checked
                    ? checked.getAttribute("choiceid")
                    : String(benefit.defaultChoiceID || "");

                var selected = benefit.choices
                    ? benefit.choices[choiceID]
                    : null;

                if (!selected) {
                    throw new Error(
                        qid +
                        ": no configured cost for choice '" +
                        choiceID + "'."
                    );
                }

                var delta = requiredNumber(
                    selected.annualCostDelta,
                    qid + " cost adjustment"
                );

                total += delta;

                adjustments.push(
                    qid + ": " +
                    (delta >= 0 ? "+" : "") +
                    delta.toFixed(2)
                );
            });

            return {
                /*
                 * Preserve the original Block 3 rule:
                 * round the annual total to a whole dollar.
                 */
                annualTotal: Math.round(total),
                adjustments: adjustments
            };
        }

        function updateDisplayAndSave() {
            try {
                var result = calculateTotal();
                var annualTotal = result.annualTotal;

                var monthlyContribution = roundMoney(
                    annualTotal *
                    contributionRate /
                    monthsPerYear
                );

                /*
                 * Update every matching summary span
                 * on the current page.
                 */
                jQuery(".block3Total").text(
                    annualTotal.toFixed(2)
                );

                jQuery(".block3permonth").text(
                    monthlyContribution.toFixed(2)
                );

                /*
                 * Save when the calculated total changes.
                 */
                if (annualTotal !== lastSavedTotal) {
                    Qualtrics.SurveyEngine.setJSEmbeddedData(
                        "block3Total",
                        annualTotal
                    );

                    Qualtrics.SurveyEngine.setJSEmbeddedData(
                        "block3permonth",
                        monthlyContribution
                    );

                    lastSavedTotal = annualTotal;
                }

                if (debugBox) {
                    debugBox.textContent = [
                        "Development mode: Block 3",
                        "Starting Block 2 total: " +
                            previousTotal.toFixed(2),
                        "",
                        "Visible-question adjustments:",
                        result.adjustments.join("\n"),
                        "",
                        "Final annual total: " +
                            annualTotal.toFixed(2),
                        "Employee monthly contribution: " +
                            monthlyContribution.toFixed(2)
                    ].join("\n");
                }

                if (errorBox) {
                    errorBox.remove();
                    errorBox = null;
                }

            } catch (error) {
                showError(error.message);
            }
        }

        /*
         * Update on radio changes, including QID65
         * if it affects which questions are visible.
         */
        jQuery(document).on(
            eventName,
            "input[type='radio']",
            updateDisplayAndSave
        );

        /*
         * Detect visibility changes that occur after
         * Qualtrics applies Display Logic.
         */
        timer = window.setInterval(
            updateDisplayAndSave,
            200
        );

        updateDisplayAndSave();

        /*
         * Clean up when leaving the page.
         */
        Qualtrics.SurveyEngine.addOnUnload(function () {
            if (timer !== null) {
                window.clearInterval(timer);
            }

            jQuery(document).off(
                eventName,
                "input[type='radio']",
                updateDisplayAndSave
            );
        });

    } catch (error) {
        showError(error.message);
    }


    function requiredNumber(value, label) {
        if (
            value === null ||
            value === undefined ||
            String(value).trim() === ""
        ) {
            throw new Error(label + " is missing.");
        }

        var number = Number(value);

        if (!isFinite(number)) {
            throw new Error(label + " is not numeric.");
        }

        return number;
    }


    function roundMoney(value) {
        return Number(value.toFixed(2));
    }


    function showError(message) {
        if (!errorBox) {
            errorBox = document.createElement("div");

            errorBox.setAttribute("role", "alert");
            errorBox.style.padding = "12px";
            errorBox.style.marginBottom = "12px";
            errorBox.style.border = "2px solid #b32d2e";

            container.insertBefore(
                errorBox,
                container.firstChild
            );
        }

        errorBox.textContent =
            "The plan cost could not be calculated. " +
            message;

        console.error(
            "Health plan Block 3 error:",
            message
        );
    }
});
```
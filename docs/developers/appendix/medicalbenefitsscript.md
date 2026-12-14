# Medical Benefits Calculator Script

```
Qualtrics.SurveyEngine.addOnReady(function () {
    var question = this;
    var container = question.getQuestionContainer();

    var planType = String(
        "${e://Field/__js_plan_type}"
    ).trim();

    var config;
    var timer = null;
    var lastSavedTotal = null;
    var debugBox = null;
    var errorBox = null;

    try {
        var cachedJSON = sessionStorage.getItem(
            "healthPlanConfig"
        );

        if (!cachedJSON) {
            throw new Error(
                "The health plan configuration is not loaded."
            );
        }

        config = JSON.parse(cachedJSON);

        var plan = config.plansByChoiceID[planType];

        if (!plan) {
            throw new Error(
                "No base cost was found for plan_type '" +
                planType + "'."
            );
        }

        var baseCost = requiredNumber(
            plan.baseAnnualCost,
            "Base annual cost"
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
                "The contribution settings are invalid."
            );
        }

        var developmentMode = (
            config.settings.developmentMode === true ||
            String(config.settings.developmentMode)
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
         * Calculate from the base cost every time.
         * Never add changes to a previously calculated total.
         */
        function calculateTotal() {
            var total = baseCost;
            var adjustments = [];

            Object.keys(config.benefitsByQID)
                .forEach(function (qid) {
                    var benefit = config.benefitsByQID[qid];

                    if (Number(benefit.block) !== 1) {
                        return;
                    }

                    var element = document.getElementById(qid);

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
                     * Preserve the original fallback when
                     * no answer is selected.
                     */
                    var choiceID = checked
                        ? checked.getAttribute("choiceid")
                        : String(benefit.defaultChoiceID || "");

                    var selected = benefit.choices[choiceID];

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
                        delta
                    );
                });

            /*
             * Add visible Block 1 sliders.
             */
            Object.keys(config.slidersByQID || {})
                .forEach(function (qid) {
                    var slider = config.slidersByQID[qid];

                    if (Number(slider.block) !== 1) {
                        return;
                    }

                    var element = document.getElementById(qid);

                    if (
                        !element ||
                        !jQuery(element).is(":visible")
                    ) {
                        return;
                    }

                    var input = element.querySelector(
                        slider.valueSelector
                    );

                    if (!input) {
                        throw new Error(
                            qid +
                            ": the configured slider input was not found."
                        );
                    }

                    var rawValue = String(
                        input.value || ""
                    ).trim();

                    var sliderValue = rawValue === ""
                        ? requiredNumber(
                            slider.defaultValue,
                            qid + " slider default"
                          )
                        : requiredNumber(
                            rawValue,
                            qid + " slider value"
                          );

                    var multiplier = requiredNumber(
                        slider.annualCostMultiplier,
                        qid + " slider multiplier"
                    );

                    var delta = sliderValue * multiplier;

                    total += delta;

                    adjustments.push(
                        qid + " slider: " +
                        (delta >= 0 ? "+" : "") +
                        delta
                    );
                });

            return {
                annualTotal: roundMoney(total),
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

                jQuery(".planBaseTotal").text(
                    "$" + baseCost.toLocaleString(
                        "en-US",
                        {
                            minimumFractionDigits: 2,
                            maximumFractionDigits: 2
                        }
                    )
                );

                jQuery(".block1Total").text(
                    annualTotal.toFixed(2)
                );

                jQuery(".block1permonth").text(
                    monthlyContribution.toFixed(2)
                );

                /*
                 * Save only when the calculated total changes.
                 */
                if (annualTotal !== lastSavedTotal) {
                    Qualtrics.SurveyEngine.setJSEmbeddedData(
                        "block1Total",
                        annualTotal
                    );

                    Qualtrics.SurveyEngine.setJSEmbeddedData(
                        "block1permonth",
                        monthlyContribution
                    );

                    lastSavedTotal = annualTotal;
                }

                if (debugBox) {
                    debugBox.textContent = [
                        "Development mode: Block 1",
                        "Plan: " + plan.name,
                        "Plan choice ID: " + planType,
                        "Base annual cost: " + baseCost.toFixed(2),
                        "",
                        "Visible-question adjustments:",
                        result.adjustments.join("\n"),
                        "",
                        "Annual total: " + annualTotal.toFixed(2),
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
         * Radio changes update the display promptly.
         */
        var eventName = "change.healthPlanBlock1";

        jQuery(document).on(
            eventName,
            "input[type='radio']",
            updateDisplayAndSave
        );

        /*
         * Polling also detects slider changes and changes
         * in question visibility.
         */
        timer = window.setInterval(
            updateDisplayAndSave,
            200
        );

        updateDisplayAndSave();

        /*
         * Clean up when leaving this page.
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
            "Health plan Block 1 error:",
            message
        );
    }
});
```
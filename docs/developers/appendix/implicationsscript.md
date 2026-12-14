# Plan Implications Block Script

```
Qualtrics.SurveyEngine.addOnReady(function () {
    var container = this.getQuestionContainer();

    var messageElement = container.querySelector(
        ".raiseMessage"
    );

    if (!messageElement) {
        console.error(
            "The compensation question is missing .raiseMessage."
        );
        return;
    }

    try {
        /*
         * Match the field used by the working Block 3 calculator.
         */
        var rawTotal = String(
            "${e://Field/__js_block3Total}"
        ).trim();

        if (!rawTotal || !isFinite(Number(rawTotal))) {
            throw new Error(
                "The final annual plan cost is missing or invalid."
            );
        }

        var total = Number(
            Number(rawTotal).toFixed(2)
        );

        var cachedJSON = sessionStorage.getItem(
            "healthPlanConfig"
        );

        if (!cachedJSON) {
            throw new Error(
                "The health plan configuration is not loaded."
            );
        }

        var config = JSON.parse(cachedJSON);

        if (
            !Array.isArray(config.outcomes) ||
            config.outcomes.length === 0
        ) {
            throw new Error(
                "healthplan.json contains no compensation outcomes."
            );
        }

        var matches = config.outcomes.filter(function (outcome) {
            var minimum = readBoundary(
                outcome.minInclusive
            );

            var maximum = readBoundary(
                outcome.maxExclusive
            );

            return (
                (minimum === null || total >= minimum) &&
                (maximum === null || total < maximum)
            );
        });

        /*
         * Detect gaps and overlapping bands rather than
         * silently displaying the wrong message.
         */
        if (matches.length !== 1) {
            throw new Error(
                "Expected one compensation outcome for $" +
                total.toFixed(2) +
                ", but found " + matches.length +
                ". Check the outcome boundaries."
            );
        }

        var selected = matches[0];

        if (!String(selected.message || "").trim()) {
            throw new Error(
                "The selected compensation message is blank."
            );
        }

        messageElement.textContent = selected.message;

        console.log("Compensation outcome:", {
            annualTotal: total,
            outcomeID: selected.outcomeID,
            message: selected.message
        });

    } catch (error) {
        messageElement.setAttribute("role", "alert");

        messageElement.textContent =
            "The compensation outcome could not be displayed. " +
            "Please contact the simulation administrator.";

        console.error(
            "Compensation outcome error:",
            error
        );
    }

    function readBoundary(value) {
        if (
            value === null ||
            value === undefined ||
            String(value).trim() === ""
        ) {
            return null;
        }

        var number = Number(value);

        if (!isFinite(number)) {
            throw new Error(
                "An outcome boundary is not numeric."
            );
        }

        return number;
    }
});
```
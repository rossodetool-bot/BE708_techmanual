#Summary Script

```
Qualtrics.SurveyEngine.addOnload(function()
{
    document.getElementById("printBtn").onclick = function() {
        window.print();
    };
});
Qualtrics.SurveyEngine.addOnReady(function () {
    var container = this.getQuestionContainer();

    var summary = container.querySelector(
        "#surveySummary"
    );

    if (!summary) {
        return;
    }

    /*
     * Hide rows with no applicable piped answer.
     * A selected answer such as "No coverage" remains visible.
     */
    var rows = summary.querySelectorAll(
        ".summary-benefit-row"
    );

    Array.prototype.forEach.call(rows, function (row) {
        var answer = row.querySelector(
            ".summary-answer"
        );

        if (!answer) {
            return;
        }

        var text = answer.textContent
            .replace(/\s+/g, " ")
            .trim();

        row.hidden = text === "";
    });

    /*
     * Format all saved monetary values with commas
     * and exactly two decimal places.
     */
    var amounts = summary.querySelectorAll(
        ".summary-money"
    );

    Array.prototype.forEach.call(amounts, function (element) {
        var rawValue = element.textContent.trim();

        if (!rawValue) {
            element.textContent = "Unavailable";
            return;
        }

        var amount = Number(rawValue);

        if (!isFinite(amount)) {
            element.textContent = "Unavailable";
            return;
        }

        element.textContent = amount.toLocaleString(
            "en-US",
            {
                minimumFractionDigits: 2,
                maximumFractionDigits: 2
            }
        );
    });
});
```
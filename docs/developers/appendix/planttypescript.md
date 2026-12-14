# Plan Type Script

```
Qualtrics.SurveyEngine.addOnReady(function () {
    var container = this.getQuestionContainer();

    var radios = Array.prototype.slice.call(
        container.querySelectorAll("input[type='radio']")
    );

    function savePlan(radio) {
        var choiceID = radio.getAttribute("choiceid");

        if (
            choiceID !== "1" &&
            choiceID !== "2" &&
            choiceID !== "4"
        ) {
            console.error(
                "Unexpected plan choice ID:",
                choiceID
            );

            return;
        }

        Qualtrics.SurveyEngine.setJSEmbeddedData(
            "plan_type",
            choiceID
        );
    }

    radios.forEach(function (radio) {
        radio.addEventListener("change", function () {
            if (this.checked) {
                savePlan(this);
            }
        });

        if (radio.checked) {
            savePlan(radio);
        }
    });
});
```
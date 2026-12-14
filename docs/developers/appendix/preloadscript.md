# Preload Script

```
Qualtrics.SurveyEngine.addOnReady(function () {
    var question = this;
    var container = question.getQuestionContainer();

    var fileURL = "https://umich.qualtrics.com/ControlPanel/File.php?F=F_3MrkH53qp7XVLba";

    var status = container.querySelector(
        "#healthPlanSetupStatus"
    );

    question.hideNextButton();

    fetch(fileURL, {
        method: "GET",
        cache: "no-store",
        redirect: "follow"
    })
    .then(function (response) {
        if (!response.ok) {
            throw new Error(
                "Configuration request returned HTTP " +
                response.status + "."
            );
        }

        return response.json();
    })
    .then(function (config) {
        if (
            !config ||
            !config.settings ||
            !config.plansByChoiceID ||
            !config.benefitsByQID
        ) {
            throw new Error(
                "The file is missing required configuration sections."
            );
        }

        var rate = Number(
            config.settings.employeeContributionRate
        );

        var months = Number(
            config.settings.monthsPerYear
        );

        if (
            !isFinite(rate) ||
            rate < 0 ||
            rate > 1 ||
            !isFinite(months) ||
            months <= 0
        ) {
            throw new Error(
                "The employee contribution settings are invalid."
            );
        }

        sessionStorage.setItem(
            "healthPlanConfig",
            JSON.stringify(config)
        );

        var developmentMode = (
            config.settings.developmentMode === true ||
            String(config.settings.developmentMode)
                .toLowerCase() === "true"
        );

        Qualtrics.SurveyEngine.setJSEmbeddedData(
            "DevelopmentMode",
            developmentMode ? 1 : 0
        );

        Qualtrics.SurveyEngine.setJSEmbeddedData(
            "HealthPlanConfigVersion",
            String(config.version || "")
        );

        if (status) {
            status.textContent = developmentMode
                ? "Development mode: configuration loaded. Version: " +
                  String(config.version || "Not specified")
                : "The simulation is ready.";
        }

        question.showNextButton();
    })
    .catch(function (error) {
        sessionStorage.removeItem("healthPlanConfig");

        if (status) {
            status.setAttribute("role", "alert");

            status.textContent =
                "The configuration could not be loaded. " +
                error.message +
                " Please refresh the page.";
        }
        console.error("Health plan preload error:", error);
    });
});
```

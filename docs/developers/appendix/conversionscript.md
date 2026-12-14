**Content Conversion Script**

```
install.packages("jsonlite")

# ============================================================
# READ SOURCE FILES
# ============================================================

read_config_csv <- function(filename) {
  data <- utils::read.csv(
    filename,
    stringsAsFactors = FALSE,
    check.names = FALSE,
    colClasses = "character",
    fileEncoding = "UTF-8-BOM",
    strip.white = TRUE,
    na.strings = "",
    comment.char = ""
  )

  names(data) <- trimws(names(data))

  if (nrow(data) == 0L) {
    stop(filename, " contains no rows.", call. = FALSE)
  }

  data
}

plans <- read_config_csv("plan_costs.csv")
benefits <- read_config_csv("benefit_costs.csv")


# ============================================================
# VALIDATION HELPERS
# ============================================================

require_columns <- function(data, required, filename) {
  missing <- setdiff(required, names(data))

  if (length(missing)) {
    stop(
      filename,
      " is missing: ",
      paste(missing, collapse = ", "),
      call. = FALSE
    )
  }
}

require_text <- function(value, label) {
  if (
    length(value) != 1L ||
    is.na(value) ||
    !nzchar(trimws(value))
  ) {
    stop(label, " cannot be blank.", call. = FALSE)
  }

  trimws(value)
}

require_number <- function(value, label) {
  text <- require_text(value, label)

  number <- suppressWarnings(
    as.numeric(text)
  )

  if (!is.finite(number)) {
    stop(label, " must be numeric.", call. = FALSE)
  }

  number
}

require_columns(
  plans,
  c("PlanType", "PlanName", "BaseAnnualCost"),
  "plan_costs.csv"
)

require_columns(
  benefits,
  c(
    "Block",
    "QID",
    "ChoiceID",
    "ChoiceLabel",
    "AnnualCostDelta"
  ),
  "benefit_costs.csv"
)


# ============================================================
# BUILD PLAN CONFIGURATION
# ============================================================

plans_by_choice_id <- list()

for (i in seq_len(nrow(plans))) {
  row <- plans[i, , drop = FALSE]

  plan_id <- require_text(
    row$PlanType[[1]],
    paste("PlanType at row", i + 1L)
  )

  if (!is.null(plans_by_choice_id[[plan_id]])) {
    stop(
      "Duplicate PlanType: ",
      plan_id,
      call. = FALSE
    )
  }

  base_cost <- require_number(
    row$BaseAnnualCost[[1]],
    paste("BaseAnnualCost at row", i + 1L)
  )

  if (base_cost < 0) {
    stop(
      "BaseAnnualCost cannot be negative.",
      call. = FALSE
    )
  }

  plans_by_choice_id[[plan_id]] <- list(
    name = require_text(
      row$PlanName[[1]],
      paste("PlanName at row", i + 1L)
    ),
    baseAnnualCost = base_cost
  )
}


# ============================================================
# BUILD RADIO BENEFIT CONFIGURATION
# ============================================================

benefits_by_qid <- list()

for (i in seq_len(nrow(benefits))) {
  row <- benefits[i, , drop = FALSE]
  csv_row <- i + 1L

  qid <- require_text(
    row$QID[[1]],
    paste("QID at row", csv_row)
  )

  choice_id <- require_text(
    row$ChoiceID[[1]],
    paste("ChoiceID at row", csv_row)
  )

  block <- require_number(
    row$Block[[1]],
    paste("Block at row", csv_row)
  )

  if (
    block != floor(block) ||
    !block %in% 1:3
  ) {
    stop(
      "Block must be 1, 2, or 3 at row ",
      csv_row,
      ".",
      call. = FALSE
    )
  }

  if (!grepl("^QID[0-9]+$", qid)) {
    stop("Invalid QID: ", qid, call. = FALSE)
  }

  if (is.null(benefits_by_qid[[qid]])) {
    benefits_by_qid[[qid]] <- list(
      block = as.integer(block),
      type = "radio",

      # Preserve the current first-choice fallback.
      # Set explicitly so CSV row order does not determine it.
      defaultChoiceID = "1",

      choices = list()
    )
  }

  if (benefits_by_qid[[qid]]$block != block) {
    stop(
      qid,
      " has inconsistent Block values.",
      call. = FALSE
    )
  }

  if (
    !is.null(
      benefits_by_qid[[qid]]$choices[[choice_id]]
    )
  ) {
    stop(
      "Duplicate QID/ChoiceID: ",
      qid,
      " / ",
      choice_id,
      call. = FALSE
    )
  }

  label <- row$ChoiceLabel[[1]]

  if (is.na(label)) {
    label <- ""
  }

  benefits_by_qid[[qid]]$choices[[choice_id]] <- list(
    label = trimws(label),
    annualCostDelta = require_number(
      row$AnnualCostDelta[[1]],
      paste("AnnualCostDelta at row", csv_row)
    )
  )
}

for (qid in names(benefits_by_qid)) {
  default_id <- benefits_by_qid[[qid]]$defaultChoiceID

  if (
    is.null(
      benefits_by_qid[[qid]]$choices[[default_id]]
    )
  ) {
    stop(
      qid,
      " is missing its default choice ",
      default_id,
      ".",
      call. = FALSE
    )
  }
}


# ============================================================
# READ AND BUILD COMPENSATION OUTCOMES
# ============================================================

outcomes <- read_config_csv("outcomes.csv")

require_columns(
  outcomes,
  c(
    "OutcomeID",
    "MinInclusive",
    "MaxExclusive",
    "Message"
  ),
  "outcomes.csv"
)

optional_boundary <- function(value, label) {
  if (
    length(value) != 1L ||
    is.na(value) ||
    !nzchar(trimws(value))
  ) {
    return(NULL)
  }

  require_number(value, label)
}

outcome_records <- lapply(
  seq_len(nrow(outcomes)),
  function(i) {
    row <- outcomes[i, , drop = FALSE]

    minimum <- optional_boundary(
      row$MinInclusive[[1]],
      paste("MinInclusive at outcome row", i + 1L)
    )

    maximum <- optional_boundary(
      row$MaxExclusive[[1]],
      paste("MaxExclusive at outcome row", i + 1L)
    )

    if (
      !is.null(minimum) &&
      !is.null(maximum) &&
      minimum >= maximum
    ) {
      stop(
        "Outcome row ", i + 1L,
        ": MinInclusive must be below MaxExclusive.",
        call. = FALSE
      )
    }

    list(
      outcomeID = require_text(
        row$OutcomeID[[1]],
        paste("OutcomeID at row", i + 1L)
      ),
      minInclusive = minimum,
      maxExclusive = maximum,
      message = require_text(
        row$Message[[1]],
        paste("Message at outcome row", i + 1L)
      )
    )
  }
)

outcome_ids <- vapply(
  outcome_records,
  function(record) record$outcomeID,
  character(1)
)

if (anyDuplicated(outcome_ids)) {
  stop(
    "outcomes.csv contains duplicate OutcomeID values.",
    call. = FALSE
  )
}


# ============================================================
# BUILD OUTPUT
# ============================================================

output <- list(
  version = format(
    Sys.time(),
    "%Y-%m-%d-%H%M%S",
    tz = "UTC"
  ),

  generatedAt = format(
    Sys.time(),
    "%Y-%m-%dT%H:%M:%SZ",
    tz = "UTC"
  ),

  settings = list(
    developmentMode = TRUE,
    employeeContributionRate = 0.30,
    monthsPerYear = 12
  ),

  plansByChoiceID = plans_by_choice_id,

  benefitsByQID = benefits_by_qid,

  slidersByQID = list(
    QID80 = list(
      block = 1,
      valueSelector =
        "input[type='hidden'][id$='true-result']",
      annualCostMultiplier = 1,
      defaultValue = 0
    )
  ),

  outcomes = outcome_records
)

# ============================================================
# WRITE JSON
# ============================================================

jsonlite::write_json(
  output,
  path = "healthplan.json",
  auto_unbox = TRUE,
  pretty = TRUE,
  na = "null",
  null = "null"
)

cat(
  "Created healthplan.json\n",
  "Plans:", length(plans_by_choice_id),
  "\nRadio benefit questions:", length(benefits_by_qid),
  "\nRadio choice records:", nrow(benefits),
  "\nSlider questions:", length(output$slidersByQID),
  "\n"
)


```
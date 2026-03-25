# skills.md
# INSTRUCTIONS: Generate a draft by prompting AI, then manually refine this file.
# Delete these comments before committing.

skills:
  - name: classify_complaint
    description: Classifies a single citizen complaint row into priority, category, reason, and flag.
    input: A single string description of the citizen complaint.
    output: category (string), priority (string), reason (string), flag (string or blank)
    error_handling: Return category "Other", priority "Low", flag "NEEDS_REVIEW", reason "Ambiguous" if description cannot be parsed or categorized.

  - name: batch_classify
    description: Reads input CSV, applies classify_complaint per row, writes output CSV.
    input: file path to input CSV (string), file path for output CSV (string)
    output: A CSV file containing the classifications.
    error_handling: Skips row, logs an error message, and continues down the CSV.

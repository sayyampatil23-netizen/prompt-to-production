# skills.md
# INSTRUCTIONS: Generate a draft by prompting AI, then manually refine this file.
# Delete these comments before committing.

skills:
  - name: load_dataset
    description: Reads CSV, validates columns, and reports null count and their specific rows before returning the data.
    input: file path to the CSV dataset (string).
    output: dataframe or list of validated dictionaries.
    error_handling: Return error if file cannot be read or expected columns are missing.

  - name: compute_growth
    description: Takes ward, category, and growth_type context, and returns a per-period table showing the formula used alongside each result.
    input: ward (string), category (string), growth_type (string), valid dataset.
    output: structured table (list of dicts) with period, computed growth, and formula shown per row.
    error_handling: Raise an alert and refuse to compute if growth_type is not provided.

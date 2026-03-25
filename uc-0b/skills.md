# skills.md
# INSTRUCTIONS: Generate a draft by prompting AI, then manually refine this file.
# Delete these comments before committing.

skills:
  - name: retrieve_policy
    description: Loads a .txt policy file and returns its content as structured, numbered sections.
    input: file path to the policy document (string).
    output: structured numbered sections (list of dicts with section number and text).
    error_handling: Return an error if the file cannot be read or sections cannot be clearly identified.

  - name: summarize_policy
    description: Takes structured sections and produces a compliant summary preserving all clauses and multi-conditions.
    input: structured numbered sections (list of dicts).
    output: A summarized text output containing references to all numbered clauses.
    error_handling: Raise an alert and refuse to summarize if a clause cannot be safely compressed without meaning loss.

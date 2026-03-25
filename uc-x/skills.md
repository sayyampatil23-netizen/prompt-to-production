# skills.md
# INSTRUCTIONS: Generate a draft by prompting AI, then manually refine this file.
# Delete these comments before committing.

skills:
  - name: retrieve_documents
    description: Loads all specified HR, IT, and Finance policy files and indexes them by document name and section number.
    input: list of file paths to policy documents (list of strings).
    output: structured indexed documents (dict maps document and section to content).
    error_handling: Return an error if any specified policy document path is invalid or cannot be read.

  - name: answer_question
    description: Searches indexed documents and returns a explicit single-source answer with correct citations, or the refusal template.
    input: employee question (string), indexed documents.
    output: answer with document and section citation (string).
    error_handling: Refuse to combine documents into a single answer, or return the strict refusal template if the answer is not found.

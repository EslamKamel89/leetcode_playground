# Document a solved LeetCode problem

For each problem the user submits, create one Markdown file in `problems/` using the supplied problem number, title, description, and Python solution.

## Name the file

1. Format the LeetCode problem number with at least two digits. Pad single-digit numbers with a leading zero and keep all digits for larger numbers.
2. Lowercase the title, replace each run of non-alphanumeric characters with a hyphen, and remove leading and trailing hyphens.
3. Join the number and title slug with a hyphen and append `.md`. For example, `1. Two Sum` becomes `problems/01-two-sum.md`.

## Write the file

1. Start with an H1 containing the problem number and title as supplied.
2. Add the supplied description in its original order. Use Markdown headings, lists, inline code, and code blocks to organize the existing text. Preserve the wording, examples, constraints, and values exactly.
   - When an example input is a tree, graph, or another structure that is easier to understand visually, keep the raw input as supplied and add a labeled text diagram directly below it. Use a fenced `text` block to preserve spacing. Match the values and relationships in the raw input.
3. Add a `## Solutions` section after the description. Use `### Python`, `### PHP`, and `### TypeScript` in that order, with fenced code blocks tagged `python`, `php`, and `typescript`.
4. Copy the supplied Python solution verbatim, including comments and indentation.
5. Translate the Python solution into PHP and TypeScript. Preserve its algorithm, control flow, data structure roles, and variable names wherever practical. Adapt syntax, types, and standard-library calls as needed for valid LeetCode submissions with equivalent behavior and time and space complexity.

## Verify the file

- Check that the filename matches the supplied number and title.
- Compare the formatted description and Python code against the submission. Preserve the original content and verify that each added text diagram matches the raw input.
- Check that both translations use the appropriate LeetCode entry point and match the Python solution on the supplied examples and relevant edge cases.

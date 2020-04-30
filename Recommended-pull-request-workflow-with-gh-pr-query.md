## Introduction

The `--todo` option in the `gh-pr-query` tool supports a particular
workflow for Pull Request reviewers and authors. This wiki page
documents this suggested workflow.

## Workflow for reviewers

### Reviewing on GitHub

- Whenever you request a change, do so by starting the request with a
  Markdown checkbox. You can do this by typing `- [ ]` at the start of
  the line, or by clicking on the task list icon in GitHub's editing
  toolbar. GitHub will render this as an unchecked checkbox, and
  `gh-pr-query --todo` will interpret it as an outstanding todo item.

  - Example: `- [ ] Something I'd like you to do`

  - Note the Markdown formatting: in `- [ ]`, there must be a space
    after the dash, between the open and close brackets, and after the
    close bracket. **Tip: if GitHub doesn't render it as a checkbox,
    then `gh-pr-query --todo` won't pick it up either. Edit your comment
    to fix your Markdown formatting.**
  
- Multiple requests can be made in a single comment, but separate
  requests should be listed on their own line, each starting with a
  checkbox.
  
- Note that only text on the same line as a checkbox will be shown by
  `gh-pr-query --todo`, so if you need multiple lines to explain your
  request, try to put a self-contained summary on the first line. (The
  output from `gh-pr-query --todo` will give a link to the full comment,
  so you can see the full details by clicking that link.)

- If a request is optional (e.g., a nit-pick), you can denote it by
  starting your text with `[optional]`, `(optional)` or `optional:`
  (case-insensitive). When running `gh-pr-query --todo`, optional todos
  will be listed after all non-optional todos. Examples:
  
  - `- [ ] [optional] If it's not too hard, please do X`
  - `- [ ] (OPTIONAL) It would be helpful if you could do Y`
  - `- [ ] Optional: If possible, please do Z`

### 

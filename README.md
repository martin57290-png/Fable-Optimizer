# Fable Optimizer

A single-page web app that turns a plain-English legal task into a fully structured
prompt for Claude Fable 5, built for conclusion-first advocacy writing.

## Use it

Open `index.html` in Chrome (double-click the file, or serve it from any static host
such as GitHub Pages). No build step, no dependencies, no network calls: everything
runs locally in the browser, so nothing you type leaves your machine.

1. Describe your task in the left box: the document you need, the key facts, any
   record excerpts. More context produces a stronger prompt.
2. Press **Optimize** (or Ctrl+Enter).
3. Press **Copy prompt** and paste the result into Claude Fable 5.

## What the optimizer does

The generated prompt follows the architecture in Anthropic's "Prompting Claude
Fable 5" guidance:

- **Give the reason, not only the request.** The prompt opens with who you are, what
  the deliverable is, and what it must accomplish. The app detects the document type
  (motion, opposition, brief, demand letter, memo, contract language, and so on) and
  frames the request accordingly.
- **Your assignment, verbatim,** inside an `<assignment>` block.
- **Voice and style rules** for senior-attorney advocacy writing: lead with
  conclusions, kill AI and junior-associate tells, vary sentence length, characterize
  the opposition firmly but professionally, advocate through word choice while keeping
  facts verbatim accurate, plain forceful English, no em dashes.
- **How to work:** act when ready instead of overplanning, stay inside the scope of
  the assignment, pause only for input only you can provide, and treat thinking-out-loud
  input as a request for assessment rather than a draft.
- **Ground every claim:** every fact audited against the record you provided, exact
  quotations, unsupported points flagged `[NEEDS SUPPORT]`, never invented authority.
- **Output shape:** lead with the winning point; readable over merely short.

Review all output before filing. You remain responsible for every citation and
representation.

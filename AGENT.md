# TalkDock Wiki Editing Guide

## Writing and source of truth

- Write concise, readable English. Use the product's names for features and preserve Korean UI labels when quoting the app.
- Verify claims about the final submission against the [`final-submission` branch](https://github.com/snuhcs-course/swpp-2026-project-team-12/tree/final-submission) of the [TalkDock project](https://github.com/snuhcs-course/swpp-2026-project-team-12). For historical work, name the iteration or commit behind the claim.
- Ask the user a specific question when the intended scope, required revision, or conflicting evidence remains unclear after checking the available sources. Wait for clarification before making edits that depend on the answer.
- Keep implementation details in [Design Documentation](Design-Documentation), user stories and acceptance criteria in [Requirements and Specifications](Requirements-and-Specifications), and evaluation methods and results in [Testing Documentation](Testing-Documentation). Preserve links to the evidence behind reported results.
- Guidelines are all in [here](docs/)

* Don't change [Project-Proposal](./Project-Proposal.md)

## Visuals

- Use a visual when it makes a workflow, architecture, or result easier to understand at a glance. Reuse project artwork from the [asset catalog](./images/assets/README.md) or existing figures in `images/`.
- Use scripts such as Python for new diagrams and charts. Aim for publication-quality figures with readable labels, a clear reading order, and scales and units where applicable. Do not use generative models to create new visuals for the wiki.
- Use wiki-relative paths with forward slashes and give images descriptive alt text. Caption screenshots with their platform and screen mode where relevant. Use demo or synthetic data and link to the source of charts or reported measurements.

## Revision history

Before committing wiki changes, update the **Document Revision History** table in [Overview](Overview). Follow the `n.x` versioning pattern for Iteration `n`, and record the date, contributor, and a brief summary of the changes.

* After finishing iteration-5, then $n=6$.

## References

- [Heuristic Evaluation](https://docs.google.com/spreadsheets/d/1qFz5aSprgZ8p72brkT9WdwVF-wHGg1RPwuhV3BV_jfM/edit?gid=1023529478#gid=1023529478)
- [UAT Cycle 1](https://docs.google.com/spreadsheets/d/1SlSloTqU0w13SzuzLH4O_bRzMFwz0yGLuNq7IoscpOM/edit?gid=0#gid=0)
- [UAT Cycle 2](https://docs.google.com/spreadsheets/d/1OOM09yjXMWIruggq98AyqoO-K7Scp29ySDfe5uqqOcM/edit?gid=1532218602#gid=1532218602)
- [Alpha Testing](https://docs.google.com/spreadsheets/d/1IO_fcanccy2echywUQdctjlJITr9iifyLwOppCsq8XQ/edit)
- [Beta Testing Results](./docs/beta_result.md)
- [Project Schedule](https://docs.google.com/spreadsheets/d/1RMPERcRnWdphGvunKcetfdBug1icTlRwCE97QlOPsnw/edit?gid=1533464390#gid=1533464390)

---
name: profile-sprint
description: "Work The profile's GitHub issues one after another, unattended, for as long as the Claude usage budget allows: picks the next issue Claude can do alone, builds and commits it, and checkpoints (push, one PR, issue notes) before the 5-hour or weekly limit runs out. Use when asked to sprint, burn down the board, 'do as many issues as you can', or work until the limit."
---

# The profile sprint

<!-- shared -->

## In this repo

**What the sprint may not do, beyond the rules above:**
- Invent or change a fact about the owner: jobs, dates, education, numbers, links. Those come from the owner.
- Replace `Andrew_Tissi_Resume.pdf`. The owner supplies the file.
- Rename `README.MD`, or move an image it uses. The page on github.com breaks.

**Build and checks.** There is no build and no test suite.
- Every `assets/` path and link in `README.MD` still resolves.
- A picture with a light and a dark version is changed in both.
- GitHub strips styles and scripts from a README: look at the branch's README on github.com, light and dark, at
  phone width too. What was not looked at there: `finish N --needs-live`.

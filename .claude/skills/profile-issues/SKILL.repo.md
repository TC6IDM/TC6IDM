---
name: profile-issues
description: "Log work on the owner's GitHub profile README and resume as GitHub issues in the house format: one parent per piece of work with a sub-issue per part, the label set, milestones and the Project board. Use whenever the owner mentions a feature, change, bug, idea, task or decision about The profile, when asked to go through the Inbox issue, and whenever anyone asks to work on, pick up, finish or close an issue."
---

# The profile's GitHub issues

Every repo-specific value (repo, Project number, milestones, labels, board fields) lives in `config.mjs` in this
folder; the scripts read it from there. The scripts themselves come from claude-workflow
(`.claude/workflow.lock.json` says which version).

## The repo is public

Never put in an issue, a comment or a PR: a phone number, a home address, a password or token, anything about an
employer that is not already on the profile, or anything from a private project that is not already public.

<!-- shared -->

## In this repo

## Labels (every issue gets one of each group that applies)

| Group | Labels |
|---|---|
| Type | `type:epic` (parent), `type:feature`, `type:bug`, `type:task`, `type:research`, `type:decision` |
| Part | `platform:readme` (`README.MD`, `assets/`), `platform:resume` (the PDF), `platform:tooling` (`.claude/`, `.github/`) |
| Area | `area:copy` `area:look` `area:devx` `area:docs` |
| Priority | `P0` broken for visitors now · `P1` next up · `P2` soon · `P3` nice to have |
| Size | `size:S` about one session · `size:M` two or three · `size:L` a week or more |
| Who | `who:claude` · `who:you` (a decision, an account, the owner's own words or files) · `who:together` (a real phone, the owner's accounts) |
| Status | `status:blocked` · `status:needs-decision` |

`inbox` is only for the pinned Inbox issue. Colours and descriptions are `LABELS` in `config.mjs`.

## Milestones

`Now`, then `Later` (`MILESTONES` in `config.mjs`).

## Titles and bodies

Titles: plain words, the outcome, part first on a sub-issue. A body says what a visitor sees today, what should
change (naming the real files), and **Done when** as `- [ ]` boxes. Say **Blocked by …** at the top when it is.
A decision issue lists the options and a recommendation.

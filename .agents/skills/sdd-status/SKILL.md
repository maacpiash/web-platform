---
name: sdd-status
description: Show which SDD step the current branch's feature is at, what is done, and what to do next. Use when the user asks where they left off on a feature or what the next SDD step is.
---

# Status

**STRICTLY READ-ONLY**: Do **not** modify any files, change git state, or run another SDD skill. Do not run tests or builds.

The user may be returning after a long time. Report what the files show, and do not rely on earlier conversation.

## 1. Find the Feature

Use the order in `docs/agents/sdd.md`, with these differences:

- Say how the feature was found: named by the user, matching branch, `.agents/feature.json`, or the only folder.
- If it was not named and does not match the branch, say that the branch has no feature of its own, and present it as the last or only feature, not as the branch's.
- If the branch is `trunk`, or no feature is found, list every folder in `docs/specs/` with its step instead of asking. If there are none, say that nothing has been started and suggest `/sdd-specify`.

## 2. Determine the Step

Use the first row that matches:

| Condition                                        | Step                     | Next                                            |
| ------------------------------------------------ | ------------------------ | ----------------------------------------------- |
| `0-spec.md` is missing                           | Not started              | `/sdd-specify`                                  |
| `0-spec.md` has template placeholders            | Specify, in progress     | `/sdd-specify`                                  |
| `0-spec.md` has `[NEEDS CLARIFICATION` markers   | Clarify, needed          | `/sdd-clarify`                                  |
| `1-plan.md` is missing                           | Specify, done            | `/sdd-plan`, optionally `/sdd-clarify` first    |
| `1-plan.md` has placeholders or unresolved items | Plan, in progress        | `/sdd-plan`                                     |
| `2-tasks.md` is missing                          | Plan, done               | `/sdd-tasks`                                    |
| `2-tasks.md` has placeholders, or has no tasks   | Tasks, in progress       | `/sdd-tasks`                                    |
| no task is checked                               | Tasks, done              | `/sdd-implement`, optionally `/sdd-analyze` first |
| some tasks are checked                           | Implement, in progress   | `/sdd-implement`                                |
| all tasks are checked                            | Implement, done          | review and commit                               |

- **Placeholders** are text from the step's template that should have been replaced, such as `[FEATURE NAME]`, `[DATE]`, or `TXXX`. Compare with the template in that skill's folder. `[P]`, `[US1]`, and checkboxes are not placeholders. `NEEDS CLARIFICATION` in `1-plan.md` is an unresolved item.
- **Tasks** are lines such as `- [ ] T001 ...`. Both `[x]` and `[X]` are checked.

`sdd-analyze` leaves no file, so never claim that it has or has not been run.

## 3. Look for Anything Off

Report only what applies:

- Unchecked items in `checklists/`
- `research.md` or `quickstart.md` missing although `1-plan.md` exists (planning may have been interrupted)
- A file that is out of date: an earlier file was committed after it, or an earlier file has uncommitted changes while it has none. Use git history, not file modification times, which change on checkout.
- Uncommitted changes in the working tree
- Unchecked tasks before a checked one
- A branch that is behind or ahead of its upstream, using only what is already fetched

## 4. Report

Keep it short enough to read at a glance. Leave out lines that do not apply.

```markdown
## 001-feature-name: [Step]

[One sentence on what the feature is, from the spec]

**Branch**: [name] ([how the feature was found])
**Last activity**: [date and how long ago] ([subject of the last commit on this branch])

- [x] Specify
- [x] Clarify ([n] questions answered)
- [x] Plan
- [x] Tasks ([n] tasks)
- [ ] Implement: [done]/[total]
  - [x] Phase 1: Setup (3/3)
  - [ ] Phase 2: Foundational (1/4) ← you are here

**Next task**: T005 [description]

**Check first**:
- [anything found in step 3]

**Next**: `/sdd-implement`
```

Show Clarify only if the spec has a `## Clarifications` section or the step is "Clarify, needed". Use the phase names in `2-tasks.md`. End with exactly one recommended next command, unless the step is "Implement, done".

# Spec-Driven Development

Read this before creating, changing, or implementing a feature specification.

Except for `sdd-status`, the `sdd-*` skills in `.agents/skills/` are adapted from [GitHub Spec Kit](https://github.com/github/spec-kit) 0.16.4 ([license](../../.agents/licenses/spec-kit.txt)). Spec Kit itself is not installed. This file replaces its scripts and settings.

## Workflow

1. `sdd-specify`
2. `sdd-clarify` (optional)
3. `sdd-plan`
4. `sdd-tasks`
5. `sdd-analyze` (optional)
6. `sdd-implement`

At any point, `sdd-status` shows which step the current branch's feature is at. It changes nothing.

## Paths

Each feature has a folder in `docs/specs/`, such as `docs/specs/001-user-auth/`. The skills refer to it with these names:

| Name                       | Meaning                                                                                                                                   |
| -------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------- |
| `FEATURE_DIR`, `SPECS_DIR` | the feature's folder                                                                                                                      |
| `FEATURE_SPEC`             | `0-spec.md` in that folder                                                                                                                |
| `IMPL_PLAN`                | `1-plan.md` in that folder                                                                                                                |
| `TASKS`                    | `2-tasks.md` in that folder                                                                                                               |
| `AVAILABLE_DOCS`           | whichever of `research.md`, `data-model.md`, `contracts/`, `quickstart.md`, and (for analyze and implement) `2-tasks.md` exist in that folder |
| `BRANCH`                   | the current git branch                                                                                                                    |

## Resolving the Feature

Every skill except `sdd-specify` finds the feature in this order:

1. The feature the user named, by number, name, or folder.
2. The folder whose name matches the current git branch, ignoring any prefix such as `feature/`.
3. The folder recorded in `.agents/feature.json`, which `sdd-specify` writes. It is local to each checkout and ignored by git.
4. The only folder in `docs/specs/`, if there is exactly one.

Otherwise, list the folders and ask.

If a required file is missing, stop and name the skill that creates it: `sdd-specify` for `0-spec.md`, `sdd-plan` for `1-plan.md`, `sdd-tasks` for `2-tasks.md`.

## Constitution

Where a skill refers to the constitution, read:

- [AGENTS.md](../../AGENTS.md), including its guiding principles
- [ARCHITECTURE.md](../../ARCHITECTURE.md), especially its stable boundaries
- the files in `docs/agents/` that apply to the work
- the accepted decisions in `docs/decisions/`

# PKB Source Package Contract — Standalone Chat Review

## Schema

Package-based modes require:

```text
PACKAGE_SCHEMA_VERSION:
1
```

Unknown or missing versions must return `BLOCKED`. Do not guess compatibility.

## Purpose

A new PKB task may not have access to the earlier Chat window, Project, or Codex task. The package must be self-contained enough to classify durable knowledge without reopening or reinterpreting the source conversation.

A Source Package is a transport format, not independent evidence.

## Repository-state Handoff

`EXPECTED_DIRTY_FILES` may be `NONE`, an explicit list of known paths, or `NEEDS_CONFIRMATION`. `NEEDS_CONFIRMATION` means the handoff author did not inspect or cannot know the local worktree. The local executor must inspect the actual Git status and may continue read-only routing, deduplication, and source review. Existing changes must be preserved. An unexplained or overlapping change stops only the write that cannot be safely isolated unless repository identity, source integrity, or privacy is uncertain.

## `CHAT_WINDOW_REVIEW`

This is the default mode for the PKB Bridge Prompt and can be used after **any Chat window**.

Require:

```text
PKB_ABSORPTION_RECOMMENDED:
YES
```

The package should contain:

- minimum Chat-window background;
- optional project or closeout background, or `NONE`;
- Personal Context candidates;
- Pitfall candidates;
- PKB operating-rule candidates;
- possible existing coverage;
- topic-specific or project-specific details to strip;
- content explicitly excluded from PKB;
- fact levels and uncertainties;
- when a candidate depends on an external project's implementation, the project Current or user-supplied reference asset that established the implementation fact, plus any unresolved evidence gap.

This mode must not require:

- a Project;
- Project Closeout;
- `PKB_SYNC_REQUIRED`;
- source-project branch, commit, Hash, or clean-worktree evidence.

If the Bridge Prompt finds no eligible durable candidate, it must output `NO_PKB_ACTION_REQUIRED` and must not create a package.

## External Prompt Library Alignment Item

The central Bridge Prompt is maintained outside this PKB repository and requires a separate owner update. The first conflict is between the candidate block `ACTION` field, which uses wording such as `MERGE_WITH_EXISTING`, and the deduplication or execution action list, which uses the Skill vocabulary `MERGE_INTO_EXISTING_ENTRY`, `UPDATE_EXISTING`, and `CREATE_NEW_ENTRY`. The second conflict is between the Bridge no-candidate branch, which uses `NO_PKB_ACTION_REQUIRED`, and the output or result section, which also presents the post-routing Skill result `ALREADY_IN_DESIRED_STATE` as a no-candidate outcome.

The PKB interface is authoritative here: Bridge candidates use the recommended actions defined in the Skill, a Bridge with no eligible candidate returns `NO_PKB_ACTION_REQUIRED` without creating a package, and `ALREADY_IN_DESIRED_STATE` is reserved for the Skill after repository routing and deduplication. Do not edit the external Prompt or its pointer from this Skill; report the two conflicting Bridge locations for the Prompt Library owner.

## `PROJECT_CLOSEOUT_PACKAGE`

This optional compatibility mode is used when a Project Closeout Skill directly generates the PKB call package.

Require an explicit:

```text
PKB_SYNC_REQUIRED:
YES
```

If `NO`, perform no PKB action. If missing or ambiguous, block only in this source mode.

The package should contain, where applicable:

- minimum source project or workstream background;
- closeout result and why the work changed;
- evidence that the source project preserved its own Current state;
- local branch/commit/clean-worktree evidence;
- Personal Context candidates;
- Pitfall candidates;
- PKB operating-rule candidates;
- possible existing coverage;
- project-specific details that must be stripped;
- items that must remain in the source project;
- fact levels and uncertainties;
- when a candidate depends on implementation facts, the source-project Current or validated reference that established them, plus any unresolved evidence gap.

Project Closeout is a convenience source, not the universal PKB entry point. PKB principles must not be used as substitute evidence for current project contracts.

## `USER_PROVIDED_SOURCE_PACKAGE`

Use for user-supplied durable knowledge not necessarily tied to a Chat review or Project Closeout, such as a pasted operating principle, research package, or manually assembled incident set.

Do not require project-closeout evidence unless the package relies on a source repository.

## `CURRENT_CODEX_THREAD`

Use only when the current Codex task actually includes the relevant work and evidence. Never assume access to an earlier task or hidden thread.

## `LOCAL_SOURCE_FILE`

Use only the explicitly supplied local file. Do not browse neighboring project files unless separately authorized and necessary.

## `REPOSITORY_ONLY`

Use only to audit current PKB structure, ownership, duplication, or existing coverage. It does not authorize inventing source evidence.


## Source Authority

For every implementation-dependent candidate, distinguish:

- `PKB_CURRENT`: durable preferences, governance, and verified Pitfalls consulted;
- `PROJECT_CURRENT`: current project files, code, formal documents, or user-supplied validated references that establish implementation facts;
- `CURRENT_SOURCE`: the current Chat, package, file, or Codex evidence and authorization.

A package may summarize project evidence, but it must identify the underlying source. When the underlying project Current or reference evidence is unavailable, preserve the gap as `NEEDS_CONFIRMATION` or keep the item project-only. Do not infer Secret names, authentication paths, module identities, schemas, field keys, Runtime structures, or other current contracts from PKB guidance alone.

## Fact Levels

Use:

- `USER_CONFIRMED`
- `USER_PROVIDED`
- `OBSERVED_WORKFLOW`
- `INFERENCE`
- `NEEDS_CONFIRMATION`

Only `USER_CONFIRMED`, `USER_PROVIDED`, or a concretely evidenced `OBSERVED_WORKFLOW` may become formal candidates. Treat the user's statement, a project-limited decision, an observed workflow, and an AI summary as distinct evidence. A historic “confirmed” label or commit does not alone establish the user's original words; disputed attribution needs a narrower statement or `NEEDS_CONFIRMATION`.

`INFERENCE` and `NEEDS_CONFIRMATION` may be reported but must not be written into PKB.

## Source Sufficiency

A source is sufficient when each candidate can be judged on:

1. the durable behavior, preference, operating rule, or lesson proposed;
2. the real evidence supporting it;
3. whether it is durable, project-only, temporary, or general-information-only;
4. the likely owner file;
5. material uncertainty or privacy boundary.

Only `PROJECT_CLOSEOUT_PACKAGE` additionally requires source-project closeout and clean-worktree evidence.

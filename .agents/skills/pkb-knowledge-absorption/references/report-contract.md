# Report Contract

## Phase-one Audit

Keep the default audit concise. Report:

### Repository Gate

- repository;
- branch;
- HEAD;
- Git status;
- read-only audit can continue: `YES` or `NO`;
- safe write scope: exact files or entries, or `NONE`;
- blocked write scope and the overlapping or unresolved change, when applicable.


### Authority and Evidence Summary

Report only the sources material to the decisions:

- PKB files or entries consulted;
- external-project Current files or user-supplied reference assets consulted;
- current Chat, Source Package, or Codex evidence used;
- implementation facts established by those sources;
- unresolved evidence gaps that must not be guessed.

The GitHub mirror may be reported as the online retrieval source, but the local PKB remains the editing and Current authority.

### Existing Coverage

State the relevant existing owner and whether the candidate is already covered.

### Candidate Decisions

For each material candidate whose disposition needs explanation, include only:

- candidate;
- fact level;
- knowledge type;
- existing owner or coverage;
- recommended action;
- project-specific details to strip;
- unresolved decision, if any.

### Bounded Execution Package

Provide one recommended set of local files and entries when a decision is still needed. If the user already authorized a bounded direct edit, execute after confirming that those files and entries can be safely isolated, then report the actual changes. State `MIRROR_SYNC_MODE` separately; mirror synchronization is never implied by file-edit approval.

### No-action Items

Identify items that are already covered, project-only, unverified, temporary, sensitive, or without durable value.

An `AUDIT_ONLY` or pending `AUDIT_THEN_CONFIRM` phase must not modify, delete, stage, or commit. Report `AUDITED_NO_WRITE` or `WAITING_FOR_DECISION`; an audit finding is not a completed edit.

Expand into detailed evidence tables only when a deletion, major compression, cross-file move, disputed classification, or other high-risk change requires it.

## Bridge and Source-mode Boundary

- A Chat-window Bridge with no eligible durable candidate returns `NO_PKB_ACTION_REQUIRED` and creates no Source Package.
- `ALREADY_IN_DESIRED_STATE` is a Skill execution result used after a valid source reaches repository routing and deduplication; it is not a replacement for the Bridge result.
- `CHAT_WINDOW_REVIEW` is the default independent source mode and must not inherit Project, Project Closeout, `PKB_SYNC_REQUIRED`, branch, commit, or clean-worktree gates.
- `PROJECT_CLOSEOUT_PACKAGE` is an optional compatibility entry whose closeout gates apply only in that source mode.

## Final Report

For routine work, report concisely: the result, actual source and scope, changed files and important movement or correction, key validation and its limits, actual blockers, branch/HEAD/worktree, and whether stage, commit, push, or mirror sync happened. Distinguish audit, edited, validated, committed, and mirrored states. For a small change, default to the result, key validation, and any real blocker; do not expand every contract field. Show a candidate and destination table only when it helps explain a disputed move, major compression, or incomplete decision.

When an external caller explicitly requires the legacy machine-readable contract, use the following fields; otherwise do not print a long list of `NONE` or `N/A` placeholders:

```text
PERSONAL_KNOWLEDGE_REVIEWED:
PACKAGE_SCHEMA_VERSION:
SOURCE_MODE:
SOURCE_SCOPE:
KNOWLEDGE_FOCUS:
EXECUTION_RESULT:
FILES_MODIFIED:
PERSONAL_CONTEXT_UPDATED:
CODING_OWNER_UPDATED:
PITFALL_LOG_UPDATED:
PKB_AGENTS_UPDATED:
PKB_PROJECT_UPDATED:
ARCHIVE_UPDATED:
KNOWLEDGE_ADDED:
KNOWLEDGE_MERGED:
KNOWLEDGE_MOVED:
ALREADY_COVERED:
PROJECT_ONLY_ITEMS:
WORKSPACE_RULE_FOLLOW_UP_REQUIRED:
PROJECT_SPECIFIC_DETAILS_ADDED:
SECRET_VALUES_EXPOSED:
SENSITIVE_INFERENCES_ADDED:
SEMANTIC_PRESERVATION_RESULT:
GIT_DIFF_CHECK:
COMMIT_HASH:
CURRENT_BRANCH:
WORKTREE_CLEAN:
MIRROR_SYNC_MODE:
MIRROR_REMOTE:
MIRROR_SYNC_STATUS:
MIRROR_COMMIT:
PUSH_PERFORMED:
CLOUD_SYNC_PERFORMED:
OTHER_REPOS_MODIFIED:
NEXT_ACTION:
```

Use `ACTION_COMPLETED_NOW`, `ALREADY_IN_DESIRED_STATE`, or `BLOCKED` for `EXECUTION_RESULT`.

Never conflate candidate identification, file edits, validation, and commit state.


## Mirror Reporting Rules

- `MIRROR_SYNC_MODE` is `NO_SYNC` or `SYNC_AFTER_VALIDATED_COMMIT`.
- `MIRROR_SYNC_STATUS` is `NOT_REQUESTED`, `COMPLETED`, `FAILED`, or `BLOCKED`.
- `MIRROR_COMMIT` is the validated local commit confirmed on the remote, or `NONE`.
- `PUSH_PERFORMED` is `YES` only when the authorized GitHub mirror push actually completed.
- `CLOUD_SYNC_PERFORMED` is `GITHUB_READ_ONLY_MIRROR_ONLY` for that authorized push; otherwise `NO`. Any other cloud synchronization is out of scope and prohibited.
- If local absorption and commit succeed but optional mirror synchronization fails, report the local work accurately as completed, set mirror status to `FAILED` or `BLOCKED`, and give the exact remaining mirror action. Do not claim that the mirror is current.

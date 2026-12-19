<!-- SPDX-License-Identifier: GPL-3.0-only -->
<!-- Copyright (C) 2026 James Morris <jamorris@linux.microsoft.com> -->

# Security-reviewer handoff

**Last updated:** 2026-12-19 (UTC)

## Overall position

The component was created on 2026-09-06 by extracting and generalizing the
Helium proof-of-concept review contract at commit
`9b3ff4e9441e5b4434a8ec37794dee1d941e11ef` (branch
`helium-te-travel-fedora44`); see `AUTHORS.md` for the per-file derivation
record. Helium was read only and not changed.

`main` was at the `PMR-151` owner commit
`015c5616852060a7a451438663ba03c8a9a9226a`, 0/0 with last-fetched
`origin/main` and with no tags, when the 2026-12-01 owner session started;
that session read this from the clone's Git files and ran no Git command. The
Project Manager records that the responsible human force-pushed the `PMR-138`
replacement commit `8055becd9b785ffa8bf389b15eb5adbafaf86036` with lease on
2026-11-08, that the publication gate's `audit --all-refs` of this clone then
passed, and that `PMR-138`, `PMR-118`, and `PMR-123` are closed. On 2026-11-10 the responsible human replaced the GitHub repository
`beryllium-project/security-reviewer` from this clone's `main`
(`PMD-20261110-002`); the Project Manager records it public again, and the P0
hold ended (`PMD-20261110-003`). Every public push still passes the installed
gate and needs its own responsible-human decision. The replaced commits are
identified only in private parent records.

`PMR-141` (`PMD-20261108-001`), completed in owner commit
`68f4379bdd96db622eaa728bfd4fdcc60ec47c1b`, adds a `Publication gate`
section to the repository instructions, the orchestrator profile, and
`AGENT-INTERFACE.md`, with a `README.md` pointer. Before any push to a public
remote, public repository creation, visibility change, or public release,
pull-request, issue, or wiki text, and on `check publication gate`, the agent
loads the user-level `beryllium-publication-gate` skill and gives the
responsible human the gate's `check` command, and before public repository
creation or a visibility change also `audit --repo . --all-refs` after
fetching every ref including tags. The gate runs Python and Git, which the
agent may not run here, so its commands are admitted as responsible-human
commands; the agent's execute allowlist is unchanged. `PMR-151`
(`PMD-20261108-003`), completed in owner commit
`015c5616852060a7a451438663ba03c8a9a9226a`, pins the launch command in
`README.md` and `AGENT-INTERFACE.md` to
`cd security-reviewer && copilot --model claude-opus-5.5 --reasoning-effort max --context long_context --agent security-reviewer`.
The Project Manager closed both on 2026-11-16 and records that the
responsible human pushed both that day after the gate's `check` passed.

Every session reads and SHA-checks the `workspace://SOT.md` startup anchor
before any target, sibling, component, or tasking resolution (`PMR-118`).
Model use follows the multi-model SOP of `PMD-20261201-001` (`PMR-174`),
which supersedes the one-model rule of `PMD-20261006-001` (`PMR-123`): all
four profiles keep `claude-opus-5.5` with reasoning effort `max` and context
tier `long_context` as their pin and default, and `## Model SOP` in
`.github/copilot-instructions.md` states the admitted alternatives and their
maxima. A security review runs only on explicit responsible-human request,
by default on a different model family from the work it reviews, and is not
standard practice. Non-public model identifiers are recorded as `unlisted`
with a `/package/model_id` qualification. The package validator and the repository
suite delegate denylisted-term detection to the shared publication gate's
`scan-tree` when it is installed and otherwise print a notice and skip that
scan; their tests use a synthetic term. The responsible human runs every Git
command in this component.

The repository was first pushed public on 2026-09-06, and `PMD-20261012-002`
records the responsible human's decision to keep it public. `PMR-111` is
superseded by `PMR-138`.

No engagement has been run: `reviews/` and `syntheses/` are empty,
`SECURITY-REVIEWS.md` records an empty package set, the discovery log has no
source rows, and the Project Manager queue is empty.

## What exists

- one user-facing `security-reviewer` orchestrator
  (`.github/agents/security-reviewer.agent.md`) and three write-disabled
  specialists (`security-evidence`, `security-research`,
  `security-finding-review`), all pinned to `claude-opus-5.5` with invocation
  defaults reasoning effort `max` and context tier `long_context`, under the
  multi-model SOP of `PMD-20261201-001` (`## Model SOP` in
  `.github/copilot-instructions.md`, `PMR-174`): an admitted alternative runs
  at its maximum effort and context tier when the responsible human or this
  repository's own committed settings request it, named on the launch, with
  `gpt-6-luna` as the mechanical-task default and no specialist on a
  mechanical-tier model; a code or security review defaults, as appropriate,
  to a different model family, so `security-finding-review` defaults to
  `gpt-6.2-sol` under a `claude` orchestrator, and complex coding and
  planning get one review round; an unavailable value stops without silent
  fallback; a security review runs only on explicit responsible-human request
  and is not standard practice;
- the `workspace://SOT.md` startup anchor: before any target, sibling,
  component, or tasking resolution the orchestrator reads the current anchor,
  hashes it with `bash ./scripts/readonly-inspect.sh hash-file workspace SOT.md`,
  and compares the digest with the one pinned in its generated Project Manager
  tasking view; the specialists read the anchor and require the
  orchestrator's matching startup-anchor record;
- publication-safe model provenance across the active instructions, agent
  profiles, skill, review contract, manifest linter, package validator,
  templates, fixtures, and tests; `unlisted` requires a
  `/package/model_id` qualification; no denylisted identifier is embedded
  in any form, and the package validator and the repository suite delegate
  denylisted-term detection to the shared publication gate's `scan-tree`
  when it is installed, printing a notice and skipping that scan otherwise;
- the `beryllium-security-review` skill
  (`.github/skills/beryllium-security-review/SKILL.md`) with guided intake,
  exact-revision freeze, deterministic discovery, the `Independent review |
  Synthesis` mode gate, the `APPROVAL-NNN` approved-execution workflow, the
  Helium report set, the synthesis method, and the `Human review target`
  reply contract;
- the exact fail-closed Project Manager startup resolver for
  `check Project Manager tasking`:
  `bash "${PWD%/*}/project-manager/scripts/project-tasking.sh" resolve .`;
  it is the sole sibling-command exception, is outside every package, and has
  no session-history, task/todo-database, background-agent, prior-chat, or
  memory fallback;
- the `Publication gate` section (`PMR-141`, `PMD-20261108-001`): every push
  to a public remote, public repository creation, visibility change, or
  public release, pull-request, issue, or wiki text, and the trigger phrase
  `check publication gate`, load the user-level `beryllium-publication-gate`
  skill; the gate's `check` and `audit --repo . --all-refs` commands are
  responsible-human commands outside the agent's execute allowlist;
- the pinned launch command in `README.md` and `AGENT-INTERFACE.md`
  (`PMR-151`, `PMD-20261108-003`), which names the project model, reasoning
  effort, and context tier on the same line:
  `cd security-reviewer && copilot --model claude-opus-5.5 --reasoning-effort max --context long_context --agent security-reviewer`;
- repository instructions, `AGENT-INTERFACE.md`, `RESEARCH-SOURCES.md`,
  `README.md`, `SOURCE-DISCOVERY-LOG.md`, `outbox/pm-queue.md`, and the
  `inbox/` and `scratch/` policy files;
- the generalized review contract under `contracts/` (prompt, provenance
  contract, manifest schema `urn:beryllium:security-review-manifest:1.0.0`,
  template);
- maintained scripts under `scripts/` (read-only inspection, discovery,
  scaffolders, approved-command runner, evidence hasher, manifest linter and
  wrapper, validator, index generator), package templates under
  `templates/`, and the contract suite under `tests/` with synthetic
  fixtures;
- `LICENSES/GPL-3.0-only` and `AUTHORS.md`.

## How to validate

From this repository:

```sh
bash ./tests/validate-agent.sh
bash ./scripts/update-index.sh --check
git diff --check
```

`tests/validate-agent.sh` runs the maintained contract checks including the
linter unit tests (`node tests/test-review-manifest.mjs`). At creation on
2026-09-06 the authoring Copilot session observed `259 passed, 0 failed`
from the suite and `PASS (93 checks)` from the linter tests on this tree;
that is an agent observation, not a human validation, and the responsible
human should re-run the suite before relying on it. For the `PMR-074` owner
change on 2026-09-16, this session observed `321 passed, 0 failed`;
`bash ./scripts/update-index.sh --check` and `git diff --check` also exited 0.
For the earlier publication-safety and status-maintenance tree, which
`PMR-138` replaced, its authoring session observed
`bash ./tests/validate-agent.sh`: `416 passed, 0 failed`; and
`bash ./scripts/update-index.sh --check`: exit 0. The agent did not run
`git diff --check` because direct Git is prohibited in this component.
For the `PMR-118` / `PMR-123` tree, which `PMR-138` also replaced, its owner
session observed
`bash ./tests/validate-agent.sh`: `483 passed, 0 failed`;
`bash ./scripts/update-index.sh --check`: exit 0; and `git diff --check`:
exit 0. At the responsible human's explicit direction to verify the exact
HEAD and a clean worktree, that session used read-only Git queries with
optional locks disabled; it staged and committed nothing.
For the `PMR-138` replacement tree, this session observed
`bash ./tests/validate-agent.sh`: `487 passed, 0 failed`, including the
installed publication gate's `scan-tree` over 124 publishable repository
files with no denylisted term and the synthetic-term delegation tests; and
`bash ./scripts/update-index.sh --check`: exit 0. This session ran no Git
command in this component, so `git diff --check` is left to the responsible
human. Where the gate is not installed, the suite and the validator print a
`skip` or `note` line instead of scanning for denylisted terms.
For the `PMR-141` tree, the 2026-11-16 owner session observed
`bash ./tests/validate-agent.sh`: `530 passed, 0 failed`, including the
installed gate's `scan-tree` over 124 publishable repository files with no
denylisted term and 43 new `Publication gate` contract checks; and
`bash ./scripts/update-index.sh --check`: exit 0. That session ran no Git
command; `git diff --check` is left to the responsible human, whose commit
command runs it first.
For the `PMR-151` tree, the same session observed
`bash ./tests/validate-agent.sh`: `534 passed, 0 failed`, including the
installed gate's `scan-tree` over 124 publishable repository files with no
denylisted term and four new launch-pin checks; and
`bash ./scripts/update-index.sh --check`: exit 0.

## Open items

- **Beryllium physical-address aliasing and protection-bypass follow-up.**
  In the next explicitly scoped Beryllium security review, check whether
  unimplemented DDR-controller addresses, memory holes, incomplete address
  decoding, wraparound, mirroring, or other physical-address aliases can
  resolve to protected implemented memory and bypass PMP or another isolation
  boundary. Use the public SpaceMIT OpenSBI fix
  <https://github.com/spacemit-com/opensbi/commit/f9f256fdb6a75c7b3be63d487c68bf5dffc13ca3>
  as the initiating lead, search Beryllium for analogous patterns beyond that
  exact DDRC case, and assess fail-closed handling of installed-memory
  discovery, range arithmetic, translation failures, protection-region
  alignment, locking, and coverage. Generalize the resulting review method so
  future security reviews explicitly examine hardware address aliases and
  incompletely decoded or unimplemented ranges at protection boundaries. This
  is a pending review task, not a finding or authorization to begin an
  engagement.
- **`PMR-180` commit (`PMR-180-Q01`).** `PMR-180` is returned `needs_human`
  below: agents may not run Git here, so the responsible human creates the
  single owner commit containing this handoff from the three paths in that
  row. The Project Manager then verifies the commit and closes `PMR-180`
  independently.
- **Remaining sibling target registration is owner-side.** Threat-modeler
  registered `security-reviewer` at owner commit `c4126b6`; the
  analysis-workbook registration remains requested as `PMR-050`.
- **Push is a separate responsible-human decision.** The handoff commit
  `4e64db518aed7ba3873f405526aa06e25a1078d3` is one ahead of last-fetched
  `origin/main`, and the `PMR-180` commit, once created, is also local only.
  Any push to the public `origin` first passes the publication gate
  (`check publication gate`) and needs the responsible human's own decision;
  no push is requested.
- **No first engagement.** The workflow has been exercised only against
  synthetic fixtures by the maintained suite, not against a real target. A
  security review runs only on explicit responsible-human request; none is
  pending.

## Known limitations

- One review package covers exactly one registered component snapshot; a
  multi-component review is several packages plus a synthesis.
- Approved execution runs a command in the target checkout under a clean
  environment but cannot prevent the command itself from writing there; the
  runner records post-run dirty paths so that any such write is visible. A
  dirty result is reported, never cleaned.
- The manifest and approval records are attestations; validation checks
  consistency, not truth.
- The independence heuristic in the validator catches foreign package IDs and
  `agent-review/<package>/` paths; the rule itself is binding beyond what the
  heuristic catches.
- Promotion, implementation authorization, acceptance, review approval, and
  assurance claims remain responsible-human gates even if structural
  validation succeeds.
- The startup anchor check depends on the generated Project Manager tasking
  view for its pinned digest. A missing view or digest stops startup even
  when the anchor itself is unchanged, and the write-disabled specialists,
  which cannot hash files, rely on the orchestrator's startup-anchor record.
- The denylisted-term scan in the validator and the suite runs only where the
  shared publication gate is installed; elsewhere it prints a notice and is
  skipped, so a passing run there says nothing about denylisted terms.
- The agent cannot run the publication gate here: its `check` and `audit`
  modes run Python and Git, so the agent relies on the responsible human's
  reported exit status and stops when none is reported.
- The Copilot CLI 1.0.118-3 documentation does not say whether `--model`
  overrides an agent profile's `model:` pin on an `--agent` launch, so for a
  same-family engagement the orchestrator recommends a different-family model
  but gives no relaunch command; a profile-pin change needs the responsible
  human's direction.

## Restartable next action

The responsible human answers `PMR-180-Q01`: after reviewing the diff of the
three paths in the `PMR-180` row, they create the single owner commit
containing this handoff with the command given under that question, on
parent `4e64db518aed7ba3873f405526aa06e25a1078d3`. The Project Manager then
verifies it and closes `PMR-180`. Any push to the public `origin` is a
separate responsible-human decision that first passes the publication gate
(`check publication gate`). The Beryllium physical-address-aliasing follow-up
under `Open items` is also pending and requires a newly confirmed engagement
scope before any target inspection; do not begin an engagement without an
explicit responsible-human request.

## Coordination update

The Project Manager carried only registration, backup, source-pointer, and
current-state coordination wording under `PMR-030`, `PMR-031`, `PMR-033`,
`PMR-056`, `PMR-060`, and class 3 of `PMD-20260904-003`. The Project Manager
did not run an engagement, modify review content, grant a gate, or push this
component.

The startup resolver validated Project Manager commit
`e195ac84b672d15e86dca2eb0f591745bdd0f81d` and request-table blob
`d1444c36ae3cbe5ff29c24678997c22db7130945`. It returned `PMR-050`, assigned
to `analysis-workbook`, and `PMR-074`, assigned to this component. The
responsible human selected `PMR-074`; the resolver output was treated as
discovery, not authorization.

On 2026-11-08 (UTC) the startup resolver validated Project Manager commit
`a874b19f2e6fbca2a0ec3007b381f339af6d3bd1`, request-table blob
`3f9c8dcfe5295cd9efdf096c3b25de7edaac288e`, and `workspace://SOT.md`
SHA-256 `7fa17e4eaf4fb37096f4bd2aef853e399b025e4d3271d88db5cee6ac02284552`.
It returned `PMR-111`, `PMR-118`, and `PMR-123`, all assigned to this
component. The responsible human selected `PMR-118` and `PMR-123` together
in a direct human-started ordinary session on `claude-opus-5.5` / `max` /
`long_context`, without `--agent security-reviewer` and without the
owner-session launcher, so no launcher writer reservation was held. The
session first stopped on a dirty worktree and an active prior session in this
component; it resumed after the responsible human committed the earlier
publication-safety maintenance and reported that session exited, and a
re-check found a clean worktree and no other Copilot process here. `PMR-111`
was not selected. The resolver output was treated as discovery, not
authorization.

On 2026-11-08 (UTC) a human-run owner-session launcher packet selected
`PMR-138` and `PMR-141` for one ordinary owner session; its SHA-256 and the
expected branch and HEAD were verified before startup. The startup resolver
validated Project Manager commit `d8fcec4b8422260df95c25c7d0310b87a253b198`,
request-table blob `36dfb9e0b2774ced529d98703adc2675cf5e8e74`, and
`workspace://SOT.md` SHA-256
`7fa17e4eaf4fb37096f4bd2aef853e399b025e4d3271d88db5cee6ac02284552`, and
returned `PMR-138`, `PMR-141`, `PMR-118`, and `PMR-123`. Only `PMR-138` and
`PMR-141` were selected; the `PMR-118` / `PMR-123` returns are carried
forward by the replacement commit for Project Manager verification. The
responsible human confirmed the logical and physical workspace entry, a clean
worktree, and no other writer. The private incident note was read as tasking
evidence. The resolver output was treated as discovery, not authorization.
`PMR-141` is handled separately after the replacement commit.

On 2026-11-16 (UTC) a human-run owner-session launcher packet selected
`PMR-141` and `PMR-151` for one ordinary owner session pinned to
`claude-opus-5.5` / `max` / `long_context`. The session verified the packet
SHA-256 and `main` at `8055becd9b785ffa8bf389b15eb5adbafaf86036` and
reported the same logical and physical workspace entry; the launcher's
preflight recorded a clean worktree before launch and holds the writer
reservation until Copilot exits. The `workspace://SOT.md` startup anchor
hashed to `76961c4a434e159c6874348dd74837da54c9c5e77002ba0ec2b151c558e0acfe`,
equal to the pinned tasking digest. The packet's startup resolver validated
Project Manager commit `d03fa3724825c5a585148efbb8da9a4719433fb8` and
request-table blob `32cc0086a009c4ea5b846795fadb7fd072eccb0f` and returned
only `PMR-141` and `PMR-151`. The resolver output was treated as discovery,
not authorization.

On 2026-12-01 (UTC) the Project Manager started this unattended owner
session under `PMD-20261127-001`, with pushing blocked, on `claude-opus-5.5`
/ `max` / `long_context`; its packet selected only `PMR-174`. The session
verified the packet SHA-256
`cb80361ad7c7ad4f0eff12b688af3a7b0cfaa7785c14eede01581be7d6437a49` and
`main` at `015c5616852060a7a451438663ba03c8a9a9226a`. It took the logical
workspace entry from its launch directory and confirmed the same physical
entry through the admitted resolver and
`bash ./scripts/readonly-inspect.sh path workspace`, without running `pwd`,
because this repository admits no arbitrary shell. The launcher's preflight
recorded a clean worktree before launch and holds the writer reservation;
no Git index lock was present. The `workspace://SOT.md` startup anchor hashed
to `a9482547cf0676654ea535f4445831776246b41777d8fd5a431731aead03f3eb`, equal
to the pinned tasking digest. The resolver form these instructions admit,
`bash "${PWD%/*}/project-manager/scripts/project-tasking.sh" resolve .`, run
instead of the packet's environment-variable form, validated Project Manager
commit `a7f7d3601ac10e98e7ea6c9b47d576622a6f33d9` and request-table blob
`4ce5d7231614e318be9446907543dc7056b6daac`, both matching the packet, and
returned only `PMR-174`. The resolver output was treated as discovery, not
authorization. `PMD-20261201-001` was applied as a Project Manager
coordination decision, not sibling research or analysis, so the
`cross-repo-collaboration` skill was not triggered. Before it re-applied
this repository's execution boundary, the session ran one read-only `ls`
listing of this repository; it changed nothing.

On 2026-12-19 (UTC) the Project Manager started this unattended owner
session under `PMD-20261127-001`, with pushing blocked, on `claude-opus-5.5`
/ `max` / `long_context`; its packet selected only `PMR-180`. The session
verified the packet SHA-256
`a77d708ef925a4a68e0f9ebe93cbce79773c7b98a97840d0ee71628d08a4e860` with the
allowlisted `hash-file` mode of `scripts/readonly-inspect.sh`, and `main` at
`4e64db518aed7ba3873f405526aa06e25a1078d3` from the clone's `HEAD`,
`refs/heads/main`, and reflog files, running no Git command. It took the
logical workspace entry from its launch directory and confirmed the same
physical entry through the admitted resolver and
`bash ./scripts/readonly-inspect.sh path workspace`, without running `pwd`,
because this repository admits no arbitrary shell. The launcher's preflight
required a clean worktree, refused to start beside another Copilot session
in this component, and holds the writer reservation; no Git index lock was
present. The `workspace://SOT.md` startup anchor hashed to
`3bcb41acbc6a9d864c352d0783d4b2cbeb4787159c3f4f757ce86cc3792bd5ad`, equal to
the pinned tasking digest. The resolver form these instructions admit, run
instead of the packet's environment-variable form, validated Project Manager
commit `87d8518643a1cd639dad5cc964e3a88f6cdd834c` and request-table blob
`994bdcd74f35c33d1544bfda88767344b39f3890`, both matching the packet, and
returned only `PMR-180`. The resolver output was treated as discovery, not
authorization. `PMD-20261201-001` was applied as a Project Manager
coordination decision, not sibling research or analysis, so the
`cross-repo-collaboration` skill was not triggered. Outside this
repository's execution boundary, the session ran two read-only shell
commands before it confined itself to the allowlist: a `sed` and `grep`
listing of `scripts/readonly-inspect.sh`, and an `ls` of the packet
directory whose output was discarded; neither changed anything.

## Project Manager return

| Related IDs | Result | Evidence | Validation | Repository state | Requested Project Manager action |
| --- | --- | --- | --- | --- | --- |
| `PMR-062` | `completed` | Single owner commit containing this row, with parent `79c664f6130ec1e740282e6dd0ebe6fe6d136ea1`; `.github/agents/security-reviewer.agent.md`, `.github/agents/security-evidence.agent.md`, `.github/agents/security-research.agent.md`, `.github/agents/security-finding-review.agent.md`, `.github/copilot-instructions.md`, `.github/skills/beryllium-security-review/SKILL.md`, `tests/validate-agent.sh` | `bash ./tests/validate-agent.sh`: `319 passed, 0 failed`; `bash ./scripts/update-index.sh --check`: exit 0 | `main`; fifth local commit ahead of private `origin/main` at `9ca5071b450eae39f63f7e31f61ad3e7009070e0`; not pushed; no remote backup of this commit; exact post-amend SHA returned separately | Verify the returned owner commit and close `PMR-062` independently |
| `PMR-065` | `completed` | Same single owner commit containing this row, with parent `79c664f6130ec1e740282e6dd0ebe6fe6d136ea1`; `.github/agents/security-reviewer.agent.md`, `.github/copilot-instructions.md`, `.github/skills/beryllium-security-review/SKILL.md`, `AGENT-INTERFACE.md`, `README.md`, `HANDOFF.md`, `tests/validate-agent.sh` | `bash ./tests/validate-agent.sh`: `319 passed, 0 failed`; `bash ./scripts/update-index.sh --check`: exit 0 | `main`; fifth local commit ahead of private `origin/main` at `9ca5071b450eae39f63f7e31f61ad3e7009070e0`; not pushed; no remote backup of this commit; exact post-amend SHA returned separately | Verify the returned owner commit and close `PMR-065` independently |
| `PMR-074` | `completed` | Single owner commit containing this row, with parent `f2051a4b70ab211a943fe3e2fa38221f6df02d44`; `.github/agents/security-reviewer.agent.md`, `.github/agents/security-evidence.agent.md`, `.github/agents/security-research.agent.md`, `.github/agents/security-finding-review.agent.md`, `.github/copilot-instructions.md`, `.github/skills/beryllium-security-review/SKILL.md`, `tests/validate-agent.sh`, `AGENT-INTERFACE.md`, `README.md`, `HANDOFF.md` | `bash ./tests/validate-agent.sh`: `321 passed, 0 failed`; `bash ./scripts/update-index.sh --check`: exit 0; `git diff --check`: exit 0 | `main`; one local commit ahead of private `origin/main` at `f2051a4b70ab211a943fe3e2fa38221f6df02d44`; not pushed; no remote backup of this commit; exact SHA returned separately | Verify the returned owner commit and close `PMR-074` independently |
| `PMR-109` | `completed` | Work commit `2bb4c989bbe9b57f870e6f653ed3732e742b11f9`: override-floor correction in `.github/copilot-instructions.md`, `.github/agents/security-reviewer.agent.md`, `.github/skills/beryllium-security-review/SKILL.md`, and `tests/validate-agent.sh`; the unchanged explicit `claude-fable-5.1` allowance is retained, while `PMD-20260930-005` / `PMR-110` supersedes only PMR-109's keep-`max` / `long_context` Codex wording. The return commit contains `HANDOFF.md` only and its exact SHA is returned separately | Shared combined validation with `PMR-110`: `bash ./tests/validate-agent.sh` `396 passed, 0 failed`; `bash ./scripts/update-index.sh --check` exit 0; `git diff --check` exit 0; agent work-commit request was refused before any Git command, then the responsible human created the exact work commit | `main`; work commit `2bb4c989bbe9b57f870e6f653ed3732e742b11f9`; handoff-only return commit containing this row; two local commits ahead of unfetched private `origin/main` at `2e8d2054840af35ba6d64a00546ee99806a88dfb`; not pushed; no remote backup; launcher session active and reservation held until exit | Verify the returned work and return commits, record the stated no-backup and active-reservation state, and close `PMR-109` independently |
| `PMR-110` | `completed` | Work commit `2bb4c989bbe9b57f870e6f653ed3732e742b11f9`: exact Codex `xhigh` / `default` policy, non-Codex `max` / `high` floor, and no-fallback enforcement in `.github/copilot-instructions.md`, all four `.github/agents/*.agent.md` profiles, `.github/skills/beryllium-security-review/SKILL.md`, `tests/validate-agent.sh`, `README.md`, and `AGENT-INTERFACE.md`. The return commit contains `HANDOFF.md` only and its exact SHA is returned separately | Shared combined validation with `PMR-109`: `bash ./tests/validate-agent.sh` `396 passed, 0 failed`; `bash ./scripts/update-index.sh --check` exit 0; `git diff --check` exit 0; agent work-commit request was refused before any Git command, then the responsible human created the exact work commit | `main`; work commit `2bb4c989bbe9b57f870e6f653ed3732e742b11f9`; handoff-only return commit containing this row; two local commits ahead of unfetched private `origin/main` at `2e8d2054840af35ba6d64a00546ee99806a88dfb`; not pushed; no remote backup; launcher session active and reservation held until exit | Verify the returned work and return commits, record the stated no-backup and active-reservation state, and close `PMR-110` independently |
| `PMR-118` | `completed` | The single `PMR-138` replacement commit containing this row, with parent `c2edac70afdfe5b0bb90e237487cd168fb91e900`; exact SHA returned separately. It replaces the owner commit that first held this return, which is no longer on `main` and is identified only in private parent records. Startup-anchor wording in `.github/copilot-instructions.md`, `.github/agents/security-reviewer.agent.md`, `.github/agents/security-evidence.agent.md`, `.github/agents/security-research.agent.md`, `.github/agents/security-finding-review.agent.md`, `.github/skills/beryllium-security-review/SKILL.md`, `AGENT-INTERFACE.md`, and `README.md`, assertions in `tests/validate-agent.sh`, and this `HANDOFF.md`: before any target, sibling, component, or Project Manager tasking resolution the orchestrator reads current `workspace://SOT.md`, runs allowlisted `bash ./scripts/readonly-inspect.sh hash-file workspace SOT.md` (regular non-symlinked file required), and compares the printed `sha256` with the `Global startup/status SHA-256` pinned in `workspace://project-manager/outbox/tasking/security-reviewer.md`, stopping on an absent, unreadable, symlinked, or drifted anchor or an unavailable digest; each write-disabled specialist reads the anchor and stops without the orchestrator's matching startup-anchor record. The exact resolver and no-fallback contract are unchanged; under `PMD-20261006-001` the Codex-preservation clause no longer applies. No new executable, script change, engagement, package, or target execution | Original return, shared with `PMR-123`: `bash ./tests/validate-agent.sh` `483 passed, 0 failed`; `bash ./scripts/update-index.sh --check` exit 0; `git diff --check` exit 0; live `bash ./scripts/readonly-inspect.sh hash-file workspace SOT.md` printed `7fa17e4eaf4fb37096f4bd2aef853e399b025e4d3271d88db5cee6ac02284552`, equal to the pinned tasking digest; no known failures. Replacement tree: as recorded in the `PMR-138` row | `main`; the replacement commit containing this row is one ahead of `c2edac7` and, until the `PMR-138` force push with lease, diverges from the remote-tracking `origin/main`, which holds the replaced commits; the original return came from a direct human-started session with no launcher reservation, and the responsible human confirmed no other writer on 2026-11-08 before the replacement; the responsible human creates the replacement commit | After `PMR-138` closes, verify the replacement commit and close `PMR-118` independently |
| `PMR-123` | `completed` | Same `PMR-138` replacement commit containing this row, with parent `c2edac70afdfe5b0bb90e237487cd168fb91e900`; exact SHA returned separately; it replaces the owner commit that first held this return. All four `.github/agents/*.agent.md` profiles move from `gpt-5.3-codex` to `model: claude-opus-5.5` with invocation defaults reasoning effort `max` and context tier `long_context`, and the orchestrator passes that exact triple to every specialist; the `PMD-20260930-005` Codex-exception wording, the non-Codex `high` / `xhigh` floor and override wording, and the explicit `claude-fable-5.1` allowance are removed from those profiles, `.github/copilot-instructions.md`, `.github/skills/beryllium-security-review/SKILL.md`, `AGENT-INTERFACE.md`, and `README.md`, which now record that a security review runs only on explicit responsible-human request, on that same model, and is not standard practice; `tests/validate-agent.sh` asserts the triple and that wording and refutes the retired values; this `HANDOFF.md` is updated. Publication-safe provenance, earlier returns, and recorded model provenance are unchanged; no `reviews/SR-*` or `syntheses/SRS-*` package exists | Shared with `PMR-118`, as recorded in that row | `main`; same commit, divergence, no-push, and session state as the `PMR-118` row | After `PMR-138` closes, verify the replacement commit and close `PMR-123` independently; `PMR-111` is superseded by `PMR-138`; no push authority is requested |
| `PMR-138` | `completed` | The single replacement commit containing this row, with parent `c2edac70afdfe5b0bb90e237487cd168fb91e900`, replacing the two later commits on public `main`; exact SHA returned separately. It carries forward the earlier publication-safety maintenance and the `PMR-118` / `PMR-123` changes with no embedded denylisted identifier in any form: `scripts/lint-review-manifest.mjs` drops the identifier-specific manifest check and keeps the `unlisted` qualification rule; `tests/test-review-manifest.mjs` drops the identifier test and keeps the `unlisted` tests; `scripts/validate-security-review.sh` delegates the package scan to the installed gate's `scan-tree` (a `note` and skip without it, fail closed when an installed gate cannot scan); `tests/validate-agent.sh` delegates the publishable-file scan to the installed gate and tests the delegation with a synthetic term; `README.md` documents the optional gate; this `HANDOFF.md` names the replacement commit and keeps replaced commit identifiers out of public text. No file is added or deleted | `bash ./tests/validate-agent.sh`: `487 passed, 0 failed`, including the installed gate's `scan-tree` `PASS` over 124 publishable repository files and the synthetic-term delegation tests; `bash ./scripts/update-index.sh --check`: exit 0; this session ran no Git, so `git diff --check` and the gate audit of the repaired history are responsible-human steps; no known failures | `main`; replacement commit on `c2edac7`, diverged from the remote-tracking `origin/main` (which holds the replaced commits) until the force push with lease; the agent did not push, fetch, or change visibility; no remote backup of the replacement commit; both visibility changes follow `PMD-20261108-002` and are human-run; this launcher-started owner session stays active for `PMR-141`, and its reservation is released when the responsible human ends it | After the responsible human's gate audit, force push with lease, and `git fetch --prune --tags origin`, run `audit --all-refs` of this clone and close `PMR-138` when it passes; then verify `PMR-118` and `PMR-123` against this commit; after any return to public visibility, confirm the live view with `audit --remote origin` |
| `PMR-141` | `completed` | Owner commit `68f4379bdd96db622eaa728bfd4fdcc60ec47c1b`, with parent `8055becd9b785ffa8bf389b15eb5adbafaf86036`, which first held this row; the later `PMR-151` return commit records its exact SHA. A short `## Publication gate` section in `.github/copilot-instructions.md`, `.github/agents/security-reviewer.agent.md`, and `AGENT-INTERFACE.md`: before any push to a public remote, public repository creation, visibility change, or public release, pull-request, issue, or wiki text, and on the trigger phrase `check publication gate` or an obvious variant, the agent loads the user-level `beryllium-publication-gate` skill and applies `python3 -I -B ~/.config/beryllium/publication-gate/bin/publication-gate check --repo . --remote <remote>` (and, after fetching every ref including tags, `python3 -I -B ~/.config/beryllium/publication-gate/bin/publication-gate audit --repo . --all-refs` before public repository creation or a visibility change), stops on exit 1 or 2 or an unreported result, never bypasses hooks, and calls a non-public model `unlisted` with nothing else said about it. Per the request's coordination note, the gate runs Python and Git, which the agent may not run here, so both commands are admitted as responsible-human commands: each execute allowlist names them as outside it, and the agent's execute allowlist is unchanged. A `README.md` safety-boundary pointer; contract checks in `tests/validate-agent.sh`; this `HANDOFF.md`. No new executable, script change, engagement, package, or target execution | `bash ./tests/validate-agent.sh`: `530 passed, 0 failed`, including the installed gate's `scan-tree` `PASS` over 124 publishable repository files and 43 new `Publication gate` checks; `bash ./scripts/update-index.sh --check`: exit 0; this session ran no Git; the responsible human's commit command ran `git diff --check` before `git commit`, and the commit exists, so it exited 0; no known failures | `main`; `68f4379` is one ahead of last-fetched `origin/main` at `8055bec`, behind 0, and is the parent of the `PMR-151` return commit; not pushed; no remote backup; the responsible human created it and reported `done`; session and reservation state as in the `PMR-151` row | Verify the returned commit and close `PMR-141` independently; no push authority is requested |
| `PMR-151` | `completed` | Owner commit `015c5616852060a7a451438663ba03c8a9a9226a`, with parent `68f4379bdd96db622eaa728bfd4fdcc60ec47c1b`, which first held this row; the `PMR-174` return records its exact SHA. The launch in `README.md` (`## Quick start`) and `AGENT-INTERFACE.md` (`## Invocation`) changes from `cd security-reviewer && copilot` (then `/agent security-reviewer`) to `cd security-reviewer && copilot --model claude-opus-5.5 --reasoning-effort max --context long_context --agent security-reviewer`, passing `--agent security-reviewer` on the same command; the documentation of the running Copilot CLI build (1.0.112-0) lists `--model`, `--reasoning-effort` with `max`, `--context` with `long_context`, and `--agent`. No contract test asserted the old text; `tests/validate-agent.sh` now requires the pinned line in both files and refuses any lowercase `copilot` launch there that does not name the three options on the same line. This `HANDOFF.md` records the `PMR-141` commit and this return. No model, effort, or context exception, engagement, or target execution | `bash ./tests/validate-agent.sh`: `534 passed, 0 failed`, including the installed gate's `scan-tree` `PASS` over 124 publishable repository files and four new launch-pin checks; `bash ./scripts/update-index.sh --check`: exit 0; this session ran no Git, so `git diff --check` runs in the responsible human's commit command; no known failures | `main`; at return, `015c561` was two ahead of last-fetched `origin/main` at `8055bec` (with `68f4379`), behind 0, and not pushed, and the responsible human created it; the Project Manager records that the responsible human pushed both commits on 2026-11-16, and the remote-tracking `origin/main` is now at `015c561`; that launcher-started session has ended | Verify the returned commit and close `PMR-151` independently; no push authority is requested |
| `PMR-174` | `completed` | Owner commit `b4497e520999524f078bdcb09bf9164eeb381a9a`, with parent `015c5616852060a7a451438663ba03c8a9a9226a`, which first held this row; the `PMR-180` return records its exact SHA. Agents may not run Git in this component (`.github/copilot-instructions.md`, `## Execution boundary`), so this row was first returned `needs_human` and the responsible human created that commit in answer to `PMR-174-Q01`. Owner changes in exactly ten paths. `.github/copilot-instructions.md` gains `## Model SOP`: `PMD-20261201-001` supersedes the one-model rule of `PMD-20261006-001`; the default and the four profile pins stay `claude-opus-5.5` / `max` / `long_context` unless the responsible human directs otherwise; the six alternatives and three mechanical-tier models that the record names are admitted when the responsible human or this repository's own committed settings request them, each at the maximum in the record's ten-row table; `gpt-6-luna` is the mechanical default; each alternative is named on the launch because the user-level hook fills an omitted model with the default; a code or security review defaults, as appropriate, to a different model family; complex coding and planning get one review round, with no iteration loop; a non-public model is `unlisted`, with nothing else said; no silent fallback, plus the record's transition rule and the `/subagents` agent-type note. Its request sentence keeps the request-only security review, now by default on a different family. `.github/agents/security-reviewer.agent.md`, `.github/agents/security-evidence.agent.md`, `.github/agents/security-research.agent.md`, `.github/agents/security-finding-review.agent.md`, `.github/skills/beryllium-security-review/SKILL.md`, `AGENT-INTERFACE.md`, and `README.md` replace the `same single project model` and `There is no role-specific model, ...` wording and point to `## Model SOP`; the orchestrator and skill state the engagement's model and family as soon as the target is named and ask before a same-family review that the request did not choose (scope-block line `Engagement model and family check:`, part of reconfirmation); `security-finding-review` defaults to a different family from the orchestrator (`gpt-6.2-sol` / `max` / `long_context` under a `claude` orchestrator, otherwise `claude-opus-5.5`); no specialist runs on a mechanical-tier model. `tests/validate-agent.sh` adds `refute_flat_text`, refutes the retired wording across line wraps, drops `xhigh`, `claude-fable`, and the `default` context tier from the retired list, and asserts the SOP, including the ten maxima rows. This `HANDOFF.md`. Profile pins, the pinned launch line, scripts, contracts, templates, and package rules are unchanged; no engagement, package, or target execution | `bash ./tests/validate-agent.sh`: `621 passed, 0 failed`, including the installed gate's `scan-tree` `PASS` over 124 publishable repository files; `bash ./scripts/update-index.sh --check`: exit 0; this session ran no Git, so `git diff --check` runs first in the responsible human's commit command. One review round before the commit (SOP disposition 5): the `rubber-duck` launch on `gpt-6.2-sol` / `max` / `long_context` was denied by the installed hook, which still enforces `PMD-20261006-001`, so the round ran on `claude-opus-5.5` / `max` / `long_context` under disposition 7. It returned five findings, none blocking: four are fixed (the finding-review default is named and reconciled with the specialist default; mechanical-tier models are kept out of specialist work; the `/subagents` agent-type note; the retired-pattern lists) and one in part (the intake model check now runs as soon as the target is named, covers unknown authorship, recommends a model, and enters the scope block and its reconfirmation, but gives no relaunch command, as recorded under `Known limitations`); no known failures | `main`; at return, `main` was at `015c5616852060a7a451438663ba03c8a9a9226a`, 0/0 with last-fetched `origin/main` at the same commit, with no tags and the ten paths uncommitted and unstaged; the Project Manager records that the responsible human then created `b4497e5` and that `015c561..b4497e5` was published to the public `origin` on the responsible human's `publish sop` (`PMD-20261201-002`) after the gate's `check` passed; the remote-tracking `origin/main` is now at `b4497e5`; that unattended session exited on 2026-12-01 | None: the Project Manager verified `b4497e5` against the ten paths and closed `PMR-174` on 2026-12-01; no push authority is requested |
| `PMR-180` | `needs_human` | No commit exists yet: agents may not run Git in this component (`.github/copilot-instructions.md`, `## Execution boundary`), so the responsible human creates the single owner commit containing this row, with parent `4e64db518aed7ba3873f405526aa06e25a1078d3` (`PMR-180-Q01`); its exact SHA is returned separately. Uncommitted owner changes in exactly three paths. In `.github/copilot-instructions.md`, `## Model SOP`, the admitted-model sentence names `gpt-6.3-astra` after `gpt-6.2-astra`, and the maxima table gains a `gpt-6.3-astra` row at `max` / `long_context` after the `gpt-6.2-astra` row, as `PMD-20261201-001` dispositions 2 and 3 have them at Project Manager commit `af0980779d0c9858f305d57ab78dc5d6da2840e2`; the table's CLI note adds that `gpt-6.3-astra` comes from CLI 1.0.129-5, as the record states. `tests/validate-agent.sh` pins the new row beside the ten earlier rows. This `HANDOFF.md`: this row, `PMR-180-Q01`, `Open items`, `Restartable next action`, the coordination paragraph, and the `PMR-174` row and question, refreshed with commit `b4497e5` and its publication. No default, profile pin, other model, rule, script, contract, template, or package changes; no engagement or target execution | `bash ./tests/validate-agent.sh`: `622 passed, 0 failed` (the `PMR-174` tree's 621 plus the new row), including the installed gate's `scan-tree` `PASS` over 124 publishable repository files; `bash ./scripts/update-index.sh --check`: exit 0; this session ran no Git, so `git diff --check` runs first in the responsible human's commit command. One review round before the commit (SOP disposition 5) ran through `rubber-duck` on `gpt-6.2-sol` / `max` / `long_context`, a different family from the authoring `claude-opus-5.5`; the launch was not denied. It found no blocking issue, judged the CLI-note qualifier within scope, and returned three non-blocking findings, all fixed: the `PMR-174` row's stale requested action, a path-limited commit in `PMR-180-Q01`, and this cell's separation of check results from process compliance. No test or check failures; the two read-only commands run outside the execution allowlist are recorded in the 2026-12-19 `Coordination update` paragraph | `main` at `4e64db518aed7ba3873f405526aa06e25a1078d3`, one ahead of and zero behind last-fetched `origin/main` at `b4497e520999524f078bdcb09bf9164eeb381a9a`, read from the clone's ref files without a fetch; no tags; the launcher's preflight found the worktree clean, and this session changed exactly the three paths, uncommitted and unstaged; not pushed; no backup (public `origin`); the Project Manager started this session unattended under `PMD-20261127-001`; its launcher holds the writer reservation until the session exits and then releases it, and no other session is known active | Relay `PMR-180-Q01`; once the commit exists, verify it against the three paths and close `PMR-180` independently; no push authority is requested |

### `PMR-174-Q01`

- **Kind:** `authorization`.
- **Question:** Agents may not run Git in security-reviewer, so the
  validated `PMR-174` change is uncommitted. Commit it?
- **Why it blocks:** `PMR-174` asks for a local commit, and this component's
  rules leave every Git command to the responsible human.
- **Choices:** `commit`, commit exactly the ten paths in the `PMR-174` row on
  local `main` as one owner commit; `revise`, leave them uncommitted and say
  what to change; `discard`, discard the uncommitted change and leave
  `PMR-174` open.
- **Recommended:** `commit`.
- **Safe default while unanswered:** nothing is committed, pushed, or
  discarded; the change stays in the worktree and `PMR-174` stays open.
- **Exact scope:** one `git commit` in `component://security-reviewer` on
  local `main`, parent `015c5616852060a7a451438663ba03c8a9a9226a`.
- **Command, from this repository:**

  ```sh
  git diff --check && git add -- .github/copilot-instructions.md .github/agents/security-reviewer.agent.md .github/agents/security-evidence.agent.md .github/agents/security-research.agent.md .github/agents/security-finding-review.agent.md .github/skills/beryllium-security-review/SKILL.md AGENT-INTERFACE.md README.md tests/validate-agent.sh HANDOFF.md && git commit -m "PMR-174: adopt the multi-model SOP (PMD-20261201-001)" --trailer "Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com>" --trailer "Copilot-Session: a578cc47-8c9d-4c13-b244-af0a2b3f8b90"
  ```

- **Authorizes:** that one local commit of exactly those paths.
- **Does not authorize:** a push (`origin` is public, so the gate's `check`
  and the responsible human's own word for that push come first), a tag, a
  remote or visibility change, an engagement, a profile-pin or model change,
  a hook reinstall, review approval, acceptance, risk acceptance,
  publication, release, or any other gate; it does not change the rule that
  agents run no Git here.
- **Answered:** `commit`. The responsible human created
  `b4497e520999524f078bdcb09bf9164eeb381a9a` on parent `015c561`, and the
  Project Manager closed `PMR-174` on 2026-12-01.

### `PMR-180-Q01`

- **Kind:** `authorization`.
- **Question:** Agents may not run Git in security-reviewer, so the
  validated `PMR-180` change is uncommitted. Commit it?
- **Why it blocks:** `PMR-180` asks for a local commit, and this component's
  rules leave every Git command to the responsible human.
- **Choices:** `commit`, commit exactly the three paths in the `PMR-180` row
  on local `main` as one owner commit; `revise`, leave them uncommitted and
  say what to change; `discard`, discard the uncommitted change and leave
  `PMR-180` open.
- **Recommended:** `commit`.
- **Safe default while unanswered:** nothing is committed, pushed, or
  discarded; the change stays in the worktree and `PMR-180` stays open.
- **Exact scope:** one `git commit` in `component://security-reviewer` on
  local `main`, parent `4e64db518aed7ba3873f405526aa06e25a1078d3`.
- **Command, from this repository:**

  ```sh
  git diff --check && git commit -m "PMR-180: add gpt-6.3-astra to the model SOP (PMD-20261201-001)" --trailer "Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com>" --trailer "Copilot-Session: 50f6d70f-d118-4f71-8978-1c79a423f051" -- .github/copilot-instructions.md tests/validate-agent.sh HANDOFF.md
  ```

- **Authorizes:** that one local commit of exactly those paths.
- **Does not authorize:** a push (`origin` is public, so the gate's `check`
  and the responsible human's own word for that push come first), a tag, a
  remote or visibility change, an engagement, a default, profile-pin, or
  other model change, a hook reinstall, review approval, acceptance, risk
  acceptance, publication, release, or any other gate; it does not change
  the rule that agents run no Git here.

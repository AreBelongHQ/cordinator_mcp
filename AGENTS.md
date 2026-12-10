# Agent handoff

Start from an open issue or a maintainer’s request. Read the target repository’s own contributor instructions and inspect its current branch before editing. Use this public repository for coordination and open the implementation PR against the repo that owns the change.

## Before an external PR can merge

Jorge reviews and approves external contributions to AreBelongHQ. Agents can inspect a PR, run checks and report findings. Leave the PR pending for Jorge's explicit approval of the current head commit. This also applies when an agent relays an outside contribution or its origin is unclear. If the commit changes, wait for a fresh approval. Agents must keep auto-merge off and must not approve, merge or cherry-pick the external change ahead of that decision.

## Give an agent a task

Copy the following into your agent and replace the bracketed fields.

```text
Work on [full issue URL] in AreBelongHQ/[target repository].
Start from [branch or commit]. The player/operator currently sees [behavior].
The goal is [observable outcome]. Keep the scope to [files, systems or interactions].
Verify [specific cases or command]. Report the actual results and anything you could not verify.
Open a PR against [base branch], link the coordination issue, and identify any downstream pin updates.
```

## Choose evidence that fits the task

- **Roster or balance** — follow the target repo's validation workflow with Node 24. Include the old and proposed values for tuning changes. For models, include the manifest, author, reuse terms and the proposed CID. The roster PR is the place to review data. [Validation workflow](https://github.com/AreBelongHQ/roster/blob/main/.github/workflows/validate.yml)
- **Shared kit** — exercise the rule independently of AreBelong. For balance processing, run `python -m unittest discover -s Tools/tests` from the kit root with its documented dependencies. Identify which game pin needs updating.
- **Game** — identify the target and the match case. For a last-hit fix, record the wallet before and after, who dealt the lethal damage, and the amount the player saw. Check an allied or nonlethal hit as a control.
- **Server or networking** — give the operator's setup, expected listener/map and actual result. Use an isolated host you control or are authorized to test. A change to source control does not authorize a deployment to a running shared service.
- **Chat or voice** — distinguish the plugin from the channel service, identify who should hear or receive the event, and test an excluded recipient as well as the intended recipient.

If you lack access to a private dependency or test environment, record the specific boundary in the issue so someone with access can verify it. Keep public issues and PRs free of credentials, private builds or maps, and raw logs that contain session or environment values. Use synthetic examples and the minimum relevant excerpt.

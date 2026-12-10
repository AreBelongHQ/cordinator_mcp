# Contribute to AreBelong

AreBelong is a multiplayer online battle arena built in C++ with Unreal Engine 5.9. The Windows player runs solo matches and connects to dedicated servers. Use this repository to find work, give a coding agent a scoped task, and coordinate PRs across the project.

[Find open work](https://github.com/AreBelongHQ/cordinator_mcp/issues) · [Request work or a PR](https://github.com/AreBelongHQ/cordinator_mcp/issues/new/choose) · [Agent handoff guide](AGENTS.md)

## Where a change belongs

| Repository | Owns | Example contribution |
| --- | --- | --- |
| [roster](https://github.com/AreBelongHQ/roster) | Public hero entries, IPFS package references, ward and courier catalogues, proposed hero tuning and its schema | Propose a cooldown change, or submit a courier CID with creator credit and reuse terms |
| [unrealMOBAkit](https://github.com/AreBelongHQ/unrealMOBAkit) | Reusable multiplayer unit data and MOBA rules, including the build-time balance processor | Improve a rule or validator that another MOBA can use |
| [superNet](https://github.com/AreBelongHQ/superNet) | The reusable Unreal chat and voice plugin and its channel service | Fix team voice routing or test channel membership |
| [megaPin](https://github.com/AreBelongHQ/megaPin) | Optional IPFS support client for public hero, ward and courier packages | Improve pin status, catalogue selection or the local node workflow |
| [unrealClient](https://github.com/AreBelongHQ/unrealClient) | Windows and editor targets, HUD, game-specific abilities, authoritative combat shared with solo and dedicated matches, and the selected balance snapshot | Fix a last-hit award or how the player sees it |
| [unrealServer](https://github.com/AreBelongHQ/unrealServer) | Dedicated target, pinned game revision, Windows and Linux operator launchers and service configuration | Add an operator setting or verify an independently hosted match |
| [cordinator_mcp](https://github.com/AreBelongHQ/cordinator_mcp) | Project navigation, work requests and cross-repository coordination | Scope a feature, ask for a PR, or document an agreed contribution workflow |

The roster, megaPin and this coordination hub are public. At the December 9, 2026 source handoff, access to the four game and kit repositories was by invitation. A private dependency may appear as a 404. Production maps and media have separate distribution terms. Contributions to this public board can describe the desired behavior using public information.

## How a change reaches a match

The roster is the authoring source for hero tuning. The game pins a roster revision and includes its JSON and schema under `Config/Balance/`. The kit validates the data. The game binds those values to its hero and ability definitions at build time. Both targets compile the same values and the server decides damage, gold and match outcomes. The current snapshot covers **10 playable heroes and 40 ability slots**. [Propose a balance change](https://github.com/AreBelongHQ/roster/blob/main/BALANCE.md)

A client revision pins both kits. A server revision pins the client project under `Game/`. A reusable kit change can therefore need three linked PRs: the kit change, the game’s dependency update, and the server’s game revision update. Report the tested revisions when the work crosses a repository boundary.

## Request or claim work

1. Search open issues for the same outcome. If it already has an owner, coordinate there before starting.
2. Open a **Work request** to describe a problem, or **Request a PR** when the intended change and acceptance checks are already clear. Include the target repository and what a contributor can observe when it works.
3. To claim an issue, comment with the target repo, your proposed scope, and how you will verify it. Maintainers can use GitHub’s assignee field to show ownership.
4. Open the implementation PR in the repository that owns the change. Link back using the full issue URL or `AreBelongHQ/cordinator_mcp#NUMBER`. Link the PR and its actual test results in the request. Keep a cross-repository request open until its required downstream changes land.

Jorge gives final approval on external PRs. Contributors can request a review as soon as the work is ready. If you add commits after approval, request review of the updated revision.

For a roster-only contribution you can start immediately with the public [character guide](https://github.com/AreBelongHQ/roster/blob/main/CONTRIBUTING.md) or [ward and courier guide](https://github.com/AreBelongHQ/roster/blob/main/WORLD_ASSETS.md).

# Triage Labels

The skills speak in terms of five canonical triage roles. This file maps those roles to the actual label strings used in this repo's issue tracker.

| Label in mattpocock/skills | Label in our tracker | Meaning                                  |
| -------------------------- | -------------------- | ---------------------------------------- |
| `needs-triage`             | `needs-triage`       | Maintainer needs to evaluate this issue  |
| `needs-info`               | `needs-info`         | Waiting on reporter for more information |
| `ready-for-agent`          | `ready-for-agent`    | Fully specified, ready for an AFK agent  |
| `ready-for-human`          | `ready-for-human`    | Requires human implementation            |
| `wontfix`                  | `wontfix`            | Will not be actioned                     |

When a skill mentions a role (e.g. "apply the AFK-ready triage label"), use the corresponding label string from this table.

Edit the "Label in our tracker" column to match whatever vocabulary you actually use.

## Lifecycle

Only the maintainer decides which triage label an issue gets. An agent can suggest one, but adds or changes it only after the maintainer agrees. The automatic changes below decide nothing: they only put an issue back in the queue or close it.

1. **Opening**: a new issue starts at `needs-triage`. The issue forms add it, but `gh issue create` doesn't use the forms, so add `--label needs-triage`. If the maintainer has already agreed the issue's content and label, use that label instead. The exception is Renovate's "Dependency Dashboard" issue: it gets no triage label and stays open.
2. **Triage**: the maintainer replaces `needs-triage` with one of the other four labels. If that is `wontfix`, close the issue with a comment giving the reason. When asked what to work on next, an agent also lists the `needs-triage` issues and suggests a label for each.
3. **Starting work**: work starts only on `ready-for-agent` or `ready-for-human`. If an issue has neither, stop and tell the maintainer. The `Issue approved` check (`.github/workflows/issue-approved.yml`) enforces this on every PR to `main`: it fails unless every issue the PR closes is open and has one of those labels, apart from the [PRs with no issue](#prs-with-no-issue) below. Changing an issue's label doesn't run the check again, so afterwards press "Re-run" on any open PR that closes it, or edit the PR's description.
4. **Waiting for information**: ask the question in a comment, and ask for the answer as a comment too, because an edited description can be missed. Make every other change to the issue, then add `needs-info` last: later comments and most other changes count as a reply. For a follow-up question, remove `needs-info`, ask, then add it again. Once a day, `.github/workflows/needs-info.yml` moves issues with a reply back to `needs-triage`, and closes those with no reply for 14 days.
5. **Closing**: a closed issue keeps no `needs-*` label. Anyone closing an issue by hand removes `needs-triage` or `needs-info`, and the workflow removes any that are missed. The other labels stay, as a record of the decision.

   If the issue was finished, not closed as `wontfix` or for lack of a reply, its acceptance criteria also get checked off after it closes. Merging its PR usually closes it automatically, so this step is easy to miss. The maintainer checks them off, or an agent does once the maintainer agrees. If the issue has an agent brief (a comment written during triage), use only the brief's list. Any boxes in the issue body then stay empty, which is expected. Otherwise, use the list in the issue body. If there's no list, there's nothing to check off.

   - Check a box only once that point has been verified. A merged PR isn't proof on its own.
   - If a point can only be verified after merging, check it off then, even though the issue is already closed.
   - If a point was dropped, not met or is still waiting to be verified, leave its box empty and say why in a comment.

6. **Reopening**: if someone replies after an issue has closed, the workflow doesn't notice. If the maintainer reopens it, replace `ready-for-agent`, `ready-for-human` or `wontfix` with `needs-triage`, and uncheck any point that no longer holds. The old label was for the finished work, and leaving a `ready-for-*` label on would let a PR pass the `Issue approved` check before the issue is triaged again.

## PRs with no issue

`no-issue-needed` is a label for PRs, not issues. It makes the `Issue approved` check pass without an approved issue, and is meant for small wording fixes, such as typos and broken links.

Only the maintainer decides whether a PR gets it. An agent can suggest it, but adds it only after the maintainer agrees. Adding it runs the check again automatically.

PRs opened by Renovate, which keeps dependencies up to date, pass the check without an issue or this label. The check trusts the PR's author, `renovate[bot]`, not the `bot:renovate` label.

## Labels added by automation

Labels that start with `bot:` are added and removed by automation, not by people or agents.

`bot:ai-assisted` is for PRs. `.github/workflows/ai-label.yml` adds it when the `**AI:**` line in the PR's description says AI was used, and removes it when the line says "None". If the line is missing or empty, the label doesn't change.

If the label is wrong, correct the `**AI:**` line instead. The label then updates by itself.

`bot:renovate` is for PRs. Renovate adds it to every PR it opens, so they're easy to find. The settings are in `renovate.json`.

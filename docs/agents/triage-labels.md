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

1. **Opening**: a new issue starts at `needs-triage`. The issue forms add it, but `gh issue create` doesn't use the forms, so add `--label needs-triage`. If the maintainer has already agreed the issue's content and label, use that label instead.
2. **Triage**: the maintainer replaces `needs-triage` with one of the other four labels. If that is `wontfix`, close the issue with a comment giving the reason. When asked what to work on next, an agent also lists the `needs-triage` issues and suggests a label for each.
3. **Starting work**: work starts only on `ready-for-agent` or `ready-for-human`. If an issue has neither, stop and tell the maintainer.
4. **Waiting for information**: ask the question in a comment, and ask for the answer as a comment too, because an edited description can be missed. Make every other change to the issue, then add `needs-info` last: later comments and most other changes count as a reply. For a follow-up question, remove `needs-info`, ask, then add it again. Once a day, `.github/workflows/needs-info.yml` moves issues with a reply back to `needs-triage`, and closes those with no reply for 14 days.
5. **Closing**: a closed issue keeps no `needs-*` label. Anyone closing an issue by hand removes `needs-triage` or `needs-info`, and the workflow removes any that are missed. The other labels stay, as a record of the decision.
6. **Reopening**: if someone replies after an issue has closed, the workflow doesn't notice. If the maintainer reopens it, add `needs-triage`.

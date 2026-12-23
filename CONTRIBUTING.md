# Contributing to opencashbook

Bug reports, ideas and pull requests (PRs) are welcome. One person maintains this project, so replies may take a while.

## Security problems

Never report a security problem in a public issue. [Report it privately](https://github.com/iangregsondev/opencashbook/security/advisories/new) instead.

## Opening an issue

Choose the form that fits:

- **[Bug report](https://github.com/iangregsondev/opencashbook/issues/new?template=bug.yml):** something is broken or gives the wrong result. Say what happened, what you expected and the steps to reproduce it.
- **[Feature request](https://github.com/iangregsondev/opencashbook/issues/new?template=feature.yml):** you want something new, or an improvement. Start with the problem: what you're trying to do, and what gets in the way.
- **[Task](https://github.com/iangregsondev/opencashbook/issues/new?template=task.yml):** maintenance, such as docs or tooling.

**Issues are public, so use made-up data only.** Replace real names, account numbers and amounts, including in screenshots and files.

You can write in English or Spanish.

### Open questions

If you work with Spanish company accounts, you can help with the [open questions in the product scope](docs/product-scope.md#open-questions). Send your answer through the [feature request form](https://github.com/iangregsondev/opencashbook/issues/new?template=feature.yml).

## What happens next

Labels show where your issue stands:

| Label | What it means for you |
| --- | --- |
| `needs-triage` | The maintainer hasn't decided yet. There's nothing you need to do. |
| `needs-info` | There's a question for you. Answer it in a comment. If there's no reply for 14 days, the issue closes. You can still reply there, but it only reopens if the maintainer reopens it. |
| `ready-for-agent` | The idea is agreed, and anyone can ask to take it. It's also clear enough for an AI agent to do alone. |
| `ready-for-human` | The idea is agreed, and anyone can ask to take it. It needs a person, so an AI agent can't do it alone. |
| `wontfix` | It won't go ahead. A comment says why. |

The [triage lifecycle](docs/agents/triage-labels.md#lifecycle) has the full details.

## Before you open a PR

Small wording fixes, such as typos and broken links, don't need an issue. Go straight to a PR. The `Issue approved` check will fail at first, which is expected: it passes once the maintainer adds the `no-issue-needed` label.

Every other PR starts from an issue labelled `ready-for-agent` or `ready-for-human`. That way the idea is agreed first, and nobody wastes their work.

1. Find an issue with one of those labels, or open one and wait for it to get one.
2. Comment to ask if you can take it.
3. Start once it's assigned to you.

Your PR must complete the whole issue and close it, with "Closes #123" in the description. If you want to do only part of an issue, ask in a comment for that part to get its own issue first.

### Dependency updates

[Renovate](https://docs.renovatebot.com/) keeps dependencies up to date, so you don't need to open a PR for a new version. It opens its own PRs, labelled `bot:renovate`, and they don't need an issue. Its settings are in [`renovate.json`](renovate.json).

## Opening a PR

Fill in the [PR template](.github/pull_request_template.md), which appears when you open one. Code, docs and PRs are in English.

Every change in behaviour needs a test, written before the code. See [Tests come first](docs/architecture.md#tests-come-first).

The maintainer can turn down any PR, even one that follows this guide.

### Using AI

You can use AI. If you do:

- Say which tool you used and what it did, on the `**AI:**` line in the PR's Summary section.
- Read, test and understand every line before you open the PR.
- Answer questions about it in your own words.

If you didn't use AI, write only "None" on that line.

A PR its author can't explain may be closed.

#### Claude Code

This only matters if you use [Claude Code](https://code.claude.com/docs/en/overview), and it's optional.

The repo turns on the [`cc-skills-golang`](https://github.com/samber/cc-skills-golang) plugin, so everyone working on the Go code has the same Go skills. Samuel Berthe (`samber` on GitHub) publishes it.

Claude Code doesn't install it for you. Once you trust the folder, Claude Code knows where the plugin comes from, but `/plugin` shows it with an error until you [install it](https://code.claude.com/docs/en/plugins/install). To install it, once in each clone:

1. Open Claude Code in the repo's folder and accept the trust dialog.
2. From the same folder, run:

   ```sh
   claude plugin install cc-skills-golang@samber --scope project
   ```

Before you install it, know that:

- It adds its list of skills to every Claude Code session in this repo, which leaves less room for everything else.
- Every one of its skills lets Claude edit files and run any `git` or `go` command without asking, while that skill is in use. Some also allow `gh` and `curl`.
- It doesn't update by itself. To get updates automatically, turn on auto-update for the `samber` marketplace in `/plugin`.

If you don't install it, that's fine. Trusting the folder still adds the `samber` marketplace to your Claude Code, and `/plugin` keeps showing the plugin with an error, which you can ignore.

## License

Your contributions come under the project's [license](LICENSE). There's nothing extra to sign.

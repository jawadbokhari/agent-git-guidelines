# Agent Git guidelines

Git guidelines for teams where AI coding agents and humans work in the same repositories. Vendor-neutral rules, a practice playbook that names products, and the research behind every rule.

**Version:** 3.5, accepted 2026-12-30. It makes deleting a merged source branch part of the merge (H4). Version 3.4 added risk labels and the conditions for landing routine changes without an approval (section 9). Version 3 added work items and multi-agent coordination (section 14).

| File | What it is |
|---|---|
| [`agent-git-guidelines.md`](./agent-git-guidelines.md) | The policy. Section 0 is the one-page summary. Rules use RFC 2119 keywords |
| [`agent-git-playbook.md`](./agent-git-playbook.md) | How to apply it: commit and PR templates, reviewer checklist, client configuration, hooks, host settings, repository sign-off checklist |
| [`agent-git-guidelines-research.md`](./agent-git-guidelines-research.md) | Sources (S1 to S132) and the rule-to-source map |
| [`examples/auto-commit.sh`](./examples/auto-commit.sh) | Reference auto-commit hook for solo repositories (rule O3) |
| [`examples/check-trailers.sh`](./examples/check-trailers.sh) | Reference provenance check (rule V3): fails a PR whose squash message would lose the `Assisted-by` trailer, and a landed commit whose `Assisted-by` line is not a trailer |
| [`examples/provenance-check.yml`](./examples/provenance-check.yml) | GitHub Actions workflow that runs the provenance check on PRs and on pushes to the default branch |
| [`examples/agents/adversarial-reviewer.md`](./examples/agents/adversarial-reviewer.md) | Claude Code subagent that reviews a policy, guideline, design or diff as a skeptic and reports concrete failure scenarios. Used to stress-test these guidelines. Copy it to `~/.claude/agents/` to use it |
| [`tests/verify-git-commands.sh`](./tests/verify-git-commands.sh) | 99 checks of the Git behaviour the rules rely on and of the example scripts. Run it after a Git upgrade |

## Using it in a repository

Link the policy from the repository's contribution guide or agent instruction file, name the tracker for work items (rule K1), and record the rules that do not apply there with a reason. The guideline allows a SHOULD to be skipped only with a recorded reason. For example:

```markdown
## Git policy
This repository follows the latest accepted version of the [agent Git guidelines](https://github.com/jawadbokhari/agent-git-guidelines/blob/main/agent-git-guidelines.md).
Exceptions last checked against: v<version>. Before the first Git write in a session, compare this with the version in the [guidelines README](https://github.com/jawadbokhari/agent-git-guidelines#readme). If the README is newer, follow the newer rules, read section 22 (Changes), and update the exceptions and this version in your next pull request. If an exception no longer fits, ask the repository owner.
Exceptions: <rule>: <reason>.
```

Following the latest version means a rule change applies without a review in each repository. If you do not control this policy, name a fixed version instead and move to a newer one on purpose. Agents read their instruction file first, so point to this section from it (for example `AGENTS.md`).

## Review

Reviewed every six months and after incidents (rule M3). Contribution policies, host features and tool defaults change often, so rules that depend on them are the first to go stale. Issues and corrections are welcome.

## Licence

Documents: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Scripts in `examples/` and `tests/`: MIT, see [`LICENSE`](./LICENSE).

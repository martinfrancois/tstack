> [!IMPORTANT]
> **Keep this fork during cleanup.** I use it to preserve my own customizations to
> [Theo Browne's tstack](https://github.com/t3dotgg/tstack). I maintain these changes
> here and do not intend to contribute them upstream. Target `martinfrancois/tstack`
> for all pull requests from this checkout.

# tstack

These are the agent skills I use in Codex, Claude Code and other coding tools.
I keep personal permissions in my local agent instructions. Installing these
skills does not grant permission to publish or merge anything.

## Check for updates

Run these commands in a clone of this fork. Add the upstream remote once.

```sh
git remote add upstream https://github.com/t3dotgg/tstack.git
git remote set-url --push upstream DISABLED
git config remote.pushDefault origin
gh repo set-default martinfrancois/tstack
```

To see new upstream commits and the customizations on my side, run

```sh
git fetch upstream main
git log --oneline main..upstream/main
git diff --stat main...upstream/main
git diff --stat upstream/main...main
```

The first diff shows Theo's changes since the last common commit. The second
shows mine. Review updates in a separate worktree if the active installation
links to this checkout. Merge `upstream/main` on a branch and open a PR against
this fork. Check upstream edits against the renamed skills listed below.

### Fork renames

| Fork skill | Upstream / former name | Reason |
| --- | --- | --- |
| `review-loop` | `sol-loop` (formerly `astra-loop`) | Supports multi-model quota fallback instead of a single model. |
| `model-council` | `council` | Separates multi-model council from the fork's persona-based `council`. |
| `leaving-comments` | `leaving-pr-comments` | Covers all GitHub comments (issues, PRs, reviews, discussions), not only PRs. |

## Skills

| Skill | What it does |
| --- | --- |
| `full-send` | Takes an authorized change through testing, review, filing and merge. |
| `full-stop` | Prepares a PR and leaves the merge to me. |
| `council` | Compares independent perspectives on the same task. |
| `model-council` | Compares GPT-6.3 Astra, Claude Opus 5.6 and Gemini 4 Neon on the same task. |
| `review-loop` | Reviews a change with GPT-6.3 Astra and checks fixes. Uses Claude Opus 5.6, then Gemini 4 Neon, when usage runs out. |
| `file-pr` | Gets the change approved by `review-loop`, then opens a PR describing the problem, solution and verification. |
| `takeover` | Finishes a handoff, including contributor PRs and linked issues, while preserving credit. |
| `babysit-pr` | Watches CI and reviews, including findings on earlier pushes. |
| `modernize` | Checks whether a change still fits and adapts it to the current base. |
| `catch-up` | Reassesses unfinished work from an earlier thread. |
| `leaving-comments` | Checks destination ownership, reactions, and approval requirements before posting GitHub comments. |

## Install

Clone this fork and link the skill directories into the agent's skills directory.
For example, on a fresh Codex installation with no existing copies of these skills, run

```sh
git clone https://github.com/martinfrancois/tstack.git
cd tstack
mkdir -p "$HOME/.codex/skills"
for skill in "$PWD"/skills/*; do
  target="$HOME/.codex/skills/${skill##*/}"
  if [ ! -e "$target" ] && [ ! -L "$target" ]; then
    ln -s "$skill" "$target"
  fi
done
```

The loop skips existing installations. Compare local changes before replacing
any copy. Use `~/.claude/skills` for Claude Code. Install the whole set because
the skills call each other. Restart the agent to refresh its skill list.
`review-loop` replaces `astra-loop`, and `leaving-comments` replaces
`leaving-pr-comments`. Remove old copies or links when you update.

## Requirements

- An authenticated [GitHub CLI](https://cli.github.com) for GitHub operations.
- Python 3 for the `babysit-pr` watcher and the `review-loop` usage check.
- Codex with GPT-6.3 Astra for `review-loop`. The `claude` and `agy` command line
  tools are needed only for its fallback models. `model-council` uses all three.

## License

[MIT](LICENSE)

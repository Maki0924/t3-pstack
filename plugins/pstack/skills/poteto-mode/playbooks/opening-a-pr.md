### Opening a PR

Invoked at the end of every other playbook.

Work from a git worktree off trunk, and keep unrelated work out of it. Rebase into small, landable commits. Run `/deslop` over the diff before commit. Before you commit, merge, or deploy from a worktree, stop every live agent that holds it with `task_cancel`, which also stops the tasks it delegated, and confirm each stop with `task_status`. A delegate's children do not inherit its brief, so a read-only instruction never reaches them. Then run `git status` and read the tree you are about to ship.

Write the PR title and body in Japanese. Title: `type(scope): 件名`, with `type` and `scope` in English and the subject in Japanese, naming a real symbol when one carries the change. Body: a one-minute briefing in Japanese under 40 lines with these `##` headings in order, dropping empty ones: `## なぜ`, `## 変えたこと`, `## 範囲`, `## 採らなかった案` (only rejected alternatives a reviewer would otherwise ask about), `## 影響範囲`, `## 確かめたこと`. The **technical-writing** rules that exist for English (Global English syntax, English word choice) do not apply to the Japanese text. Its structure rules still do.

Stack follow-ups by base branch. Open PRs ready, through the run's PR tool with `draft: false`. Without one, use `gh pr create` without `--draft`, or `origin pr create --status open` when Origin's CLI resolves the repository. Opening a PR does not start a babysit.

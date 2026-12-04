# CLAUDE.md

This repository is a public source of experimental Qlty plugins, used by Qlty's own repositories and open to anyone. Each plugin lives in `linters/<name>/plugin.toml`. `source.toml` enables nothing: each repository that adds this source turns plugins on with its own `[[plugin]]` blocks and lists its exemptions in `[[exclude]]`.

Commits must be signed. Keep one commit per pull request: squash and force-push after revisions.

## Pull requests and AI review

- Iterate in draft: Claude Code Review runs when a pull request is marked ready and after every push, never on a draft. Mark it ready once the work is complete, Qlty findings and merge conflicts are fixed, and `/code-review high`, if you can run it, shows no 🔴 these rules say to fix.
- Past about 500 changed lines, excluding generated files and lockfiles, look for a simpler design, then propose to a person a stacked split along real seams, deletions first. Keep upper stacked pull requests in draft until the one below merges.
- A pull request leaving part of an issue undone says `Part of #N`, with no closing keyword.
- After each push, wait for the review. Its check ends neutral; read the 🔴 threads. In one push, fix every 🔴 unless a fact settles it:
  - It rests on something false. Cite it.
  - It predates this change, which neither exposes it nor makes it worse.
  - The case can't reach this code. Cite what rules it out, from real data when you can, or fix it.
  - A person decided otherwise (for a product principle, the approver REVIEW.md names), in their own words on the issue or pull request or quoted and attributed on the thread.
- If hitting a reachable edge case fails silently, with a wrong result, lost data or a misleading pass, fix it. If it already fails loudly with a clear error before changing any data, that settles it. If the full fix is large, make it fail that way instead, and say so on the thread and in the PR description.
- For a 🔴 you don't fix, reply on its thread with the settling fact and list it under "Review findings not fixed" in the PR description. Ask a person first if skipping it changes what users or API callers see, or how access, secrets, billing or security work. Never resolve a 🔴 thread you didn't fix.
- If three rounds in a row find new 🔴s with one cause, write a short design note, have a fresh subagent critique it, and implement it, asking a person first if it changes any of those areas or would grow the change well past its plan. Redesign each time that happens, counting rounds afresh after each one. If causes differ, keep going.
- Request a human reviewer once every 🔴 is fixed or has a reply citing its settling fact, every question to a person is answered, and other checks pass.

The review rules, which `/code-review` and Claude Code Review on GitHub both follow, are in REVIEW.md:

@REVIEW.md

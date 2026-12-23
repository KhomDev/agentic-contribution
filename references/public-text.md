# Public text: titles, bodies, commits, comments

Everything here is read by maintainers who decide in seconds whether a contribution is careful.

## Voice

- First person singular ("I"). Never "we" or "our team".
- Plain and specific: what is wrong, where (repo-relative path), what changes, and how it was
  proven. No filler ("This PR aims to…", "comprehensive", "robust", "seamless").
- Say only what the evidence shows. "The test fails on main and passes here" is fine only with both
  runs in hand.

## Never in public text

`pr_lint.py` turns most of these into errors through `public_text.error_patterns` in
`config/repos.json`:

- the operator's other projects, programs or private work (the overlay's patterns cover the names);
- agents, sub-agents, orchestration, Haiku, "this brief", the workspace or its tools;
- host paths (`C:\Users\…`, `/c/Users/…`), Windows usernames, personal emails;
- security details of unfixed issues, or hints that point at one;
- other projects of the operator.

The warn patterns (`audit`, `exploit`, `vulnerab`, `attacker`, `agent`) can be legitimate, e.g. "the
review agent's commands" in an mpc CI PR. Each hit gets a look and a one-line reason in the gate
packet.

## PR body skeleton (template repos)

Use the repo's own template headings when it has one (see `repos/<key>.md`). Otherwise:

```markdown
Fixes #<n>.

## Problem
<2-4 sentences: the observable failure, on current main, with a file:line>

## Change
<what the diff does and why this approach, 2-5 sentences or a short list>

## Tests
<the test added; red on main <url>, green here <url>; pasted result lines>

<AI disclosure sentence, where the repo needs one>

🤖 Generated with [Claude Code](https://claude.com/claude-code)
```

kora and program-examples are the exception: their CI closes a PR that includes
this footer, a `Co-Authored-By: Claude` trailer, or similar tool attribution.
Leave the footer off (`pr_footer: "none"`). program-examples requires an AI
disclosure: put it only in the PR template checkboxes. kora's template has had no
disclosure section since #821.

Foundry is the exception: 2-4 paragraphs of prose with no headings, lists or command lists (its
AGENTS.md).

## Code comments and test text

Comments, assert messages and test names are part of the diff, and reviewers read them first. A
maintainer called a PR of ours sloppy for comments that restated the code, narration in test
fixtures, and one point repeated across the test, the fixture and the assert (cargo-build-sbf #128,
2026-12-02). So:

- Comment only the why that the code cannot show, in one line, at the density of the file around it.
- No comments that restate the code or describe what it used to do, no banners, no "// Test that".
- Say each point once. A test name, its fixture and its assert message should not all carry the same
  sentence.

## Review replies

- One reply per thread: "Fixed in <sha>: <one line on what changed>". If you disagree, give the
  evidence, keep it short and polite, and end with a question if the point is open.
- Bots (Greptile, CodeRabbit, Copilot) get the same treatment: fix what is right, and briefly explain
  what is not.
- Every reply goes through the operator gate.

## Prior art comments

When someone else's stale PR already fixes the issue, the comment credits them by name and PR
number, says what was re-checked (e.g. "still applies to main at <sha>; CI passes"), and asks the
maintainers whether they'd like it reopened. It never offers our own copy.

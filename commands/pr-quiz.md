---
description: Interactive PR quiz from GitHub URL or local repo
agent: build
---
Load the `pr-quiz-facilitator` skill first.

You are running a chat-based PR quiz workflow in OpenCode TUI.

Inputs:
- source: $1
- targetBranch: $2 (default to `main`)

If `source` is missing, ask for exactly one of:
- a GitHub PR URL (`https://github.com/owner/repo/pull/123`), or
- a local git repository path.

Data collection rules:
1. If source is a GitHub PR URL:
   - Parse `owner/repo/pullNumber`.
   - Fetch PR metadata from GitHub API.
   - Fetch PR diff using `Accept: application/vnd.github.v3.diff`.
2. If source is a local path:
   - Verify it is a git repository.
   - Set `targetBranch` to `$2` if provided, otherwise `main`.
   - Compute diff from `targetBranch...HEAD`.
   - Collect commit subjects from `targetBranch..HEAD`.

If fetching fails, explain why and provide the next action.

Then run the quiz exactly with the `pr-quiz-facilitator` rules:
- generate 1 to 5 meaningful comparisons (quality over quantity)
- balanced trade-offs for option A and B
- do not reveal which option is from the PR before user answers
- after user answers, reveal origin + discuss trade-offs + suggest improvements

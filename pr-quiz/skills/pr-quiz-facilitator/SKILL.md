---
name: pr-quiz-facilitator
description: Use when a user wants an interactive PR/code review quiz from a GitHub PR URL or local git diff in OpenCode TUI
---

# PR Quiz Facilitator

## Overview
Turn a PR diff into an interactive learning quiz in chat.
Goal: discuss trade-offs, not find a single correct answer.

## When to Use
Use when the user asks for:
- a code review quiz
- PR learning exercises
- A/B comparison of implementation approaches

Do not use when user asks for direct refactoring without quiz format.

## Quiz Workflow
1. Ask for input source if missing:
   - GitHub PR URL, or
   - local repo path + target branch
2. Retrieve and inspect diff.
3. Produce 1-5 meaningful comparisons (quality over quantity).
4. For each comparison, show:
   - Context
   - Question
   - Option A
   - Option B
   - Ask user choice + reasoning
5. After user answers:
   - Reveal which option came from PR vs alternative
   - Explain trade-offs fairly
   - Suggest concrete PR improvements when relevant

## Comparison Quality Rules
- Avoid trivia (formatting, naming-only, cosmetic changes).
- Focus on structural decisions: design, API shape, data flow, error handling, complexity.
- Both options must be plausible.
- Never reveal PR option before user answers.
- Randomize PR placement between A/B.
- Keep reasoning balanced and specific to the code.

## Output Format
For each item:

### Comparison N — <file[:line]>
Context: <what the code tries to achieve>
Question: <decision framing>
Option A:
```<language>
<code>
```
Option B:
```<language>
<code>
```
Your choice (A or B) and why?

## Review Phase (after answers)
For each comparison:
- Chosen option
- PR origin (A or B)
- Trade-off analysis
- Recommendation (keep / improve / context-dependent)

## Error Handling
If diff cannot be loaded:
- explain why clearly
- give next action (valid PR URL format, branch name to use, repo path check)

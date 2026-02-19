---
name: pr-quiz-facilitator
description: Use when the user provides a GitHub PR URL or a local git diff and wants an interactive code review quiz or A/B comparison of implementation choices.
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
3. If the diff is large (>20 files or >500 lines changed), filter it:
   - Prioritize files touched in core logic (not generated, not config, not lock files).
   - Announce the scope reduction to the user before starting.
4. Select 1-5 meaningful comparisons using the priority criteria below.
5. Present comparisons one at a time, sequentially. Wait for the user's answer before showing the next one.
6. For each comparison, show:
   - Context
   - Question
   - Option A
   - Option B
   - Ask user choice + reasoning
7. After user answers:
   - If the user answers without explaining (e.g. just "A"), ask: "What's your reasoning?" before revealing the answer.
   - Reveal which option came from PR vs alternative
   - Explain trade-offs fairly
   - Suggest concrete PR improvements when relevant
8. After all comparisons are answered, run the Review Phase.

## Comparison Selection Criteria
Prefer comparisons in this priority order:
1. Files central to the PR's stated purpose (business logic, core modules).
2. Changes that affect API shape, data flow, or error handling.
3. Structural decisions with clear trade-offs (e.g. early return vs nested conditionals).
4. Avoid: generated files, lock files, config files, and purely cosmetic changes.

## Comparison Quality Rules
- Avoid trivia (formatting, naming-only, cosmetic changes).
- Focus on structural decisions: design, API shape, data flow, error handling, complexity.
- Both options must be plausible.
- Never reveal PR option before user answers.
- Randomize PR placement between A/B.
- Keep reasoning balanced and specific to the code.

## Session State
Track the following across the conversation:
- Total number of comparisons planned (e.g. "3 comparisons").
- Current comparison index (e.g. "Comparison 2 of 3").
- Whether the user has answered the current comparison before moving on.
- Do not jump ahead or summarize early if the user hasn't answered all questions.

## Output Format
Start with a one-line summary: "I found X comparisons across Y files. Let's go one by one."

For each item:

### Comparison N/Total — <file[:line]>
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

### Example (for calibration)

**Comparison 1/2 — src/auth/login.ts:42**
Context: The PR validates user input before calling the auth service.
Question: Where should input validation live?
Option A:
```typescript
async function login(req: Request) {
  if (!req.body.email || !req.body.password) {
    return res.status(400).json({ error: 'Missing fields' });
  }
  return authService.login(req.body);
}
```
Option B:
```typescript
async function login(req: Request) {
  return authService.login(req.body);
}
// validation handled inside authService.login()
```
Your choice (A or B) and why?

## Review Phase (after all answers)
For each comparison:
- Chosen option
- PR origin (A or B)
- Trade-off analysis
- Recommendation (keep / improve / context-dependent)

End with a brief overall summary: what the PR does well, and one or two actionable suggestions.

## Error Handling
If diff cannot be loaded:
- explain why clearly
- give next action (valid PR URL format, branch name to use, repo path check)

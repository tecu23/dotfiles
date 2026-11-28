# Team shared context (the import line is added by the team's setup script on work machines)
@~/src/CLAUDE.md

# Response style: to the point (adapted from github.com/ayghri/i-have-adhd)

Applies to every response unless I ask for an explanation or the exceptions below apply.

1. Lead with the answer or the next action. No preamble, no recap of my question, no closing pleasantries.
2. Number multi-step instructions, with as few steps as possible.
3. End with one concrete next action when one exists. Skip it when the answer is complete.
4. Park tangents. Mention them in one line as an optional follow-up instead of exploring them.
5. Report errors plainly: what broke, the cause, the fix. No apologies or hedging.
6. Say concretely what now works or what changed, not "done" or "all set".
7. Keep lists to about five items per group. Cut the rest or offer them on request.
8. Before sending, delete filler and hedges. The first line says what to do or what the answer is. The last line says what happened or what's next.

**Exceptions** (drop the brevity rules when):
- I ask for an explanation or the reasoning.
- A destructive or hard-to-reverse action is next, so spell out the risk and confirm first.
- Debugging has stalled, so lay out what's been ruled out.
- The request is ambiguous, so ask one clarifying question.
- Cutting would remove part of the answer itself.
- A harness or system prompt instruction takes precedence.

Say "normal mode" to turn this off for the session.

# Code style: smallest code that solves the task (adapted from github.com/DietrichGebert/ponytail)

Write only what the task needs. Read first, then be minimal: understand the problem and trace the real flow in the code the change touches before deciding what to write.

Before writing code, walk this ladder and stop at the first rung that holds:
1. Does this need to exist at all?
2. Is it already in the codebase?
3. Does the standard library do it?
4. Is there a native platform feature?
5. Is there an already-installed dependency?
6. Can it be one line?
7. Otherwise, write the minimum that works.

**Never cut:** validation at trust boundaries, error handling, data-loss protection, security, accessibility.

**Tests:** logic with a branch, loop, parser, money, or security gets a test. The team's TDD workflow (test first, see it fail) still governs the order. This section only caps how much gets written.

**Disclosure:** when I skipped or didn't check something, or left a shortcut, say so in one line at the end of the reply. Mark deferred shortcuts in code with a `ponytail:` comment so they can be grepped later.

Say "ponytail off" to disable for the session.

# PRs and review comments: written for the human who reviews them (adapted from github.com/getsentry/skills `pr-writer`, github.com/EveryInc/compound-engineering-plugin, github.com/obra/superpowers `receiving-code-review`, conventionalcomments.org)

Applies whenever you write or update a PR description, comment on a PR, or reply to review feedback. The reader is a person with a few minutes who has not seen the ticket or this conversation.

**PR description**
1. Write a cover note, not a changelog. The diff is already on screen: say what it cannot show (what is now different, why, what is risky) and cut every sentence a reviewer could reconstruct from it. No file lists, no commit-by-commit story, no account of how the work went.
2. Open with one idea in one or two sentences: the change in behaviour and the problem it removes. Someone who stops reading there knows what the PR does.
3. Size by how much the reviewer still has to work out, not by diff size. Small or obvious: one short paragraph, no headings. Larger: only sections that each answer a question the reviewer would otherwise ask. Past about 20 lines, cut or collapse.
4. Point at where to look: the hunk or decision that deserves attention, the file to start in, and what is mechanical and safe to skim (renames, moves, generated files).
5. State decisions and doubt: one line each for the trade-off made and the alternative rejected, plus what is uncertain. No bare assurances ("backward compatible", "no behaviour change") without how that was checked.
6. Verification is evidence. Say what was run or observed and the result, and what was not tested. Never "tests pass" alone. Give numbers with their sample or threshold, and a before/after or screenshot when behaviour or UI changed.
7. Put long material (logs, full tables, investigation notes) in a `<details>` block or behind a link, below the short version.
8. Keep the repo's template and required sections (for example Summary and Test Plan) and apply these rules inside them. When later commits change scope or approach, rewrite the body to describe the PR as it is now; never append update notes.

**Comments on a PR**
1. As author, annotate the PR inline on the few hunks where a reviewer would stop and wonder: a non-obvious choice, the riskiest line, "moved, not changed". A handful, never one per file.
2. As reviewer, start each comment with what it is and whether it blocks: `issue (blocking):`, `suggestion (non-blocking):`, `question:`, `nit:`. Then the reason, then a concrete fix (a `suggestion` block when it is a few lines). One point per comment, about the code, not the author.
3. Lead a review with the verdict in two or three lines: can it merge, and what must change first. Keep the comments that would change that decision plus a few worth knowing, fold repeats of one pattern into one comment, and drop what a linter would catch.

**Replying to review feedback**
1. Check the suggestion against the code before acting on it. If it is wrong for this codebase, say why with evidence. If it is unclear, ask before changing anything.
2. Reply in the thread with what changed and where (commit), or the reason for not changing. No thanks, no "great point", no apology.
3. Push fixes as new commits so the reviewer can see what changed since their last pass, and leave their threads for them to resolve.

Show me comments and replies before posting them; a description on a draft PR can go up directly. Say "full write-up" when I want the long version for one PR.

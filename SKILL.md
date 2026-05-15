---
name: prwrite
version: 0.1.0
description: |
  Generate a professional, thorough pull request description from your git diff. Covers
  what changed, why, how it was tested, risks, and what's next. Auto-detects issue
  references in commit messages, auto-flags higher-risk changes (migrations, auth,
  deploy config, secrets), and supports template modes (feature/bugfix/refactor/hotfix/
  experiment). Optional --ship flag opens the PR via gh CLI directly. Makes you look
  like a senior engineer regardless of how the code got written. Use before every PR
  or code handoff.
triggers:
  - prwrite
  - write pr
  - pr description
  - write pull request
  - generate pr
  - draft a pr
  - pr body
allowed-tools:
  - Bash
  - Read
  - Grep
  - Glob
---

# prwrite — Pull Request Description Generator

## What it does

Reads your git diff and generates a complete, professional PR description — the kind senior engineers write. Clear motivation, specific changes, honest tradeoffs, testing evidence, next steps. Optionally opens the PR for you.

## Inputs

- **No args**: uses `git diff <base>..HEAD` where `<base>` is auto-detected (main, master, develop, or the branch's merge-base)
- **`prwrite --staged`**: uses `git diff --staged` (pre-commit mode, for when you want to write the body before even creating the branch's PR)
- **`prwrite --since <commit>`**: diff from a specific commit (e.g. `--since HEAD~5`)
- **`prwrite --template <type>`**: adjusts format. Types: `feature`, `bugfix`, `refactor`, `hotfix`, `experiment`. If omitted, infer from commit message keywords (feat/fix/refactor/hotfix).
- **`prwrite --context <name>`**: loads `~/.claude/skills/research/research/<name>/CONTEXT.md` if present (so the description can match the company's vocabulary). Falls back to no-context silently.
- **`prwrite --copy`**: copies the output to your macOS clipboard via `pbcopy` (one-step paste into GitHub).
- **`prwrite --ship`**: after generating, actually opens the PR with `gh pr create --body-file <tmp>`. Bypasses the copy-paste step entirely. Will prompt for title if not auto-derivable from the top commit.
- **`prwrite --draft`**: marks the output as `Status: DRAFT` and passes `--draft` to gh if shipping.

## Workflow

### Step 1: Gather context

Run these in order:

```bash
# detect base branch (prefer main > master > develop > whatever the upstream is)
git remote show origin | grep "HEAD branch" | awk '{print $NF}'
# or fallback:
git symbolic-ref --short refs/remotes/origin/HEAD 2>/dev/null | sed 's@^origin/@@'

# the diff
git diff <base>..HEAD
git log <base>..HEAD --pretty='%h %s'           # commit subjects
git log <base>..HEAD --pretty='%h %s%n%b' --no-merges  # subjects + bodies (catch Co-Authored-By)
git diff <base>..HEAD --stat                    # file-level summary
git diff <base>..HEAD --name-only               # raw file list for risk analysis
```

If `--context <name>` was passed, also `Read ~/.claude/skills/research/research/<name>/CONTEXT.md` (or wherever the research skill stored it).

### Step 2: Analyze before writing

Before composing, answer these for yourself:

1. **One-sentence summary** of the core change. (If you can't, the diff is doing too much — flag that in the body.)
2. **What problem does it solve?** Don't invent a problem if the diff is purely additive.
3. **Non-obvious decisions** made. (Why this library? Why this pattern? Why didn't you do the simpler thing?)
4. **What could break?** Be specific. "Could break things" is not a risk; "rollout to existing users with NULL emails will throw — needed a migration" is.
5. **What was deliberately NOT changed** that a reviewer might expect to be?

### Step 3: Auto-detect signals

Scan the diff + commit messages for these signals and bake them into the description:

#### Issue/ticket references
- Look in commit messages for: `fix(es|ed)? #\d+`, `close(s|d)? #\d+`, `resolve(s|d)? #\d+`, JIRA-style `[A-Z]+-\d+`, linear-style `[A-Z]+-\d+`.
- Include them in a `Closes:` / `Related:` line near the top.

#### Co-authors
- Grep commit message bodies for `Co-Authored-By:` lines. Preserve them at the very bottom of the PR body in the GitHub-recognized format.

#### Risk auto-flag (mark these in the Risk section automatically)
Trigger automatic risk callouts if the diff touches any of:
- **Migrations**: files matching `migrations/`, `alembic/`, `*.sql`, `prisma/migrations/`, `db/migrate/` → "Schema change. Verify on staging before prod. Rollback requires reverse migration."
- **Auth**: `auth.ts`, `auth.py`, `middleware`, `session`, `token`, `jwt`, `oauth` → "Touches authentication. Manual test login + permission flows before merge."
- **Deploy config**: `Dockerfile`, `docker-compose*.yml`, `*.yaml` in `k8s/`, `.github/workflows/`, `vercel.json`, `fly.toml`, `Procfile` → "Changes deploy config. Watch first deploy."
- **Secrets / env**: `.env*`, `secrets.ts`, `config/secrets*` → "Touches secrets/env config. Verify all environments have required keys."
- **Public API surface**: `routes/`, `api/`, `controllers/`, `handlers/` with new endpoints → "Adds public surface. Consider versioning + rate limit + auth."
- **package.json / requirements.txt / Cargo.toml deps changed** → "Dependency change. Lockfile updated. Worth a quick `npm audit` / `pip-audit`."

#### Diff size warning
- If diff is >800 lines or touches >20 files, add a note at the top: "This PR is large (X lines, Y files). Consider splitting if reviewers struggle."

### Step 4: Generate the description

Output a complete markdown PR body. Don't include the literal HTML comments shown below in your final output — they're guidance only. Replace bracketed sections with real content.

```markdown
## Summary

<!-- 2-4 sentences. What this PR does + why. Written for a reviewer who has not seen the issue. -->

[Real summary here.]

## Problem

[Specific. Link to issue/ticket if found.]

Closes: #123
<!-- if issue refs were detected -->

## Solution

[Walk through key decisions. Explain non-obvious ones.]

## Changes

[File-level breakdown. Group related files. Skip noise (lockfile, generated, formatting).]

- `path/to/file.py` — [what changed and why]
- `path/to/other.ts` — [what changed and why]

## Testing

- [x] Unit tests: [what's covered]
- [x] Manual testing: [what you actually ran]
- [ ] Edge cases considered: [list, mark which were tested]
- **Not tested**: [be honest here — what didn't you cover and why]

## Risk & Rollback

**Risk**: [specific failure modes]
**Rollback**: [exact steps — `git revert <sha>` is usually enough; if migration, describe the down migration]

<!-- Auto-flagged risks from Step 3 land here -->

## Screenshots / Output

[If UI: paste screenshot. If CLI / API: paste sample output.]

## Out of scope

[What you deliberately did NOT change that someone might expect to.]

## Follow-up

- [ ] [follow-up task]
- [ ] [monitoring / metric to watch post-merge]

---
🤖 Generated with `/prwrite`. Co-authored-By: any humans + AIs that wrote this.
```

### Step 5: Template calibration

After generating the body, adjust tone per template:

- **`feature`**: emphasize problem-solved + user impact. Lead with the "before vs after" experience. Include screenshots/sample output.
- **`bugfix`**: start with **root cause**, not symptom. Include "before behavior" and "after behavior" side by side. If it's a regression, identify which PR introduced it.
- **`refactor`**: emphasize **what stayed the same** (behavior parity). Include test evidence that nothing broke. Note any subtle behavior changes (there always are some).
- **`hotfix`**: urgency context up top ("blocking prod since X, affecting Y users"). Rollback section is the most prominent. Skip Out-of-scope and Follow-up if it slows the merge.
- **`experiment`**: replace Problem section with **Hypothesis**. Add **Success Metrics** section. Note that this may be reverted if metrics don't move.

### Step 6: Quality check

Before outputting, verify:

1. **Skim test**: if someone reads ONLY the Summary, do they understand what this PR does? If not, rewrite.
2. **Honesty test**: does the Testing section sound real, or performative? "Manually tested" with no specifics = performative. "Hit POST /api/x with both valid and malformed payloads, confirmed 400 on bad input and 200 on good" = real.
3. **Non-obvious decision count**: at least one explained in Solution. If everything is obvious, you're under-explaining or the diff is too small to need a PR-write.
4. **Tone**: confident but not arrogant. "Implemented X to solve Y" not "Crushed it 🚀💪". Also not "I'm sorry but I think maybe..."
5. **No em dashes.** Use commas, periods, parens, colons, or "...". Em dashes scream LLM-generated.
6. **Length**: 200-600 words for typical PRs. >1000 means the PR is probably doing too much.

### Step 7: Output

Print the full markdown. Then take the requested action:

- If `--copy`: pipe to `pbcopy` (macOS) or `xclip -selection clipboard` (linux). Tell the user "copied to clipboard, paste into GitHub."
- If `--ship`: write to a temp file, run:
  ```
  gh pr create --title "<derived title>" --body-file /tmp/prwrite-<timestamp>.md [--draft]
  ```
  Print the resulting PR URL.
- Otherwise: just print the markdown and say "Copy this into your PR description. Edit the bracketed sections, especially Testing — be honest about what you actually ran."

## Quality bar

- **Lead with the summary, always.** Reviewers triage by reading the summary first. Bury the lede and you've lost them.
- **Be specific in Testing.** "Tested the happy path" is empty. "Ran the new endpoint with payloads X, Y, Z; confirmed behaviors A, B, C" is real.
- **Honest > impressive.** "Did not test the migration on production-scale data" is better than pretending you did.
- **Cite, don't invent.** If you can't find a ticket reference in commits, don't make one up.

## Anti-patterns

- Don't generate placeholder bullets ("- [ ] Add tests"). Either there are tests or there aren't.
- Don't open with "This PR introduces..." — every PR introduces something. Lead with what + why.
- Don't list every changed line in Changes. Group, summarize, skip the trivial.
- Don't add a "Reviewer notes" section unless there's something specific to flag. Reviewers know how to read.

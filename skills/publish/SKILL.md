---
name: publish
description: Commit, push the branch, and open a solid pull request once the work is done and verified — then, once the PR is merged, sync the default branch and delete the merged branch. Use when the user says "ship it" or wants finished work delivered to the remote, and again when they say "I merged the branch" and the merged branch needs cleaning up.
---

# publish 🚢

The outward tail. Take work that's **done and verified** and deliver it: commit, publish the branch,
and open a real pull request in one motion. Two steps people forget are separate — "Publish Branch"
only pushes; a PR is a second action on top — so this skill does both and never leaves you
half-shipped, and it writes a PR a reviewer can actually act on instead of GitHub's branch-name
default.

**Two halves, one skill.** Shipping isn't done when the PR opens — it's done when the branch is
merged and cleaned up. So `/publish` is lifecycle-aware:
- **Deliver** (steps 1–8) — the branch isn't merged yet: commit → push → PR.
- **Land** (step 9) — you've merged the PR and say so: verify it really merged, sync the default
  branch, and delete the merged branch.

**Pick the half by state, first thing.** If I say the branch/PR is merged ("I merged the branch",
"clean up the merged branch"), or `gh pr view` reports the current branch's PR as `MERGED`, go
straight to **step 9 (Land)** — don't re-run the deliver steps. Otherwise run Deliver.

Not a spine phase — shipping is the delivery action that follows a green **Verify**. Cheap,
mechanical work — no strong model needed; if you're on the strong model, say so and offer the switch
before a long push/CI wait.

**Optional flags** (read them off the invocation; all optional):
- `--dry-run` — compute the branch, commit, and PR, print the preview, change nothing.
- `--ticket <KEY>` — the Orbit ticket key to reference and move (e.g. `RING-9`).
- `--title "…"` — override the derived PR title.

## Steps

### 1. Earn the ship
Deliver only work that's finished. Confirm, quickly:
- **Verify passed.** Tests green, success criteria met. If Verify never ran, say so and offer to run
  it first; evidence is what earns the ship.
- **Chronicle considered.** Verify hands off to Chronicle before delivery (see Verify, "Hand off to
  Chronicle"), so on a normal flow the call was already made — **confirm it happened.**
  Only if you arrived straight at publish without that handoff (no Verify this session) do you raise the
  Chronicle question yourself: did anything earn a record (a surprising bug, a hard-won decision, a
  lesson)? If yes and nothing's captured, offer `/chronicle` first; if genuinely nothing, say so.
  Publish is the backstop: ask once if the handoff never happened, and otherwise trust that it did.
- **There's something to ship.** If `git status` is clean *and* the branch is already pushed with a
  PR, there's nothing to do — say so and stop.

If the work is clearly unfinished, say so and stop. Shipping half-work is worse than not shipping.

### 2. Determine branch, commit, and PR — then, if `--dry-run`, stop
Work out everything *before* touching the remote: the branch name (step 3), the commit message
(step 4), and the PR title + body (step 6).

If the invocation contains **`--dry-run`**, print the preview and make **no** changes — no
`checkout`, `add`, `commit`, `push`, or `pr create`:
```
## /publish --dry-run

Branch:     <name>
Commit:     <conventional commit message>
Push to:    origin/<name>
PR title:   <title>
PR body:    <first ~10 lines, truncated with "…">
```
Then stop and tell me to re-run without `--dry-run` to actually ship.

### 3. Get onto a real branch
- **If on `main`/the default branch, branch first** — never push straight to default. Name it in the
  repo's convention (read a recent branch): `feat/ring-9-<slug>` for `--ticket RING-9`, otherwise a
  slug from the work. If you can't derive a sensible name, ask.
- **If already on a feature branch,** use it.

### 4. Stage and commit
- `git diff --stat` to show what's going in.
- Stage changes, but **never stage secrets** — warn and exclude any `.env` / credential file rather
  than committing it. The safety hook blocks these too, but it's a floor under you, not the check
  itself.
- Write a commit in the repo's house style (read recent commits — match `type(scope): summary`):
  - **Body** — the success criteria this delivers / what was built, not a file list.
  - **Footer** — `Refs: <KEY>` when a ticket's in play.
  - **No `Co-Authored-By: Claude` trailer** — I don't want Claude listed as a repo contributor.

### 5. Publish the branch
```bash
git push -u origin <branch>
```
`-u` sets upstream so future pushes are one word. If already published, this just fast-forwards.

### 6. Open the PR — or report the one that exists
Check first: `gh pr view` (or `gh pr status`). **One PR per branch** — if one already exists, the
push above updated it, so report that one.

Otherwise **build a real PR** — never GitHub's default (which mangles the branch slug into the title
and leaves the body empty). Read the commits and diff, and a recent merged PR for house format:
```bash
git log --oneline <default>..HEAD
git diff --stat <default>...HEAD
gh pr view <recent-n>        # match the format
```

**Title** (< 70 chars) — one crisp line naming the *outcome*, in the repo's commit style
(`feat(RING-9): reusable gallery primitive + halo composition`). From `--title` if given, else the
ticket title, else the commit — never the raw branch slug.

**Body** — structured; include the sections that apply and leave out the rest:
```markdown
## Summary
What this delivers and why it exists — one or two sentences.

## Changes
- The meaningful changes, grouped by area — the what and why, not a bare file list.

## Acceptance Criteria
- [x] The success criteria from Understand/Verify, checked off.

## Test Plan
- [ ] How a reviewer confirms it: what to run, what to look at.

## Ticket
Refs: <KEY>   <!-- link the ticket; or `Closes #<issue>` to auto-close on merge -->
```
End the body with:
```
🤖 Generated with [Claude Code](https://claude.com/claude-code)
```

Show the draft (title + body + base branch) and **confirm before creating** — a PR is
outward-facing. Pushing your own branch needs no permission; opening the PR is the checkpoint. Then
create it, passing the body via a file so markdown survives:
```bash
gh pr create --base <default> --title "…" --body-file <path>
```

**If, instead of confirming, I say it's already merged** — a normal shortcut: GitHub shows its own
"Compare & pull request" banner right after every push, and it's easy to create and merge it there
before answering here. Take it at face value and go and look: you never ran `gh pr create`, so
creating one now would only make a duplicate. Verify what's actually on the remote
(`gh pr view <branch>`), and once it shows `MERGED`, jump to **step 9 (Land)**. Step 7 (Orbit
→ In Review) never ran in this path, and that's fine — Land's Orbit step (9c) moves it from
wherever the ticket actually is, not from an assumed In Review.

### 7. Update Orbit — if a ticket's in play
Paths below are relative to `$ORBIT_URL/api/v1/` with `Authorization: Bearer $ORBIT_API_TOKEN` — the
exact `curl` shape is in start-ticket, step 1. Don't guess a URL; on a 401 or redirect, check the
path before suspecting the token, and never print the token (test it with `[ -n "$ORBIT_API_TOKEN" ]`).
When a `--ticket`/`Refs` key exists, close the loop on the tracker — but first check whether this
PR is the **whole ticket** or **one checkpoint of many** (`specs/<TICKET-KEY>.md` exists with
checkpoints still unticked after this one):
- **Whole ticket** → set it to **In Review** (`PATCH tickets/<KEY>` with
  `{"status": "in_review"}`) and comment the PR URL (`POST tickets/<KEY>/comments`).
- **One checkpoint of many** → **don't move it.** The ticket stays **In Progress** — a checkpoint
  PR is not the ticket being ready for review. Just comment the PR URL, naming the checkpoint:
  *"CP2 PR opened: <url>"*.

### 8. Report
```
## Published 🚢
- Branch: <branch>
- Commit: <hash> — <summary>
- PR:     <url>
- Orbit:  <KEY> → In Review   (if applicable; or "stays In Progress — CP<n> of <TICKET-KEY>, more to come")

Next: merge when checks pass, or keep iterating on this branch.
```
It's published when the PR is actually open — if checks fail after the push, say so with the output.

### 9. Land — after the PR merges
Triggered when I tell you the PR is merged (or `gh pr view` shows `MERGED`). This half syncs the
default branch and removes the merged branch. It deletes a branch, so **verify before you cut** —
don't act on my word alone.

**a. Confirm it actually merged.** Fetch, prune remote-tracking refs, and check the PR state:
```bash
git fetch origin --prune
gh pr view <branch-or-#> --json state,mergedAt,mergeCommit -q '.state + " @ " + (.mergedAt // "n/a")'
```
Works the same whether *you* opened the PR (step 6) or *I* opened and merged it myself on GitHub —
`gh pr view` reads the branch's PR regardless of who created it, so there's nothing to reconcile
about *who* did it, only whether it's actually `MERGED`. If the PR is **not** `MERGED` (still open,
or closed-unmerged), **stop** — say what the real state is and don't delete anything. Only a genuine
merge earns the cleanup.

**b. Sync the default branch and delete the merged branch.**
```bash
git checkout <default>
git merge --ff-only origin/<default>      # fast-forward only — never a merge commit here
git branch -d <feature-branch>            # -d refuses to delete if it isn't merged (a safety net)
```
- If the remote branch still exists (origin didn't auto-delete on merge), remove it too:
  `git push origin --delete <feature-branch>`.
- If `git branch -d` refuses ("not fully merged"), **don't force with `-D`** — that means git can't
  see the merge (e.g. squash-merge). Confirm the PR is `MERGED` from step a, tell me it was a
  squash/rebase merge, and only then delete.

**c. Update Orbit — only if this finished the ticket.** A merge is not automatically "ticket done."
- **Whole ticket delivered** → set it to **Done** (`PATCH tickets/<KEY>` with
  `{"status": "done"}`) and comment the merge.
- **One checkpoint of many** → the ticket stays **In Progress** for the next checkpoint (if step 7
  bumped it to In Review, move it back). Don't re-author the progress note — Verify already recorded
  which checkpoint landed and ticked `specs/<TICKET-KEY>.md` when it closed the checkpoint (see
  Verify, "Close the checkpoint"). Just comment the merge — *"CP2 merged (PR #14, `a1b2c3d`). CP3
  started (MODULES/ARCHETYPES registration)."* — the only comment that means a checkpoint is done.
  Then run the idempotent reconcile
  (see start-ticket, *"Reconcile the tracker"*) so a mirror that drifted during the checkpoint gets
  repaired from the spec — a no-op when they already agree.
- **Unsure which** → ask before moving it. Closing a ticket mid-work is worse than a question.

**d. Report the landing.**
```
## Landed 🛬
- <default>: fast-forwarded to <hash> (the #<pr> merge) — in sync with origin/<default>
- Merged branch <feature-branch> deleted (local<, and remote> if applicable)
- Orbit: <KEY> → Done   (or "stays In Progress — CP<n> landed, CP<n+1> next"; omit if no ticket)

Next: <the next piece of work, if one is obvious from the ticket/plan — else "ready for the next task">.
```

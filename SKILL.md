---
name: dream-memories
description: Triggered when the user asks Claude to "dream" / "consolidate memory" / "memory health check" / "做梦" / "整理 memory" / "梳理记忆" / "memory 体检". Analogous to sleep-time memory consolidation in humans — does NOT take in new information, only audits existing memory files to (a) reconcile contradictions and (b) tighten vague/timestamp-less/context-less wording. Conclusions are preserved; only clarity and consistency are improved. When the user makes any such request, invoke this skill rather than improvising.
---

# Dream Memories — Memory Consolidation

Sleep does memory consolidation: not ingesting new input, not writing new memories, just **cleaning up** what's already there — resolving contradictions, sharpening fuzziness, marking the obsolete as obsolete. This skill is the direct analog.

## Why this exists

Long-running projects (research notebooks, engineering codebases) accumulate memory rot:
- **Stale retractions don't propagate**: an old memory says "X is real alpha, ship it"; a newer memory says "X was disproven, don't ship"; but the old one isn't marked RETRACTED, and other memories still link to its old conclusion.
- **Vague numbers**: "+27pp cumulative / Sharpe 6.28" without saying which pool, which date range, against which baseline. Unreadable six months later.
- **Undefined shorthand**: "new pool / old strategy / D#1 candidate" used without an in-file one-liner defining them.
- **Dead TODOs**: "Next-step candidates" listed but actually all done or retracted.
- **Index-line drift**: MEMORY.md's one-line description doesn't match the file's actual current `description:` field, or doesn't tell the reader when this memory should be consulted.

Let this grow unchecked and future sessions cite wrong info → decisions go wrong, judgment gets polluted, the user asks "is X still true?" and Claude can't answer.

## When to trigger

Any of these user phrasings:
- "dream" / "let's dream" / "dream on the memories"
- "consolidate memory" / "tidy up memory" / "memory cleanup" / "memory health check"
- "做梦" / "对 memory 做梦" / "梦一下"
- "整理 memory" / "梳理记忆" / "memory 体检" / "记忆复盘" / "记忆一致性检查"

Also trigger when the request **sounds like asking Claude to proactively audit memory** even without the exact keywords — e.g. "check memories for stale stuff" / "are there any contradictions in memory?" / "what's outdated in memory?".

Do **not** trigger when:
- User is **writing a single new memory** (use normal memory-writing flow)
- User is **asking what's in memory about topic X** (just read and report)
- User wants memory **deleted wholesale** (that's not consolidation, ask for confirmation)

## The two-pass flow

Consolidation is not one-shot. Human sleep does it in stages too (deep sleep + REM). Run two relatively independent passes:

- **Pass 1: contradictions** (hard conflicts, higher priority)
- **Pass 2: vagueness** (soft conflicts, medium priority)

Do them **in order**, not mixed. Mixing causes you to skip cases. Each pass is its own subagent dispatch + verification + edit cycle.

### Pass 1: Find contradictions

Contradiction types to look for:
1. **Direct contradiction**: memory A says "do X", memory B says "do not X"
2. **Overlap misaligned**: two memories discuss the same thing but conclusions or numbers differ
3. **Stale retraction doesn't propagate**: a memory has been disproven/revised by a later memory, but other memories still cite the old conclusion
4. **Mutually exclusive recommendations**: A's action item contradicts B's
5. **MEMORY.md index line drifts from the file's actual current description**

#### How to scan

Dispatch an **Explore subagent**. Hand it the list of memory file paths. Ask it to produce a contradictions list with file + line + raw quote + suggested handling.

Template prompt:

```
Read all .md files under <memory_directory> (N kph-* files + 1 MEMORY.md index).

Task: find front-to-back contradictions, including:
1. Direct contradiction (A says do X, B says don't)
2. Overlap misaligned (same topic, different numbers/conclusions)
3. Stale retraction not propagated (A disproven by B but other memories still cite A)
4. Mutually exclusive recommendations
5. MEMORY.md index line drifts from file body

Output format:
## Contradiction N: [one-line title]
**Files**: a.md (line X), b.md (line Y)
**Conflict**: specific description
**Suggested fix**: edit a.md / delete b.md / merge / add RETRACTED tag

Each contradiction MUST include the precise quote and line numbers so the caller can edit directly. Don't say "these two are inconsistent" without showing where.

Pay extra attention to high-cited memories (list 5-10 by name based on what links to what).

No commit, just the list. 800-1200 words max.
```

### Pass 2: Find vagueness

Vagueness types to look for:
1. **Numbers without timestamp/pool/scope**: "Sharpe 10.57" but no "which pool, which date range, against what baseline"
2. **Undefined deictic references**: "new strategy" / "the improvement" / "the upgrade" without specifying what
3. **Hedging that masks a hard rule**: "consider keeping" / "might not ship" when production actually has a strict rule
4. **Stale TODOs**: "next-step candidates" / "todo" pointing at things actually done or retracted, without internal update
5. **In-file shorthand not defined**: "T1 only" / "1833 pool" / "v1.5.3 backdoor" used without a one-line in-file gloss — reader has to jump to other memories to piece it together
6. **MEMORY.md index lines fuzzy**: 150-char description that doesn't convey "when should I consult this memory"

#### How to scan

Same Explore-subagent dispatch pattern. Output format:

```
## Vague point N: [one-line title]
**File**: a.md (line X)
**Quote**: "..."
**Why vague**: explanation
**Suggested rewrite**: exact new wording the caller can paste in
```

Each item MUST include the exact new sentence. "This section needs more context" without giving the new sentence is useless — caller can't apply it.

## Verify before editing (critical)

Subagent reports are **starting points, not gospel**. They often:
- Hallucinate contradictions where files are actually compatible (e.g. confusing role separation for conflict)
- Miss real conflicts in files outside the high-cited list
- Cite wrong line numbers after recent edits
- Suggest rewrites that contradict the file's current state (e.g. claim something is "already fixed" when it isn't)

After receiving the subagent's report:
1. **Open the cited files yourself** with Read to verify each claim
2. **Reject false positives** — explain to the user why a flagged item isn't actually a conflict, don't just edit blindly
3. **Add your own findings** — your own read may catch things the subagent missed (especially in less-cited memories)
4. **Then edit** — only the verified items

Skip step 1 and you'll silently corrupt memory while believing you're fixing it.

## What to edit, what NOT to edit

**Edit**:
- Add `⚠ RETRACTED` header to memories whose core claim was disproven (keep body for historical record)
- Add timestamp + pool + baseline to floating numbers ("Sharpe 6.28" → "Sharpe 6.28 (pool X, 2025-12 to 2026-05, vs baseline Y)")
- Add cross-link `[[other-memory]]` when a memory's conclusion depends on another's that's since been revised
- Update MEMORY.md index lines whose file body has drifted
- Update TODO/follow-up sections inside memories when items are demonstrably done or retracted

**DO NOT**:
- Delete entire memories (history matters — even retracted memories teach future-you what was tried)
- Change conclusions based on your own inference (consolidation reconciles existing facts, doesn't generate new ones)
- Rewrite tone/style for the sake of consistency (the messiness of authentic notes has value)
- Touch user-preference memories or external-reference memories unless the contradiction is direct

## Output to user (end of session)

After both passes, give the user a short report:

```
Pass 1 (contradictions): N flagged, M verified, K edited.
Pass 2 (vagueness):       N flagged, M verified, K edited.

Files touched:
- a.md (RETRACTED header + cross-link to b.md)
- b.md (timestamp added to Sharpe figure)
- MEMORY.md (3 index lines updated)

Not changed (false positives or out-of-scope):
- c.md: subagent flagged as conflict with d.md but role-separated, not conflict
- ...
```

Brief is fine. The user mainly wants to know that the audit happened and what concretely moved.

## Anti-patterns

- **Trusting subagent output blindly**: leads to silent memory corruption. Always Read-verify.
- **One-pass scan trying to do both jobs**: Pass 1 and Pass 2 catch different things; combining them causes both to be done worse. Run sequentially.
- **Editing in the same dispatch as scanning**: separates concerns badly. Scan returns a report; then you (the main session) verify and edit. Do not let the scanning subagent edit.
- **Rewriting conclusions during consolidation**: this skill is for reconciliation, not for re-deriving. If you genuinely think a memory's conclusion is wrong, surface it to the user and ask, don't silently rewrite.
- **Touching CLAUDE.md / project docs / git-tracked files**: scope is **memory files only**, typically under `~/.claude/projects/*/memory/`. Don't expand scope without asking.

## Notes

- Memory files generally don't go into git. No need to commit after this skill.
- Skill is **idempotent**: running it twice in a row should produce a near-empty report the second time (the first run did the work). If the second run finds substantial issues, the first run wasn't thorough.
- For small memory sets (< 10 files), consider skipping the Explore subagent and doing inline read + audit — the overhead isn't worth it. The two-pass structure still applies.

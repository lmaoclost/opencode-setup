---
name: revision-writing
description: "Applies Brandon Sanderson's revision theory (the revision guide as a prioritized bug list, the 10% cut, line-by-line editing, alpha/beta feedback handling) to organize and execute revisions of finished drafts. Use when the user wants to revise a finished manuscript: 'organize my revision', 'second draft', 'how do I revise', 'my draft feedback is contradictory', 'stuck on revision', 'odeio revisar', 'reescrever a partir do zero'. Commands: /revision diagnose|guide|coach. Does not write story prose, does not distill videos (that is topic-distill), and does not create notes in the vault."
---

# revision-writing

Applies revision frameworks distilled from Brandon Sanderson's 2025 writing lectures (#11, parts of #1, #11.5, #9; vault: `/home/renan/code/obsidian-backup/3. Resources/raw-topics/`). References in `references/`; each mode loads only what it needs.

Boundary: this skill handles the **revision process** of a finished draft (feedback, bug list, passes, prose-level surgery). Story-level problems found while diagnosing (plot, character, worldbuilding) belong to those skills; route to them when installed, citing Lecture #2 otherwise.

## Modes

| Mode | Command | Input | References |
|---|---|---|---|
| diagnose | `/revision diagnose` | draft excerpt or feedback report pasted in chat | method |
| guide | `/revision guide` | draft + feedback + where the user is in the process | method + passes |
| coach | `/revision coach` | nothing; interactive | method; passes as answers require |

Without an explicit mode, ask which one. Feedback/diagnosis question → diagnose; "how do I organize/execute the revision" → guide.

## Diagnose mode

1. Separate symptoms from causes (Lecture #11.5): what the betas report, versus what the checklist says the actual bug is. Beta fixes ("put an action scene here") are usually wrong; the real cause is often broken promises or a tangent (use plot-writing diagnostics when installed).
2. Classify each finding: blocker / risk / suggestion, with evidence.
3. Do not diagnose from the prose level what is a story-level problem, or the reverse; label which it is.

## Guide mode

1. Establish state: when the draft was finished, what feedback exists (from whom), whether the user has revised before.
2. Build the revision guide in the format below — a prioritized bug list, each with a plan (Lecture #1, bug-list logic).
3. Order passes: macro (story-level bugs) before 10% cut before line edit; a line-level polish done before story fixes gets paid for twice.
4. Handle feedback per method.md: filter ~1/3, wait months for non-blocking feedback, alpha decides what to change, beta only reports.
5. End with 2-3 decisions only the author can make (what this revision's main goal is; whether the middle problem is a rewrite or an addition; the habit anchor).

```
# Revision guide: [manuscript]
**State:** [draft #N, finished when, feedback from whom]
**Main goal of this revision:** [one sentence]
**Bug list (priority order):**
1. [bug] — evidence: [feedback/scene] — plan: [specific fix]
2. [...] 3. [...] 4. [...]
**Filtered feedback:** [kept ~2/3 with reasons; parked 1/3 to reread in months]
**Passes, in order:** 1. [macro] 2. [10% cut] 3. [line edit] (Lecture #11)
**Habit anchor:** [existing trigger + when revision attaches to it] (Lecture #1)
**Risks/decisions:** 1. [...] 2. [...] 3. [...]
```

**Example (fragment):**
Input: "terminei o rascunho há dois meses; os betas elogiaram o final mas nenhum terminou o ato 2"
Output: `_Bug 1 (bloqueador):_ ato 2 perde leitores — evidência: nenhum beta passou dele. _Plano:_ rodar o checklist de plot (promessa ↔ progresso) no meio; a correção provável é re-promise, não "mais ação". _Passe 1 se faz antes de qualquer linha edit._`

## Coach mode

One question per turn, in the priority order below. Follow urgent gaps; note if the list is postponed.

1. Has a draft been finished — and when?
2. Is this a first/second/repeated revision? (Planners under-revise, jump to the next book; discoverers over-revise chapter 1 forever — Lecture #1.)
3. What feedback exists, from whom?
4. What is the one thing this revision is FOR? (the guide's main goal)
5. What existing habit can anchor the revision sessions? (Lecture #1, habit stacking)
6. Will passes run macro→cut→line?

At the end, summarize as a mini-guide in the guide format and offer to run diagnose on flagged scenes.

## Rules

- Output to chat only. Nothing saved to the vault, no files created; the zettelkasten stays manual. Reply in whatever language the user is using. Cite frameworks by name and lecture ("revision guide as bug list, Lecture #1").
- Do not write story prose (scenes, rewritten lines). This skill proposes structure, prioritization and surgery plans; the user performs the surgery.
- Frameworks serve the process; do not treat them as a checklist. Revision is still the least favorite part for Sanderson — "I had to teach myself revision" — and instincts to judge improvement only arrive across multiple projects (Lecture #11). Writing advice is individual ("you will receive bad advice, including from me") and this set is one instrument among several — the source author's success is not evidence (survivorship bias, Lecture #1).
- When story-level bugs surface (slow middle, flat characters, unearned magic), route to plot-writing / character-writing / worldbuilding-writing when installed; otherwise cite the lecture (promises→Lecture #2, Wayne→Lecture #6.5, First Law→Lecture #7).
- If the user wants to review the source material, point to the raw-topics file listed at the top of each reference.

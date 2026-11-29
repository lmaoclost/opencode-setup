---
name: plot-writing
description: "Applies Brandon Sanderson's plot theory (Promise-Progress-Payoff, story structures, plot archetypes) to generate outlines, diagnose existing stories, and run interactive coaching. Use when the user wants to plan, structure, or fix a story's plot: 'structure my story', 'the middle sags', 'my story stalls', 'plan my novel', 'help me write a fantasy', 'why doesn't my story hold attention'. Direct commands: /plot outline|diagnose|coach. Does not write story prose, does not distill videos (that is topic-distill), and does not create notes in the vault."
---

# plot-writing

Applies plot frameworks distilled from Brandon Sanderson's 2025 writing lectures (#2 through #4.5, distilled in the vault at `/home/renan/code/obsidian-backup/3. Resources/raw-topics/`). References live in `references/`; each mode loads only the files it needs.

## Modes

| Mode | Command | Input | References |
|---|---|---|---|
| outline | `/plot outline "<premise>"` | premise (or loose idea) | core-theory + structures + archetypes |
| diagnose | `/plot diagnose` | outline, synopsis, or draft pasted in chat | diagnostics + core-theory |
| coach | `/plot coach` | nothing; interactive | core-theory; the others as answers require |

Without an explicit mode, ask which one. Existing story under discussion → start with diagnose; new premise → outline.

## Outline mode

1. Premise. If the essentials are missing, ask before proposing: what does the protagonist want, what does he need, why can't he have it (character promise).
2. Choose the primary archetype (heist, master apprentice, mystery, romance, information plot) and how it shifts mid-story (e.g. heist → revolution, relationship → betrayal).
3. Define the Big P plot in 1-2 sentences + the dramatic question, posed by the end of act one.
4. Propose: opening promises (tone? cold open? character?), map points (3-5 milestones), midpoint as reframing, one try/fail per milestone, planned payoff, progress type with signposts.
5. Calibrate scope: word-count target vs scope (table in archetypes.md).
6. Present in the format below, in short sections. End with 2-3 decisions only the author can make.

```
# Outline: [title/premise]
**Archetype:** [primary] → [how it shifts, if it does] (Lecture #N)
**Big P:** [1-2 sentences]
**Dramatic question:** [question] (Lecture #N)
**Opening promise:** [tone? cold open? character?]
**Progress:** [type] — signposts: [how the reader perceives it]
**Map points:** 1. [milestone] 2. [milestone] 3. [midpoint-reframing] 4. [all is lost] 5. [climax/payoff]
**Payoff:** [surprising yet inevitable — how]
**Risks/decisions:** 1. [...] 2. [...] 3. [...]
```

**Example (fragment):**
Input: "história de um aprendiz de ferreiro que acha uma lâmina viva"
Output: `_Archetype:_ master apprentice → information plot in act two (the blade has memory). _Big P:_ the blade chose the apprentice over an old debt no one knows — not even him. _Dramatic question:_ he forges his own fate or accepts the blade's?`

## Diagnose mode

1. Read the text. Before judging, list: the promises you identified (explicit or implicit), the progress delivered per sequence/chapter, and the promised payoff.
2. Run the checklist in diagnostics.md in order. Classify each finding: blocker / risk / suggestion.
3. For each finding: evidence in the text + violated framework (with lecture number) + correction. Default rule: if promise/progress misaligns, the usual fix is making new promises; changing the progress rarely works.
4. Do not invent problems. A non-canonical practice that works: record it as a deliberate author choice.

## Coach mode

One question per turn, in the priority order below. The order is a starting point; if an answer opens a more urgent gap (e.g. promise/progress misalignment), follow the gap and note why the list was postponed.

1. What is the dramatic question?
2. What is the Big P plot, in one or two sentences?
3. What type of plot? (archetype)
4. What does the character want / need / why can't he have it?
5. What progress does the reader feel, chapter by chapter?
6. Where are the try/fail cycles?
7. When and how does the payoff land?

Use each answer for the next step. User stuck: offer 2-3 concrete options from the corresponding framework. Idea generator when stuck (Lecture #1 — ideas are cheap): ask for the user's two worst ideas, or mix the plot of a film he loves with a different genre (the Codex Alera exercise); the idea is never the value — the user's ability to execute it is. At the end, summarize as a mini-outline and offer to move to diagnose.

## Rules

- Output to chat only. Nothing saved to the vault, no files created; the zettelkasten stays manual. Reply in whatever language the user is using. Cite frameworks by name and lecture ("Promise-Progress-Payoff, Lecture #2").
- Do not write story prose (scenes, dialogue). This skill proposes structure and diagnosis; drafting belongs to the user.
- Frameworks are diagnosis and gradual-outline tools. Do not treat them as a draft checklist: if three layers conflict with the user's story, the story wins; record the conflict openly. Writing advice is individual ("you will receive bad advice, including from me") and this set is one instrument among several — the source author's success is not evidence (survivorship bias, Lecture #1).
- If the user wants to review the source material, point to the raw-topics file listed at the top of each reference.

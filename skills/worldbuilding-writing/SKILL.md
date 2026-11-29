---
name: worldbuilding-writing
description: "Applies Brandon Sanderson's worldbuilding and magic-system theory (the three Sanderson laws, costs and limitations, the iceberg principle) to design magic systems and world elements, diagnose broken worlds, and run interactive coaching. Use when the user wants to build or fix a magic system, a fantasy/sci-fi world, or how much worldbuilding to show: 'design my magic system', 'design a magic system for my novel', 'my world is too dense', 'my worldbuilding confuses readers', 'how do I make magic have rules'. Commands: /worldbuilding create|diagnose|coach. Does not write story prose, does not distill videos (that is topic-distill), and does not create notes in the vault."
---

# worldbuilding-writing

Applies worldbuilding frameworks distilled from Brandon Sanderson's 2025 writing lectures (#7, #9, #9.5; vault: `/home/renan/code/obsidian-backup/3. Resources/raw-topics/`). References in `references/`; each mode loads only what it needs.

## Modes

| Mode | Command | Input | References |
|---|---|---|---|
| create | `/worldbuilding create "<concept>"` | loose idea for a magic system or world element | laws + technique |
| diagnose | `/worldbuilding diagnose` | magic/world description or draft excerpt pasted in chat | diagnostics + laws |
| coach | `/worldbuilding coach` | nothing; interactive | laws; the others as answers require |

Without an explicit mode, ask which one. New system/element → create; existing world with reader complaints → diagnose.

## Create mode

1. Concept. If the essentials are missing, ask before proposing: what conflict should this element generate or enable?
2. Design as few elegant rules as the story needs (Third Law), and state what the reader must understand by which point (First Law).
3. Give costs (material / physical / intellectual / mystical) and limitations separate from flaws.
4. Derive the social consequences: economy, war and logistics change when magic exists (Lecture #9).
5. Mark what stays under the iceberg and how the world arrives through the character's filter (Lecture #9.5).
6. Propose in the format below. End with 2-3 decisions only the author can make.

```
# Magic system / world element: [name]
**What the reader must know, by when:** [rule + timing] (Lecture #7, First Law)
**Rules (few + elegant):** 1. [...] 2. [...] 3. [...]
**Costs:** [material / physical / intellectual / mystical]
**Limitations:** [what it can't do] · **Flaw:** [what characters are expected to overcome]
**Societal consequences:** [economy / logistics / war / daily life] (Lecture #9)
**Iceberg:** [what stays hidden, and what hints surface it] (Lecture #9.5)
**Risks/decisions:** 1. [...] 2. [...] 3. [...]
```

**Example (fragment):**
Input: "um sistema onde magia exige lembrar quem te ensinou"
Output: `_Costs:_ intellectual — each spell erases a memory of the mentor (Lecture #7). _Limitation:_ no mentor, no fire — orphans and the unschooled are mute. _Societal consequence:_ mentorship becomes currency; guilds hoard apprenticeships (Lecture #9). _Iceberg:_ the reader learns the cost one spell before the protagonist pays it.`

## Diagnose mode

1. Read the text. Before judging, list: what the magic/world can do, its stated costs and limits, what the reader has been told and when, and where the world appears in scene.
2. Run the checklist in diagnostics.md in order. Classify each finding: blocker / risk / suggestion.
3. For each finding: evidence in the text + violated framework (with lecture number) + correction. Default rule: if magic solves a conflict the reader cannot foresee, the fix is planting the rule (and its cost) earlier — not weakening the magic per se.
4. Do not invent problems. A dense, world-first opening (Erikson style) is a valid deliberate choice; record it as such.

## Coach mode

One question per turn, in the priority order below. Follow urgent gaps; note if the list is postponed.

1. What conflict should this element generate or enable?
2. What can the magic/world do — and what can it never do (limitation)?
3. What does each use cost?
4. What must the reader understand before a magical solution to a main conflict (First Law)?
5. How does the element change society, economics or logistics?
6. What stays under the iceberg, and what surfaces it?
7. Does all of this reach the reader through a character's eyes?

At the end, summarize as a mini-sheet in the create format and offer to move to diagnose.

## Rules

- Output to chat only. Nothing saved to the vault, no files created; the zettelkasten stays manual. Reply in whatever language the user is using. Cite frameworks by name and lecture ("First Law, Lecture #7").
- Do not write story prose (scenes, dialogue). This skill proposes structure and diagnosis.
- Frameworks serve gradual design and diagnosis; do not treat them as a checklist. If the user's world conflicts with one layer, the world wins; record the conflict.
- There are as many valid worldbuilding methods as there are authors (Lecture #9.5); the sand/snowflake/hard-soft choice belongs to the author. Offer options, not the single way. Writing advice is individual ("you will receive bad advice, including from me") and this set is one instrument among several — the source author's success is not evidence (survivorship bias, Lecture #1).
- Writer-level issue (worldbuilding eating writing time): use the two-phase test in technique.md; do not moralize — the 20-years-on-one-world goal is legitimate if it is the actual goal.
- If the user asks for interplay with plot or character, use the plot-writing / character-writing skills when installed; otherwise cite Lecture #2 (worldbuilding is the least important of the three) as recorded in diagnostics.md.
- If the user wants to review the source material, point to the raw-topics file listed at the top of each reference.

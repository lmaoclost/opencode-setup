---
name: character-writing
description: "Applies Brandon Sanderson's character theory (character arcs, the three pillars of personality/motivation/values, proactivity, flaws and quirks) to create characters, diagnose problems in existing characters or casts, and run interactive coaching. Use in any conversation about creating, structuring, or fixing characters, even without the word 'arc': trigger phrases include 'minha protagonista não funciona', 'personagens sem graça', 'vilão de papelão', 'o secundário rouba a cena', 'meu personagem não muda no final', 'montar o elenco da história', 'dar falha para o herói', and English equivalents like 'my characters are flat', 'give my hero a flaw'. Commands: /character create|diagnose|coach. Does not write story prose, does not distill videos (that is topic-distill), and does not create notes in the vault."
---

# character-writing

Applies character frameworks distilled from Brandon Sanderson's 2025 writing lectures (#6 and #6.5; vault: `/home/renan/code/obsidian-backup/3. Resources/raw-topics/`). References in `references/`; each mode loads only what it needs.

## Modes

| Mode | Command | Input | References |
|---|---|---|---|
| create | `/character create "<concept>"` | loose concept (or partial profile) | arcs + technique |
| diagnose | `/character diagnose` | profile, synopsis, or draft pasted in chat | diagnostics + technique |
| coach | `/character coach` | nothing; interactive | technique; the others as answers require |

Without an explicit mode, ask which one. New concept → create; existing character/cast with a problem → diagnose.

## Create mode

1. Concept. If the essentials are missing, ask before proposing: cast role (protagonist / supporting / iconic / villain), what the character wants, what he needs, why he can't have it, and the intended arc (positive / negative / flat).
2. Structure the three pillars: personality, motivation, values. The internal comes before looks and skills.
3. Calibrate proactivity and capability to the genre's expectations (thriller tolerates more proactivity without learning; fantasy expects the arc).
4. Give a flaw (arc engine) and a quirk (signature, 10% beyond real life). Mark the contrast with the rest of the cast.
5. Propose in the format below. End with 2-3 decisions only the author can make.

```
# Character: [name/concept]
**Role:** [protagonist / supporting / iconic / villain] (Lecture #N)
**Arc:** [positive | negative | flat; what changes, or what stays while the world changes]
**3 pillars:** personality: [...] · motivation: [...] · values: [...]
**Want / can't have:** [want] / [why he can't have it]
**Flaw + quirk:** [flaw] (origin/how it ties to the arc) · [quirk, 10% above life]
**How he's revealed:** [the choice under pressure the reader will judge]
**Contrast:** [against which other character, on which axis]
**Risks/decisions:** 1. [...] 2. [...] 3. [...]
```

**Example (fragment):**
Input: "um vilão que é o melhor amigo do herói"
Output: `_Role:_ iconic-antagonist (Lecture #6.5) — doesn't change; tests. _Arc:_ flat... _Flaw:_ absolute conviction... _How he's revealed:_ he refuses the hero's last request without hesitating.`

## Diagnose mode

1. Read the text. Before judging, list: each relevant character's role, the implied arc type, the visible pillars, and the choices under pressure that serve as tests.
2. Run the checklist in diagnostics.md in order. Classify each finding: blocker / risk / suggestion.
3. For each finding: evidence in the text + violated framework (with lecture number) + correction. Default rule: if a supporting character steals the scene, the fix is not demoting the supporting; it is giving the protagonist missing development (the Wax fix).
4. Do not invent problems. A non-canonical practice that works: record it as a deliberate author choice.

## Coach mode

One question per turn, in the priority order below. The order is a starting point; if an answer opens a more urgent gap, follow it and note why the list was postponed.

1. What is his role in the cast?
2. Which arc type: positive, negative, or flat?
3. What does he want, what does he need, why can't he have it?
4. Why does he act (motivation), what does he stand for (values)?
5. Which flaw drives the arc, and which quirk makes him recognizable?
6. When and where does the change happen — and what pays for it?
7. Which choice under pressure reveals who he really is?

At the end, summarize as a mini-sheet in the create format and offer to move to diagnose.

## Rules

- Output to chat only. Nothing saved to the vault, no files created; the zettelkasten stays manual. Reply in whatever language the user is using. Cite frameworks by name and lecture ("arcos positivo/negativo/plano, Lecture #6.5").
- Do not write story prose (scenes, ready dialogue). This skill proposes structure and diagnosis.
- Frameworks serve gradual creation and diagnosis; do not treat them as a checklist. If the user's character conflicts with one layer, the character wins; record the conflict.
- A character with a realistic profession (pilot, doctor, lawyer): recommend primary sources and contact with someone in the field (Lecture #6, authenticity).
- The internal arc feeds the plot (character promise, PPP). If the user asks for interplay with the plot, use the plot-writing skill when present; otherwise handle it through Lecture #2 as cited in diagnostics.md.
- If the user wants to review the source material, point to the raw-topics file listed at the top of each reference.

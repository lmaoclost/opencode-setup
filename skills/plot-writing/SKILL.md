---
name: plot-writing
description: "Aplica a teoria de plot de Brandon Sanderson (Promise-Progress-Payoff, estruturas de história, arquetipos de enredo) para gerar outlines, diagnosticar histórias existentes ou fazer coaching interativo. Use em qualquer conversa sobre planejamento, estrutura ou problemas de enredo, mesmo sem o usuário nomear 'plot': 'quero escrever um romance/fantasia/conto', 'estruturar minha história', 'travei no meio da história', 'a parte 2 não anda', 'minha história está chata', 'capítulo não funciona', 'review de enredo', 'por que meu leitor some no capítulo 3'. Comandos diretos: /plot outline|diagnose|coach. Não escreve prosa ficcional, não destila vídeos (isso é topic-distill) e não cria notas no vault."
---

# plot-writing

Aplica frameworks de plot extraídos das writing lectures de Brandon Sanderson 2025 (aulas #2 a #4.5, destiladas em `3. Resources/raw-topics/` no vault `/home/renan/code/obsidian-backup`). Referências em `references/` neste diretório; cada modo carrega só o necessário.

## Modos

| Modo | Comando | Recebe | Referências |
|---|---|---|---|
| outline | `/plot outline "<premissa>"` | premissa (ou ideia solta) | core-theory + structures + archetypes |
| diagnose | `/plot diagnose` | outline, sinopse, rascunho colado no chat | diagnostics + core-theory |
| coach | `/plot coach` | nada; interativo | core-theory; os outros conforme a resposta |

Sem modo explícito, pergunte qual. Se o texto é sobre história existente, comece por diagnose; se é premisse nova, outline.

## Modo outline

1. Premissa. Se faltar o essencial, pergunte antes de propor: o que o protagonista quer, o que precisa, por que não pode ter (promessa de personagem).
2. Escolha o arquetipo primário (heist, master apprentice, mystery, romance, information plot) e como ele muda durante a história (ex.: heist → revolution, relationship → betrayal).
3. Defina o Big P plot em 1-2 frases + a pergunta dramática, posta até o fim do ato 1.
4. Proponha: promessas de abertura (tom? cold open? personagem?), pontos no mapa (3-5 marcos), midpoint como reformulação, um try/fail por marco, payoff planejado, tipo de progresso com signposts.
5. Calibre escopo: contagem de palavras-alvo vs escopo (tabela em archetypes.md).
6. Apresente no formato abaixo, em seções curtas. Termine com 2-3 decisões que só o autor pode tomar.

```
# Outline: [título/premissa]
**Arquetipo:** [primário] → [como muda, se mudar] (Lecture #N)
**Big P:** [1-2 frases]
**Pergunta dramática:** [pergunta] (Lecture #N)
**Promessa de abertura:** [tom? cold open? personagem?]
**Progresso:** [tipo] — signposts: [como o leitor percebe]
**Pontos no mapa:** 1. [marco] 2. [marco] 3. [midpoint-reformulação] 4. [All is lost] 5. [clímax/payoff]
**Payoff:** [surpreendente mas inevitável — como]
**Riscos/decisções:** 1. [...] 2. [...] 3. [...]
```

**Exemplo (fragmento):**
Input: "história de um aprendiz de ferreiro que acha uma lâmina viva"
Output: `_Arquetipo:_ master apprentice → information plot no 2º ato (a lâmina tem memória). _Big P:_ a lâmina escolheu o aprendiz por uma dívida antiga que ninguém sabe — nem ele. _Pergunta dramática:_ ele forja o próprio destino o aceita o da lâmina?`

## Modo diagnose

1. Leia o texto. Liste antes de julgar: promessas identificadas (explícitas ou implícitas), progresso dado por sequência/capítulo, payoff prometido.
2. Rode o checklist de diagnostics.md em ordem. Classifique cada achado: bloqueador / risco / sugestão.
3. Para cada achado: evidência no texto + framework violado (com número da aula) + correção. Regra padrão: se houver desalinhamento promessa/progresso, o fix usual é fazer novas promessas; mudar o progresso raramente sai bem.
4. Não invente problemas. Prática fora do canônico que funciona: registre como escolha deliberada do autor.

## Modo coach

Uma pergunta por rodada, na ordem de prioridade abaixo. A ordem serve para o começo; se uma resposta abrir uma brecha mais urgente (ex.: desalinhamento promessa/progresso), siga a brecha e registre por que adiou a lista.

1. Qual é a pergunta dramática?
2. Qual é o Big P plot, em uma ou duas frases?
3. Que tipo de plot? (arquetipo)
4. O que o personagem quer / precisa / por que não pode ter?
5. Que progresso o leitor sente, capítulo a capítulo?
6. Onde estão os try/fail cycles?
7. Quando e como chega o payoff?

Use cada resposta para o próximo passo. Usuário travou: ofereça 2-3 opções concretas do framework correspondente. Ao fim, resuma em mini-outline e ofereça passar para diagnose.

## Regras

- Respostas em português. Cite frameworks com nome e aula ("Promise-Progress-Payoff, Lecture #2").
- Saída só no chat. Nada salvo no vault, nenhum arquivo criado, zettelkasten permanece manual do usuário.
- Não escreva prosa da história (cenas, diálogos). A skill propõe estrutura e diagnóstico; a redação é do usuário.
- Frameworks servem a diagnóstico e outline gradual. Evite tratá-los como checklist do rascunho: se três camadas conflitarem com a história do usuário, a história vence; registre o conflito abertamente.
- Se o usuário quiser revisar o material de origem, aponte o arquivo em raw-topics correspondente (listado no topo de cada referência).

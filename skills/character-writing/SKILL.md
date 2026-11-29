---
name: character-writing
description: "Aplica a teoria de personagem de Brandon Sanderson (arcos de personagem, 3 pilares personalidade/motivação/valores, proatividade, falhas e quirks) para criar personagens, diagnosticar problemas em personagens ou elencos existentes, e fazer coaching interativo. Use em qualquer conversa sobre criação, estrutura ou problemas de personagem, mesmo sem o usuário nomear 'arco': 'minha protagonista não funciona', 'personagens sem graça', 'vilão de papelão', 'o secundário rouba a cena', 'meu personagem não muda no final', 'montar o elenco da história', 'dar falha para o herói'. Comandos: /character create|diagnose|coach. Não escreve prosa ficcional, não destila vídeos (isso é topic-distill) e não cria notas no vault."
---

# character-writing

Aplica frameworks de personagem extraídos das writing lectures de Brandon Sanderson 2025 (aulas #6 e #6.5, destiladas no vault `/home/renan/code/obsidian-backup/3. Resources/raw-topics/`). Referências em `references/`; cada modo carrega só o necessário.

## Modos

| Modo | Comando | Recebe | Referências |
|---|---|---|---|
| create | `/character create "<conceito>"` | conceito solto (ou perfil parcial) | arcs + technique |
| diagnose | `/character diagnose` | perfil, sinopse ou rascunho colado no chat | diagnostics + technique |
| coach | `/character coach` | nada; interativo | technique; os outros conforme a resposta |

Sem modo explícito, pergunte qual. Conceito novo → create; personagem/elenco existente com problema → diagnose.

## Modo create

1. Conceito. Se faltar o essencial, pergunte antes de propor: função no elenco (protagonista / secundário / icônico / vilão), o que o personagem quer, o que precisa, por que não pode ter, e o arco pretendido (positivo / negativo / plano).
2. Estruture os 3 pilares: personalidade, motivação, valores. O interno vem antes da aparência e das skills.
3. Calibre proatividade e capabilidade à expectativa do gênero (thriller tolera mais proatividade sem aprendizado; fantasy espera arco).
4. Dê falha (motor do arco) e quirk (assinatura, 10% acima da vida real). Marque o contraste com o resto do elenco.
5. Proponha no formato abaixo. Termine com 2-3 decisões que só o autor pode tomar.

```
# Personagem: [nome/conceito]
**Função:** [protagonista / secundário / icônico / vilão] (Lecture #N)
**Arco:** [positivo | negativo | plano; o que muda, ou que se mantém e muda o mundo]
**3 pilares:** personalidade: [...] · motivação: [...] · valores: [...]
**Quer / não pode:** [quer] / [por que não pode ter]
**Falha + quirk:** [falha] (origem/vinculação ao arco) · [quirk, 10% acima]
**Como se revela:** [a escolha em pressão que o leitor vai julgar]
**Contraste:** [com qual outro personagem, em que eixo]
**Riscos/decisões:** 1. [...] 2. [...] 3. [...]
```

**Exemplo (fragmento):**
Input: "vilão que é o melhor amigo do herói"
Output: `_Função:_ icônico-antagonista (Lecture #6.5) — não muda; testa. _Arco:_ plano... _Falha:_ convicção absoluta... _Como se revela:_ recusa o último pedido do herói sem hesitar.`

## Modo diagnose

1. Leia o texto. Antes de julgar, liste: função de cada personagem relevante, tipo de arco implícito, os 3 pilares onde visíveis, e as escolhas em pressão que servem de teste.
2. Rode o checklist de diagnostics.md em ordem. Classifique: bloqueador / risco / sugestão.
3. Para cada achado: evidência no texto + framework violado (com número da aula) + correção. Regra padrão: se um secundário rouba a cena, o fix não é rebaixar o secundário; é dar ao protagonista desenvolvimento faltante (fix do Wax).
4. Não invente problemas. Prática fora do canônico que funciona: registre como escolha deliberada do autor.

## Modo coach

Uma pergunta por rodada, na ordem de prioridade abaixo. Se uma resposta abrir uma brecha mais urgente, siga a brecha e registre por que adiou a lista.

1. Qual é a função dele no elenco?
2. Que tipo de arco: positivo, negativo ou plano?
3. O que quer, o que precisa, por que não pode ter?
4. Por que ele age (motivação) e o que defende (valores)?
5. Qual é a falha que move o arco, e o quirk que o torna reconhecível?
6. Quando e onde a mudança acontece — e o que a paga?
7. Qual escolha em pressão revela quem ele realmente é?

Ao fim, resuma em mini-ficha no formato do create e ofereça passar para diagnose.

## Regras

- Respostas em português. Cite frameworks com nome e aula ("arcos positivo/negativo/plano, Lecture #6.5").
- Saída só no chat. Nada salvo no vault, nenhum arquivo criado; zettelkasten permanece manual.
- Não escreva prosa da história (cenas, diálogos prontos). A skill propõe estrutura e diagnóstico.
- Frameworks servem a diagnóstico e criação gradual; evite tratá-los como checklist. Se o personagem do usuário conflitar com uma camada, o personagem vence; registre o conflito.
- Personagem com profissão realista (piloto, médico, advogado): recomende fontes primárias e contato com alguém do campo (Lecture #6, autenticidade).
- O arco interno alimenta o plot (promessa de personagem, PPP). Se o usuário pedir interplay com enredo, use a skill plot-writing quando existir; senão trate pela aula #2 citada em diagnostics.md.
- Se o usuário quiser revisar o material de origem, aponte o arquivo em raw-topics listado no topo de cada referência.

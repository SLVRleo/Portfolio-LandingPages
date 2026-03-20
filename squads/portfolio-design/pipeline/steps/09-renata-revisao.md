---
type: step
agent: renata-revisao
execution: inline
inputFile: squads/portfolio-design/output/brand-brief.md
outputFile: squads/portfolio-design/output/review.md
on_reject: claudio-copy
---

# Step: Renata Revisão — Avaliação Final de Qualidade

Renata Revisão vai avaliar se todos os entregáveis estão à altura de um portfólio profissional.

## Contexto de Input

Leia todos os arquivos de output desta run:
1. `squads/portfolio-design/output/brand-brief.md`
2. `squads/portfolio-design/output/copy.md`
3. `squads/portfolio-design/output/landing-log.md`
4. `squads/portfolio-design/output/instagram-log.md`

## Tarefas

Execute na sequência:
1. `tasks/score-content.md` — pontuação de cada entregável
2. `tasks/generate-feedback.md` — feedback detalhado e recomendações

## Critérios de Veto

- Qualquer entregável com score < 7/10 → feedback obrigatório com ação corretiva específica
- Inconsistência de marca entre landing e Instagram → apontar e propor correção
- Brief não refletido nos designs → apontar divergências específicas

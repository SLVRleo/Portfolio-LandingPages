---
type: step
agent: claudio-copy
execution: inline
inputFile: squads/portfolio-design/output/brand-brief.md
outputFile: squads/portfolio-design/output/copy.md
---

# Step: Cláudio Copy — Criação dos Textos

Cláudio Copy vai escrever todos os textos da marca: landing page e Instagram.

## Contexto de Input

1. `squads/portfolio-design/output/brand-brief.md` — brief aprovado da marca
2. `squads/portfolio-design/pipeline/data/visual-references.md` — referências visuais

## Tarefas

Execute na sequência:
1. `tasks/copy-landing.md` — copy completa da landing page (hero, seções, CTA, footer)
2. `tasks/copy-instagram.md` — copy do post de Instagram (legenda + texto do post)

## Critérios de Veto

- Hero headline com mais de 8 palavras → encurtar
- CTA genérico ("Saiba Mais", "Clique Aqui") → especificar
- Tom inconsistente com o brief → reescrever
- Texto da landing sem hierarquia clara (H1 → H2 → body) → reestruturar

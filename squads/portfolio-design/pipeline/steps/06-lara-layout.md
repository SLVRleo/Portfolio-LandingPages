---
type: step
agent: lara-layout
execution: inline
inputFile: squads/portfolio-design/output/copy.md
outputFile: squads/portfolio-design/output/landing-log.md
---

# Step: Lara Layout — Landing Page no Paper MCP

Lara Layout vai criar a landing page como um artboard no Paper MCP.
A página ficará editável diretamente no Paper.

## Contexto de Input

1. `squads/portfolio-design/output/brand-brief.md` — brief da marca (paleta, tipografia, tom)
2. `squads/portfolio-design/output/copy.md` — todos os textos aprovados
3. `squads/portfolio-design/pipeline/data/visual-references.md` — território visual da marca

## Tarefas

Execute na sequência:
1. `tasks/create-landing.md` — criação do artboard e seções principais no Paper
2. `tasks/optimize-landing.md` — refinamento visual, tipografia e espaçamento

## Instruções especiais

- Use Paper MCP (mcp__paper__*) para criar e editar o artboard
- Artboard width: 1440px (desktop)
- Crie o artboard com o nome da marca como título
- Após criar, tire screenshot final e salve o log

## Critérios de Veto

- Paleta incompatível com o brief → corrigir cores
- Tipografia não respeita o brief (família/peso) → corrigir
- Hierarquia visual quebrada (headline menor que subheadline) → corrigir
- Espaçamento inconsistente entre seções → corrigir

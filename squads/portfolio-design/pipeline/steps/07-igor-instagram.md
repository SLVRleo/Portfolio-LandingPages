---
type: step
agent: igor-instagram
execution: inline
inputFile: squads/portfolio-design/output/copy.md
outputFile: squads/portfolio-design/output/instagram-log.md
---

# Step: Igor Instagram — Post no Paper MCP

Igor Instagram vai criar o post de Instagram como artboard 1080×1080 no Paper MCP.
O post ficará editável diretamente no Paper.

## Contexto de Input

1. `squads/portfolio-design/output/brand-brief.md` — brief da marca
2. `squads/portfolio-design/output/copy.md` — copy do post aprovada

## Tarefas

Execute:
1. `tasks/create-post.md` — criação do artboard 1080×1080 no Paper

## Instruções especiais

- Use Paper MCP (mcp__paper__*) para criar o artboard
- Artboard: 1080×1080px, nome "{marca} — Post Instagram"
- O post deve ser visualmente coerente com a landing page criada por Lara
- Após criar, tire screenshot e salve o log

## Critérios de Veto

- Post sem identidade visual reconhecível da marca → refazer
- Texto ilegível ou muito pequeno → corrigir
- Layout desequilibrado (peso visual concentrado em só um lado) → corrigir
- Inconsistência de paleta com a landing page → corrigir

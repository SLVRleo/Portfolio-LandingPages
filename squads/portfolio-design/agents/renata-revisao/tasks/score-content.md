---
name: score-content
order: 1
input: brand-brief.md + copy.md + landing-log.md + instagram-log.md
output: scores document (passed to next task)
---

## Process

1. Leia todos os arquivos de output desta run
2. Para cada entregável, avalie e atribua score 0–10:
   - **Brief de Marca**: clareza, especificidade, coerência interna, completude
   - **Copy da Landing**: headline, CTAs, hierarquia, tom, ausência de clichês
   - **Landing Page (Paper)**: hierarquia visual, tipografia, cor, espaçamento, coerência com brief
   - **Post de Instagram (Paper)**: composição, legibilidade, coerência com landing
3. Identifique inconsistências cross-entregável:
   - Brief prometeu X, copy entregou Y?
   - Copy mencionou paleta X, design usou Y?
   - Post visualmente inconsistente com landing?
4. Compile scores e inconsistências

## Output Format

```markdown
# Scores — [Nome da Marca]

## Brief de Marca
**Score:** [X]/10
**Ponto forte:** [1 frase]
**Ponto fraco:** [1 frase]

## Copy da Landing
**Score:** [X]/10
**Ponto forte:** [1 frase]
**Ponto fraco:** [1 frase]

## Landing Page (Paper MCP)
**Score:** [X]/10
**Ponto forte:** [1 frase]
**Ponto fraco:** [1 frase]

## Post de Instagram (Paper MCP)
**Score:** [X]/10
**Ponto forte:** [1 frase]
**Ponto fraco:** [1 frase]

## Score Médio: [X]/10

## Inconsistências Identificadas
- [inconsistência 1: qual entregável ↔ qual entregável, o que diverge]
- [inconsistência 2: ...]
*(ou: "Nenhuma inconsistência significativa identificada.")*
```

## Quality Criteria

- 4 entregáveis avaliados com scores numéricos: ✓/✗
- Cada score com ponto forte e ponto fraco: ✓/✗
- Inconsistências cross-entregável verificadas: ✓/✗

## Veto Conditions

- Score atribuído sem justificativa → adicionar justificativa
- Entregável não avaliado → avaliar todos os 4

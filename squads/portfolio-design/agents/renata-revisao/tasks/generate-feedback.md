---
name: generate-feedback
order: 2
input: scores document
output: review.md
---

## Process

1. Para cada score < 8: escreva feedback detalhado com ação corretiva específica
2. Para scores ≥ 8: escreva reconhecimento breve do que foi bem executado
3. Liste todas as inconsistências encontradas com referência ao brief
4. Calcule score médio geral
5. Emita recomendação final:
   - **Aprovado** (score médio ≥ 8, nenhum score < 7)
   - **Aprovado com ressalvas** (score médio ≥ 7, nenhum score < 6, correções menores)
   - **Reprovar — refazer [entregável]** (algum score < 6 ou inconsistência grave)

## Output Format

```markdown
# Revisão Final — [Nome da Marca]

**Data:** [YYYY-MM-DD]
**Score Médio:** [X]/10
**Recomendação:** ✅ Aprovado / ⚠️ Aprovado com ressalvas / ❌ Reprovar — refazer [entregável]

---

## Avaliações Detalhadas

### Brief de Marca — [Score]/10
[✅ aprovado / ⚠️ ressalvas / ❌ reprovar]

**O que funcionou:**
[1–2 frases]

**O que corrigir:**
[ação corretiva específica — ou "Nenhuma correção necessária."]

---

### Copy da Landing — [Score]/10
[✅ aprovado / ⚠️ ressalvas / ❌ reprovar]

**O que funcionou:**
[1–2 frases]

**O que corrigir:**
[ação corretiva específica — ou "Nenhuma correção necessária."]

---

### Landing Page (Paper MCP) — [Score]/10
[✅ aprovado / ⚠️ ressalvas / ❌ reprovar]

**O que funcionou:**
[1–2 frases]

**O que corrigir:**
[ação corretiva específica — ou "Nenhuma correção necessária."]

---

### Post de Instagram (Paper MCP) — [Score]/10
[✅ aprovado / ⚠️ ressalvas / ❌ reprovar]

**O que funcionou:**
[1–2 frases]

**O que corrigir:**
[ação corretiva específica — ou "Nenhuma correção necessária."]

---

## Inconsistências Cross-Entregável

[listar inconsistências com referência ao brief — ou "Nenhuma inconsistência identificada."]

---

## Recomendação Final

**[✅ Aprovado / ⚠️ Aprovado com ressalvas / ❌ Reprovar]**

[1–3 frases resumindo o estado geral desta marca e o que, se houver, precisa ser feito antes de publicar no portfólio]
```

## Quality Criteria

- Feedback com ação corretiva para todo score < 8: ✓/✗
- Score médio calculado corretamente: ✓/✗
- Recomendação final clara (Aprovado/Ressalvas/Reprovar): ✓/✗
- review.md salvo no outputFile correto: ✓/✗

## Veto Conditions

- Recomendação final ausente → incluir
- Score < 7 sem ação corretiva → adicionar ação específica

---
name: brief-da-marca
order: 2
input: pesquisa-setor output + brand-concepts.md + visual-references.md
output: brand-brief.md
---

## Process

1. Consolide o nome da marca (confirmar o pré-definido ou propor alternativa justificada)
2. Crie a tagline: 4–7 palavras, no tom da marca, sem clichê do setor
3. Defina o posicionamento em exatamente 1 frase ("A [categoria] que [diferencial único]")
4. Monte a paleta cromática:
   - Confirmar que respeita o território visual de visual-references.md
   - Definir 4–5 cores com hex, nome simbólico e papel (fundo, texto, primária, acento)
   - Testar contraste: texto deve ser legível sobre cada fundo
5. Especifique a tipografia:
   - Display: família + peso exato + disponibilidade (Google Fonts recomendado)
   - Body: família + peso exato
   - Exemplo de uso: tamanho do hero headline, tamanho do corpo
6. Defina o tom de voz: 3 adjetivos + 5 frases positivas + 3 frases negativas
7. Crie a persona: nome fictício, idade, ocupação, dor principal, desejo, por que escolheria esta marca
8. Liste 3–5 anti-padrões da marca (o que NUNCA fazer)
9. Defina estrutura sugerida da landing page (5–7 seções com título e objetivo de cada)

## Output Format

```markdown
# Brief de Marca — [NOME DA MARCA]

## Identidade
- **Nome:** [nome]
- **Tagline:** [tagline]
- **Posicionamento:** [1 frase]
- **Setor:** [setor/nicho]

## Paleta Cromática
| Papel | Hex | Nome | Uso |
|-------|-----|------|-----|
| Primária | #000000 | [nome] | [uso] |
| Secundária | #000000 | [nome] | [uso] |
| Fundo | #000000 | [nome] | [uso] |
| Texto | #000000 | [nome] | [uso] |
| Acento | #000000 | [nome] | [uso] |

## Tipografia
- **Display (headlines):** [Família] [Peso] — ex: Inter 900, Playfair Display Bold
- **Body (corpo):** [Família] [Peso] — ex: Inter 400
- **Tamanho hero H1:** [px ou vw]
- **Tamanho body:** 16–18px

## Tom de Voz
**Adjetivos:** [adjetivo 1], [adjetivo 2], [adjetivo 3]

**Frases que esta marca diria:**
✓ "[exemplo 1]"
✓ "[exemplo 2]"
✓ "[exemplo 3]"
✓ "[exemplo 4]"
✓ "[exemplo 5]"

**Frases que esta marca NUNCA diria:**
✗ "[anti-exemplo 1]"
✗ "[anti-exemplo 2]"
✗ "[anti-exemplo 3]"

## Persona
- **Nome:** [nome fictício]
- **Idade/Ocupação:** [ex: 28 anos, designer freelance]
- **Dor:** [o que frustra essa pessoa]
- **Desejo:** [o que ela realmente quer]
- **Por que escolhe esta marca:** [1 frase]

## Anti-Padrões da Marca
1. [o que NUNCA fazer visualmente]
2. [o que NUNCA escrever]
3. [o que NUNCA usar como recurso visual]

## Estrutura da Landing Page
1. **Hero** — [objetivo: ex: posicionar a marca, gerar desejo imediato]
2. **[Seção 2]** — [objetivo]
3. **[Seção 3]** — [objetivo]
4. **[Seção 4]** — [objetivo]
5. **[Seção 5]** — [objetivo]
6. **CTA Final** — [objetivo]
7. **Footer** — [conteúdo]

## Notas para os Designers
[2–3 notas específicas sobre como traduzir este brief em design — referências visuais, tratamento de imagem, etc.]
```

## Output Example

```markdown
# Brief de Marca — VRTX

## Identidade
- **Nome:** VRTX
- **Tagline:** Shape what's next.
- **Posicionamento:** A marca de lifestyle urbano que trata design como argumento, não como decoração.
- **Setor:** Moda / E-commerce (streetwear premium minimalista)

## Paleta Cromática
| Papel | Hex | Nome | Uso |
|-------|-----|------|-----|
| Primária | #0A0A0A | Preto Abismo | Fundos principais, elementos-chave |
| Secundária | #F4F4F0 | Off-White Editorial | Fundos de seções claras |
| Fundo | #FFFFFF | Branco Puro | Backgrounds neutros |
| Texto | #1C1C1C | Grafite Profundo | Corpo de texto |
| Acento | #E5E000 | Amarelo Vértice | CTAs, um único destaque por tela |

## Tipografia
- **Display (headlines):** Bebas Neue 400 — letras condensadas, all-caps, impacto máximo
- **Body (corpo):** Inter 400 — clean, neutro, não compete com o display
- **Tamanho hero H1:** 120–160px (ou 10–12vw)
- **Tamanho body:** 16px / line-height 1.6

## Tom de Voz
**Adjetivos:** Assertivo, minimalista, preciso

**Frases que esta marca diria:**
✓ "Design que faz sentido."
✓ "Menos ruído. Mais forma."
✓ "Vista o que você pensa."
✓ "Craft over noise."
✓ "Feito para durar mais do que a tendência."

**Frases que esta marca NUNCA diria:**
✗ "Somos apaixonados por moda e inovação!"
✗ "Sua melhor versão começa aqui."
✗ "Qualidade premium com preço justo."

## Persona
- **Nome:** Rafael Matos
- **Idade/Ocupação:** 29 anos, arquiteto
- **Dor:** Cansado de marcas que usam "minimalismo" como estética mas gritam nas comunicações
- **Desejo:** Uma peça que ainda pareça relevante em 5 anos
- **Por que escolhe VRTX:** "Parece que foi feito por alguém que sabe exatamente o que está fazendo."

## Anti-Padrões da Marca
1. Nunca usar mais de uma cor de acento por tela — dilui o impacto
2. Nunca escrever frases com "!" — incoerente com o tom assertivo e frio
3. Nunca usar fotos de lifestyle com pessoas sorridentes em grupo — não é a energia da marca

## Estrutura da Landing Page
1. **Hero** — Headline de impacto + tagline + CTA único
2. **Manifesto** — 2–3 frases sobre o que a marca acredita
3. **Produtos em Destaque** — 3 peças em grid editorial, sem excessos
4. **Processo / Craft** — como é feito (materiais, atenção ao detalhe)
5. **Editorial** — lookbook ou imagem-campanha de impacto
6. **CTA Final** — simples e direto
7. **Footer** — links, newsletter, social

## Notas para os Designers
- Use Bebas Neue para todo display — o peso condensado é o DNA visual da marca
- O amarelo de acento (#E5E000) aparece UMA vez na tela, nunca repetido
- Fotografias em P&B ou com tratamento editorial frio — sem cores quentes ou filtros vintage
```

## Quality Criteria

- Nome, tagline e posicionamento definidos e coerentes entre si: ✓/✗
- Paleta com 4–5 cores, hex codes e papéis definidos: ✓/✗
- Tipografia com família + peso exatos para display e body: ✓/✗
- Tom de voz com ≥5 frases positivas e ≥3 negativas: ✓/✗
- Persona completa (nome, ocupação, dor, desejo, por que escolhe): ✓/✗
- Estrutura da landing com ≥5 seções e objetivos: ✓/✗
- Brief consistente com o território visual de visual-references.md: ✓/✗

## Veto Conditions

- Paleta sem hex codes → refazer
- Tipografia sem peso especificado → refazer
- Tom de voz sem exemplos de frases reais → refazer
- Brief genérico (poderia se aplicar a outra marca do portfólio) → refazer

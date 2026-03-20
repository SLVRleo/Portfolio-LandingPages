---
name: copy-landing
order: 1
input: brand-brief.md
output: landing copy (passed to next task)
---

## Process

1. Leia o brief completo: nome, tagline, posicionamento, tom, estrutura de seções sugerida
2. Escreva o hero:
   - H1: máx. 6 palavras, no tom exato da marca
   - Subheadline: máx. 15 palavras, complementa o H1
   - CTA principal: máx. 4 palavras, diz o que acontece ao clicar
3. Para cada seção da estrutura sugerida no brief:
   - Título (H2): máx. 5 palavras
   - Body: 2–4 linhas, uma mensagem principal
   - CTA opcional (quando a seção pede ação)
4. Escreva o footer:
   - Tagline ou frase curta de fechamento
   - CTA de newsletter (1 linha)
5. Revise: teste cada headline sozinha — funciona sem contexto?

## Output Format

```markdown
# Copy — Landing Page — [Nome da Marca]

## Hero
**H1:** [headline]
**Subheadline:** [subheadline]
**CTA:** [texto do botão] →

---

## [Nome da Seção 2]
**H2:** [título]
**Body:**
[linha 1]
[linha 2]
[linha 3 — opcional]
**CTA:** [texto — se aplicável]

---

## [Nome da Seção N]
...

---

## Footer
**Frase de fechamento:** [frase ou tagline]
**Newsletter CTA:** [ex: "Novidades direto no seu e-mail. Sem spam."] → [texto do botão]

---

*Nota do copywriter: [1–2 linhas sobre decisões de tom relevantes, se necessário]*
```

## Output Example

```markdown
# Copy — Landing Page — VRTX

## Hero
**H1:** Shape what's next.
**Subheadline:** Design urbano feito para durar além da temporada.
**CTA:** Ver a coleção →

---

## Manifesto
**H2:** Menos ruído. Mais forma.
**Body:**
VRTX não faz moda. Faz escolhas.
Cada peça é uma decisão sobre o que fica — e o que vai embora.
Design que você não precisa explicar.

---

## Produtos em Destaque
**H2:** O essencial, bem executado.
**Body:**
Três peças. Cada uma projetada para durar.
Materiais que envelhecem bem. Cortes que não pedem desculpas.
**CTA:** Explorar todos →

---

## Processo
**H2:** Craft, não produção em massa.
**Body:**
Cada peça VRTX passa por revisão manual antes de sair.
Não porque é marketing — porque é o que faz sentido.

---

## Editorial
**H2:** VRTX SS26.
*(sem body — imagem fala sozinha)*

---

## CTA Final
**H2:** Pronto pra começar?
**CTA:** Entrar na lista →

---

## Footer
**Frase de fechamento:** Shape what's next.
**Newsletter CTA:** Novidades primeiro, só pra quem importa. → Entrar

---

*Nota: O manifesto usa frases nominais intencionalmente — mais pesadas, mais da marca.*
```

## Quality Criteria

- H1 com ≤6 palavras: ✓/✗
- Subheadline com ≤15 palavras: ✓/✗
- CTA específico em cada seção: ✓/✗
- ≥5 seções escritas (conforme estrutura do brief): ✓/✗
- Nenhum clichê de copy: ✓/✗
- Tom consistente com o brief em todas as seções: ✓/✗

## Veto Conditions

- H1 com mais de 8 palavras → cortar
- CTA genérico ("Saiba Mais") → especificar
- Seção com mais de 1 mensagem principal → dividir ou escolher

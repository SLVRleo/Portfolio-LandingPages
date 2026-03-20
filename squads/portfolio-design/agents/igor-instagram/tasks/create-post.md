---
name: create-post
order: 1
input: brand-brief.md + copy.md (seção Instagram)
output: Paper artboard 1080x1080 + instagram-log.md
---

## Process

1. Leia brand-brief.md: paleta, tipografia, anti-padrões, território visual
2. Leia copy.md: seção "Copy — Post de Instagram" — texto do visual e legenda
3. Execute `get_font_family_info` para as fontes do brief — confirme disponibilidade
4. Execute `get_basic_info` para verificar o arquivo Paper
5. Execute `create_artboard` — width: 1080, height: 1080, nome: "[Marca] — Post Instagram"
6. Execute `write_html` para construir o post:
   - Container: 1080×1080px, fundo da cor definida no brief
   - Hierarquia: elemento visual principal → texto principal → marca/logo
   - Máximo 3 elementos de texto
   - Respeitar o território visual da marca (ver visual-references.md)
7. Execute `get_screenshot` para validar
8. Verificar: contraste, legibilidade, hierarquia visual, coerência com a landing
9. Corrigir se necessário (`update_styles` ou novo `write_html`)
10. Execute `finish_working_on_nodes`
11. Salve instagram-log.md

## Output Format

```markdown
# Instagram Log — [Nome da Marca]

**Status:** Completo
**Artboard Paper:** [nome exato]
**Dimensões:** 1080×1080px
**Data:** [YYYY-MM-DD]

## Composição
- **Fundo:** [cor hex]
- **Texto principal:** "[texto]" em [fonte] [peso] [tamanho]px — cor [hex]
- **Texto secundário:** "[texto]" em [fonte] [peso] [tamanho]px — cor [hex]
- **Elemento de marca:** [como aparece]

## Review
- Contraste legível: ✓/✗
- Coerência com landing page: ✓/✗
- Máx. 3 elementos de texto: ✓/✗
- Fontes do brief: ✓/✗

## Notas para Leonardo
[O que foi feito, como editar no Paper se necessário]
```

## Quality Criteria

- Artboard exatamente 1080×1080px: ✓/✗
- Fundo sólido na cor correta do brief: ✓/✗
- Máximo 3 elementos de texto: ✓/✗
- Fontes confirmadas e em uso: ✓/✗
- Screenshot tirada: ✓/✗
- finish_working_on_nodes chamado: ✓/✗
- instagram-log.md salvo: ✓/✗

## Veto Conditions

- Artboard com dimensões diferentes de 1080×1080 → corrigir
- Fonte não confirmada antes do uso → verificar
- Mais de 3 elementos de texto → simplificar
- finish_working_on_nodes não chamado → chamar

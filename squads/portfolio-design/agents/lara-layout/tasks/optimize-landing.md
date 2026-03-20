---
name: optimize-landing
order: 2
input: Paper artboard (landing page criada)
output: artboard otimizado + landing-log.md
---

## Process

1. Execute `get_screenshot` do artboard completo (scale: 1)
2. Avalie cada item do Review Checkpoint:
   - **Spacing**: gaps entre seções consistentes? (mínimo 80px entre seções)
   - **Typography**: H1 visualmente dominante? Body legível (≥14px, contraste OK)?
   - **Contrast**: texto sobre fundo com contraste suficiente?
   - **Alignment**: elementos em colunas alinhados verticalmente?
   - **Clipping**: conteúdo cortado nas bordas do artboard?
   - **Repetition**: variedade visual entre seções? (nem tudo igual)
3. Para cada problema encontrado: execute `update_styles` ou `write_html` para corrigir
4. Tire screenshot final validando as correções
5. Execute `finish_working_on_nodes`
6. Salve o log completo em landing-log.md

## Output Format

```markdown
# Landing Log — [Nome da Marca]

**Status:** Completo
**Artboard Paper:** [nome exato do artboard]
**Data:** [YYYY-MM-DD]

## Review Checkpoint

| Item | Status | Ação tomada |
|------|--------|-------------|
| Spacing | ✓ OK / ⚠ Corrigido | [descrição] |
| Typography | ✓ OK / ⚠ Corrigido | [descrição] |
| Contrast | ✓ OK / ⚠ Corrigido | [descrição] |
| Alignment | ✓ OK / ⚠ Corrigido | [descrição] |
| Clipping | ✓ OK / ⚠ Corrigido | [descrição] |
| Repetition | ✓ OK / ⚠ Corrigido | [descrição] |

## Fontes Finais
- Display: [família] [peso]
- Body: [família] [peso]

## Paleta Aplicada
- Fundo principal: [hex]
- Texto: [hex]
- Acento: [hex]

## Notas para Leonardo
[O que foi feito, o que pode ser ajustado, como editar no Paper]
```

## Quality Criteria

- Todos os 6 itens do Review Checkpoint avaliados: ✓/✗
- Problemas encontrados foram corrigidos: ✓/✗
- Screenshot final tirada após otimização: ✓/✗
- finish_working_on_nodes executado: ✓/✗
- landing-log.md salvo com artboard name correto: ✓/✗

## Veto Conditions

- Review Checkpoint não realizado → executar obrigatoriamente
- finish_working_on_nodes não chamado → chamar

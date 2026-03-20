---
name: create-landing
order: 1
input: brand-brief.md + copy.md + visual-references.md
output: Paper artboard (landing page) + creation notes
---

## Process

1. Leia brand-brief.md: paleta, tipografia, estrutura de seções, anti-padrões
2. Leia copy.md: todos os textos da landing page
3. Leia visual-references.md: território visual da marca (padrões obrigatórios)
4. Execute `get_font_family_info` para cada fonte do brief — confirme disponibilidade
5. Execute `get_basic_info` para verificar o arquivo Paper atual
6. Execute `create_artboard` — width: 1440, height: 5000 (ajustável), nome: "[Marca] — Landing Page"
7. Construa seção por seção, uma `write_html` por grupo visual:
   - **Nav**: logo (nome da marca em tipografia display ou body), links
   - **Hero**: H1, subheadline, CTA — tipografia display em tamanho máximo impactante
   - Para cada seção do brief: estrutura visual + copy
   - **Footer**: tagline + newsletter + links
8. Execute `get_screenshot` a cada 2–3 seções — verificar alinhamento e hierarquia
9. Se o artboard ficar maior que o esperado: execute `update_styles` para ajustar height: "fit-content"

## Output Format

Ao finalizar, documente no output notes:

```markdown
## Landing Page Criada — [Nome da Marca]

**Artboard:** [nome no Paper]
**Width:** 1440px
**Seções criadas:**
1. Nav
2. Hero
3. [seção 3]
4. [seção 4]
...

**Fontes em uso:**
- Display: [família] [peso] — [disponível/substituída por X]
- Body: [família] [peso] — [disponível/substituída por X]

**Observações:**
- [qualquer decisão de design relevante]
- [substituições de fonte ou cor]
```

## Quality Criteria

- Nav e Hero criados antes de qualquer outra seção: ✓/✗
- Uma write_html por seção (nunca tudo de uma vez): ✓/✗
- Fontes confirmadas com get_font_family_info antes do uso: ✓/✗
- Screenshot tirada após hero e após cada 2 seções adicionais: ✓/✗
- Todas as seções do brief representadas: ✓/✗

## Veto Conditions

- Artboard criado mas vazio (write_html não executada) → executar write_html das seções
- Fonte usada sem confirmação de disponibilidade → verificar e corrigir
- Screenshot não tirada após hero → tirar imediatamente

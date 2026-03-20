---
name: pesquisa-setor
order: 1
input: brand-concepts.md + brand-selection.md
output: research-notes.md (internal — passed to next task)
---

## Process

1. Leia brand-concepts.md para identificar o setor, nicho e público da marca selecionada
2. Execute WebSearch: `"[setor] brand identity design examples [ano]"` — extraia 3 padrões visuais dominantes
3. Execute WebSearch: `"[nicho] marketing linguagem copywriting"` — extraia clichês a evitar e linguagem eficaz
4. Execute WebSearch: `"marcas [nicho] Brasil posicionamento"` — identifique 2–3 concorrentes/referências
5. Para cada referência encontrada: anote posicionamento (1 frase), elemento visual marcante, tom de voz (1 adjetivo)
6. Compile em notas internas para a próxima tarefa

## Output Format

```markdown
# Pesquisa de Setor — [Nome da Marca]

## Setor: [setor/nicho]

## Padrões Visuais do Setor
- [padrão 1]: [descrição breve]
- [padrão 2]: [descrição breve]
- [padrão 3]: [descrição breve]

## Clichês a Evitar
- [clichê 1]: por que aparece muito e dilui o posicionamento
- [clichê 2]: ...

## Linguagem Eficaz no Setor
- [termo/abordagem]: como usar
- ...

## Referências Analisadas
| Marca | Posicionamento | Visual | Tom |
|-------|---------------|--------|-----|
| [marca] | [1 frase] | [1 elemento] | [1 adjetivo] |
| ...   | ...           | ...    | ... |

## Oportunidade de Diferenciação
[1–2 frases sobre como esta marca pode se destacar das referências]
```

## Output Example

```markdown
# Pesquisa de Setor — VRTX

## Setor: Moda/lifestyle urbano minimalista

## Padrões Visuais do Setor
- Fundo escuro: marcas premium frequentemente usam preto/navy como base
- Tipografia condensed: comum em streetwear para transmitir densidade e impacto
- Produto em destaque: fotografias de produto limpas, sem cenário elaborado

## Clichês a Evitar
- "Feito para quem não segue tendências": usado por quase todo streetwear premium
- Letras douradas em fundo preto: associação imediata com luxo fake
- "Exclusivo" como palavra de ordem: desgastado pelo uso excessivo

## Linguagem Eficaz no Setor
- Verbos de ação direta ("use", "vista", "leve") — sem gerúndio
- Frases curtas sem sujeito — estilo telegráfico
- Referências a materiais e processo (não a "sonhos" e "estilo de vida")

## Referências Analisadas
| Marca | Posicionamento | Visual | Tom |
|-------|---------------|--------|-----|
| Carne Bolinho | Streetwear autoral brasileiro | P&B + ilustrações irreverentes | Irônico |
| Farm | Moda colorida com identidade brasileira | Estampas + cores fortes | Alegre |
| Oakley | Performance + estética radical | Preto + acentos fluorescentes | Assertivo |

## Oportunidade de Diferenciação
VRTX pode ocupar o espaço de moda urban premium com comunicação editorial — mais próxima de revista de moda do que de streetwear casual, diferenciando-se pelo rigor tipográfico.
```

## Quality Criteria

- Pelo menos 3 padrões visuais do setor identificados: ✓/✗
- Pelo menos 3 clichês a evitar com justificativa: ✓/✗
- Pelo menos 2 referências de mercado analisadas: ✓/✗
- Oportunidade de diferenciação clara em 1–2 frases: ✓/✗

## Veto Conditions

- Pesquisa genérica que não identifica o setor específico da marca → refazer
- Referências irrelevantes para o nicho → substituir por pesquisa mais focada

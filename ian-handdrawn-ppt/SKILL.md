---
name: ian-handdrawn-ppt
description: >
  Gera páginas PNG estilo PPT técnico à mão no Grok (não PPTX). Capa 21:9 e corpo 16:9
  a partir de artigo, outline, notas ou ideia. Use para slides, curso, capa de blog,
  deck, blueprint de páginas. image_gen + image_edit. Texto curto na imagem (PT-BR ou chinês).
metadata:
  short-description: "Páginas handdrawn tipo PPT em PNG (Grok)"
---

# Ian Handdrawn PPT (Grok Build)

## Posicionamento

Material → **deck de imagens raster** estilo explicação técnica à mão.

- **Capa:** `aspect_ratio: "20:9"` no Grok (equivalente ultra-wide; `21:9` **não** é aceito pela API Imagine)  
- **Corpo / slide:** `aspect_ratio: "16:9"`  
- Entrega = PNG/JPG de página, **não** arquivo `.pptx` (salvo pedido explícito fora desta skill).

Xiaohei **não** é obrigatório; no máximo um leitor/engenheiro discreto.

Irmãs: **ian-xiaohei-illustrations** (whiteboard 1.0), **ian-xiaohei-scenes** (objeto real 2.0).

## Runtime Grok

| Situação | Ferramenta |
|----------|------------|
| Página nova | `image_gen` + ratio |
| Ajuste | `image_edit` |
| Consistência de deck | style lock idêntico em todo prompt; opcional 1ª página como ref em `image_edit` |
| QA | `read_file` |

## Referências

- `references/intake.md`
- `references/narrative-planning.md`
- `references/slide-archetypes.md`
- `references/visual-dna-v6.md`
- `references/prompt-patterns.md`
- `references/output-quality.md`
- `assets/theme-tokens.json`
- `assets/reference-handdrawn-article-illustration-style.png` (âncora de estilo se usar `image_edit`)

## Fluxo

1. **Intake** — tema, público, comprimento, suficiência.  
2. **Narrativa** — tipo de deck (ensino / persuasão / relatório / produto / cards).  
3. **Blueprint** — cada página: título, um ponto, arquétipo, texto exato, brief do diagrama.  
4. **Style lock** — colar o mesmo bloco em todos os prompts (`prompt-patterns.md`).  
5. **Gerar** — uma `image_gen` por página.  
6. **QA** — `output-quality.md`.  
7. **Salvar** — `assets/<slug>-handdrawn-ppt/`.

Defaults: ideia curta 5–8 páginas; artigo 8–12; curso 15–30 (confirmar).

## Planejamento apenas

Se pedirem só plano: entregar blueprint, **sem** gerar.

## Entrega

Pasta, contagem, tipo de deck, premissas, riscos de texto no modelo de imagem.

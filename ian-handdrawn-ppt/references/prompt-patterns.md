# Padrões de prompt — Grok

## Style lock do deck (colar em toda página)

```text
Refined handdrawn technical article/PPT illustration.
Complete raster page on very light warm white paper near #FBFAF5, subtle grain.
No full-page border. Upper-left small handwritten page number on body pages.
Centered medium handwritten title with one pale blue underline; small subtitle if needed.
Keep title optical size consistent across body pages.
Fine black ink/pencil lines, delicate hatching.
Muted pastel labels: pale blue, sage green, peach, lavender.
Sparse corner construction marks. Generous negative space. Premium teaching-note feel.
At most one tiny person in a far corner. No Xiaohei unless asked.
Avoid yellow paper, giant fonts, corporate PowerPoint template, dense bullets, neon, shadows, gradients, gibberish, watermark, crowded layout.
```

## Página de corpo (`aspect_ratio: "16:9"`)

```text
{style lock}

Page role: body illustration 16:9.
Page number: {NN / TT}
Title exactly: "{título}"
Subtitle exactly: "{subtítulo ou vazio}"
Archetype: {contraste | fluxo | ciclo | classificação | matriz | metáfora | resumo}
Main point: {uma frase}
Composition: {diagrama de objetos à mão, não caixas genéricas}
Required text only:
- "{string1}"
- "{string2}"
Central diagram ~50-60% width, 35-45% height. One idea only.
```

## Capa (`aspect_ratio: "20:9"` no Grok)

```text
{style lock}

Page role: ultra-wide article cover (very wide landscape). Not a body slide.
Title exactly: "{título}"
Subtitle exactly: "{opcional}"
Archetype: cover metaphor
Main point: {uma frase}
Composition: one strong handdrawn metaphor ~50-55% width; lots of empty paper.
Required text only: title (and optional subtitle). No page number unless asked.
```

## image_edit — texto / limpeza

```text
Keep the same layout, paper tone, and diagram. Fix only: {mudança}. Do not add new paragraphs or objects. Maintain handdrawn technical style.
```

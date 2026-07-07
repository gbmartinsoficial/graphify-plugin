# graphify (plugin)

Transforma qualquer pasta (código, docs, PDFs, imagens, vídeos) em um grafo de
conhecimento navegável e persistente. Saídas em `graphify-out/`: `graph.html`,
`graph.json` e `GRAPH_REPORT.md`.

## Instalar (cada pessoa do time roda uma vez)

```
/plugin marketplace add SUA-ORG/graphify-plugin
/plugin install graphify@sales-ai-plugins
```

Depois é só usar: `/graphify <pasta>`

## Requisito

Precisa de Python >= 3.10. Se não tiver, instale o `uv` (a skill instala o
pacote `graphifyy` sozinha no primeiro uso):

```
curl -LsSf https://astral.sh/uv/install.sh | sh
```

## Comandos principais

- `/graphify <pasta>` — constrói o grafo
- `/graphify query "pergunta"` — responde navegando pelo grafo
- `/graphify path "A" "B"` — menor caminho entre dois conceitos
- `/graphify explain "Nó"` — explica um nó em linguagem simples

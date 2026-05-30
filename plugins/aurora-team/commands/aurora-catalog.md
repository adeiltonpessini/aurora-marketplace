---
description: Busca no catálogo curado Aurora (skills, MCPs, repos) por query em linguagem natural. Devolve resultados com nome, autor, licença e link.
allowed-tools: ["mcp__aurora__aurora_search_catalog"]
---

Use a tool **`aurora_search_catalog`** do servidor MCP `aurora` passando o seguinte termo como `query`:

$ARGUMENTS

A tool retorna até 10 resultados do catálogo Aurora — skills, MCPs e repositórios curados pela equipe, com atribuição e licença preservadas. Apresenta cada resultado com:

- **Nome** + tipo (SKILL / MCP / REPO / AWESOME)
- **Autor** original
- **Licença**
- **Por que está no catálogo** (descrição curta)
- **Link** pro repo original

Se o usuário pediu pra instalar algo do catálogo, mostre os resultados e pergunte qual ele quer antes de prosseguir.

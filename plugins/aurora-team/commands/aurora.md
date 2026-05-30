---
description: Chama a Equipe Aurora (time crescente de especialistas, orquestrados pelo Otto). Você descreve o problema; Otto planeja e decide quais especialistas entram.
allowed-tools: ["mcp__aurora__aurora_team"]
---

Use a tool **`aurora_team`** do servidor MCP `aurora` passando o seguinte pedido como `task`:

$ARGUMENTS

A tool retorna um plano do Otto (CEO orquestrador da Equipe Aurora) com:

- **Diagnóstico** — premissas e riscos
- **Plano** — passos numerados com critério de aceite
- **Time atuando** — qual especialista atua em cada passo (e qual tool MCP chamar se precisar encadear: `aurora_nora`, `aurora_bruno`, etc)
- **Execução sugerida** — primeiro passo concreto
- **Definition of Done** — checklist final

Siga o plano dele. Se Otto indicar que um especialista deve atuar num próximo passo, chame a tool MCP correspondente (`mcp__aurora__aurora_<nome>`).

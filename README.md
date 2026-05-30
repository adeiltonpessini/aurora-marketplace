# Aurora Marketplace

Plugins oficiais do **Aurora MCP** pra Claude Code. Um time de 16 especialistas de engenharia (orquestrados pelo Otto) acessíveis via slash commands.

## Como instalar

1. **Crie sua conta** em [app.aurora-mcp.com](https://app.aurora-mcp.com) e gere uma API key no dashboard (scope `mcp:use`).

2. **Adicione o servidor MCP** no Claude Code. Edita seu `mcp.json`:

   ```json
   {
     "mcpServers": {
       "aurora": {
         "url": "https://app.aurora-mcp.com/api/mcp",
         "headers": {
           "Authorization": "Bearer aurora_live_XXXXXXXXXXXX"
         }
       }
     }
   }
   ```

3. **Adicione este marketplace** no Claude Code:

   - Abre **Manage Plugins → Marketplaces**
   - Cola a URL: `https://github.com/adeiltonpessini/aurora-marketplace.git`
   - Clica **Add**

4. **Instala o plugin** `aurora-team`. Pronto — você ganha:

   - `/aurora <pedido>` — entry-point único. Router decide qual especialista atende.
   - `/aurora-catalog <busca>` — busca skills/MCPs/repos curados.

## Como funciona

Quando você roda `/aurora <pedido>`, a tool MCP `aurora_team` recebe o texto e:

1. **Router por keywords** identifica a área dominante (security, deploy, frontend, testes, etc).
2. Despacha pra **persona certa** com o playbook dela completo:
   - Nora → security/compliance/OWASP/LGPD
   - Mauro → testes/cobertura/vitest
   - Davi → deploy/Docker/CI/CD
   - Leo → React/Next/frontend
   - Bruno → backend/Prisma/server action
   - Iris → API/webhook/integrações
   - Aura → design system/Aurora Glass
   - Vera → arquitetura/decisões
   - Clara → IA/RAG/LLM
   - Edu → firmware/ESP32
   - Caio → industrial/OPC UA
   - Tux → Linux/kernel/perf
   - Sofia → docs/README
   - Yuri → produto/UX research
   - Marina → pricing/GTM
   - **Otto** → orquestra quando é multi-área ou ambíguo
3. A persona escolhida responde seguindo o **contrato Aurora** (Diagnóstico → Plano → Execução → DoD).
4. Se precisar de encadeamento, a resposta indica qual tool MCP chamar a seguir (`aurora_nora`, `aurora_bruno`, etc).

## Comandos disponíveis

| Comando | O que faz |
|---|---|
| `/aurora <pedido>` | Entry-point. Router escolhe especialista. |
| `/aurora-catalog <busca>` | Busca catálogo curado (skills/MCPs/repos) |

Próximas versões vão adicionar atalhos diretos pras personas (`/aurora-secure`, `/aurora-test`, `/aurora-deploy`, etc) e scaffolders.

## Sobre

- **Site**: [app.aurora-mcp.com](https://app.aurora-mcp.com)
- **Licença**: MIT
- **Bug reports / PRs**: [github.com/adeiltonpessini/aurora-marketplace/issues](https://github.com/adeiltonpessini/aurora-marketplace/issues)

# Aurora Marketplace

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Claude Code](https://img.shields.io/badge/Claude%20Code-Plugin-EF6C00?logo=anthropic&logoColor=white)](https://claude.com/claude-code)
[![MCP](https://img.shields.io/badge/MCP-2025--06--18-21958F)](https://modelcontextprotocol.io/)
[![Aurora](https://img.shields.io/badge/Aurora-app.aurora--mcp.com-21958F)](https://app.aurora-mcp.com)

Plugins oficiais do **Aurora MCP** pra Claude Code. Um time de time crescente de especialistas de engenharia (orquestrados pelo Otto) acessíveis via slash commands.

## Slash commands disponíveis

| Comando | O que faz |
|---|---|
| `/aurora <pedido>` | Router automático — Aurora escolhe a persona certa (Nora pra security, Mauro pra testes, Davi pra deploy, etc) |
| `/aurora-catalog <busca>` | Busca skills/MCPs/repos curados pela equipe |

## Como instalar

### 1. Crie sua conta Aurora

Em [app.aurora-mcp.com](https://app.aurora-mcp.com) → cria conta → gera API key no dashboard (scope `mcp:use`).

### 2. Adiciona o servidor MCP no Claude Code

Edita `~/.claude.json` (Linux/Mac) ou `%APPDATA%\Claude\claude.json` (Windows):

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

### 3. Adiciona este marketplace

No Claude Code: **Manage Plugins → Marketplaces → Add** → cola:

```
https://github.com/adeiltonpessini/aurora-marketplace.git
```

### 4. Instala o plugin `aurora-team`

Vai aparecer na aba **Plugins**. Clica install. Pronto — `/aurora` e `/aurora-catalog` estão no autocomplete.

## Como funciona o router

Quando você executa `/aurora <pedido>`:

1. **Servidor analisa** o texto por keywords
2. **Despacha pra persona certa** com playbook completo:

| Keyword | Persona | Área |
|---|---|---|
| security, owasp, lgpd, auth | 🔒 Nora | Security & Compliance |
| test, cover, vitest | 🧪 Mauro | QA |
| deploy, docker, ci, traefik | 🚀 Davi | DevOps |
| react, next, frontend, jsx | 💻 Leo | Frontend |
| backend, prisma, server action | ⚙️ Bruno | Backend |
| webhook, api, openapi | 🔌 Iris | API & Integrations |
| design system, glass, tokens | 🎨 Aura | Design System |
| rag, llm, embedding | 🧠 Clara | AI / IA |
| arquitetura, adr | 🏛️ Vera | Architect |
| docs, readme, onboarding | 📚 Sofia | Knowledge |
| pricing, gtm, mrr | 💰 Marina | Pricing |
| produto, ux research | 🎯 Yuri | Product |
| linux, kernel, perf | 🐧 Tux | Linux |
| esp32, firmware | 🔧 Edu | Firmware |
| opc-ua, scada, industrial | 🏭 Caio | Industrial |
| _multi-área / ambíguo_ | 🎯 **Otto** | Orquestrador |

3. **Resposta** vem com `[Aurora Router] Pedido roteado para <persona>` no topo, seguido do playbook + plano de execução.

## Planos pagos têm extras

Clientes **Business** e **Enterprise** podem criar **Playbooks Privados** — markdowns próprios com padrões internos da empresa. O router considera esses playbooks ANTES das personas públicas. Veja em [app.aurora-mcp.com/dashboard/playbooks](https://app.aurora-mcp.com/dashboard/playbooks).

## Outras superfícies Aurora

- 🔌 [Servidor MCP](https://app.aurora-mcp.com) — universal (qualquer cliente MCP)
- 🆚 [Extensão VS Code/Cursor/Windsurf](https://github.com/adeiltonpessini/aurora-vscode) (open source MIT)
- 📦 Plugin Claude Code (este repo)

## Links

- 🌐 [Site Aurora](https://app.aurora-mcp.com)
- 🐛 [Reportar bug](https://github.com/adeiltonpessini/aurora-marketplace/issues)

## Licença

[MIT](./LICENSE) © 2026 Aurora MCP

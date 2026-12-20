# Ockto no Claude

O plugin está em [`claude/`](.) e vale no Claude Code. Enquanto ele não estiver no diretório da Anthropic, Claude.ai, Cowork e o Claude Desktop entram por conector customizado, com a URL do servidor.

Servidor: `https://mcp.ockto.ai/mcp`

## Claude Code

Plugin em [`.claude-plugin/plugin.json`](.claude-plugin/plugin.json), MCP em [`.mcp.json`](.mcp.json) (`type: http`) e skills em `skills/`. O catálogo do repositório está em [`.claude-plugin/marketplace.json`](../.claude-plugin/marketplace.json).

Referências: [plugins](https://code.claude.com/docs/en/plugins-reference), [marketplaces](https://code.claude.com/docs/en/plugin-marketplaces), [MCP](https://code.claude.com/docs/en/mcp).

```text
/plugin marketplace add OcktoAi/ockto-plugins
/plugin install ockto@ockto
```

Sem o plugin, no Claude Code:

```text
claude mcp add --transport http ockto https://mcp.ockto.ai/mcp
```

Na primeira conexão, autorize no navegador. Deixe client id e client secret em branco. O registro do cliente é dinâmico.

## Claude.ai, Cowork e Claude Desktop

Conector customizado por URL. Não há `plugin.json` para esses clientes.

- Plano individual: Customize → Connectors → Add custom connector. URL `https://mcp.ockto.ai/mcp`. Advanced settings fica vazio.
- Team ou Enterprise: um Owner adiciona em Organization settings → Connectors → Add → Custom → Web. Depois cada membro conecta em Customize → Connectors.

Atalho com nome e URL preenchidos, documentado em [directory vs custom](https://claude.com/docs/connectors/building/directory-vs-custom):

```text
https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Ockto&connectorUrl=https%3A%2F%2Fmcp.ockto.ai%2Fmcp
```

O usuário ainda confirma antes de adicionar. Guias: [conector remoto](https://claude.com/docs/connectors/custom/remote-mcp) e [primeiros passos](https://support.claude.com/en/articles/11175166-get-started-with-custom-connectors-using-remote-mcp).

Não coloque client id, secret nem header. A descoberta OAuth parte de `https://mcp.ockto.ai/.well-known/oauth-protected-resource/mcp`.

## Skills

- `conectar` — OAuth, escopos, assistente do canal, templates, chat bubble e chat direto
- `contatos` — contatos, canais e notas, e os contatos nas jornadas
- `jornadas` — jornadas e etapas
- `paginas` — páginas, formulários externos e domínios
- `pixels` — pixels de integração
- `assistentes` — assistentes de IA e cérebros
- `automacoes` — rascunho, ativação e execuções
- `conversas` — ler, responder, transferir e métricas
- `organizacao` — membros, limites do plano, saldo e extrato de créditos
- `negocios` — marcas da organização

O plugin não substitui o app da Ockto. A submissão ao diretório da Anthropic é feita pelo dono da conta, em claude.ai/directory/manage.

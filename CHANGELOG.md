# Changelog

## 2.15.2

- Contatos: a skill explica o contato do WhatsApp sem telefone (nome de usuário do WhatsApp), que aparece com `@usuario` ou um código da Meta no canal.

## 2.15.1

- Contatos: a skill cita a coluna `marketingConsent` de `importar_contatos` ("sim" registra o consentimento de marketing, "não" descadastra).

## 2.15.0

- Negócios: `criar_negocio` e `atualizar_negocio` aceitam `redes_sociais` (o link do perfil no Instagram, Facebook, LinkedIn, TikTok, YouTube e X, ou `@usuario` no Instagram, TikTok e X) e `documento` (CNPJ, CPF ou outro). `obter_negocio` devolve os dois.
- Cérebros: `listar_cerebros` filtra por `negocio_id`. A fonte de imagem, como documento e áudio, só se envia pelo console.
- Contatos: `listar_contatos` filtra por `marketing` (`descadastrado`, `consentiu`, `sem_registro`), e o contato traz a situação de marketing. Descadastro, consentimento e campanhas ficam no console.
- Automações: a skill cita os nós Contato e Jornada e o limite de mensagens fora do assunto do Perguntar.

## 2.14.0

- "Link direto" passa a se chamar "Chat direto". As ferramentas trocaram de nome (`listar_links_diretos` → `listar_chats_diretos`, `obter_link_direto` → `obter_chat_direto`, `criar_link_direto` → `criar_chat_direto`, `atualizar_link_direto` → `atualizar_chat_direto`, `excluir_link_direto` → `excluir_chat_direto`), e o parâmetro `link_id` virou `chat_direto_id`. Os nomes antigos continuam respondendo até o próximo major. No Claude e no ChatGPT, as ferramentas renomeadas pedem aprovação de novo na primeira vez.
- `criar_jornada` e `atualizar_jornada` aceitam `negocio_id`, e `listar_jornadas` e `listar_automacoes` filtram por ele (`nenhum` lista os sem Negócio).

## 2.13.0

- "Funcionário IA" passa a se chamar "Assistente IA". A skill `funcionarios` virou `assistentes`, e as ferramentas trocaram de nome (`obter_funcionario` → `obter_assistente`, `listar_funcionarios` → `listar_assistentes`, `criar_funcionario` → `criar_assistente`…), como os parâmetros (`funcionario_id` → `assistente_id`, `funcionario_padrao_id` → `assistente_padrao_id`, `passar_para_funcionario` → `passar_para_assistente`). Os nomes antigos continuam respondendo até o próximo major. No Claude e no ChatGPT, a permissão guardada por ferramenta ("sempre permitir") não passa para o nome novo: as ferramentas renomeadas pedem aprovação de novo na primeira vez.

## 2.12.0

- Skill `automacoes`: o gatilho "Evento da Ockto" (`product_event_trigger`: contato criado, entrou na etapa, mensagem recebida), as variáveis da automação (`flow_data.variables` e `{{vars.<nome>}}`) e o nó "Repetir para cada item" (`loop`, com as saídas `item` e `done`).

## 2.11.0

- `excluir_etapa_jornada`, `excluir_pagina` e `excluir_formulario_externo` aceitam `remover_contatos: true`: os contatos da etapa saem da jornada e continuam em Contatos. Pede também o escopo `contacts:delete`; a resposta traz `contatos_removidos`.
- Skills `jornadas` e `paginas` atualizadas.

## 2.10.0

- `obter_cerebro` traz, por fonte, quantos trechos ela tem, os nomes dos segredos configurados (nunca os valores) e a releitura; com `fonte_id` e `pagina_trechos`, os trechos extraídos da fonte, 10 por página.
- `atualizar_cerebro` aceita `sinonimos`: grupos de palavras que a busca do cérebro trata como iguais.
- `adicionar_fonte_cerebro` aceita Notion (`token_notion`, `paginas_notion`) e Google Drive (`url_arquivo`).
- `definir_releitura_fonte_cerebro` (`assistants:write`, com confirmação): a fonte remota lê de novo sozinha todo dia, semana ou mês, cobrada como ler de novo.
- Skill `funcionarios` atualizada.
- Skill `automacoes`: `desativar_automacao` pede `automations:activate` e confirmação em dois passos, e aceita `cancelar_aguardando`, como no MCP.
- O `validate.sh` confere, para cada ferramenta com confirmação, que o parágrafo dela explica o `codigo_confirmacao`.

## 2.9.0

- `excluir_etapa_jornada`, `excluir_pagina` e `excluir_formulario_externo` aceitam `mover_contatos_para`: com contatos na etapa, eles vão para outra etapa da jornada. Sem destino, a primeira chamada recusa e diz quantos contatos há. Tirar os contatos da jornada continua só no console. A resposta traz `contatos_movidos`.
- `listar_aprovacoes` (`conversations:read`): as perguntas das automações para você, pendentes ou fechadas. Responder continua só no console.
- Skills `jornadas`, `paginas` e `automacoes` atualizadas.

## 2.8.0

- Ferramentas com nome em pt-BR: `publicar_automacao` (antes `publish_automation`), `listar_dominios_pagina` (antes `list_page_domains`) e `verificar_caminho_pagina` (antes `check_page_path`), com parâmetros e respostas em pt-BR (`automacao_id`, `versao_rascunho`, `dominio_id`, `caminho`, `pode_publicar`, `ocupado_por`…). Os nomes e os parâmetros antigos continuam respondendo até o próximo major. No Claude e no ChatGPT, a permissão guardada por ferramenta ("sempre permitir") não passa para o nome novo: as três pedem aprovação de novo na primeira vez.
- Skill `automacoes`: publicar o rascunho com `publicar_automacao`; `ativar_automacao` recusa um fluxo ativo com alterações.
- Skill `paginas`: escolher o domínio com `listar_dominios_pagina` (só `pages:read`), conferir o endereço com `verificar_caminho_pagina`; em `publicar_pagina`, `dominio_id` é opcional.

## 2.7.0

- Escopo `integrations:delete`. Conexão antiga precisa reconectar e consentir de novo para excluir chat bubble e link direto: `excluir_chat_bubble` e `excluir_link_direto` passam a exigir esse escopo e somem da lista até o consentimento novo.
- `listar_membros_organizacao` traz o nome e o e-mail de cada membro, o papel com `id`, `name` e `description`, e `dono`.

## 2.6.0

- Contato no lugar de lead em todas as skills. A skill `crm` passou a se chamar `contatos`.
- Ferramentas com nome novo: `mover_contato`, `fixar_contato`, `remover_contato_da_jornada` e `listar_contatos_da_jornada`. `criar_lead_jornada` entrou em `criar_contato`, que aceita `jornada_id` e `coluna_id` para criar o contato já numa etapa. Os nomes antigos continuam respondendo por um tempo, mas saem do MCP.
- Escopos `contacts:read`, `contacts:write` e `contacts:delete` no lugar de `leads:*`. Conexão antiga continua valendo; a renovação do token troca os nomes.
- Métricas da jornada: recorte `movimentacoes` (antes `negociacoes`) e `progresso`. Etapa com `resultado` `sucesso` ou `perda` conclui ou encerra o contato na jornada.
- Palavras-chave e descrição curta sem cara de segmento único: automação, atendimento, contatos e jornadas.

## 2.5.2

- Ícone do plugin unificado no isotipo da Ockto em todos os clientes.

## 2.5.1

- O caminho do conector avulso no ChatGPT passou a ser Developer mode em Settings → Security and login, depois ChatGPT Plugins → + (README e skill `conectar`).

## 2.5.0

- Skills acompanham as 150 ferramentas do MCP: páginas e formulários externos, pixels de integração, chat bubble, link direto e leitura de domínios.
- Escopos `pages:read`, `pages:write`, `pages:publish`, `pages:delete`, `pixels:read`, `pixels:write`, `pixels:delete` e `domains:read`. Conexão antiga precisa reconectar e consentir de novo. Chat bubble e link direto usam `integrations:read` e `integrations:write`.
- Publicar página exige domínio com `pronto_para_publicar`. Excluir página ou formulário com etapa tira os leads da jornada. Criar formulário cria etapa. HTML, pixel manual, avatar e criar domínio continuam no console.
- A etapa WhatsApp de vincular e desvincular funcionário é tentativa. O extrato aceita a carteira `PENDING`. Contato já na etapa não reprocessa; mover para a mesma etapa não faz nada.

## 2.4.0

- Skills acompanham as 113 ferramentas do MCP: vincular e desvincular funcionário de canal com confirmação, sincronizar e criar template de WhatsApp, saldo e extrato de créditos.
- Escopos `integrations:write` e `billing:read`. Conexão antiga precisa reconectar e consentir de novo.
- `adicionar_contato_jornada` avisa as ações da etapa: webhook de entrada e de saída, template de WhatsApp aprovado, Mailchimp e ActiveCampaign.
- Conectar e desconectar canal, token, excluir template, enviar template na conversa e compra de créditos continuam no console.

## 2.3.0

- Skills acompanham as 107 ferramentas do MCP: responder conversa com confirmação (atendente humano, sem crédito de IA, janela de 24h), transferir para humano ou IA, atribuir responsável, fechar, reabrir, marcar como lida, listar membros e limites do plano.
- Escopos `conversations:write` e `organization:read`. Conexão antiga precisa reconectar e consentir de novo.
- Template fora da janela, anexo, canal do funcionário, páginas, convite e pagamento continuam no console.

## 2.2.0

- Skills acompanham as 98 ferramentas do MCP: pausa e reativação, execução, amostra, biblioteca de agente, agenda, capacidades, sincronização de fonte, exclusão forçada de cérebro, notas, memória e importação de contatos.
- Importação padrão mescla; substituir só se o usuário pedir. Arquivo, volume acima de 2000, upload de documento ou áudio, teste de nó, agente público, evento de agenda, credencial, SQL, exportação, domínio, equipe e billing ficam no console. Responder conversa, transferir, ligar funcionário a canal, páginas, saldo de créditos e membros não têm ferramenta.

## 2.1.0

- Skills acompanham as 79 ferramentas do MCP: edição de automação por nó, leituras novas e `pagina`/`limite` (teto 50, com os tetos menores de cada ferramenta).
- Segredo mascarado `***` não deve ser reenviado. Credencial, OAuth, SQL livre, equipe, billing, domínio, exportação e super-admin ficam no console.

## 2.0.1

- Metadados de listagem. O MCP permanece em `https://mcp.ockto.ai/mcp` e as skills não mudam.
- ChatGPT: subtítulo de até 30 caracteres e URLs de site, suporte, privacidade e termos.
- Claude: política, termos, documentação, suporte e ícone do diretório.
- Gemini: workflow que empacota `gemini/` num `ockto.tar.gz` na release de uma tag `v*`.

## 2.0.0

- Breaking: o servidor MCP passa de `https://api.ockto.ai/mcp` para `https://mcp.ockto.ai/mcp`.
- Breaking: os escopos `mcp:read` e `mcp:write` saem. O consentimento usa 19 escopos granulares.
- O repositório vira monorepo: Cursor, Claude Code, ChatGPT/Codex e Gemini CLI.
- Skills de domínio em `content/skills/`, copiadas para cada cliente que carrega skills.
- Claude.ai, Cowork, Claude Desktop e o conector avulso do ChatGPT ficam como guia, sem manifest inventado.

## 1.0.0

- Initial release: Ockto remote MCP server (`https://api.ockto.ai/mcp`) with OAuth sign-in.

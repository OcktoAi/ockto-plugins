---
name: automacoes
description: Cria, edita, pausa e duplica fluxos de automação por nó, consulta e cancela execuções, e só ativa ou reativa com confirmação, porque isso consome créditos.
---

# Automações

A organização é a do consentimento. Criar e editar não ligam o fluxo.

Em `listar_automacoes` e `listar_gatilhos_automacao`, `pagina` começa em 1, `limite` tem teto 50 e a resposta traz `total`, `pagina`, `limite` e `tem_mais`.

## Leitura

- `listar_automacoes` (`automations:read`, só lê) lista os fluxos. Filtros opcionais: `busca`, `status` (`draft`, `active`, `paused`) e `negocio_id` (id de `listar_negocios`, ou `nenhum` para os sem Negócio). `pagina` e `limite` (padrão 20, teto 50).
- `obter_automacao` (`automations:read`, só lê) devolve status, `versao` (updatedAt) e o grafo: nós com `data` e posição, ligações e viewport. Exige `automacao_id`. `pagina_nos` e `limite_nos` (teto 50) paginam os nós quando a resposta traz `tem_mais_nos`. Token, senha, header de auth e chave vêm como `***`. Não reenvie `***` nem URL `://***@`.
- `listar_tipos_no_automacao` (`automations:read`, só lê) lista os `type` válidos. Consulte antes de `criar_automacao`, `editar_automacao` ou `atualizar_automacao`. Sem argumentos. O grupo "Contatos e jornadas" tem os nós `contact` (busca, cria ou atualiza o contato) e `journey` (põe na etapa, tira da jornada ou define o valor), que gravam com a automação como autora. No nó Perguntar, `data.unrelatedLimit` (0 a 5) diz quantas mensagens fora do assunto o Assistente IA responde com a pergunta ainda aberta. A descrição de cada nó, com `data` e as saídas, vem na resposta.
- `listar_gatilhos_automacao` (`automations:read`, só lê) lista gatilhos de um fluxo: tipo, caminho, modo de auth, prévia do segredo (nunca o token), cron e checkout. Exige `automacao_id`. `pagina` e `limite` (padrão 20, teto 50).
- `listar_execucoes_automacao` (`automations:read`, só lê) lista runs. Exige `automacao_id`. `status` opcional: `pending`, `running`, `completed`, `failed`, `cancelled`, `waiting`. `pagina` (padrão 1) e `limite` (teto 20). A resposta traz `total` e `pagina`.
- `obter_execucao_automacao` (`automations:read`, só lê) detalha uma run. Exige `automacao_id` e `execucao_id`.
- `previsualizar_cron` (`automations:read`, só lê) mostra as próximas execuções de uma expressão cron e não grava. Exige `expressao`. `fuso` (IANA) e `quantidade` (teto 50) são opcionais. Use antes de um nó agendado.
- `estimar_custo_automacao` (`automations:read`, só lê) estima o custo de um nó de agente e não executa o fluxo. Exige `automacao_id` e `no_id` (de `obter_automacao`). Opcionais: `modelo`, `max_tokens`, `instrucoes`, `papel`, `nome`, `formato_saida`, `entrada`.

## Edição por nó

`editar_automacao` (`automations:write`, destrutiva: `remover_no` apaga o nó e as ligações; repetir `adicionar_no` cria outro nó) é a ferramenta para mudar um nó, uma ligação ou um campo de `data`. Não reescreva o `flow_data` inteiro para uma edição pontual.

Exige `automacao_id`, `versao` (o campo `versao` de `obter_automacao`) e `operacoes` (lista não vazia, nesta ordem):

- `adicionar_no`: `{ op, no: { id, tipo, posicao: { x, y }, data? } }`
- `atualizar_no`: `{ op, no_id, data?, posicao?, rotulo? }` — `data` faz merge parcial
- `remover_no`: `{ op, no_id }`
- `ligar_nos`: `{ op, de, para, ligacao_id?, origem_handle?, destino_handle? }`
- `desligar_nos`: `{ op, ligacao_id }` ou `{ op, de, para, origem_handle? }`

Não muda status. Valor `***` em campo secreto não sobrescreve o segredo real. Se a `versao` divergir, a chamada é recusada: leia de novo com `obter_automacao`.

## Gatilhos da Ockto, variáveis e repetição

- **Evento da Ockto** (`product_event_trigger`) inicia o fluxo quando algo acontece na própria Ockto. `data.event` diz o quê:
  - `contact_created`: um contato nasce;
  - `journey_stage_entered`: um contato entra numa etapa. Exige `data.journeyId`; `data.stageIds` é opcional e vazio vale qualquer etapa;
  - `message_received`: um contato manda mensagem. `data.channels` é opcional (`whatsapp`, `instagram`, `messenger`, `site`).

  A mensagem da IA, a da equipe e a do chat interno não disparam. Cada evento dispara uma vez, até 120 por minuto por gatilho, e só depois de publicar. Os dados chegam em `{{trigger.…}}` (`contact`, e `journey`, `stage` ou `text`, conforme o evento).
- **Variáveis da automação** ficam em `flow_data.variables`: até 50, cada uma com `name`, `type` (`text`, `number`, `boolean`, `json`) e `value`. Nos passos, use `{{vars.<nome>}}`. Elas vão com a versão ao publicar. Não guarde segredo nelas: quem lê a automação vê o valor. `obter_automacao` traz as variáveis em `grafo.variaveis`. `atualizar_automacao` sem `variables` mantém as de hoje.
- **Repetir para cada item** (`loop`) roda os passos ligados à saída `item` uma vez por item, até 100, e depois segue pela saída `done`. Ligue com `origem_handle` `item` ou `done`. `data.items` é a lista; `data.onItemError` é `stop` (padrão) ou `continue`. Nos passos do corpo, use `{{loop.item}}`, `{{loop.index}}` e `{{loop.count}}`. O corpo fica fechado: nada dele liga a passos de fora, e Esperar, Perguntar e outro Repetir não entram. Cada passo do corpo é cobrado a cada volta. "Transformar em lista" (`for_each`) só monta a lista e não repete.

## Rascunho e substituição

- `criar_automacao` (`automations:write`) exige `nome` e nasce sempre `draft`. Não aceite `status` aqui. `flow_data` é opcional (`nodes`, `edges`, `viewport`). Sem `flow_data`, o fluxo fica vazio. Se houver nó `webhook` novo, o servidor gera um token e a resposta não inclui esse valor: veja ou rotacione no console da Ockto.
- `atualizar_automacao` (`automations:write`, destrutiva: `flow_data` substitui o grafo inteiro) altera nome, descrição, `flow_data` ou status. Exige `automacao_id`. `status` aqui só aceita `draft` ou `paused`. Reserve esta ferramenta para trocar o canvas inteiro. Valor mascarado (`***` ou URL `://***@`) no `flow_data` é restaurado do mesmo nó; se não houver segredo correspondente, a chamada é recusada.

## Ativar, pausar e reativar

`ativar_automacao` (`automations:activate`, destrutiva: o fluxo passa a disparar ações externas) passa o fluxo de `draft` ou `paused` para `active`. A partir daí os gatilhos disparam de verdade e nós de agente consomem créditos a cada execução. O plano também limita quantas automações podem ficar ativas.

Confirmação em dois passos:

1. Chame só com `automacao_id`, sem `codigo_confirmacao`. A resposta lista os gatilhos e a quantidade de nós de agente, e devolve o código. Se o fluxo já estiver ativo, não há código.
2. Mostre isso ao usuário. Para confirmar, chame de novo com o mesmo `automacao_id` e `codigo_confirmacao`. O código expira em 120 segundos e vale uma vez.

Um fluxo ativo com alterações no rascunho não é ativado de novo: `ativar_automacao` recusa e aponta `publicar_automacao`.

`publicar_automacao` (`automations:activate`, destrutiva: a versão nova passa a disparar ações externas) publica o rascunho. Ele vira a versão no ar e passa a ser o que os gatilhos executam. Na primeira vez, ativa a automação; uma pausada continua pausada; as execuções que já começaram terminam na versão delas. Use depois de `editar_automacao` ou `atualizar_automacao`. Exige `automacao_id` e `versao_rascunho` (o de `obter_automacao`: publica exatamente o rascunho lido). Confirmação em dois passos. A primeira chamada, sem `codigo_confirmacao`, mostra o que bloqueia, o que avisa, o que muda, as execuções em andamento e os créditos por execução; com bloqueio ou sem nada novo, recusa sem código. A segunda repete os mesmos argumentos com `codigo_confirmacao`. 120 segundos, uso único. O nome antigo `publish_automation` ainda funciona, mas use o novo.

`desativar_automacao` (`automations:activate`, destrutiva) põe o fluxo em `paused`: os gatilhos param de iniciar execuções. As execuções que aguardam continuam e terminam na versão delas; com `cancelar_aguardando: true`, são canceladas. Não apaga o grafo nem o rascunho, não rotaciona segredo e não revela token de webhook. Exige `automacao_id`. Confirmação em dois passos. A primeira chamada, sem `codigo_confirmacao`, diz quantas execuções aguardam. A segunda repete os mesmos argumentos com `codigo_confirmacao`. 120 segundos, uso único. Se já estiver pausado, não grava de novo. Para voltar a `active`, use `ativar_automacao`.

`reativar_automacao` (`automations:activate`, destrutiva: o fluxo volta a poder disparar e nós de agente passam a consumir crédito; o gatilho pode chamar serviço externo) tira a interdição de crédito. Não é o mesmo que `ativar_automacao` e não cria credencial. Exige `automacao_id`. Confirmação em dois passos. A primeira chamada, sem `codigo_confirmacao`, mostra o nome do fluxo, que a interdição de crédito é limpa e que os nós de agente voltam a consumir créditos. A segunda repete o mesmo `automacao_id` com `codigo_confirmacao`. 120 segundos, uso único.

## Execução

- `cancelar_execucao_automacao` (`automations:write`) cancela um run em andamento e mantém o histórico. Exige `automacao_id` e `execucao_id` (de `listar_execucoes_automacao`). Repetir no mesmo run não acumula. Para apagar o registro, use `excluir_execucao_automacao`.
- `excluir_execucao_automacao` (`automations:delete`, destrutiva) apaga o registro da execução. Sem restauração. Exige `automacao_id` e `execucao_id`. Confirmação em dois passos. A primeira chamada, sem `codigo_confirmacao`, mostra o id e o status do run e diz que o histórico some. A segunda repete os mesmos argumentos com `codigo_confirmacao`. 120 segundos, uso único.

## Cópia, amostra e mapeamento

- `duplicar_automacao` (`automations:write`) cria outro fluxo `draft` copiando o grafo. Segredo (token, senha, chave) não é copiado: gere de novo no console. Exige `automacao_id`. `nome` é opcional; sem ele, o nome fica "Cópia de …". Cada chamada gera um fluxo. Sem grafo, a chamada é recusada.
- `salvar_amostra_no_automacao` (`automations:write`) grava o JSON de amostra de um nó para o mapeamento de variáveis. Exige `automacao_id`, `no_id` (de `obter_automacao`) e `saida` (objeto JSON, não lista). Repetir substitui a mesma amostra. A resposta não devolve o JSON. Não executa o nó.
- `resetar_mapeamento_no_automacao` (`automations:write`, destrutiva) apaga o schema de saída e a amostra daquele nó. As variáveis derivadas somem. Exige `automacao_id` e `no_id`. Confirmação em dois passos. A primeira chamada, sem `codigo_confirmacao`, mostra o `no_id` e avisa que o mapeamento e a amostra serão apagados. A segunda repete os mesmos argumentos com `codigo_confirmacao`. 120 segundos, uso único.

Biblioteca de agente (`salvar_agente_biblioteca`, `atualizar_agente_biblioteca`, `excluir_agente_biblioteca`): skill `assistentes`.

## Aprovações

`listar_aprovacoes` (`conversations:read`, só lê) lista as perguntas que as automações fizeram à pessoa conectada, como a tela Aprovações. Por padrão, as pendentes: pergunta, tipo de resposta (`sim_ou_nao`, `escolha` ou `texto_livre`), opções, prazo (`vence_em`), automação, passo, contato e Assistente IA. `situacao: "fechadas"` traz as respondidas e vencidas dos últimos 30 dias, da mais nova para a mais velha, com `limite` (teto 50) e `cursor` (o `proximo_cursor` da resposta anterior). Responder uma pergunta é só no console, em Aprovações: diga isso ao usuário e não tente responder pelo MCP.

## Excluir

`excluir_automacao` (`automations:delete`, destrutiva) faz exclusão lógica: o fluxo some das listagens e os gatilhos deixam de disparar. Confirmação em dois passos com o mesmo `automacao_id` e `codigo_confirmacao`. 120 segundos, uso único.

## Fora do MCP

Credencial (token, senha, URI de banco, segredo OAuth), fluxo de autorização OAuth, teste de nó e SQL livre ficam no console da Ockto (https://console.ockto.ai). Um nó pode citar o id de uma conexão já existente (`obter_conexao`); o segredo não entra no `data`. Agente de biblioteca com visibilidade pública também fica no console.

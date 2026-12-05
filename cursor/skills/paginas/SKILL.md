---
name: paginas
description: Consulta e altera páginas e formulários externos das jornadas, publica em domínio e lê os domínios da organização na Ockto. O HTML fica no editor.
---

# Páginas, formulários e domínios

A organização é a do consentimento. O `jornada_id` vem de `listar_jornadas` ou `obter_jornada` (skill `jornadas`). Contatos na etapa ficam na skill `contatos`.

Se a ferramenta não aparecer, ou a chamada responder `insufficient_scope`, reconecte o MCP e consinta de novo. Os escopos são `pages:read`, `pages:write`, `pages:publish`, `pages:delete` e `domains:read`. A renovação do token não acrescenta escopo que o consentimento antigo não gravou. O passo a passo está na skill `conectar`. Escopo não substitui a permissão do membro.

Leituras de página não devolvem HTML, CSS, JavaScript, dados do editor nem screenshot.

## Páginas

- `listar_paginas` (`pages:read`, só lê) lista as páginas de uma jornada. Exige `jornada_id`.
- `obter_pagina` (`pages:read`, só lê) lê uma página. Exige `pagina_id`. A resposta traz `id`, `jornada_id`, `nome`, `descricao`, `caminho`, `url`, `status`, `publicada`, `externa`, `dominio_id`, `etapa_id`, `no_id`, `visitas`, `envios_formulario` e `visitantes`.
- `criar_pagina` (`pages:write`; cada chamada cria outra) cria a página só com nome, caminho e descrição. Não publica e não envia HTML. Exige `jornada_id`, `nome` (até 200) e `caminho` (caminho público, por exemplo `/captura`). `descricao` é opcional (até 500). Não pede `codigo_confirmacao`.
- `atualizar_pagina` (`pages:write`) altera nome e/ou descrição. Exige `pagina_id` e ao menos `nome` ou `descricao`. Não muda caminho, status, publicação nem HTML. Não pede `codigo_confirmacao`.

O conteúdo visual fica no editor da Ockto, no console (https://console.ockto.ai). Não há ferramenta para gravar HTML.

## Publicar

Publicar põe no ar o HTML já salvo no editor. O arquivo segue para o domínio, o cache é invalidado e um screenshot é pedido. Não envia HTML novo.

1. `listar_dominios_pagina` (`pages:read`, só lê) lista os domínios da organização com `id`, `nome`, `pode_publicar` e, quando não pode, o `motivo` (aguardando o DNS, validando, com erro). Não pede argumento e só precisa de `pages:read`; `listar_dominios` (`domains:read`) traz os mesmos domínios com `status` e `tipo`.
2. Escolha um domínio com `pode_publicar`. Para conferir o endereço antes, `verificar_caminho_pagina` (`pages:read`, só lê) recebe `dominio_id` e `caminho` (e `pagina_id`, opcional: a própria página não conta como ocupando) e devolve `disponivel`, `valido` e `ocupado_por`. Só páginas no ar reservam endereço.
3. `publicar_pagina` (`pages:publish`, destrutiva: a página vai para o ar). Exige `pagina_id`; `dominio_id` é opcional (sem ele, vale o domínio escolhido na página).

Os nomes antigos `list_page_domains` e `check_page_path` ainda funcionam, mas use os novos.

Confirmação em dois passos. Sem `codigo_confirmacao` a ferramenta descreve a página e o domínio. Domínio inexistente ou que ainda não pode publicar recusa antes, com o motivo: use `listar_dominios_pagina` e escolha um pronto. Se a leitura do domínio for recusada, a confirmação segue e a publicação confere na hora se ele está ativo e configurado. Mostre página e domínio ao usuário e espere o ok. A segunda chamada repete os mesmos argumentos com `codigo_confirmacao`. 120 segundos, uso único.

- `despublicar_pagina` (`pages:publish`, destrutiva) tira a página do ar e remove os arquivos publicados no domínio. Exige `pagina_id`. Confirmação em dois passos. Sem `codigo_confirmacao` a ferramenta mostra o nome e a URL atual, quando houver. A segunda repete o mesmo `pagina_id` com `codigo_confirmacao`. 120 segundos, uso único.

## Excluir página

`excluir_pagina` (`pages:delete`, destrutiva). Exige `pagina_id`. Se a página tem etapa (`etapa_id`), a etapa é apagada junto. Com contatos nela, passe `mover_contatos_para` com o id de outra etapa da jornada (de `obter_jornada`): sem ele, a primeira chamada recusa e diz quantos contatos há. Para tirar os contatos da jornada (eles continuam em Contatos), passe `remover_contatos: true` no lugar de `mover_contatos_para`: pede também o escopo `contacts:delete`; sem ele, a chamada recusa com o escopo que falta. Sem etapa, nenhum contato muda. Confirmação em dois passos. Sem `codigo_confirmacao` a ferramenta diz o que acontece com a etapa e os contatos. Mostre isso ao usuário. A segunda repete os mesmos argumentos com `codigo_confirmacao`. A resposta traz `contatos_movidos` e `contatos_removidos`. 120 segundos, uso único.

## Formulários externos

O snippet não traz segredo: o envio vai para a rota pública de submit.

- `listar_formularios_externos` (`pages:read`, só lê) lista os da jornada. Exige `jornada_id`. Sem screenshot.
- `obter_formulario_externo` (`pages:read`, só lê) lê um. Exige `formulario_id`. Sem screenshot. A resposta traz `id`, `jornada_id`, `etapa_id`, `no_id`, `nome`, `url`, `tipo`, `texto_botao`, `redirect_url`, `incluir_email`, `ativo`, `envios` e `visitas`.
- `obter_codigo_formulario` (`pages:read`, só lê) devolve o snippet público. Exige `formulario_id`.

- `criar_formulario_externo` (`pages:write`; cria uma etapa na jornada com o nome do formulário; a URL pode pedir screenshot). Exige `jornada_id`, `nome` (até 200) e `url` (a página onde o formulário será usado). Opcionais: `node_id`, `texto_botao` (até 80), `redirect_url` e `incluir_email`. Confirmação em dois passos. Sem `codigo_confirmacao` a ferramenta mostra nome, jornada e URL e avisa que uma etapa será criada. Mostre isso ao usuário. A segunda repete os mesmos argumentos com `codigo_confirmacao`. 120 segundos, uso único.

- `atualizar_formulario_externo` (`pages:write`; URL nova pede screenshot). Exige `formulario_id` e ao menos um campo: `nome`, `url`, `texto_botao`, `redirect_url`, `incluir_email` ou `ativo`. `ativo` falso faz o formulário deixar de aceitar envios. Confirmação em dois passos. A segunda repete os mesmos argumentos com `codigo_confirmacao`. 120 segundos, uso único.

- `excluir_formulario_externo` (`pages:delete`, destrutiva). Exige `formulario_id`. Se o formulário tem etapa, a etapa é apagada junto. Com contatos nela, passe `mover_contatos_para` com o id de outra etapa da jornada: sem ele, a primeira chamada recusa e diz quantos contatos há. Para tirar os contatos da jornada (eles continuam em Contatos), passe `remover_contatos: true` no lugar de `mover_contatos_para`: pede também o escopo `contacts:delete`; sem ele, a chamada recusa com o escopo que falta. Sem etapa, nenhum contato muda. Confirmação em dois passos. A segunda repete os mesmos argumentos com `codigo_confirmacao`. A resposta traz `contatos_movidos` e `contatos_removidos`. 120 segundos, uso único.

## Domínios

Só leitura. `listar_dominios` e `obter_dominio` estão na seção Publicar. Nenhuma das duas pede `codigo_confirmacao`.

Criar domínio, DNS, repetir a configuração e excluir domínio ficam no console (https://console.ockto.ai).

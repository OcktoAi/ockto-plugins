---
name: negocios
description: Consulta e altera negócios (marcas) da organização na Ockto. Cérebro e assistente podem ficar restritos a um negócio.
---

# Negócios

Negócio aqui é a marca da organização, não o valor de um contato.

- `listar_negocios` (`businesses:read`, só lê) lista nome, segmento e status. `busca` opcional. `pagina` (começa em 1) e `limite` (padrão 20, teto 50). A resposta traz `total`, `pagina`, `limite` e `tem_mais`.
- `obter_negocio` (`businesses:read`, só lê) detalha um negócio, com `redes_sociais` e `documento`. Exige `negocio_id`.
- `criar_negocio` (`businesses:write`) exige `nome`. Segmento, descrição, site, ano de fundação, contato, status, `redes_sociais` e `documento` são opcionais.
  - `redes_sociais`: objeto com o link de cada rede (`instagram`, `facebook`, `linkedin`, `tiktok`, `youtube`, `x`). Cada uma recebe o link do perfil (`https://…`) ou, no Instagram, no TikTok e no X, `@usuario`; `null` ou `""` numa rede apaga. Rede desconhecida é recusada.
  - `documento`: `{ tipo: "cnpj" | "cpf" | "outro", numero }`, com ou sem pontuação; CNPJ e CPF têm os dígitos conferidos; `null` apaga. O Assistente IA pode informar o número aos contatos.
  - O logotipo só se envia pelo console.
- `atualizar_negocio` (`businesses:write`) altera só os campos enviados. Exige `negocio_id`. Em `redes_sociais`, o objeto enviado substitui o conjunto: mande também as redes que ficam.
- `excluir_negocio` (`businesses:delete`, destrutiva) apaga a marca de forma permanente. A exclusão é recusada se ainda houver cérebro ou assistente vinculado: desvincule antes (skill `assistentes`). Confirmação em dois passos: sem `codigo_confirmacao` a chamada só descreve; a segunda repete o mesmo `negocio_id` com `codigo_confirmacao`. O código expira em 120 segundos e vale uma vez.

`negocio_id` deste catálogo é o que `criar_cerebro`, `atualizar_cerebro`, `criar_assistente` e `atualizar_assistente` aceitam para restringir a marca.

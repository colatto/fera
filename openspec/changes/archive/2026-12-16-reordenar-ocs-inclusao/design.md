# Design: reordenar-ocs-inclusao

## Context

Conforme descrito em `proposal.md`, `listarOrdensCompra()` (`src/queries/projetos.ts`) consulta `public.v_ordens_compra_administrativo` ordenando apenas por `data_oc` decrescente. Como não há critério secundário, OCs com a mesma data retornam na ordem física das tuplas no PostgreSQL, tornando a posição indefinida (por exemplo, a OC `88825` aparecendo após `88817..88800`).

A view `public.v_ordens_compra_administrativo` já expõe `id`, `numero`, `data_oc`, `registrado_por`, `registrado_em` e `atualizado_em`, e `ordem_compra` não sofre edições ou exclusões pelo fluxo da aplicação — apenas inserções sequenciais via `registrar_ordem_compra` (`id` `generated always as identity` e `registrado_em` `default now()`). `DialogOrdemCompra` (`src/routes/projetos/projeto-detalhe.tsx`) é o único consumidor de `listarOrdensCompra()` no sistema.

## Goals / Non-Goals

**Goals:**

- Garantir ordenação estrita por ordem de inclusão decrescente (mais recente para menos recente) e determinística na consulta de OCs do diálogo **Ordem de compra**.
- Manter zero alterações no banco de dados, preservando todas as OCs cadastradas e suas datas.
- Cobrir todos os projetos com acesso à opção **Vincular existente** a partir de um único ponto.

**Non-Goals:**

- Alterar o rótulo exibido nas opções (`{oc.numero} — {formatarData(oc.data_oc)}`) ou adicionar busca/filtro/paginação ao seletor (atualmente são 422 OCs na base).
- Alterar a view `v_ordens_compra_administrativo`, índices, RPCs ou dados históricos.
- Alterar a ordenação da listagem de projetos ou de qualquer outra consulta do sistema.

## Decisions

### D1 — Ordenação pura por inclusão: `.order("registrado_em", { ascending: false }).order("id", { ascending: false })`

Substituir `.order("data_oc", { ascending: false })` por `.order("registrado_em", { ascending: false }).order("id", { ascending: false })` em `listarOrdensCompra()`.

- **Por quê:** atende literalmente à regra de listar por ordem de inclusão da mais recente para a menos recente e garante que qualquer OC recém-incluída — inclusive com data retroativa ou quando o registro sucede e o vínculo falha — apareça imediatamente no topo do seletor. O critério secundário `id` decrescente assegura determinismo caso duas inserções compartilhem o mesmo timestamp (`now()` é constante dentro de uma mesma transação).
- **Alternativa considerada:** manter `data_oc` como chave primária e usar `registrado_em DESC, id DESC` apenas como desempate. Descartada porque, em cadastros retroativos (375 de 422 OCs na base atual têm `data_oc` anterior à data de inclusão), uma OC recém-incluída ficaria longe do topo, contrariando a proposta de listar por ordem de inclusão.

### D2 — Alteração restrita à consulta no frontend, sem mudança de view ou banco

Realizar a ordenação diretamente na consulta PostgREST em `src/queries/projetos.ts`, sem recriar `public.v_ordens_compra_administrativo`.

- **Por quê:** a view já projeta `registrado_em` e `id` (e o tipo `OrdemCompraAdm` em `src/types/database.types.ts` já os declara). Não há outros consumidores dessa view para listagem ordenada por inclusão, evitando qualquer operação DDL no banco.

### D3 — Invalidação de cache e cobertura dos projetos elegíveis mantidas

`invalidarAposFluxo` (`src/queries/fluxo.ts`) e o tratamento de falha parcial em `DialogOrdemCompra` (`src/routes/projetos/projeto-detalhe.tsx`) já invalidam a chave `["ordens-compra"]`. Como `DialogOrdemCompra` é aberto para qualquer projeto `ENVIADO` (ADM) e consome `listarOrdensCompra()`, a mudança cobre automaticamente todos os projetos elegíveis.

## Risks / Trade-offs

- [Datas exibidas fora de ordem cronológica em cadastros retroativos] → Comportamento esperado e aceito na escolha pela ordem de inclusão: a ordenação prioriza a inclusão mais recente enquanto cada item continua exibindo sua `data_oc` real.
- [Teto padrão de 1.000 linhas do PostgREST em `select("*")`] → Fora do escopo desta mudança (base atual tem 422 OCs); caso o volume venha a ultrapassar 1.000 OCs no futuro, será necessário introduzir busca/paginação dedicada no seletor.

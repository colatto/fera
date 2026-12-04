# Design

## Context

Ver proposal.md — Why. Estado atual relevante, conferido no projeto remoto:

- `projeto.centro_custo varchar(100)` anulável, com o índice único `projeto_centro_custo_unico`. É índice avulso: não sustenta FK nem constraint, e nenhuma consulta do app filtra ou ordena por centro de custo — só o projeta.
- `vincular_ordem_compra(p_projeto, p_oc, p_centro default null)`: exige ADM e status `ENVIADO`, normaliza com `btrim` (vazio -> null) e executa `update projeto set ordem_compra_id, centro_custo, status = 'OC_REGISTRADA'` dentro de um bloco com `exception when unique_violation`, que levanta "Centro de custo já pertence a outro projeto". Em seguida grava o evento da transição `ENVIADO -> OC_REGISTRADA`.
- As demais chaves únicas de `projeto` são `(ano, numero)` e `codigo_pasta`, não tocadas por esse `update`. Os dois triggers da tabela (`projeto_atualizado` e `projeto_protegido`) não levantam `unique_violation`.
- `alterar_status_projeto` limpa `centro_custo` na reversão `OC_REGISTRADA -> ENVIADO`. Não muda nesta change.
- Frontend: `DialogOrdemCompra` envia o centro de custo nos dois modos pela mesma RPC e exibe a mensagem do banco no toast. O diálogo "Cancelar vínculo de OC" afirma que o centro de custo "fica livre para outros projetos".
- Dados: 622 projetos com centro de custo, dos quais quatro com sufixo " - 1" (os únicos com espaço). 14 OCs atendem mais de um projeto, uma delas 65.
- Restrições: banco somente via MCP Supabase; `banco.sql` é referência declarativa; sem testes automatizados — verificação por `npm run build` (`tsc -b`) e validação direta no banco.

## Goals / Non-Goals

**Goals:**
- Remover do banco a unicidade global do centro de custo e, com ela, a recusa de centro de custo repetido no vínculo.
- Corrigir os quatro centros de custo com sufixo " - 1".
- Manter intacto todo o resto do contrato do centro de custo.

**Non-Goals:**
- Nenhuma unicidade substituta (por OC, por cliente, por operadora).
- O centro de custo não volta a ser atributo da OC e não ganha cadastro próprio.
- Nenhuma edição de centro de custo após o vínculo.
- Nenhuma normalização do texto além do `btrim` vigente.

## Decisions

1. **Derrubar o índice sem substituto.** `drop index public.projeto_centro_custo_unico`. O índice não tem dependentes e nada consulta por centro de custo, então a queda não tem efeito colateral. Alternativa considerada: unicidade por OC, `unique (ordem_compra_id, centro_custo)` — rejeitada na exploração. Os dois pares de contorno conhecidos estão dentro da mesma OC 77439: a regra não resolveria o caso real e manteria uma restrição que o negócio não pede. Unicidade por cliente foi descartada pelo mesmo motivo.

2. **Remover o tratamento de `unique_violation`, não mantê-lo por precaução.** Sem o índice, o `update` do vínculo não pode violar chave única de `projeto`; o bloco seria inalcançável e, se um dia disparasse, reportaria a causa errada. `create or replace function` preserva a assinatura `(bigint, bigint, varchar)` e, com ela, os grants — nada a reemitir. Alternativa considerada: manter o bloco como defesa em profundidade — rejeitada por afirmar uma regra que deixou de existir.

3. **Um único migration, na ordem índice, função, dados.** Aplicado numa transação pelo MCP: não há estado intermediário visível. O índice sai antes da correção porque dois dos quatro valores corrigidos criam duplicata e falhariam nele. Alternativa considerada: um migration por passo, como na change `centro-custo-no-projeto` — rejeitada porque lá havia conferência entre os passos da migração de dados; aqui os valores são uma lista fechada.

4. **Correção de dados como quatro `update` explícitos, um por projeto, guardados pelo valor antigo.** `update public.projeto set centro_custo = '<novo>' where codigo_pasta = '<código>' and centro_custo = '<antigo>'`. A guarda torna a operação idempotente e impede sobrescrever um valor que entretanto tenha mudado.

   | Projeto | OC | Antigo | Novo |
   |---|---|---|---|
   | F-2026-0389 | 77439 | `SN_BTGSH2 - 1` | `SN_BTGSH2` |
   | F-2026-0419 | 77439 | `SN_BTGSH0 - 1` | `SN_BTGSH0` |
   | F-2026-0480 | 81011 | `RSLSH - 1` | `RSLSH` |
   | F-2026-0531 | 81026 | `MGEFC - 1` | `MGEFC` |

   Alternativa considerada: um `regexp_replace` genérico sobre a tabela — rejeitado porque reescreveria silenciosamente qualquer código futuro com sufixo " - N"; a correção é uma lista fechada, decidida com o usuário.

   - **Sem evento na linha do tempo.** É correção de dado fora do fluxo, não operação do fluxo: a imutabilidade do centro de custo após o vínculo segue valendo para as operações do fluxo e não é violada. Mesmo padrão da migração anterior; o enum de eventos não tem tipo para isso e criar um ampliaria a change.
   - **`atualizado_em` avança nas quatro linhas** (trigger `fn_atualizar_timestamp`). Sem efeito visível: o frontend não exibe nem ordena por `atualizado_em`.

5. **Frontend: uma frase.** Em `src/routes/projetos/projeto-detalhe.tsx`, a descrição do diálogo "Cancelar vínculo de OC" troca "e o centro de custo fica livre para outros projetos" por "e o centro de custo é removido do projeto". O diálogo "Ordem de compra" não muda: o campo continua opcional e passa a aceitar qualquer texto, sem aviso adicional. Tipos, queries, views, linha do tempo, CSV e card "Financeiro" não mudam — a assinatura da RPC e as projeções são as mesmas.

6. **Validação funcional sem testes automatizados.** A RPC exige um ADM autenticado. Pelo MCP, a chamada é feita em transação revertida, com `set local request.jwt.claims` apontando para um ADM ativo: `auth.uid()` lê `request.jwt.claim.sub` ou `request.jwt.claims ->> 'sub'` (conferido no remoto). O `rollback` desfaz vínculo, status e evento; a única marca é uma lacuna na sequência de `evento_projeto`.

7. **`banco.sql` como última tarefa de banco.** Remover a linha do índice e o bloco de exceção, espelhando o remoto.

## Risks / Trade-offs

- [Porta de mão única: depois de existirem centros de custo repetidos, restaurar a unicidade exige limpar os dados antes] → decisão do usuário (opção A); registrada aqui e no rollback.
- [Os destinos de F-2026-0480 e F-2026-0531 são inferidos: o código-base não existe hoje na base] → `update` guardado pelo valor antigo e tabela de valores antigos neste design; se o código real for outro, são dois `update` pontuais.
- [`atualizado_em` avança em quatro projetos `PAGO`] → aceito; sem uso no frontend.
- [Ordem de deploy livre entre banco e frontend] → não há acoplamento funcional, a assinatura não muda. Com o banco aplicado e o frontend antigo, a frase "fica livre para outros projetos" fica temporariamente imprecisa, sem efeito funcional.
- [Texto livre permite variantes quase iguais de um mesmo código] → segue como antes; os quatro sufixos conhecidos saem na correção.

## Migration Plan

1. Conferir que o MCP Supabase está conectado ao projeto correto. Pré-checagem por `select`: o índice existe; as quatro linhas têm os valores antigos da tabela; nenhum outro centro de custo casa com ` - [0-9]+$`.
2. Aplicar um único migration pelo MCP: `drop index`; `create or replace function vincular_ordem_compra` sem o bloco de exceção; os quatro `update` guardados. Se qualquer passo falhar, nada deve ter sido aplicado.
3. Conferir por `select`: o índice não consta de `pg_indexes`; `pg_get_functiondef` de `vincular_ordem_compra` não contém `unique_violation`; as quatro linhas têm os valores novos; a contagem de centros de custo com sufixo ` - [0-9]+$` é zero.
4. Validar a RPC em transação revertida (decisão 6): o vínculo com centro de custo já usado em outro projeto retorna sem erro e o projeto vai a `OC_REGISTRADA` com o centro gravado.
5. Atualizar `banco.sql`, a frase do diálogo e rodar `npm run build`.

Rollback: `banco.sql` no commit anterior traz o corpo antigo da função e a linha do índice. Para restaurar a unicidade, devolver primeiro os quatro valores antigos (tabela da decisão 4) — os dois primeiros corrigidos são duplicatas — e tratar também os centros de custo repetidos que usuários tiverem criado depois; só então recriar o índice e a função antiga. Reverter apenas a função ou a frase do diálogo não depende dos dados.

## Open Questions

Nenhuma.

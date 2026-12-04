# Tasks

## 1. Banco — migration único (MCP Supabase)

- [x] 1.1 Pré-checagem por `select`: `projeto_centro_custo_unico` existe em `pg_indexes`; as quatro linhas (F-2026-0389, F-2026-0419, F-2026-0480, F-2026-0531) têm os valores antigos da tabela da decisão 4; nenhum outro centro de custo casa com ` - [0-9]+$`. Verificar que as três consultas retornam exatamente o esperado antes de prosseguir.
- [x] 1.2 Aplicar um único migration via MCP: `drop index public.projeto_centro_custo_unico`; `create or replace function public.vincular_ordem_compra` com a mesma assinatura, mesmos guards e evento, sem o bloco `exception when unique_violation`; os quatro `update` guardados por `codigo_pasta` e valor antigo. Verificar que o migration aplica sem erro.
- [x] 1.3 Conferência pós-migração por `select`: o índice não consta de `pg_indexes`; `pg_get_functiondef` de `vincular_ordem_compra` não contém `unique_violation`; as quatro linhas exibem os valores novos; a contagem de centros de custo com sufixo ` - [0-9]+$` é zero.
- [x] 1.4 Validar a RPC em transação revertida: com `set local request.jwt.claims` de um ADM ativo, chamar `vincular_ordem_compra` num projeto em `ENVIADO` informando centro de custo já gravado em outro projeto — retorno sem erro, projeto a `OC_REGISTRADA` com o centro gravado e evento na linha do tempo; `rollback` desfaz tudo.

## 2. Referência declarativa

- [x] 2.1 Atualizar `banco.sql`: remover a linha do índice `projeto_centro_custo_unico` e o bloco `begin ... exception when unique_violation ... end;` de `vincular_ordem_compra`, deixando o `update` direto, idêntico ao remoto. Verificar por leitura do arquivo que não resta menção ao índice nem ao tratamento de violação.

## 3. Frontend

- [x] 3.1 Em `src/routes/projetos/projeto-detalhe.tsx`, trocar na descrição do diálogo "Cancelar vínculo de OC" o trecho "e o centro de custo fica livre para outros projetos" por "e o centro de custo é removido do projeto". Verificar com `grep` que a frase antiga não resta no arquivo.
- [x] 3.2 Rodar `npm run build` (`tsc -b`) sem erros e checar manualmente no app: vínculo com centro de custo já usado em outro projeto é aceito nos modos "Vincular existente" e "Registrar nova", sem toast de duplicidade; o diálogo "Cancelar vínculo de OC" exibe a nova frase.

## Workflow follow-up

- Archive a change após as verificações acima e o commit, conforme o fluxo do projeto.

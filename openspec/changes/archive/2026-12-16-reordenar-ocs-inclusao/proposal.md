# Proposal: reordenar-ocs-inclusao

## Why

Na tela Projetos, ao abrir um projeto em status `ENVIADO` (por exemplo `F-2026-0831`) e acessar **Ordem de compra → Vincular existente**, o seletor **Selecione a OC** lista atualmente as ordens de compra apenas por `data_oc` decrescente. Quando várias OCs compartilham a mesma data — como as 19 OCs registradas em `15/12/2026` — a ordem entre elas fica indefinida pelo banco, fazendo com que a última OC incluída (`88825`) apareça no meio da lista (depois de `88817`, `88816`, ..., `88800`), dificultando a localização da OC desejada.

## What Changes

- A listagem de ordens de compra exibida no seletor **Selecione a OC** (modo **Vincular existente** do diálogo **Ordem de compra**) passa a ordenar por **ordem de inclusão no sistema, da mais recente para a menos recente** (`registrado_em` decrescente com `id` decrescente como critério determinístico de desempate), em vez de `data_oc` decrescente.
- A nova ordenação vale para **todos os projetos com acesso à opção Vincular existente** (projetos com status `ENVIADO` no perfil ADM), sem alterar a exibição do rótulo de cada opção (`{numero} — {data_oc}`).
- **Sem alteração no banco de dados**: a view `public.v_ordens_compra_administrativo` já expõe `registrado_em` e `id`, e todas as OCs já cadastradas e suas datas permanecem intactas.

## Capabilities

### New Capabilities

(nenhuma)

### Modified Capabilities

- `fluxo-projetos`: passa a definir explicitamente a ordenação da lista de ordens de compra no modo **Vincular existente** do diálogo **Ordem de compra** por ordem de inclusão decrescente (mais recente para a menos recente), aplicável a todos os projetos com acesso à vinculação.

## Impact

- **Frontend**: alteração pontual em `src/queries/projetos.ts` (`listarOrdensCompra`), único ponto de consulta das OCs para `DialogOrdemCompra` em `src/routes/projetos/projeto-detalhe.tsx`. Nenhum componente visual, tipo TypeScript ou invalidação de cache precisa mudar.
- **Banco de dados**: nenhuma alteração de schema, view, RPC, RLS ou dados existentes.
- **Verificação**: build de produção (`npm run build`) e conferência na tela Projetos com projeto em `ENVIADO` (ex.: `F-2026-0831`) confirmando que a OC `88825` aparece antes de `88817`, `88816`, `88815`, `88814`, `88813`, `88812`, `88811`, `88810`, `88809` etc.

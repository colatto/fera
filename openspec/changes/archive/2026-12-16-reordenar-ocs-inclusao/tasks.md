# Tasks

## 1. Consulta de ordens de compra

- [x] 1.1 Atualizar `listarOrdensCompra()` em `src/queries/projetos.ts` substituindo `.order("data_oc", { ascending: false })` por `.order("registrado_em", { ascending: false }).order("id", { ascending: false })` e atualizar o comentário adjacente para documentar a ordenação por inclusão decrescente (spec `fluxo-projetos`, decisão D1); verificar por busca no código que `listarOrdensCompra()` é o único ponto de ordenação do seletor de OCs e que `npm run build` (`tsc -b && vite build`) conclui sem erros.

## 2. Verificação integrada

- [x] 2.1 Validar via consulta somente leitura no MCP Supabase sobre `public.v_ordens_compra_administrativo` (`order by registrado_em desc, id desc`) que a OC `88825` (`15/12/2026`) aparece antes de `88817`, `88816`, `88815`, `88814`, `88813`, `88812`, `88811`, `88810`, `88809` e demais OCs de `15/12/2026`, com o total de OCs cadastradas e suas datas preservados sem alteração no banco.
- [x] 2.2 Verificar na interface (tela Projetos → projeto `ENVIADO`, ex.: `F-2026-0831` → **Ordem de compra** → **Vincular existente** → **Selecione a OC**, e um segundo projeto `ENVIADO` para confirmar abrangência) que a OC `88825` aparece antes de `88817..88800` e que as opções mantêm o rótulo `{numero} — {data_oc}`.

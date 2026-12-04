# Proposal

## Why

A unicidade global do centro de custo — regra "um mesmo centro de custo pertence a no máximo um projeto", imposta pelo índice `projeto_centro_custo_unico` — faz o diálogo "Ordem de compra" recusar, nos modos "Vincular existente" e "Registrar nova", qualquer centro de custo já gravado em outro projeto. O negócio reutiliza o mesmo centro de custo em mais de uma ordem de compra, e a regra passou a ser contornada à mão: a base tem quatro centros de custo gravados com sufixo " - 1" (os únicos com espaço entre os 622 existentes), dois deles dentro de uma mesma OC.

## What Changes

- **Regra do centro de custo (banco):** removida a unicidade global. Um projeto continua tendo no máximo um centro de custo, mas um mesmo centro de custo pode ser gravado em quantos projetos for preciso — na mesma OC ou em OCs diferentes. Nenhuma unicidade substitui a anterior.
- `vincular_ordem_compra` deixa de recusar centro de custo repetido: o bloco que capturava `unique_violation` e levantava "Centro de custo já pertence a outro projeto" é removido. A assinatura `(p_projeto, p_oc, p_centro default null)` não muda — não é alteração rompedora.
- Diálogo "Ordem de compra": o campo "Centro de custo (opcional)" passa a aceitar, em ambos os modos, centro de custo já usado em outro projeto. O campo em si não muda.
- Diálogo "Cancelar vínculo de OC": a descrição deixa de afirmar que o centro de custo "fica livre para outros projetos".
- Correção de dados (decisão fechada): os quatro centros de custo com sufixo " - 1" voltam ao código-base.
  - F-2026-0389: `SN_BTGSH2 - 1` -> `SN_BTGSH2`
  - F-2026-0419: `SN_BTGSH0 - 1` -> `SN_BTGSH0`
  - F-2026-0480: `RSLSH - 1` -> `RSLSH`
  - F-2026-0531: `MGEFC - 1` -> `MGEFC`

  Nos dois primeiros o destino é confirmado por um projeto-irmão da mesma OC 77439 que já usa o código-base (F-2026-0386 e F-2026-0418). Nos dois últimos o código-base não existe hoje na base: o destino é a remoção do sufixo.
- **Inalterado:** o centro de custo continua atributo do projeto (não volta à OC); continua opcional, imutável enquanto a OC estiver vinculada e limpo na reversão de OC; `registrar_ordem_compra` continua sem centro de custo; views, projeções, linha do tempo, CSV e card "Financeiro" não mudam.
- `banco.sql` atualizado como referência declarativa; toda alteração de banco exclusivamente via MCP Supabase.

## Capabilities

### New Capabilities

(nenhuma)

### Modified Capabilities

- `fluxo-projetos`: dois requisitos removidos e substituídos por equivalentes com a regra nova, e um modificado.
  - REMOVED "Centro de custo pertence ao projeto" -> ADDED "Centro de custo do projeto reutilizável": sai a exclusividade — um centro de custo em no máximo um projeto, garantida por índice único —; o centro de custo continua atributo do projeto, agora reutilizável em quantos projetos for preciso.
  - REMOVED "Vínculo de ordem de compra aplica o centro de custo do projeto" -> ADDED "Vínculo de ordem de compra grava o centro de custo do projeto": sai a falha de vínculo por centro de custo duplicado; o vínculo transacional e a imutabilidade após o vínculo permanecem.
  - MODIFIED "Reversão de OC para enviado": deixa de tratar a reversão como liberação do centro de custo para outros projetos; a limpeza afeta somente o projeto revertido.

## Impact

- **Banco (via MCP Supabase):** `drop index projeto_centro_custo_unico`; `vincular_ordem_compra` recriada sem o tratamento de `unique_violation`; atualização pontual das quatro linhas. Sem mudança de assinatura, RLS, views, grants ou triggers.
- **Frontend:** `src/routes/projetos/projeto-detalhe.tsx` (descrição do diálogo "Cancelar vínculo de OC"). `src/queries/fluxo.ts` e `src/types/database.types.ts` não mudam.
- **Dados:** quatro centros de custo corrigidos em projetos `PAGO`; `atualizado_em` desses quatro projetos avança pela trigger de timestamp.
- **Specs:** `fluxo-projetos` (três requisitos MODIFIED). `consulta-projetos` exibe o centro de custo do projeto sem impor unicidade e não muda.

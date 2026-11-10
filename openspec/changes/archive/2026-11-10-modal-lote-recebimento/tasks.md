# Tasks

## 1. Cap de viewport no DialogContent base

- [x] 1.1 Em `src/components/ui/dialog.tsx`, adicionar `max-h-[calc(100dvh-2rem)]` e `overflow-y-auto` às classes do `DialogContent` (Decisão 1 do design) e verificar que `npm run build` passa sem erros de tipo

## 2. Modal do lote com rodapé persistente

- [x] 2.1 Em `src/routes/projetos/dialog-lote.tsx`, converter o `DialogContent` para `flex flex-col` com o cap de altura, marcar o header com `shrink-0`, envolver data de emissão + linhas + "Adicionar item" em wrapper `flex-1 min-h-0 overflow-y-auto flex flex-col gap-3` e manter o `DialogFooter` como irmão do wrapper (Decisão 2 do design); verificar que `npm run build` passa sem erros de tipo
- [x] 2.2 Verificar a modal do lote no navegador (`npm run dev`, perfil ADM, listagem de projetos): com lote de ~20 linhas em viewport baixa (ex.: ~700 px de altura via devtools), a área de conteúdo rola internamente e "Voltar" e "Confirmar lote" permanecem visíveis e acionáveis a cada instante; o ✕ do cabeçalho permanece visível; "Adicionar item", validação inline de valor, pre-fill com o saldo e liberação de nota ao remover linha seguem funcionando como antes (regras de `fluxo-projetos` inalteradas)

## 3. Verificação integrada

- [x] 3.1 Abrir as demais modais do sistema (cadastros de clientes/operadoras/tipos, usuários, detalhe do projeto — ações novas, editar, pasta local, OC, nota e recebimento) e confirmar que nenhuma mudou de comportamento com o cap da base
- [x] 3.2 Rodar `npm run build` e confirmar build limpo

## Workflow follow-up

- Arquivar o change após os requisitos de revisão do projeto serem atendidos (`/opsx:archive`).
- Verificar o resultado arquivado.

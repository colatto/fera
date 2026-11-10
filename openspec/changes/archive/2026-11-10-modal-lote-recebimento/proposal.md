# Proposal

## Why

Na modal "Lote de recebimentos", quando o ADM adiciona muitos itens (ou usa viewport baixa), o conteúdo cresce além da altura da tela e os botões "Voltar" e "Confirmar lote" saem da caixa do diálogo — sem possibilidade de rolagem, pois o scroll do body fica travado enquanto a modal está aberta. O lote fica impossível de confirmar ou abandonar. A spec `interface-web` já exige essa contenção no requisito "Integridade de modais com conteúdo longo" (cenário "Múltiplos itens permanecem contidos" promete rodapé dentro da caixa), mas a implementação cobriu apenas o eixo horizontal: o eixo vertical ficou sem mecanismo.

## What Changes

- Limitar o componente base `DialogContent` à altura da viewport, com rolagem interna (`max-h` + `overflow-y-auto`) — rede de segurança para todas as modais do sistema.
- Reestruturar a modal do lote em coluna flexível: área de conteúdo (data, linhas, "Adicionar item") rola internamente e o rodapé ("Voltar" / "Confirmar lote") permanece fixo e visível fora da área rolável.
- Amendar o requisito "Integridade de modais com conteúdo longo" em `interface-web` para explicitar o mecanismo vertical: modal limitada à viewport, área de conteúdo rolável e ações do rodapé permanentemente visíveis quando o conteúdo excede a altura disponível.

## Capabilities

### New Capabilities

(nenhuma)

### Modified Capabilities

- `interface-web`: o requisito "Integridade de modais com conteúdo longo" passa a exigir explicitamente a contenção vertical — modais com conteúdo mais alto que a viewport são limitadas à altura disponível, rolam o conteúdo internamente e mantêm as ações do rodapé sempre visíveis; a modal do lote é o caso canônico, com cenário novo para lote extenso em viewport baixa.

## Impact

- **Código**: `src/components/ui/dialog.tsx` (classes do `DialogContent`) e `src/routes/projetos/dialog-lote.tsx` (estrutura de layout). Nenhuma outra modal é reescrita.
- **Comportamento**: exclusivamente de layout/UX — nenhum fluxo, RPC, dado ou regra de negócio do lote muda (requisitos de `fluxo-projetos` permanecem intactos). As demais modais do sistema (cadastros, usuários, detalhe do projeto) são formulários curtos e ficam inalteradas na prática; o cap na base é inerte para elas.
- **Sem alteração de banco**: nenhuma operação no Supabase (schema, RPC, RLS) é necessária.

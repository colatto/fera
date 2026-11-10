# Design

## Context

O `DialogContent` base (`src/components/ui/dialog.tsx:64`) é um elemento `fixed` centralizado (`top-1/2 -translate-y-1/2`) sem `max-h` nem mecanismo de rolagem. Enquanto a modal está aberta o Radix trava o scroll do body, então conteúdo mais alto que a viewport transborda para cima e para baixo sem ser alcançável — nem por rolagem, nem por foco via teclado. A modal do lote (`src/routes/projetos/dialog-lote.tsx:166-251`) empilha linhas dinâmicas (select + data + valor + remover) e é a única do sistema com conteúdo potencialmente ilimitado; as demais 7 modais que usam `DialogContent` são formulários curtos. A contenção horizontal já existe (`sm:max-w-2xl`, `min-w-0`, truncamento); a vertical não. Ver proposal.md — Why.

## Goals / Non-Goals

**Goals:**

- "Voltar" e "Confirmar lote" visíveis e acionáveis em qualquer quantidade de linhas e qualquer viewport suportada.
- Regra geral de contenção vertical estruturalmente verdadeira para toda modal nova (requisito "Integridade de modais com conteúdo longo").
- Preservar integralmente o comportamento do lote (regras de `fluxo-projetos` intocadas).

**Non-Goals:**

- Redesenhar as demais modais (cadastros, usuários, detalhe do projeto): o cap da base basta para elas.
- Comportamento "sticky" para o botão "Adicionar item" (fica no fim da área rolável — ver Decisão 3).
- Substituir a modal do lote por página dedicada ou sheet.
- Qualquer alteração de banco, RPC ou regra de negócio.

## Decisions

### 1. Cap de viewport na base `DialogContent` (rede de segurança)

`DialogContent` recebe `max-h-[calc(100dvh-2rem)]` + `overflow-y-auto`.

- **Por quê**: a spec diz "toda modal"; um cap na base torna a regra estrutural, cobrindo modais futuras sem decisão por caso. O `calc(100dvh-2rem)` espelha o padrão já usado na largura (`max-w-[calc(100%-2rem)]`, mesmas 2rem de margem).
- **Alternativas consideradas**: cap só na modal do lote (recusado — a próxima modal alta recidiva); flex container no portal pai (recusado — o `DialogPrimitive.Content` é um elemento `fixed` portado, sem pai estruturável para distribuir altura).
- Com o cap, em modal genérica alta tudo rola junto — o rodapé deixa de estar visível durante a rolagem, mas volta a ficar **alcançável**, o que elimina o estado de travamento atual. A visibilidade permanente do rodapé é garantida apenas na modal do lote (Decisão 2), exatamente como o delta da spec distingue os dois níveis.
- Efeito colateral aceito: nas modais genéricas em que a rolagem atuar, o botão ✕ (absoluto no topo do conteúdo) rola junto; header + ✕ permanecem fixos na modal do lote.

### 2. Modal do lote: coluna flex com rodapé persistente

`DialogContent` do lote passa a `flex flex-col max-h-[calc(100dvh-2rem)]`; header com `shrink-0`; corpo atual (data de emissão + linhas + "Adicionar item") vira wrapper `flex-1 min-h-0 overflow-y-auto flex flex-col gap-3`; `DialogFooter` permanece irmão do wrapper, fora da área rolável.

- **Por quê**: com o rodapé como irmão do scroll, "Voltar" e "Confirmar lote" ficam permanentemente visíveis durante a rolagem das linhas — o usuário confere o lote e confirma sem ir e voltar. Os `-mx-4 -mb-4` do `DialogFooter` continuam válidos sobre o `p-4` do pai, estendendo o rodapé até as bordas inferiores.
- **Alternativa considerada**: rodapé `sticky bottom-0` dentro do próprio scroll container (recusado — exige trucagem de sombra/fundo contra o conteúdo que passa por trás e interage mal com as margens negativas; irmão de flex é mais simples e garante ausência de oclusão).
- A troca de `grid` para `flex` é override por `className` nesta modal; a base continua `grid` para as demais.

### 3. "Adicionar item" permanece no fim da área rolável (premissa)

Novas linhas surgem imediatamente antes do botão, no fim da lista — comportamento natural de formulário repetível, sem duplicar âncoras de navegação. Se a experiência com lotes muito grandes indicar o contrário, torná-lo fixo no pé da lista é polimento isolado, sem impacto na spec.

### 4. Selects e datas não exigem tratamento adicional

`SelectContent` do Radix renderiza em portal, fora do scroll container — nada é clipado. Os inputs de data são nativos. Nenhuma adaptação prevista.

## Risks / Trade-offs

- [Alguma modal existente ficar mais alta que a viewport e passar a rolar] → Auditoria das 7 modais restantes indica formulários curtos; tarefa de verificação inclui abrir as principais modais após o cap para confirmar inércia.
- [`dvh` sem suporte em browser antigo derruba o `max-h` (volta ao comportamento atual)] → Público é desktop Windows com browsers modernos; degradação é para o estado de hoje, não para algo pior.
- [Margens negativas do `DialogFooter` em coluna flex] → Padrão idêntico ao atual sobre `p-4`; verificação visual da tarefa 3 cobre bordas e arredondamento.
- [Dupla barra de rolagem] → Uma única scroll container por construção (apenas o wrapper do corpo).

## Migration Plan

Mudança exclusivamente de front-end, sem dados nem contrato de API: deploy pelo build/commit normal; rollback por revert do commit.

## Open Questions

Nenhuma.

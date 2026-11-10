# Spec Delta

## MODIFIED Requirements

### Requirement: Integridade de modais com conteúdo longo
Toda modal da interface MUST manter todo o próprio conteúdo — campos, rótulos, valores selecionados e ações do rodapé — dentro dos limites da caixa do diálogo, em qualquer viewport suportado. Quando um rótulo ou valor selecionado exceder o espaço disponível, a interface MUST truncá-lo com indicação visual de corte em vez de expandir a modal, deslocar campos para fora da caixa ou sobrepor elementos. Quando o conteúdo de qualquer modal exceder a altura disponível da viewport, a modal MUST ser limitada a essa altura e o conteúdo excedente MUST ser alcançado por rolagem interna da própria modal, sem mover nem redimensionar a caixa, e as ações do rodapé MUST permanecer acessíveis. Na modal de confirmação de recebimentos em lote, o rodapé com "Voltar" e "Confirmar lote" MUST permanecer permanentemente visível enquanto o conteúdo — data de emissão, linhas do lote e "Adicionar item" — rola internamente. A modal de confirmação de recebimentos em lote MUST ser apresentada em largura ampliada em relação às modais padrão do sistema, comportando na mesma linha do item a nota selecionada, a data e o valor.

#### Scenario: Seleção de nota mantém a modal do lote íntegra
- **WHEN** o ADM abre "Lote de recebimentos", adiciona um item e seleciona uma nota com rótulo longo (pasta, número da nota e saldo)
- **THEN** o seletor da nota, a data, o valor e o botão de remover permanecem dentro da caixa da modal, o rodapé segue inteiro dentro dela e o rótulo da nota selecionada é truncado com reticências

#### Scenario: Múltiplos itens permanecem contidos
- **WHEN** o ADM adiciona vários itens ao lote e seleciona notas em todos
- **THEN** cada linha permanece contida na modal, sem empurrar as demais linhas nem o rodapé para fora da caixa

#### Scenario: Largura ampliada da modal de lote
- **WHEN** o ADM abre a modal de confirmação de recebimentos em lote em janela de computador
- **THEN** a modal é apresentada com largura ampliada em relação às modais padrão do sistema, exibindo nota, data e valor lado a lado na mesma linha

#### Scenario: Rodapé acessível com lote extenso em viewport baixa
- **WHEN** o ADM adiciona itens em quantidade suficiente para o conteúdo da modal do lote exceder a altura da viewport (ex.: muitas notas na mesma data de emissão, em tela baixa)
- **THEN** a modal é limitada à altura da viewport, a área de conteúdo (data de emissão, linhas do lote e "Adicionar item") rola internamente e "Voltar" e "Confirmar lote" permanecem visíveis e acionáveis a cada instante, sem exigir rolagem

#### Scenario: Modal alta limitada à viewport
- **WHEN** qualquer modal da interface tem conteúdo mais alto que a altura disponível da viewport
- **THEN** a caixa da modal é limitada a essa altura, sem transbordar a tela, e o conteúdo excedente é alcançado por rolagem interna da modal, permanecendo as ações do rodapé acessíveis

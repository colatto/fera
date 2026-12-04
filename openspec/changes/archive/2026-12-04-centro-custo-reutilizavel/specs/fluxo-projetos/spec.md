# Spec Delta

## REMOVED Requirements

### Requirement: Centro de custo pertence ao projeto
**Reason**: A regra de exclusividade — um mesmo centro de custo pertencente a no máximo um projeto, garantida pelo índice `projeto_centro_custo_unico` — deixa de existir: o negócio reutiliza o mesmo centro de custo em mais de uma ordem de compra, e a recusa transacional de centro de custo repetido é substituída pela aceitação.
**Migration**: O índice `projeto_centro_custo_unico` é derrubado no banco e os centros de custo gravados com sufixo de contorno (" - 1") voltam ao código-base. A regra vigente passa a ser o requisito "Centro de custo do projeto reutilizável" deste delta.

### Requirement: Vínculo de ordem de compra aplica o centro de custo do projeto
**Reason**: A falha de vínculo por centro de custo duplicado deixa de existir: sem a unicidade, a RPC `vincular_ordem_compra` aceita qualquer centro de custo e o tratamento de `unique_violation` sai da função. O restante do requisito — vínculo e centro de custo numa única transação, imutabilidade após o vínculo — sobrevive no requisito novo.
**Migration**: `vincular_ordem_compra` é recriada sem o bloco de exceção, com a mesma assinatura e os mesmos guards. A regra vigente passa a ser o requisito "Vínculo de ordem de compra grava o centro de custo do projeto" deste delta.

## ADDED Requirements

### Requirement: Centro de custo do projeto reutilizável
O centro de custo MUST ser um atributo do projeto — um projeto MUST ter no máximo um centro de custo, e múltiplos projetos sem centro de custo são permitidos. Um mesmo centro de custo MUST poder ser gravado em mais de um projeto, na mesma ordem de compra ou em ordens de compra diferentes: nenhum centro de custo é exclusivo de um projeto e o banco MUST NOT impor unicidade de centro de custo entre projetos. A ordem de compra MUST NOT carregar centro de custo: o registro de ordem de compra (`registrar_ordem_compra`) MUST NOT aceitar centro de custo, e a ordem de compra vinculada a vários projetos não define o centro de custo de nenhum deles.

#### Scenario: Projeto sem centro de custo
- **WHEN** um projeto é criado e enviado sem que um centro de custo seja informado
- **THEN** o projeto permanece sem centro de custo e o fluxo de ordem de compra funciona normalmente

#### Scenario: Mesmo centro de custo em projetos de ordens de compra diferentes
- **WHEN** o ADM informa no diálogo "Ordem de compra" um centro de custo já gravado em projeto vinculado a outra ordem de compra
- **THEN** a informação é aceita e o centro de custo passa a constar nos dois projetos

#### Scenario: Mesmo centro de custo em projetos da mesma ordem de compra
- **WHEN** o ADM informa no diálogo "Ordem de compra" um centro de custo já gravado em outro projeto vinculado à mesma ordem de compra
- **THEN** a informação é aceita e o centro de custo passa a constar nos dois projetos

#### Scenario: Registro de ordem de compra sem centro de custo
- **WHEN** o ADM registra uma nova ordem de compra pelo modo "Registrar nova"
- **THEN** a ordem é criada sem centro de custo — o campo do diálogo pertence ao projeto e é aplicado no vínculo

### Requirement: Vínculo de ordem de compra grava o centro de custo do projeto
`vincular_ordem_compra` MUST aceitar um centro de custo opcional e aplicar vínculo da OC e centro de custo do projeto numa única transação, somente para projeto em status `ENVIADO`: em caso de sucesso, o projeto passa a `OC_REGISTRADA` com a OC vinculada e o centro de custo gravado no projeto, com o evento correspondente na linha do tempo; em caso de falha de qualquer etapa, nada é aplicado. O centro de custo informado MUST ser aceito ainda que já esteja gravado em outro projeto — a repetição de centro de custo não é falha de vínculo. O centro de custo gravado no vínculo MUST ser imutável enquanto a OC permanecer vinculada: nenhuma operação do fluxo MUST alterá-lo ou removê-lo, e a única remoção é a reversão de OC para `ENVIADO` (requisito "Reversão de OC para enviado"), que desvincula a OC e limpa o centro de custo do projeto na mesma transação. Quando o registro da nova OC succeed e a vinculação subsequente falha, a OC registrada MUST permanecer disponível para vinculação posterior pelo modo "Vincular existente".

#### Scenario: Vincular existente com centro de custo
- **WHEN** o ADM, no diálogo de ordem de compra de um projeto em `ENVIADO`, escolhe o modo "Vincular existente", seleciona uma OC, informa um centro de custo e confirma
- **THEN** a OC é vinculada e o centro de custo é gravado no projeto numa única transação, o detalhe passa a exibir `OC_REGISTRADA` com o evento na linha do tempo, e o CC informado aparece associado ao projeto

#### Scenario: Vincular existente sem centro de custo
- **WHEN** o ADM vincula uma OC existente sem informar centro de custo
- **THEN** o vínculo ocorre normalmente e o projeto permanece sem centro de custo

#### Scenario: Registrar nova com centro de custo no mesmo campo
- **WHEN** o ADM registra uma nova ordem de compra informando o centro de custo no campo único do diálogo
- **THEN** a OC é criada sem centro de custo e o vínculo subsequente grava o centro de custo no projeto — o comportamento é o mesmo do modo "Vincular existente"

#### Scenario: Vínculo com centro de custo já usado em outro projeto
- **WHEN** o ADM, no modo "Vincular existente", informa um centro de custo já gravado em outro projeto e confirma
- **THEN** a OC é vinculada e o centro de custo é gravado no projeto numa única transação, o projeto passa a `OC_REGISTRADA` com o evento na linha do tempo e nenhuma mensagem de duplicidade é exibida

#### Scenario: Registro de nova OC com centro de custo já usado em outro projeto
- **WHEN** o ADM, no modo "Registrar nova", informa um centro de custo já gravado em outro projeto e confirma
- **THEN** a OC é criada e vinculada, o centro de custo é gravado no projeto e o projeto passa a `OC_REGISTRADA`, sem mensagem de duplicidade

#### Scenario: Centro de custo imutável após o vínculo
- **WHEN** o projeto está em `OC_REGISTRADA`, `AUTORIZADO_FATURAMENTO`, `NOTA_EMITIDA` ou `PAGO`
- **THEN** nenhuma ação do fluxo altera ou remove o centro de custo gravado no projeto; ele somente é removido pela reversão de OC para `ENVIADO`, que desvincula a OC e limpa o centro na mesma transação

## MODIFIED Requirements

### Requirement: Reversão de OC para enviado
A interface MUST oferecer a ação "Cancelar vínculo de OC" somente ao ADM e somente para projeto em status `OC_REGISTRADA`, com diálogo de confirmação antes da execução. A reversão MUST usar a RPC `alterar_status_projeto` com destino `ENVIADO`, sem motivo, e MUST desvincular a ordem de compra, limpar o centro de custo e mudar o status numa única transação, preservando `data_envio`. A limpeza do centro de custo MUST afetar somente o projeto revertido: o mesmo centro de custo gravado em outro projeto MUST permanecer intacto.

#### Scenario: Reversão válida por ADM
- **WHEN** o ADM confirma o diálogo "Cancelar vínculo de OC" de um projeto em status `OC_REGISTRADA`
- **THEN** o status volta a `ENVIADO`, a OC é desvinculada, o centro de custo do projeto é limpo, `data_envio` permanece preenchida e a linha do tempo registra o evento `OC_REGISTRADA → ENVIADO` com autor e data, sem motivo

#### Scenario: Confirmação obrigatória
- **WHEN** o ADM clica em "Cancelar vínculo de OC"
- **THEN** um diálogo de confirmação abre e nenhuma chamada à RPC ocorre antes da confirmação

#### Scenario: Ações de ENVIADO voltam a ser oferecidas
- **WHEN** a reversão é confirmada com sucesso
- **THEN** o detalhe passa a oferecer "Cancelar envio" e "Ordem de compra" (ADM), e deixa de oferecer "Cancelar vínculo de OC" e "Autorizar faturamento"

#### Scenario: OC desvinculada permanece reaproveitável
- **WHEN** a reversão é confirmada e o ADM abre o diálogo "Ordem de compra" em qualquer projeto
- **THEN** a OC desvinculada permanece registrada no sistema e selecionável no modo "Vincular existente"

#### Scenario: Centro de custo liberado para outros projetos
- **WHEN** a reversão limpa o centro de custo de um projeto
- **THEN** o mesmo centro de custo pode ser gravado em vinculação de outro projeto e permanece intacto nos projetos que já o usam

#### Scenario: Re-vinculação após reversão
- **WHEN** o ADM vincula uma OC — a mesma ou outra, com ou sem centro de custo — ao projeto revertido
- **THEN** o status volta a `OC_REGISTRADA` com a OC e o centro da nova vinculação, e a linha do tempo acumula os eventos das duas transições

#### Scenario: Ação exclusiva de ADM
- **WHEN** um usuário OPER consulta o detalhe de um projeto em status `OC_REGISTRADA`
- **THEN** a ação "Cancelar vínculo de OC" não é oferecida, mantendo as demais ações do status

#### Scenario: Ação indisponível fora de OC_REGISTRADA
- **WHEN** o ADM abre o detalhe de um projeto com status `CADASTRADO`, `ENVIADO`, `AUTORIZADO_FATURAMENTO`, `NOTA_EMITIDA`, `PAGO` ou `CANCELADO`
- **THEN** a interface não oferece a ação "Cancelar vínculo de OC", mantendo as demais ações do status

#### Scenario: Nenhum retrocesso a partir da autorização
- **WHEN** o projeto está em status `NOTA_EMITIDA` ou `PAGO`
- **THEN** nenhuma ação de retrocesso de status é oferecida ao usuário

#### Scenario: Dashboards e listagem refletem a reversão
- **WHEN** um projeto com `data_envio` dentro do período é revertido de `OC_REGISTRADA` para `ENVIADO`
- **THEN** ele volta a contar em "Enviados no período" e em "Enviados sem OC", e a OC e o centro de custo deixam de ser exibidos no detalhe e na listagem

#### Scenario: RPC recusa reversão fora de OC_REGISTRADA
- **WHEN** uma chamada à RPC `alterar_status_projeto` solicita `ENVIADO` para projeto em status diferente de `OC_REGISTRADA` e `CADASTRADO`
- **THEN** a RPC falha com erro transacional informando que a reversão exige status `OC_REGISTRADA`, e o status, a OC vinculada, o centro de custo, a linha do tempo e os dados do projeto permanecem inalterados

#### Scenario: RPC recusa não ADM
- **WHEN** uma chamada à RPC `alterar_status_projeto` solicita a reversão de OC por usuário sem perfil ADM
- **THEN** a RPC falha com erro transacional de permissão e nenhum dado é alterado

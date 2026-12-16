# Spec Delta

## ADDED Requirements

### Requirement: Ordenação das ordens de compra por ordem de inclusão

No diálogo **Ordem de compra**, modo **Vincular existente**, o seletor **Selecione a OC** MUST listar as ordens de compra registradas em ordem decrescente de inclusão no sistema (da mais recente para a menos recente), com desempate determinístico. A ordenação MUST valer para todos os projetos com acesso à opção **Vincular existente**, preservando as ordens de compra já cadastradas, suas datas e o rótulo exibido (`número — data da OC`).

#### Scenario: OCs incluídas na mesma data ordenadas da mais recente para a menos recente
- **WHEN** existem várias ordens de compra com a mesma data (por exemplo, 19 OCs em `15/12/2026`, sendo `88825` a última incluída após `88817`, `88816`, ..., `88800`) e o ADM abre **Ordem de compra → Vincular existente → Selecione a OC**
- **THEN** a OC `88825` é exibida antes de `88817`, `88816`, `88815`, `88814`, `88813`, `88812`, `88811`, `88810`, `88809` e demais OCs incluídas anteriormente naquela data

#### Scenario: OC incluída mais recentemente com data retroativa aparece no topo
- **WHEN** uma nova ordem de compra é incluída no sistema com data anterior à de outras ordens de compra já existentes e o ADM abre **Selecione a OC** em qualquer projeto elegível
- **THEN** a ordem de compra recém-incluída aparece na primeira posição da lista, acima das ordens de compra incluídas anteriormente, mantendo sua data original exibida no rótulo

#### Scenario: Mesma ordenação em todos os projetos elegíveis
- **WHEN** o ADM abre **Ordem de compra → Vincular existente** a partir de qualquer projeto em status `ENVIADO`
- **THEN** a lista **Selecione a OC** apresenta exatamente a mesma ordenação por ordem de inclusão decrescente, com todas as OCs já cadastradas e suas datas preservadas

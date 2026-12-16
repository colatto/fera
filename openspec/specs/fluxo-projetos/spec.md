## Purpose

Define as operações do fluxo de projetos na interface — criação, envio, cancelamento, ordem de compra, autorização, nota fiscal, recebimentos e compatibilização — executadas exclusivamente pelas RPCs transacionais do banco, com feedback fiel do resultado.

## Requirements

### Requirement: Criação de projeto
A interface MUST oferecer ao ADM a criação de projeto com tipo, cliente e identificador, operadora e identificador, cidade, UF, valor e responsável, usando a RPC `criar_projeto`; somente cadastros ativos podem ser selecionados. O seletor de tipo MUST exibir apenas o nome do tipo, sem próximo número nem faixa. O valor do projeto MUST ser informado, monetário e positivo; sua alteração posterior rege-se pelo requisito "Imutabilidade do valor do projeto". O valor MUST NOT constar no evento de criação da linha do tempo. Em caso de sucesso, a interface MUST exibir o código `F-AAAA-NNNN` gerado e o projeto passa a constar na listagem com status inicial `CADASTRADO`. A RPC `criar_projeto` MUST NOT aceitar parâmetro de projeto predecessor, e a interface MUST NOT oferecer campo de predecessor na criação.

A criação MUST definir a pasta local do projeto como `P:\_OBRAS_<ano>\<código>`, em que `<código>` é o código `F-AAAA-NNNN` reservado e `<ano>` é o mesmo ano desse código, derivados na mesma transação da criação. A base `P:\_OBRAS_` é fixa no sistema e o ano acompanha automaticamente o ano de cada criação: a virada do ano MUST NOT exigir qualquer atualização manual de configuração. O preenchimento automático é o valor inicial da pasta — sua edição e limpeza posteriores seguem os requisitos "Edição de identificadores em CADASTRADO" e "Edição da pasta local em qualquer status ativo", sem restrição adicional. O sistema apenas registra o caminho: a existência da pasta física na unidade `P:` é responsabilidade externa e sua ausência MUST NOT constituir erro da criação.

#### Scenario: Criação válida
- **WHEN** o ADM cria um projeto com dados válidos, incluindo valor positivo
- **THEN** a interface exibe o código `F-AAAA-NNNN` reservado e o projeto aparece com status `CADASTRADO`, evento inicial na linha do tempo e valor gravado

#### Scenario: Valor ausente ou inválido
- **WHEN** o ADM tenta criar um projeto sem valor informado ou com valor que não seja número positivo
- **THEN** a interface bloqueia o envio localmente antes de chamar a RPC

#### Scenario: Valor ausente da linha do tempo
- **WHEN** o ADM consulta a linha do tempo de um projeto recém-criado
- **THEN** o evento de criação não exibe o valor do projeto em nenhuma forma

#### Scenario: Erro da reserva de número
- **WHEN** a RPC rejeita a criação (por exemplo, tipo inexistente ou inativo, cliente inexistente ou inativo)
- **THEN** a interface exibe a mensagem de erro do banco e nenhum projeto é adicionado

#### Scenario: Formulário sem predecessor
- **WHEN** o ADM abre o formulário de novo projeto
- **THEN** nenhum campo de projeto predecessor é oferecido, e nenhum projeto cancelado é carregado para alimentá-lo

#### Scenario: Seletor de tipo sem dados de numeração
- **WHEN** o ADM abre o seletor de tipo de projeto no formulário de novo projeto
- **THEN** as opções exibem apenas o nome do tipo, sem próximo número nem faixa

#### Scenario: Pasta local definida na criação
- **WHEN** o ADM cria um projeto cujo código reservado é, por exemplo, `F-2026-0042`
- **THEN** o projeto nasce com a pasta local `P:\_OBRAS_2026\F-2026-0042`, exibida no detalhe com a ação "Abrir pasta" disponível desde a criação

#### Scenario: Ano da pasta acompanha o ano da criação
- **WHEN** o primeiro projeto de um novo ano é criado (por exemplo, código `F-2027-0001`)
- **THEN** sua pasta local nasce com o ano novo (`P:\_OBRAS_2027\F-2027-0001`), sem qualquer atualização manual de configuração no sistema

#### Scenario: Pasta automática permanece editável
- **WHEN** o ADM edita ou limpa a pasta local de um projeto cujo caminho foi definido automaticamente na criação
- **THEN** a operação segue as regras vigentes de edição da pasta local, sem restrição adicional ao caminho automático

#### Scenario: Pasta física ausente não é erro da criação
- **WHEN** um projeto é criado e a pasta física correspondente ainda não existe na unidade `P:`
- **THEN** a criação é concluída normalmente com o caminho registrado, sem erro da aplicação

### Requirement: Numeração sequencial anual do projeto
O número do projeto MUST ser alocado de uma sequência global anual compartilhada por todos os tipos de projeto: o primeiro projeto criado em cada ano MUST receber número `0001` (código `F-AAAA-0001`) e cada projeto seguinte no mesmo ano MUST receber o número sequencial seguinte, sem reinício por tipo de projeto e sem lacunas causadas pelo tipo. O tipo de projeto selecionado MUST NOT influenciar o número nem o código gerado. A alocação MUST ocorrer na mesma transação da criação: criações concorrentes MUST NOT receber o mesmo número no mesmo ano, e uma criação que falhe MUST NOT consumir o número reservado. A unicidade do par ano e número MUST ser garantida pelo banco.

#### Scenario: Primeiro projeto do ano
- **WHEN** o ADM cria o primeiro projeto do ano corrente, com qualquer tipo de projeto
- **THEN** o projeto recebe o código `F-AAAA-0001`

#### Scenario: Sequência única entre tipos
- **WHEN** o ADM cria, no mesmo ano, projetos de tipos diferentes em sequência
- **THEN** os números seguem uma única sequência global (por exemplo, `0001`, `0002`, `0003`), sem reinício nem lacuna ao trocar o tipo

#### Scenario: Novo ano reinicia a sequência
- **WHEN** o primeiro projeto de um novo ano é criado
- **THEN** ele recebe o número `0001`, com o código iniciado pelo ano novo

#### Scenario: Criações concorrentes não duplicam número
- **WHEN** dois usuários ADM criam projetos simultaneamente no mesmo ano
- **THEN** cada projeto recebe um número distinto da sequência e nenhum número é duplicado

#### Scenario: Falha de criação não consome número
- **WHEN** a RPC falha após reservar o número (por exemplo, por violação de unicidade) ou é recusada antes da reserva
- **THEN** o número reservado não é consumido pela tentativa mal-sucedida, e o próximo projeto criado recebe o número seguinte da sequência vigente, sem lacuna

### Requirement: Imutabilidade do valor do projeto
O valor do projeto MUST ser definido na criação e MUST poder ser alterado exclusivamente enquanto o projeto estiver em status `CADASTRADO`, somente por ADM pela ação de edição do detalhe (requisito "Edição de identificadores em CADASTRADO"). Fora dessa janela, o valor MUST NOT ser alterado por nenhuma operação do fluxo (envio, cancelamento, ordem de compra, autorização, nota fiscal, recebimentos ou compatibilização); cancelamento de projeto MUST NOT zerar, alterar nem remover o valor gravado.

#### Scenario: Projeto cancelado preserva o valor
- **WHEN** um projeto com valor gravado é cancelado
- **THEN** o valor permanece o vigente antes do cancelamento, sem zerar nem remover, para consulta do ADM

#### Scenario: Valor corrigido na janela CADASTRADO
- **WHEN** o ADM altera o valor de um projeto em status `CADASTRADO` pela ação "Editar" do detalhe
- **THEN** o novo valor passa a vigorar no projeto e a alteração fica registrada na linha do tempo

#### Scenario: Valor imutável fora de CADASTRADO
- **WHEN** qualquer operação do fluxo é executada em projeto fora de `CADASTRADO` (envio, ordem de compra, autorização, nota, recebimento, compatibilização ou cancelamento)
- **THEN** o valor do projeto permanece o vigente, sem alteração

### Requirement: Edição de identificadores em CADASTRADO
A interface MUST oferecer a ação "Editar" na tela de detalhe somente para projeto em status `CADASTRADO` e somente ao ADM, abrindo diálogo com os campos "Identificador do cliente" e "Identificador da operadora" pré-preenchidos com os valores atuais, o campo opcional "Pasta local" pré-preenchido com o caminho vigente, quando existir, e o campo "Valor (R$)" pré-preenchido com o valor vigente. A edição MUST abranger apenas o texto desses dois identificadores, a pasta local e o valor do projeto: cliente e operadora vinculadas e os demais dados do projeto MUST NOT ser alteráveis por essa ação. A interface MUST validar localmente que ambos os identificadores, após remoção de espaços das pontas, não estejam vazios, e que o valor submetido seja monetário e positivo, antes de chamar a RPC `editar_identificadores_projeto`. A pasta local, quando preenchida, MUST ser aparada nas pontas e MUST corresponder a um caminho Windows absoluto iniciado por letra de unidade seguida de dois-pontos e barra invertida, sem caracteres de controle; caminho que não atenda a isso MUST ser bloqueado localmente. Deixar o campo da pasta vazio MEANS limpar a pasta local do projeto; a pasta é opcional e sua ausência MUST NOT impedir a confirmação do diálogo.

A RPC `editar_identificadores_projeto` MUST ser transacional, MUST exigir perfil ADM e status `CADASTRADO` e MUST atualizar os dois identificadores, a pasta local e o valor do projeto em uma única operação: parâmetro de pasta ausente preserva o valor vigente, vazio limpa, e caminho inválido informado é recusado; parâmetro de valor ausente preserva o valor vigente, e valor informado que não seja positivo é recusado. Com sucesso, o projeto MUST registrar na linha do tempo um evento `Alteração cadastral` quando identificadores ou pasta mudarem e um evento `Alteração do valor` quando o valor mudar, cada um com o registro de quem alterou e quando, sem detalhes dos valores; um envio que altere os dois aspectos grava um evento de cada natureza. Os dados atualizados MUST refletir imediatamente no detalhe, na listagem (identificadores e valor do ADM) e na linha do tempo. O evento `Alteração do valor` MUST constar na linha do tempo também para OPER, apenas como rótulo, sem qualquer montante. Quando os dois identificadores, a pasta e o valor submetidos forem todos idênticos aos vigentes, a RPC MUST NOT alterar o projeto nem gravar evento.

#### Scenario: Edição válida por ADM
- **WHEN** o ADM abre o detalhe de um projeto em status `CADASTRADO`, clica em "Editar", altera um dos identificadores e confirma
- **THEN** os dois identificadores são atualizados e o projeto registra um único evento "Alteração cadastral" na linha do tempo

#### Scenario: Edição define a pasta local
- **WHEN** o ADM confirma o diálogo preenchendo a Pasta local com um caminho Windows válido, com ou sem alteração nos identificadores
- **THEN** o caminho é gravado junto com os identificadores na mesma operação e passa a constar no detalhe, com um único evento "Alteração cadastral"

#### Scenario: Campo da pasta vazio limpa a pasta local
- **WHEN** o ADM confirma o diálogo deixando a Pasta local vazia em um projeto que a possui
- **THEN** a pasta local deixa de estar definida e o detalhe passa a indicar a ausência, com um único evento "Alteração cadastral"

#### Scenario: Pasta local com formato inválido
- **WHEN** o ADM informa um caminho que não inicia por letra de unidade com dois-pontos e barra invertida (por exemplo `Projetos/F-2026-0042`) ou contém caracteres de controle
- **THEN** a interface bloqueia o envio localmente antes de chamar a RPC

#### Scenario: Valor corrigido pelo ADM
- **WHEN** o ADM altera o campo "Valor (R$)" do diálogo de um projeto em `CADASTRADO` e confirma
- **THEN** o valor do projeto é atualizado e reflete no detalhe e na listagem de ADM, e a linha do tempo registra um único evento "Alteração do valor", sem detalhes dos montantes

#### Scenario: Valor inválido bloqueado localmente
- **WHEN** o ADM submete o diálogo com o valor vazio, zero, negativo ou não numérico
- **THEN** a interface bloqueia o envio localmente antes de chamar a RPC

#### Scenario: Mudança cadastral e de valor no mesmo envio
- **WHEN** o ADM altera um identificador e o valor no mesmo envio do diálogo
- **THEN** a RPC grava um evento "Alteração cadastral" e um evento "Alteração do valor", um por natureza da mudança

#### Scenario: OPER vê a alteração de valor na linha do tempo
- **WHEN** a OPER consulta a linha do tempo de um projeto que teve o valor alterado
- **THEN** o evento "Alteração do valor" aparece com autor e data, sem qualquer montante

#### Scenario: Reflexo imediato dos valores editados
- **WHEN** a edição é confirmada com sucesso
- **THEN** os novos identificadores e o novo valor aparecem no detalhe e na listagem de ADM, a pasta atualizada aparece no detalhe, e os eventos com autor e data aparecem na linha do tempo sem recarregar a página

#### Scenario: Campo de identificador vazio ou só de espaços
- **WHEN** o ADM submete o diálogo com algum identificador vazio ou composto apenas de espaços
- **THEN** a interface bloqueia o envio localmente antes de chamar a RPC, independentemente do conteúdo do campo da pasta

#### Scenario: Botão indisponível fora de CADASTRADO
- **WHEN** o ADM abre o detalhe de um projeto com status `ENVIADO`, `OC_REGISTRADA`, `AUTORIZADO_FATURAMENTO`, `NOTA_EMITIDA`, `PAGO` ou `CANCELADO`
- **THEN** a interface não oferece a ação "Editar", mantendo as demais ações do status

#### Scenario: RPC recusa não ADM
- **WHEN** uma chamada à RPC `editar_identificadores_projeto` é feita por usuário sem perfil ADM
- **THEN** a RPC falha com erro transacional de permissão e nenhum dado é alterado

#### Scenario: RPC recusa fora de CADASTRADO
- **WHEN** uma chamada à RPC `editar_identificadores_projeto` solicita edição para projeto em status diferente de `CADASTRADO`
- **THEN** a RPC falha com erro transacional informando que a edição exige status `CADASTRADO`, e os dados e a linha do tempo permanecem inalterados

#### Scenario: Submissão sem alteração efetiva
- **WHEN** o ADM confirma o diálogo com os dois identificadores, a pasta e o valor idênticos aos vigentes
- **THEN** a RPC não altera o projeto e não grava evento, e a linha do tempo permanece como estava

#### Scenario: Cliente e operadora vinculadas preservadas
- **WHEN** o ADM edita os identificadores de um projeto
- **THEN** o cliente e a operadora vinculadas ao projeto permanecem os mesmos antes e depois da edição

### Requirement: Edição da pasta local em qualquer status ativo
A interface MUST oferecer ao ADM a ação **"Editar"** na linha da pasta local do detalhe do projeto, em qualquer status, exceto `CANCELADO`; a ação MUST estar **oculta** em `CADASTRADO`, onde a edição da pasta permanece responsabilidade da ação "Editar" do cabeçalho (requisito "Edição de identificadores em CADASTRADO"). A ação MUST aparecer também quando a pasta local não está definida, ao lado do placeholder de ausência, permitindo incluir o caminho. A ação rotula-se "Editar" e abre diálogo com um único campo pré-preenchido com o caminho vigente, quando existir; deixar o campo vazio MEANS limpar a pasta local e MUST NOT impedir a confirmação. A interface MUST validar localmente que o caminho, quando preenchido e aparado nas pontas, corresponda a um caminho Windows absoluto iniciado por letra de unidade seguida de dois-pontos e barra invertida, sem caracteres de controle; caminho que não atenda a isso MUST ser bloqueado localmente. Usuário OPER MUST NOT ter acesso à ação.

A RPC `editar_pasta_local` MUST ser transacional, MUST exigir perfil ADM e MUST recusar somente o status `CANCELADO` — qualquer outro status, inclusive `PAGO`, permite a edição. A RPC MUST atualizar apenas a pasta local do projeto: nenhum identificador, vínculo ou dado financeiro MUST ser alterável por ela. Caminho preenchido é aparado nas pontas e validado com o mesmo padrão do requisito local (padrão Windows absoluto, sem caracteres de controle, até 500 caracteres); caminho inválido informado é recusado. Com sucesso, o projeto MUST registrar na linha do tempo um único evento `Alteração cadastral` com o registro de quem alterou e quando, sem detalhes dos valores, e a pasta atualizada MUST refletir imediatamente no detalhe. Quando o caminho submetido for idêntico ao vigente, a RPC MUST NOT alterar o projeto nem gravar evento.

#### Scenario: ADM edita a pasta em projeto Pago
- **WHEN** o ADM aciona "Editar" na linha da pasta local de um projeto com status `PAGO` e confirma um caminho válido
- **THEN** a pasta local é atualizada, o detalhe passa a exibir o novo caminho e a linha do tempo registra o evento `Alteração cadastral`

#### Scenario: ADM inclui pasta em projeto sem pasta
- **WHEN** o ADM consulta o detalhe de um projeto sem pasta local definida, em status fora de `CADASTRADO` e `CANCELADO`
- **THEN** a ação "Editar" aparece ao lado do placeholder de ausência e permite cadastrar o caminho

#### Scenario: Ação oculta em CADASTRADO
- **WHEN** o projeto está em status `CADASTRADO`
- **THEN** a linha da pasta local não oferece a ação "Editar", pois a pasta é editável pela ação "Editar" do cabeçalho

#### Scenario: Ação indisponível em projeto cancelado
- **WHEN** o projeto está em status `CANCELADO`
- **THEN** nenhuma ação de edição da pasta local é oferecida, mantendo o caminho apenas exibido

#### Scenario: OPER não edita a pasta
- **WHEN** um usuário OPER consulta o detalhe de um projeto com pasta definida ou não
- **THEN** nenhuma ação de edição da pasta local é oferecida

#### Scenario: Campo vazio limpa a pasta
- **WHEN** o ADM confirma o diálogo com o campo vazio em um projeto com pasta definida
- **THEN** a pasta local é removida, o detalhe passa a indicar a ausência de forma neutra e a linha do tempo registra o evento

#### Scenario: Caminho inválido bloqueado
- **WHEN** o ADM informa um caminho que não atende ao padrão Windows validado
- **THEN** a confirmação é bloqueada localmente com mensagem explícita e a RPC não é chamada

#### Scenario: Envio idêntico ao vigente
- **WHEN** o caminho submetido é idêntico ao vigente do projeto
- **THEN** nenhum dado é alterado e nenhum evento é gravado

### Requirement: Envio de projeto
A interface MUST oferecer envio a ADM e OPER somente para projeto em status `CADASTRADO` e ativo, usando a RPC `alterar_status_projeto` com gravação da data de envio.

#### Scenario: OPER envia projeto
- **WHEN** o OPER envia um projeto cadastrado
- **THEN** o status passa a `ENVIADO` com `data_envio` preenchida e evento registrado na linha do tempo

#### Scenario: Envio em status indevido
- **WHEN** a ação de envio é tentada em projeto fora de `CADASTRADO`
- **THEN** a RPC falha e a interface exibe o erro sem alterar o status

### Requirement: Reversão de envio para cadastrado
A interface MUST oferecer a ação "Cancelar envio" a ADM e OPER somente para projeto em status `ENVIADO`, posicionada à esquerda do botão "Ordem de compra" no detalhe do projeto, com diálogo de confirmação antes da execução. A reversão MUST usar a RPC `alterar_status_projeto` com destino `CADASTRADO`, sem motivo, e MUST limpar `data_envio` junto com a mudança de status numa única transação. A RPC MUST recusar a transição para `CADASTRADO` a partir de qualquer status diferente de `ENVIADO` com erro transacional, sem alterar o projeto. A reversão MUST registrar o evento `Alteração de status` (`ENVIADO → CADASTRADO`) na linha do tempo, sem motivo. Com sucesso, o status, a data de envio, a linha do tempo, a listagem e os dashboards MUST refletir imediatamente o resultado — sem recarregar a página nem navegar entre telas —, e as ações exclusivas de `CADASTRADO` (enviar, editar, cancelar) voltam a ser oferecidas. O re-envio posterior MUST gravar nova data de envio, sem reaproveitar a data anterior.

#### Scenario: Reversão válida por ADM ou OPER
- **WHEN** o usuário confirma o diálogo "Cancelar envio" de um projeto em status `ENVIADO`
- **THEN** o status volta a `CADASTRADO`, `data_envio` fica vazia e a linha do tempo registra o evento `ENVIADO → CADASTRADO` com autor e data, sem motivo

#### Scenario: Ações de CADASTRADO voltam a ser oferecidas
- **WHEN** a reversão é confirmada com sucesso
- **THEN** o detalhe passa a oferecer "Enviar projeto", "Editar" (ADM) e "Cancelar projeto", e deixa de oferecer "Cancelar envio" e "Ordem de compra"

#### Scenario: Confirmação obrigatória
- **WHEN** o usuário clica em "Cancelar envio"
- **THEN** um diálogo de confirmação abre e nenhuma chamada à RPC ocorre antes da confirmação

#### Scenario: Dashboards e listagem refletem a reversão
- **WHEN** um projeto com `data_envio` dentro do período é revertido para `CADASTRADO`
- **THEN** ele deixa de contar em "Enviados no período" e em "Enviados sem OC", e a coluna "Envio" da listagem e o campo "Data de envio" do detalhe passam a exibir vazio

#### Scenario: Re-envio após reversão grava nova data
- **WHEN** um projeto revertido para `CADASTRADO` é enviado novamente
- **THEN** o status passa a `ENVIADO` com a data de envio da nova operação, e a linha do tempo acumula os dois eventos de status

#### Scenario: Ação indisponível fora de ENVIADO
- **WHEN** o usuário abre o detalhe de um projeto com status `CADASTRADO`, `OC_REGISTRADA`, `AUTORIZADO_FATURAMENTO`, `NOTA_EMITIDA`, `PAGO` ou `CANCELADO`
- **THEN** a interface não oferece a ação "Cancelar envio", mantendo as demais ações do status

#### Scenario: RPC recusa reversão fora de ENVIADO
- **WHEN** uma chamada à RPC `alterar_status_projeto` solicita `CADASTRADO` para projeto em status diferente de `ENVIADO`
- **THEN** a RPC falha com erro transacional informando que a reversão exige status `ENVIADO`, e o status, a `data_envio`, a linha do tempo e os dados do projeto permanecem inalterados

### Requirement: Cancelamento com motivo
A interface MUST exigir motivo para cancelar projeto, ADM e OPER, e MUST oferecer a ação de cancelamento somente para projeto em status `CADASTRADO`, usando a RPC `alterar_status_projeto`; a RPC MUST recusar a transição para `CANCELADO` a partir de qualquer outro status (`ENVIADO`, `OC_REGISTRADA`, `AUTORIZADO_FATURAMENTO`, `NOTA_EMITIDA`, `PAGO`) com erro transacional, sem alterar o projeto. Cancelado com sucesso, o projeto é finalizado como `CANCELADO` e a interface MUST NOT oferecer novas ações de fluxo ou de documentos para ele.

#### Scenario: Cancelamento válido
- **WHEN** o usuário cancela um projeto em status `CADASTRADO` informando motivo
- **THEN** o status passa a `CANCELADO` com evento registrado e as ações de fluxo deixam de ser oferecidas

#### Scenario: Motivo ausente
- **WHEN** a tentativa de cancelamento não informa motivo
- **THEN** a interface bloqueia o envio localmente antes de chamar a RPC

#### Scenario: Ação indisponível fora de CADASTRADO
- **WHEN** o usuário abre o detalhe de um projeto com status `ENVIADO`, `OC_REGISTRADA`, `AUTORIZADO_FATURAMENTO`, `NOTA_EMITIDA` ou `PAGO`
- **THEN** a interface não oferece a ação de cancelamento, mantendo as demais ações do status

#### Scenario: RPC recusa cancelamento fora de CADASTRADO
- **WHEN** uma chamada à RPC `alterar_status_projeto` solicita `CANCELADO` para projeto em status diferente de `CADASTRADO`
- **THEN** a RPC falha com erro transacional informando que o cancelamento exige status `CADASTRADO`, e o status, a linha do tempo e os dados do projeto permanecem inalterados

### Requirement: Unicidade do número da ordem de compra
Cada ordem de compra MUST ter `numero` único no sistema, e o registro de uma nova ordem de compra (`registrar_ordem_compra`) com número já existente MUST falhar transacionalmente sem criar a ordem nem alterar o projeto. O número MUST ser armazenado sem espaços nas pontas; tentativa de registrar número com espaços nas pontas MUST falhar transacionalmente. A falha MUST ser exibida na interface como mensagem amigável que identifique o número duplicado, sem alterar o estado exibido. Vincular uma ordem de compra já existente a outro projeto (`vincular_ordem_compra`) MUST continuar permitido, pois o reuso de uma mesma OC por vários projetos ocorre pela vinculação, não pelo registro de nova OC.

#### Scenario: Registro de OC com número inédito
- **WHEN** o ADM registra uma nova OC com número que não existe no sistema
- **THEN** a OC é criada e vinculada ao projeto conforme o fluxo atual

#### Scenario: Registro de OC com número duplicado
- **WHEN** o ADM registra uma nova OC com número igual ao de uma OC já existente
- **THEN** a operação falha transacionalmente, nenhuma OC é criada, e a interface exibe mensagem amigável indicando que já existe ordem de compra com aquele número

#### Scenario: Número com espaços nas pontas
- **WHEN** uma chamada à RPC `registrar_ordem_compra` recebe número com espaços no início ou no fim
- **THEN** a operação falha transacionalmente e nenhuma OC é criada

#### Scenario: Reuso de OC existente por outro projeto
- **WHEN** o ADM vincula, pelo modo "Vincular existente", uma OC já registrada a outro projeto
- **THEN** a vinculação ocorre normalmente, sem exigir registro de nova OC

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

### Requirement: Reversão da autorização de faturamento
A interface MUST oferecer a ação "Cancelar autorização de faturamento" somente ao ADM e somente para projeto em status `AUTORIZADO_FATURAMENTO`, com diálogo de confirmação antes da execução. A reversão MUST usar a RPC `alterar_status_projeto` com destino `OC_REGISTRADA`, sem motivo, e MUST apagar o registro da autorização em `autorizacao_faturamento` e mudar o status numa única transação.

#### Scenario: Reversão válida por ADM
- **WHEN** o ADM confirma o diálogo "Cancelar autorização de faturamento" de um projeto em status `AUTORIZADO_FATURAMENTO`
- **THEN** o status volta a `OC_REGISTRADA`, o registro da autorização é apagado de `autorizacao_faturamento`, a OC vinculada, o centro de custo, `data_envio` e o valor do projeto permanecem intactos, e a linha do tempo registra o evento `AUTORIZADO_FATURAMENTO → OC_REGISTRADA` com autor e data, sem motivo

#### Scenario: Confirmação obrigatória
- **WHEN** o ADM clica em "Cancelar autorização de faturamento"
- **THEN** um diálogo de confirmação abre e nenhuma chamada à RPC ocorre antes da confirmação

#### Scenario: Ações de OC_REGISTRADA voltam a ser oferecidas
- **WHEN** a reversão é confirmada com sucesso
- **THEN** o detalhe passa a oferecer "Cancelar vínculo de OC" e "Autorizar faturamento", e deixa de oferecer "Cancelar autorização de faturamento" e "Registrar nota fiscal"

#### Scenario: Autorização apagada sai da exibição
- **WHEN** a reversão é confirmada com sucesso
- **THEN** o detalhe e a listagem deixam de exibir quem autorizou e quando, e o item "Autorização de faturamento" sai da linha do tempo de documentos

#### Scenario: Re-autorização após reversão
- **WHEN** o ADM autoriza o faturamento novamente em um projeto revertido
- **THEN** o status volta a `AUTORIZADO_FATURAMENTO` com novo registro de autorização — novo autor e nova data —, a linha do tempo acumula as transições e a autorização volta a constar na linha do tempo de documentos

#### Scenario: Ação exclusiva de ADM
- **WHEN** um usuário OPER consulta o detalhe de um projeto em status `AUTORIZADO_FATURAMENTO`
- **THEN** a ação "Cancelar autorização de faturamento" não é oferecida, mantendo as demais ações do status

#### Scenario: Ação indisponível fora de AUTORIZADO_FATURAMENTO
- **WHEN** o ADM abre o detalhe de um projeto com status `CADASTRADO`, `ENVIADO`, `OC_REGISTRADA`, `NOTA_EMITIDA`, `PAGO` ou `CANCELADO`
- **THEN** a interface não oferece a ação "Cancelar autorização de faturamento", mantendo as demais ações do status

#### Scenario: Dashboards refletem a reversão
- **WHEN** um projeto em `AUTORIZADO_FATURAMENTO` é revertido para `OC_REGISTRADA`
- **THEN** o dashboard operacional passa a contá-lo pela nova transição na linha do tempo e o dashboard financeiro permanece inalterado, pois nenhum valor faturado é tocado

#### Scenario: RPC recusa reversão fora de AUTORIZADO_FATURAMENTO
- **WHEN** uma chamada à RPC `alterar_status_projeto` solicita `OC_REGISTRADA` para projeto em status diferente de `AUTORIZADO_FATURAMENTO`
- **THEN** a RPC falha com erro transacional informando que a reversão exige status `AUTORIZADO_FATURAMENTO`, e o status, o registro de autorização, a linha do tempo e os dados do projeto permanecem inalterados

#### Scenario: RPC recusa não ADM
- **WHEN** uma chamada à RPC `alterar_status_projeto` solicita a reversão da autorização por usuário sem perfil ADM
- **THEN** a RPC falha com erro transacional de permissão e nenhum dado é alterado

### Requirement: Unicidade do número da nota fiscal
Cada nota fiscal MUST ter `numero` único no sistema, e o registro de nota fiscal (`registrar_nota_fiscal`) com número já existente — inclusive em projeto diferente — MUST falhar transacionalmente sem criar a nota nem alterar o projeto. O número MUST ser armazenado sem espaços nas pontas; tentativa de registrar número com espaços nas pontas MUST falhar transacionalmente. A falha MUST ser exibida na interface como mensagem amigável que identifique o número duplicado, sem alterar o estado exibido do projeto.

#### Scenario: Registro de nota com número inédito
- **WHEN** o ADM registra uma nota fiscal com número que não existe no sistema
- **THEN** a nota é criada e o fluxo segue como hoje: status passa a `NOTA_EMITIDA` com evento na linha do tempo

#### Scenario: Registro de nota com número duplicado em outro projeto
- **WHEN** o ADM registra uma nota fiscal com número igual ao de uma nota já existente em outro projeto
- **THEN** a operação falha transacionalmente, nenhuma nota é criada, o projeto permanece em `AUTORIZADO_FATURAMENTO`, e a interface exibe mensagem amigável indicando que já existe nota fiscal com aquele número

#### Scenario: Número com espaços nas pontas
- **WHEN** uma chamada à RPC `registrar_nota_fiscal` recebe número com espaços no início ou no fim
- **THEN** a operação falha transacionalmente e nenhuma nota é criada

### Requirement: Valor da nota fiscal derivado do projeto
O registro de nota fiscal MUST usar exclusivamente o valor do projeto: a RPC `registrar_nota_fiscal` MUST derivar o valor da nota de `projeto.valor` e MUST NOT aceitar valor informado pelo cliente (nenhuma assinatura da RPC recebe parâmetro de valor). A nota criada MUST ficar com valor igual ao valor gravado do projeto. O diálogo "Registrar nota fiscal" MUST exibir o valor do projeto como texto somente leitura, formatado em moeda, e MUST NOT oferecer campo editável de valor; a habilitação do registro MUST depender apenas de número e data de emissão preenchidos. As regras existentes do registro (exigir ADM, exigir status `AUTORIZADO_FATURAMENTO`, unicidade do número, transição para `NOTA_EMITIDA` com evento) permanecem inalteradas.

#### Scenario: Diálogo exibe o valor do projeto como somente leitura
- **WHEN** o ADM abre o diálogo "Registrar nota fiscal" em um projeto autorizado
- **THEN** o diálogo exibe o valor do projeto como texto formatado em moeda, não oferece campo editável de valor, e o botão de registro habilita com número e data de emissão preenchidos

#### Scenario: Nota registrada fica com o valor do projeto
- **WHEN** o ADM registra uma nota fiscal com número e data válidos
- **THEN** a nota é criada com valor igual ao valor gravado do projeto, o status passa a `NOTA_EMITIDA` e a linha do tempo exibe a nota com esse valor e a previsão de recebimento

#### Scenario: RPC não aceita valor do cliente
- **WHEN** uma chamada à RPC `registrar_nota_fiscal` tenta informar um argumento de valor
- **THEN** a chamada falha por ausência de assinatura compatível e nenhuma nota é criada, permanecendo o projeto em `AUTORIZADO_FATURAMENTO`

#### Scenario: Recebimentos limitados ao valor do projeto
- **WHEN** a nota derivada do projeto está emitida e o ADM lança recebimentos até a quitação
- **THEN** o total recebido não pode exceder o valor do projeto, e a parcela que o atinge integralmente transiciona o projeto para `PAGO`

### Requirement: Ações financeiras exclusivas de ADM
Registrar ordem de compra (`registrar_ordem_compra`, `vincular_ordem_compra`), autorizar faturamento (`autorizar_faturamento`), registrar nota fiscal (`registrar_nota_fiscal`) e registrar recebimento (`registrar_recebimento`) MUST ser oferecidos somente na navegação do ADM; o sucesso de qualquer delas MUST refletir imediatamente em status, linha do tempo e dashboards — sem recarregar a página nem navegar entre telas —, e a falha MUST exibir a mensagem transacional do banco sem alterar o estado exibido. A vinculação de ordem de compra em qualquer um dos modos do diálogo (vincular existente; registrar nova e vincular em seguida) MUST refletir imediatamente o status `OC_REGISTRADA`, o evento correspondente na linha do tempo e a OC na listagem de ordens de compra do próprio diálogo. Quando o registro da nova OC succeeds e a vinculação subsequente falha, a interface MUST exibir o erro da vinculação, o projeto MUST permanecer inalterado e a OC registrada MUST permanecer disponível para vinculação posterior pelo modo "Vincular existente".

#### Scenario: ADM registra nota após autorização
- **WHEN** o ADM registra nota fiscal em projeto autorizado
- **THEN** o status passa a `NOTA_EMITIDA` e a nota aparece na linha do tempo com previsão de recebimento

#### Scenario: Ação fora de ordem
- **WHEN** o ADM tenta registrar nota sem autorização de faturamento
- **THEN** a RPC falha, a interface exibe o erro e nada é alterado no projeto

#### Scenario: Vinculação de OC existente reflete imediatamente
- **WHEN** o ADM vincula, pelo modo "Vincular existente", uma OC a um projeto em status `ENVIADO`
- **THEN** o detalhe passa a exibir `OC_REGISTRADA`, a linha do tempo mostra o evento da transição e os dashboards refletem a mudança, tudo sem recarregar a página nem navegar entre telas

#### Scenario: Registro e vinculação de nova OC refletem imediatamente
- **WHEN** o ADM registra uma nova OC pelo modo "Registrar nova" e ela é vinculada com sucesso
- **THEN** o detalhe passa a exibir `OC_REGISTRADA` com a OC vinculada, e a OC criada aparece na listagem de ordens de compra do diálogo, tudo sem recarregar a página

#### Scenario: Falha na vinculação após registro de nova OC
- **WHEN** o registro da nova OC succeeds e a vinculação subsequente é recusada pelo banco (por exemplo, projeto fora de `ENVIADO`)
- **THEN** a interface exibe o erro da vinculação, o projeto permanece com status e dados inalterados, e a OC registrada permanece disponível na listagem para vinculação posterior

### Requirement: Recebimentos em lote
A interface MUST oferecer ao ADM o lançamento de recebimentos em lote pela RPC `confirmar_recebimentos_lote`, por meio do botão "Lote de recebimentos" posicionado exclusivamente no cabeçalho da página de listagem de projetos, sem vínculo a projeto específico. O botão MUST ser exibido apenas para o perfil ADM e MUST estar sempre presente nessa página, sem condicionamento a status de projeto; o detalhe do projeto MUST NOT oferecer a entrada do lote. Quando não houver notas com saldo em aberto, o clique no botão MUST exibir o aviso "Nenhuma nota pendente de recebimento" sem abrir o diálogo de lote. No diálogo, enquanto nenhuma data de emissão tiver sido escolhida, o clique em "Adicionar item" MUST exigir primeiro a seleção de uma data de emissão em um calendário (campo de data nativo); datas de emissão sem notas com saldo em aberto MUST NOT permitir a criação de linhas — ao serem escolhidas, a interface MUST informar a ausência de pendências e o "Adicionar item" MUST NOT criar linha enquanto a data escolhida não possuir notas com saldo em aberto. Após a escolha, o seletor de nota de cada linha MUST exibir somente as notas com saldo em aberto cuja data de emissão seja a data escolhida: o lote MUST restringir-se a notas de uma mesma data de emissão e notas de outras datas MUST NOT ser selecionáveis. A data de emissão escolhida é somente critério de filtro e MUST NOT ser gravada: a data de recebimento de cada linha permanece um campo próprio, editável, com default na data corrente do fuso local. Se qualquer nota ou parcela do lote falhar, a interface MUST informar falha integral sem aplicar nenhum recebimento, e o sucesso aplica todos os itens. O sucesso do lote MUST refletir imediatamente em status, linha do tempo e dashboards — sem recarregar a página nem navegar entre telas —, incluindo a transição para `PAGO` quando o lote quita integralmente a nota.

#### Scenario: Entrada exclusiva na listagem de projetos
- **WHEN** o ADM acessa a página de listagem de projetos
- **THEN** o botão "Lote de recebimentos" está presente no cabeçalho, independentemente do status dos projetos listados, e o detalhe de um projeto não oferece o botão

#### Scenario: Botão restrito ao ADM
- **WHEN** um usuário de perfil operacional acessa a listagem de projetos
- **THEN** o botão "Lote de recebimentos" não é exibido

#### Scenario: Clique sem notas pendentes
- **WHEN** o ADM clica em "Lote de recebimentos" e não há notas com saldo em aberto
- **THEN** a interface exibe o aviso "Nenhuma nota pendente de recebimento" e o diálogo de lote não abre

#### Scenario: Data de emissão exigida antes da lista
- **WHEN** o ADM clica em "Adicionar item" no diálogo de lote e nenhuma data de emissão foi escolhida
- **THEN** o diálogo exige a seleção de uma data de emissão antes de apresentar o seletor de notas, e nenhuma linha com seleção de nota é criada sem data escolhida

#### Scenario: Calendário para escolher a data de emissão
- **WHEN** o ADM clica em "Adicionar item" no diálogo de lote e nenhuma data de emissão foi escolhida
- **THEN** o diálogo apresenta um calendário (campo de data nativo) para a escolha da data de emissão

#### Scenario: Data sem pendentes não permite linhas
- **WHEN** o ADM escolhe no calendário uma data de emissão sem notas com saldo em aberto
- **THEN** a interface informa a ausência de notas pendentes na data e o clique em "Adicionar item" não cria linha até que uma data com pendentes seja escolhida

#### Scenario: Lista de notas filtrada pela data escolhida
- **WHEN** o ADM escolhe uma data de emissão e abre o seletor de nota de uma linha
- **THEN** apenas as notas com saldo em aberto cuja data de emissão é a data escolhida aparecem, e notas de outras datas não são exibidas nem selecionáveis

#### Scenario: Lote válido
- **WHEN** o ADM confirma lote com notas e parcelas válidas
- **THEN** todos os recebimentos são aplicados e quitação parcial/total reflete no projeto

#### Scenario: Lote com item inválido
- **WHEN** o lote contém uma parcela que excederia a nota
- **THEN** a operação falha integralmente, a interface informa e nenhum recebimento é aplicado

#### Scenario: Lote que quita a nota reflete imediatamente
- **WHEN** o ADM confirma um lote cuja última parcela quita integralmente a nota de um projeto
- **THEN** o status do projeto passa a `PAGO` e o evento da transição aparece na linha do tempo, sem recarregar a página

### Requirement: Valor do recebimento pré-preenchido com o saldo e limitado a ele
O diálogo "Registrar recebimento" do detalhe do projeto MUST preencher automaticamente o campo Valor com o saldo a receber da nota no momento de cada abertura do diálogo — não apenas na primeira montagem —, de modo que uma reabertura após recebimento parcial apresente o saldo corrente. No diálogo de lote, ao selecionar uma nota em uma linha, o campo Valor dessa linha MUST ser preenchido automaticamente com o saldo corrente da nota selecionada. Em ambos os diálogos o valor pré-preenchido MUST permanecer editável e o valor digitado pelo usuário prevalece sobre o preenchimento automático. O envio MUST ser bloqueado localmente, com erro inline identificando o saldo, quando o valor informado for menor ou igual a zero ou exceder o saldo a receber da nota correspondente; a habilitação do botão de confirmação MUST refletir essa validação. O banco permanece a fonte da verdade: se o saldo exibido estiver defasado, a falha transacional MUST ser exibida sem alterar o estado, como hoje.

#### Scenario: Pre-fill no detalhe
- **WHEN** o ADM abre "Registrar recebimento" em um projeto com nota emitida e saldo em aberto
- **THEN** o campo Valor vem preenchido com o saldo a receber da nota, permanece editável, e o botão Registrar está habilitado

#### Scenario: Reabertura reflete o saldo corrente
- **WHEN** o ADM registra um recebimento parcial, reabre o diálogo "Registrar recebimento" do mesmo projeto
- **THEN** o campo Valor vem preenchido com o saldo atualizado após o recebimento anterior, e não com o valor de uma abertura anterior

#### Scenario: Valor editado prevalece
- **WHEN** o ADM altera o valor pré-preenchido para um valor positivo dentro do saldo antes de confirmar
- **THEN** o recebimento é registrado com o valor informado, preservando o recebimento parcial

#### Scenario: Valor acima do saldo bloqueia o submit
- **WHEN** o ADM informa, em qualquer um dos diálogos de recebimento, um valor maior que o saldo a receber da nota
- **THEN** o botão de confirmação fica desabilitado e um erro inline indica o saldo disponível, sem chamada à RPC

#### Scenario: Valor menor ou igual a zero bloqueia o submit
- **WHEN** o ADM informa ou mantém um valor que não seja número positivo
- **THEN** o botão de confirmação fica desabilitado e o erro inline é exibido, sem chamada à RPC

#### Scenario: Pre-fill por linha no lote
- **WHEN** o ADM seleciona uma nota em uma linha do lote
- **THEN** o campo Valor da linha vem preenchido com o saldo corrente dessa nota e permanece editável

#### Scenario: Linha do lote acima do saldo bloqueia o lote
- **WHEN** alguma linha do lote fica com valor maior que o saldo da nota correspondente
- **THEN** o botão "Confirmar lote" fica desabilitado e a linha em erro exibe o erro inline, sem chamada à RPC

#### Scenario: Saldo defasado segue sendo recusado pelo banco
- **WHEN** o submit passa na validação local, mas o saldo real mudou desde a abertura e a RPC recusa o valor
- **THEN** a interface exibe a mensagem transacional do banco e nenhum recebimento é aplicado

### Requirement: Nota única por linha do lote
No diálogo de lote, uma nota fiscal já selecionada em uma linha MUST NOT ser selecionável nas demais linhas: MUST permanecer visível no select das outras linhas, porém desabilitada e marcada como já em uso. Trocar a nota de uma linha ou remover a linha MUST tornar a nota liberada selecionável novamente nas demais linhas. A data de emissão escolhida MUST permanecer travada enquanto houver linhas no lote; o clique em "Adicionar item" com linhas existentes MUST adicionar a nova linha na mesma data, sem exigir nova seleção, e a remoção da última linha MUST liberar nova escolha de data. As linhas e a data escolhida do diálogo de lote MUST ser reiniciadas a cada abertura: nenhuma linha, valor ou data persiste de uma abertura para a seguinte.

#### Scenario: Nota selecionada fica desabilitada nas demais linhas
- **WHEN** o ADM seleciona uma nota na primeira linha e abre o select de outra linha
- **THEN** a nota já selecionada aparece na lista desabilitada e marcada como em uso, não permitindo nova seleção

#### Scenario: Troca de nota libera a anterior
- **WHEN** o ADM troca a nota de uma linha que já tinha seleção
- **THEN** a nota anterior volta a ser selecionável nas demais linhas e o valor da linha é preenchido com o saldo da nova nota

#### Scenario: Remoção de linha libera a nota
- **WHEN** o ADM remove uma linha que tinha nota selecionada
- **THEN** a nota dessa linha volta a ser selecionável nas demais linhas

#### Scenario: Data travada com linhas existentes
- **WHEN** o lote possui linhas e o ADM clica em "Adicionar item"
- **THEN** a nova linha é criada já restrita à mesma data de emissão escolhida, sem pergunta de data e sem permitir trocar a data do lote

#### Scenario: Remoção da última linha libera a data
- **WHEN** o ADM remove a última linha do lote e clica em "Adicionar item"
- **THEN** o diálogo volta a exigir a seleção de uma data de emissão, liberando escolha de data diferente da anterior

#### Scenario: Reabertura do lote sem linhas residuais
- **WHEN** o ADM fecha o diálogo de lote com linhas preenchidas e o reabre
- **THEN** o diálogo abre sem linhas, valores ou data escolhida da abertura anterior

### Requirement: Compatibilização de fundação
A interface MUST oferecer ao ADM a marcação e desmarcação de compatibilização de fundação pela RPC `definir_compatibilizacao_fundacao`, com alteração auditada refletida no detalhe do projeto.

#### Scenario: Marcação auditada
- **WHEN** o ADM marca a compatibilização de um projeto
- **THEN** o detalhe passa a exibir a marcação com a alteração registrada em auditoria

### Requirement: Feedback transacional sem aplicação otimista
Toda ação do fluxo MUST exibir o resultado real da RPC: sucesso confirmado ou a mensagem de erro do banco; a interface MUST NOT aplicar mudança local de status, documento ou evento antes da confirmação da RPC.

#### Scenario: Falha de chamada
- **WHEN** uma ação do fluxo falha por erro de rede ou negação do banco
- **THEN** a interface exibe o erro e preserva integralmente o estado anterior

### Requirement: Datas de negócio com default no fuso local
Os diálogos do fluxo que pré-preenchem uma data de negócio (ordem de compra, nota fiscal e recebimentos em lote) MUST usar como default a data corrente no fuso local do usuário e MUST NOT derivar esse default de uma representação UTC; o valor informado pelo usuário prevalece sobre o default.

#### Scenario: Registro de OC no fim da noite
- **WHEN** o ADM abre o modo "Registrar nova" do diálogo de ordem de compra entre 21h e meia-noite no fuso local
- **THEN** a data pré-preenchida é a data corrente local, e não a data de amanhã

#### Scenario: Defaults dos demais diálogos de data
- **WHEN** o ADM abre os diálogos de nota fiscal e de recebimentos em lote
- **THEN** as datas pré-preenchidas também correspondem à data corrente local

#### Scenario: Valor informado prevalece
- **WHEN** o ADM altera a data pré-preenchida antes de confirmar
- **THEN** a data alterada é a gravada, sem sobreposição pelo default

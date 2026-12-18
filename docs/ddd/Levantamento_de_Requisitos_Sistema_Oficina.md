# 1 Contexto e problema

A oficina realiza atendimento, diagnóstico, execução e entrega de
veículos utilizando anotações manuais e planilhas. Esse cenário provoca
falhas de priorização, controle de peças e insumos, acompanhamento dos
serviços, manutenção do histórico de clientes e veículos e gestão de
orçamentos e autorizações.

A solução proposta centraliza essas informações e processos. Clientes
poderão consultar o andamento dos serviços e autorizar reparos
adicionais por meio da aplicação. Funcionários utilizarão o sistema para
administrar cadastros, ordens de serviço, orçamentos, execução e
estoque.

## 1.1 Objetivo do produto

Disponibilizar um back-end monolítico que integre a gestão de
clientes, veículos, serviços, peças, insumos e ordens de serviço,
oferecendo rastreabilidade do atendimento, orçamento e aprovação,
controle de status e apoio à gestão operacional da oficina.

## 2. Visão geral da solução

## 2.1 Escopo do projeto

- Back-end monolítico organizado em camadas.

- APIs RESTful para operações administrativas e consulta de ordens de serviço pelo cliente.

- Gestão de clientes, veículos, serviços, peças e insumos.

- Criação, orçamento, aprovação, acompanhamento e encerramento de ordens de serviço.

- Controle de estoque associado às peças e aos insumos.

- Autenticação JWT nas APIs administrativas.

- Documentação da API, testes automatizados e execução local conteinerizada.

## 2.2 Premissas e dependências

- A oficina possui funcionários responsáveis por registrar e atualizar os atendimentos.

- O cliente é identificado por CPF ou CNPJ e possui um ou mais veículos cadastrados.

- O cadastro de serviços e de peças/insumos fornece os valores utilizados na composição do orçamento.

- O sistema externo identificado na visão de contexto é um gateway de pagamentos; o escopo exato da integração precisa ser validado.

- A solução definida para o projeto utiliza Front-end React, API Python com FastAPI e banco relacional PostgreSQL.

- A comunicação entre front-end e API ocorrerá por HTTP/HTTPS, utilizando REST/JSON; a API acessará o PostgreSQL por SQL/driver apropriado.

## 3. Stakeholders e atores

| Ator / stakeholder | Descrição | Objetivos e responsabilidades |
| :--- | :--- | :--- |
| **Cliente** | Pessoa física ou jurídica atendida pela oficina. | Ser identificado; consultar seus veículos e o andamento da OS; visualizar orçamento; aprovar ou rejeitar orçamento e reparos adicionais. |
| **Funcionário da oficina** | Usuário interno que opera o sistema. | Cadastrar e manter dados; abrir OS; registrar diagnóstico; incluir serviços, peças e insumos; atualizar andamento; administrar estoque e entrega. |
| **Administrador / responsável** | Perfil interno com responsabilidade administrativa (perfil específico a definir). | Acessar operações administrativas protegidas e administrar informações e usuários conforme permissões definidas. |
| **Gateway de pagamentos** | Sistema externo identificado no contexto C1. | Interagir com o sistema para processamento/consulta de pagamentos, caso esse fluxo seja incluído; contrato e eventos a definir. |

## 4. Requisitos funcionais

Os requisitos abaixo descrevem o comportamento esperado do sistema. Os
requisitos marcados como O derivam diretamente das funcionalidades
obrigatórias; os marcados como P refletem definições
do projeto.

## 4.1 Gestão de clientes

| ID | Requisito | Descrição | Prioridade | Base |
| :--- | :--- | :--- | :--- | :--- |
| **RF-CLI-01** | Cadastrar cliente | O sistema deve permitir cadastrar clientes informando, no mínimo, CPF ou CNPJ e os dados cadastrais necessários ao atendimento. | Alta | O |
| **RF-CLI-02** | Consultar cliente | O sistema deve permitir localizar e visualizar os dados de um cliente, inclusive para abertura de OS. | Alta | O |
| **RF-CLI-03** | Atualizar cliente | O sistema deve permitir atualizar os dados cadastrais de um cliente. | Alta | O |
| **RF-CLI-04** | Remover/inativar cliente | O sistema deve oferecer operação de exclusão lógica ou física de cliente, respeitando vínculos e histórico. A estratégia deve ser definida na implementação. | Média | O/AV |
| **RF-CLI-05** | Validar documento | O sistema deve validar CPF ou CNPJ e impedir o cadastro de documento inválido. | Alta | O |

## 4.2 Gestão de veículos

| ID | Requisito | Descrição | Prioridade | Base |
| :--- | :--- | :--- | :--- | :--- |
| **RF-VEI-01** | Cadastrar veículo | O sistema deve permitir cadastrar veículo vinculado a um cliente, contendo placa, marca, modelo e ano. | Alta | O |
| **RF-VEI-02** | Consultar veículos | O sistema deve permitir listar e detalhar veículos vinculados a um cliente. | Alta | O |
| **RF-VEI-03** | Atualizar veículo | O sistema deve permitir atualizar os dados cadastrais do veículo. | Alta | O |
| **RF-VEI-04** | Remover/inativar veículo | O sistema deve permitir remover ou inativar veículo, preservando a integridade do histórico de OS. | Média | O/AV |
| **RF-VEI-05** | Validar placa | O sistema deve validar o formato da placa informado e rejeitar valores inválidos conforme padrão adotado. | Alta | O |

## 4.3 Catálogo de serviços

| ID | Requisito | Descrição | Prioridade | Base |
| :--- | :--- | :--- | :--- | :--- |
| **RF-SRV-01** | Cadastrar serviço | O sistema deve permitir cadastrar serviços oferecidos pela oficina e seus dados necessários à composição do orçamento. | Alta | O |
| **RF-SRV-02** | Consultar serviços | O sistema deve permitir listar e detalhar os serviços cadastrados. | Alta | O |
| **RF-SRV-03** | Atualizar serviço | O sistema deve permitir atualizar dados e valores dos serviços. | Alta | O |
| **RF-SRV-04** | Remover/inativar serviço | O sistema deve permitir remover ou inativar serviços sem comprometer OS históricas. | Média | O/AV |

## 4.4 Gestão de peças, insumos e estoque

| ID | Requisito | Descrição | Prioridade | Base |
| :--- | :--- | :--- | :--- | :--- |
| **RF-EST-01** | Cadastrar peça e insumo | O sistema deve permitir cadastrar peças e insumos utilizados nos serviços da oficina. | Alta | O |
| **RF-EST-02** | Consultar e manter catálogo | O sistema deve permitir listar, detalhar e atualizar peças e insumos. | Alta | O |
| **RF-EST-03** | Controlar estoque | O sistema deve registrar e disponibilizar a quantidade em estoque de peças e insumos. | Alta | O |
| **RF-EST-04** | Registrar movimentações | O sistema deve permitir registrar movimentações de estoque necessárias à operação, mantendo rastreabilidade da quantidade. | Alta | O/AV |
| **RF-EST-05** | Relacionar consumo à OS | O sistema deve permitir identificar as peças e os insumos previstos/utilizados em uma OS. | Alta | O |
| **RF-EST-06** | Consultar disponibilidade | O sistema deve permitir consultar a disponibilidade de peças e insumos para apoiar a elaboração do orçamento e a execução. | Alta | P/AV |

## 4.5 Ordem de Serviço (OS)

| ID | Requisito | Descrição | Prioridade | Base |
| :--- | :--- | :--- | :--- | :--- |
| **RF-OS-01** | Abrir OS | O sistema deve permitir criar uma OS identificando o cliente por CPF/CNPJ e vinculando um veículo cadastrado. | Alta | O |
| **RF-OS-02** | Registrar solicitação | O sistema deve permitir incluir na OS os serviços solicitados pelo cliente. | Alta | O |
| **RF-OS-03** | Incluir peças e insumos | O sistema deve permitir incluir peças e insumos necessários à OS. | Alta | O |
| **RF-OS-04** | Registrar diagnóstico | O sistema deve permitir registrar as informações do diagnóstico realizado no veículo. | Alta | P/AV |
| **RF-OS-05** | Gerar orçamento | O sistema deve gerar automaticamente o orçamento com base nos serviços, peças e insumos incluídos na OS. | Alta | O |
| **RF-OS-06** | Disponibilizar orçamento | O sistema deve disponibilizar ou encaminhar o orçamento ao cliente para análise e aprovação. | Alta | O |
| **RF-OS-07** | Registrar decisão do orçamento | O sistema deve registrar a aprovação ou rejeição do orçamento pelo cliente. | Alta | O |
| **RF-OS-08** | Listar OS | O sistema deve permitir que usuários administrativos listem ordens de serviço. | Alta | O |
| **RF-OS-09** | Detalhar OS | O sistema deve permitir consultar os dados completos de uma OS, incluindo cliente, veículo, itens, orçamento e status. | Alta | O |
| **RF-OS-10** | Reparos adicionais | O sistema deve permitir apresentar ao cliente orçamento de reparos adicionais e registrar sua autorização ou rejeição. | Alta | P |
| **RF-OS-11** | Histórico da OS | O sistema deve manter informações suficientes para consultar o histórico e as alterações relevantes da OS. | Média | P/AV |

## 4.6 Acompanhamento e ciclo de vida da OS

| ID | Requisito | Descrição | Prioridade | Base |
| :--- | :--- | :--- | :--- | :--- |
| **RF-ACO-01** | Controlar status | Cada OS deve possuir um status dentre: Recebida, Em diagnóstico, Aguardando aprovação, Em execução, Finalizada e Entregue. | Alta | O |
| **RF-ACO-02** | Atualizar status | O sistema deve alterar o status conforme as ações realizadas no fluxo da OS, aplicando as regras de transição definidas. | Alta | O |
| **RF-ACO-03** | Consultar andamento pelo cliente | O sistema deve disponibilizar API para que o cliente consulte o progresso da OS. | Alta | O |
| **RF-ACO-04** | Exibir andamento atualizado | A consulta deve retornar o status atual da OS e informações de acompanhamento pertinentes. | Alta | P/AV |
| **RF-ACO-05** | Rastrear transições | O sistema deve manter registro das mudanças de status para permitir rastreabilidade. | Média | P/AV |

## 4.7 Gestão operacional e indicadores

| ID | Requisito | Descrição | Prioridade | Base |
| :--- | :--- | :--- | :--- | :--- |
| **RF-GES-01** | Calcular tempo médio | O sistema deve monitorar ou calcular o tempo médio de execução dos serviços. | Alta | O |
| **RF-GES-02** | Consultar indicador | O sistema deve disponibilizar os dados ou consulta necessários para acompanhar o tempo médio de execução. | Média | O/AV |

## 4.8 Autenticação e integração externa

| ID | Requisito | Descrição | Prioridade | Base |
| :--- | :--- | :--- | :--- | :--- |
| **RF-SEG-01** | Autenticar acesso administrativo | O sistema deve autenticar usuários das APIs administrativas por meio de JWT. | Alta | O |
| **RF-SEG-02** | Proteger endpoints administrativos | O sistema deve exigir autenticação válida nos endpoints classificados como administrativos. | Alta | O/AV |
| **RF-INT-01** | Integração com gateway | A arquitetura de contexto prevê integração com gateway de pagamentos. Operações, momento do pagamento, estados, callbacks e tratamento de falhas deverão ser especificados antes de tornar esta integração requisito implementável. | Média | P/AV |

## 5. Regras de negócio

As regras abaixo consolidam restrições expressas e regras
operacionais necessárias para dar consistência aos fluxos.

| ID | Regra | Classificação |
| :--- | :--- | :--- |
| **RN-01** | Uma OS deve estar associada a um cliente identificado por CPF ou CNPJ. | Obrigatória |
| **RN-02** | A OS deve referenciar um veículo com placa, marca, modelo e ano. | Obrigatória |
| **RN-03** | O orçamento deve ser calculado a partir dos serviços, peças e insumos incluídos na OS. | Obrigatória |
| **RN-04** | A decisão do cliente sobre o orçamento deve ser registrada como aprovação ou rejeição. | Obrigatória |
| **RN-05** | O ciclo de vida da OS deve utilizar os seis status definidos. | Obrigatória |
| **RN-06** | As mudanças de status devem respeitar transições válidas, e não ser uma alteração arbitrária de texto. | Obrigatória; matriz de transição a validar |
| **RN-07** | A consulta de andamento deve retornar apenas informações da OS que o cliente esteja autorizado a consultar. | Segurança; mecanismo de identificação/autorização a validar |
| **RN-08** | O cálculo do orçamento deve utilizar valores vigentes dos itens ou preservar os valores aplicados no momento da composição, para manter consistência histórica. | A validar |
| **RN-09** | A saída/consumo de item deve respeitar a disponibilidade do estoque e não gerar saldo negativo. | A validar |
| **RN-10** | A movimentação de estoque relacionada à OS deve manter vínculo/rastreabilidade com a ordem correspondente. | A validar |
| **RN-11** | A exclusão de cadastros que possuam vínculos históricos não deve invalidar OS já registradas; avaliar inativação lógica. | A validar |
| **RN-12** | O tempo médio deve ser calculado a partir de marcos temporais consistentes de início e fim da execução. | A validar: definir marcos e critérios de cálculo |
| **RN-13** | O pagamento via gateway, caso implementado, deve possuir estados e tratamento de confirmação/falha definidos pelo contrato da integração. | A validar |

## 5.1 Matriz inicial de status da OS

| Status | Significado funcional | Próxima etapa / condição |
| :--- | :--- | :--- |
| **Recebida** | OS registrada pela oficina. | Encaminhar para diagnóstico. |
| **Em diagnóstico** | Veículo em avaliação e identificação dos serviços/itens necessários. | Concluir diagnóstico e preparar orçamento. |
| **Aguardando aprovação** | Orçamento disponibilizado ao cliente e aguardando decisão. | Aprovação: encaminhar para execução; rejeição: definir encerramento, revisão ou cancelamento. |
| **Em execução** | Serviços autorizados sendo realizados. | Concluir os serviços e registrar finalização. |
| **Finalizada** | Execução dos serviços concluída. | Preparar e registrar entrega do veículo. |
| **Entregue** | Veículo entregue ao cliente. | Estado final do fluxo padrão. |

## 6. Requisitos não funcionais

| ID | Categoria | Requisito | Base |
| :--- | :--- | :--- | :--- |
| **RNF-01** | Arquitetura | O back-end deve ser implementado como aplicação monolítica organizada em camadas. | Obrigatório |
| **RNF-02** | Persistência | O banco de dados é de livre escolha; a decisão deve ser justificada. No projeto foi definido PostgreSQL relacional. | Obrigatório / Projeto |
| **RNF-03** | API | As interfaces do back-end devem seguir estilo RESTful. | Obrigatório |
| **RNF-04** | Documentação | A API deve possuir documentação acessível por Swagger, OpenAPI ou equivalente. | Obrigatório |
| **RNF-05** | Segurança | As APIs administrativas devem utilizar autenticação JWT. | Obrigatório |
| **RNF-06** | Validação | Dados sensíveis de identificação (CPF/CNPJ e placa) devem ser validados. | Obrigatório |
| **RNF-07** | Testabilidade | Devem existir testes unitários e de integração para os principais fluxos. | Obrigatório |
| **RNF-08** | Cobertura | A cobertura automatizada deve ser de, no mínimo, 80% nos domínios críticos. | Obrigatório |
| **RNF-09** | Conteinerização | O projeto deve disponibilizar Dockerfile e docker-compose.yml para build e orquestração do ambiente completo. | Obrigatório |
| **RNF-10** | Instalação e operação | O README deve explicar pré-requisitos, configuração e execução local da aplicação e dos testes. | Obrigatório |
| **RNF-11** | Transações | As operações críticas devem tratar adequadamente transações e consistência dos dados. | Obrigatório |
| **RNF-12** | Comunicação | A comunicação entre front-end e back-end deve utilizar HTTP/HTTPS e REST/JSON; o acesso ao banco será realizado pelo back-end. | Projeto |
| **RNF-13** | Manutenibilidade | A solução deve manter separação de responsabilidades entre apresentação/API, aplicação, domínio e infraestrutura, conforme a arquitetura em camadas adotada. | Projeto / AV |
| **RNF-14** | Proteção de dados | Credenciais, tokens e dados sensíveis não devem ser versionados no repositório; segredos devem ser configurados fora do código-fonte. | Obrigatório nas orientações de entrega |
| **RNF-15** | Rastreabilidade | A documentação de domínio e os diagramas devem representar a solução efetivamente implementada. | Obrigatório |

## 7. Interfaces externas e integrações

| Interface | Origem / destino | Dados / protocolo | Observações |
| :--- | :--- | :--- | :--- |
| **Front-end da aplicação** | React ↔ API FastAPI | HTTP/HTTPS; REST; JSON | Consome endpoints de autenticação, cadastros, OS, orçamento, acompanhamento e estoque conforme permissões. |
| **Banco de dados** | API FastAPI ↔ PostgreSQL | SQL via driver/ORM | Persistência relacional; decisões de modelagem e justificativa devem constar na documentação. |
| **Gateway de pagamentos** | API ↔ serviço externo | API HTTP/HTTPS (contrato a definir) | A existência do gateway está indicada no contexto C1. Confirmar se a integração será implementada. |
| **Documentação da API** | Usuários técnicos / avaliadores | Swagger / OpenAPI | Deve permitir compreender e testar os endpoints documentados. |

## 8. Requisitos de dados

Entidades/conceitos de informação identificados a partir do escopo
funcional. A lista não determina, por si só, agregados ou tabelas; essa
decisão deve ser feita durante a modelagem DDD.

| Conceito | Atributos mínimos / informações |
| :--- | :--- |
| **Cliente** | Identificador; CPF ou CNPJ; dados cadastrais necessários ao contato e atendimento. |
| **Veículo** | Identificador; cliente associado; placa; marca; modelo; ano. |
| **Serviço** | Identificador; descrição/nome; valor/preço e informações necessárias à composição do orçamento. |
| **Peça / insumo** | Identificador; descrição; classificação (peça ou insumo); valor/preço; informação de controle de estoque. |
| **Ordem de Serviço** | Identificador; cliente; veículo; serviços; peças/insumos; orçamento; status; datas relevantes. |
| **Orçamento** | Itens que o compõem; valores; total; situação da aprovação; registro da decisão do cliente. |
| **Movimentação de estoque** | Item; tipo de movimentação; quantidade; data; referência à OS quando aplicável. |
| **Histórico de status** | OS; status anterior e novo; data/hora; responsável ou origem da alteração. |
| **Usuário administrativo** | Identificador; credenciais armazenadas com segurança; perfil/permissões a definir. |

## 9. Critérios de aceitação

| ID | Cenário verificável | Resultado esperado |
| :--- | :--- | :--- |
| **CA-01** | Cadastrar cliente com CPF/CNPJ válido e tentar cadastrar documento inválido. | Cadastro válido é persistido; documento inválido é rejeitado com mensagem adequada. |
| **CA-02** | Cadastrar veículo com placa, marca, modelo e ano; informar placa inválida. | Veículo válido é associado ao cliente; placa inválida é rejeitada. |
| **CA-03** | Criar OS para cliente e veículo existentes, incluindo serviços e peças/insumos. | OS é criada com os vínculos e itens informados. |
| **CA-04** | Gerar orçamento para uma OS com serviços e itens. | Sistema calcula e apresenta o total a partir dos itens incluídos. |
| **CA-05** | Registrar aprovação e rejeição de orçamento. | Decisão do cliente fica registrada e pode ser consultada. |
| **CA-06** | Percorrer o fluxo de status da OS. | Status são atualizados conforme ações válidas e transições inválidas são impedidas. |
| **CA-07** | Consultar andamento de uma OS pela API do cliente. | API retorna status e dados de acompanhamento permitidos para aquele cliente. |
| **CA-08** | Executar operações administrativas sem JWT e com JWT válido. | Acesso sem autenticação é negado; token válido permite acesso conforme autorização. |
| **CA-09** | Cadastrar peças/insumos e registrar movimentação de estoque. | Saldo é atualizado e movimentação fica registrada. |
| **CA-10** | Consultar o tempo médio de execução dos serviços. | Sistema apresenta ou disponibiliza dados calculados a partir dos registros de execução. |
| **CA-11** | Executar testes automatizados e gerar relatório de cobertura. | Existem testes unitários e de integração; domínios críticos atingem pelo menos 80% de cobertura. |
| **CA-12** | Subir o ambiente usando Docker Compose e consultar a documentação. | Aplicação e dependências iniciam conforme README; Swagger/OpenAPI está acessível. |

## 10. Segurança, privacidade e tratamento de erros

- Autenticar as APIs administrativas com JWT e validar assinatura,
    expiração e demais claims aplicáveis.

- Validar e normalizar CPF/CNPJ e placa antes de persistir os dados.

- Não retornar dados pessoais além do necessário para a operação
    solicitada.

- Garantir que a consulta do cliente não permita enumerar ou acessar
    OS de terceiros; o mecanismo de autenticação/identificação do
    cliente precisa ser definido.

- Tratar erros de validação, ausência de recursos, conflitos de
    negócio e falhas de integração com respostas HTTP coerentes.

- Registrar eventos relevantes para auditoria operacional sem expor
    senhas, tokens ou segredos nos logs.

- Utilizar transações nas operações que alterem conjuntamente OS,
    orçamento e estoque, conforme limites de consistência definidos.

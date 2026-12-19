# Linguagem Ubíqua — Gestão de Manutenção Veicular (Tech Challenge)

## 1. Objetivo
Este documento define o vocabulário comum, preciso e compartilhado entre especialistas de domínio e o time de desenvolvimento para o sistema de **Gestão de Manutenção Veicular**.

> **Princípio vivo:** Este dicionário não é estático. Ele deve ser atualizado continuamente na medida em que novas interações com o negócio acontecem, refinando a tensão entre **Realidade vs. Desejo** e evitando termos ambíguos.

---

## 2. Contextos Delimitados (Bounded Contexts)
Os limites abaixo organizam o modelo de domínio de modo que cada termo tenha significado claro e inequívoco dentro do seu contexto:

* **Atendimento e Ordem de Serviço (*Core*):** gerencia o ciclo da Ordem de Serviço (OS), diagnóstico, orçamento, aprovação/rejeição do cliente, transições de status, acompanhamento de andamento e monitoramento do tempo médio de execução.
* **Cadastros de Clientes e Veículos (*Suporte*):** gerencia os dados cadastrais de clientes e veículos vinculados aos atendimentos.
* **Catálogo de Serviços e Estoque de Peças/Insumos (*Suporte*):** gerencia serviços oferecidos, peças/insumos e disponibilidade/saldo em estoque.
* **Identidade e Acesso (*Genérico*):** gerencia autenticação e autorização para acesso protegido às operações administrativas.

---

## 3. Glossário da Linguagem Ubíqua

| Termo / Expressão | Contexto Delimitado | Definição no Negócio | Como Refletir no Modelo / Código |
| :--- | :--- | :--- | :--- |
| **Ordem de Serviço (OS)** | Atendimento e Ordem de Serviço | Registro central que acompanha a manutenção de um veículo desde a entrada na oficina até a entrega ao cliente. | Entidade `OrdemDeServico` e consultas/endpoints de acompanhamento. |
| **Observações** | Atendimento e Ordem de Serviço | Registro de detalhes para auxiliar no serviço. | Entidade `OrdemDeServico` e consultas/endpoints de acompanhamento. |
| **Fila de (OS)** | Atendimento e Ordem de Serviço | Listagem de ordens de serviços separadas por status. | Entidade `OrdemDeServico` e consultas/endpoints de acompanhamento. |
| **Notificação** | Atendimento e Ordem de Serviço | Disparo de mensagem para alerta de alguma troca de status ou ação necessária por parte do cliente ou atendente. | Serviço externo de disparo. |
| **Transição de Status da OS** | Atendimento e Ordem de Serviço | Mudança controlada entre os estados da OS (*Recebida*, *Em diagnóstico*, *Aguardando aprovação*, *Em execução*, *Finalizada*, *Entregue*) conforme regras de negócio. | Métodos explícitos de transição de estado e validações de fluxo (evitar simples *setters* genéricos). |
| **Orçamento** | Atendimento e Ordem de Serviço | Levantamento de serviços e peças/insumos necessários após o diagnóstico, submetido à decisão do cliente. | Objeto de valor ou entidade/estrutura associada à OS com cálculo de itens. |
| **Aprovação / Rejeição de Orçamento** | Atendimento e Ordem de Serviço | Decisão do cliente sobre o orçamento apresentado, determinando o avanço para execução ou o ajuste/encerramento da OS. | Comandos/operações `aprovarOrcamento()` e `rejeitarOrcamento()` e seus efeitos sobre a OS e recursos. |
| **Tempo Médio de Execução** | Atendimento e Ordem de Serviço | Indicador de acompanhamento da duração média da execução dos serviços na oficina. | Consulta/serviço de cálculo ou leitura de métricas de execução. |
| **Cliente** | Cadastros de Clientes e Veículos | Pessoa (física ou jurídica) proprietária ou responsável pelo veículo atendido, com dados cadastrais válidos. | Entidade `Cliente` com validações de identificação (ex.: CPF/CNPJ). |
| **Veículo** | Cadastros de Clientes e Veículos | Automóvel atendido pela oficina, identificado por dados como placa, marca, modelo e ano. | Entidade `Veiculo` vinculada ao cliente e referenciada na OS. |
| **Serviço** | Catálogo de Serviços e Estoque | Tipo de mão de obra ou manutenção oferecido pela oficina para compor um orçamento e uma OS. | Entidade `Servico` no contexto de catálogo. |
| **Produto** | Catálogo de Serviços e Estoque | Materiais ou componentes utilizados na manutenção e a quantidade disponível para uso/reserva/baixa. | Entidades `Produto` e operações de controle de quantidade/estoque. |
| **Acesso Autorizado** | Identidade e Acesso | Permissão válida de um usuário autenticado para executar operações administrativas ou acessar recursos protegidos. | Políticas/mecanismos de autenticação e autorização (ex.: JWT). |

---

## 4. Diretrizes de Uso e Boas Práticas
* **Evite jargões técnicos no lugar de regras de negócio:** prefira termos como `rejeitarOrcamento()` ou `iniciarExecucao()` em vez de nomes genéricos como `atualizarStatus()` ou `processarDados()`.
* **Respeite os limites entre contextos:** quando o mesmo conceito aparecer em contextos diferentes, explicite seu papel local ou traduza-o na fronteira do contexto em vez de misturar responsabilidades em uma única estrutura.
* **Valide com o *Domain Expert*:** sempre que surgir dúvida sobre o significado de um termo durante o *Event Storming*, *code review* ou testes, alinhe com o especialista de domínio e registre a decisão aqui.
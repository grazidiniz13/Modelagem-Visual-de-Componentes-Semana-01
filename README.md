# Arquitetura de Componentes UML – Fluxo de Pedidos (iFood)

Modelagem visual de alto nível (sem código) representando a arquitetura de componentes do sistema **iFood** com foco no fluxo de realização, pagamento e entrega de pedidos, incluindo recursos de escalabilidade e alta disponibilidade.

## Diagrama de Componentes

![Diagrama de Componentes UML - iFood](DIAGRAMA%20IFOOD.jpeg)

> 📄 **Versão em documento:** [Clique aqui para visualizar ou baixar o diagrama em PDF](DIAGRAMA%20IFOOD.jpeg)

---

## Parte 1 – Escopo e Responsabilidades dos Componentes

* **Sistema Escolhido:** iFood
* **Escopo Definido:** Apenas o fluxo principal de visualização de cardápio, montagem do carrinho, confirmação do pedido, processamento de pagamento e acompanhamento da entrega.

| Componente | Responsabilidade Principal |
| :--- | :--- |
| **App Cliente** | Interface mobile onde o consumidor consulta cardápios, monta o pedido, efetua o pagamento e acompanha o status da entrega. |
| **App Entregador** | Interface mobile usada pelo entregador para aceitar corridas, confirmar a retirada no restaurante e finalizar a entrega. |
| **Load Balancer** | Distribui o tráfego de requisições entre múltiplas instâncias do API Gateway, evitando sobrecarga e garantindo escalabilidade. |
| **API Gateway** | Ponto único de entrada da arquitetura; gerencia autenticação, *rate limiting* e roteia as chamadas para os microsserviços internos. |
| **Serviço de Catálogo e Pedidos** | Gerencia os cardápios dos restaurantes, valida itens/preços e controla todo o ciclo de vida e status do pedido. |
| **Cache (Redis)** | Armazenamento em memória para consultas rápidas e recorrentes (como cardápios populares), reduzindo a latência e a carga no banco. |
| **Serviço de Pagamentos** | Processa cobranças, valida dados de cartão/meios de pagamento e registra a aprovação financeira do pedido. |
| **Serviço de Notificações** | Dispara alertas em tempo real (Push/WebSocket) sobre atualizações do pedido e da rota para o cliente e o entregador. |
| **Banco de Dados Principal** | Armazena de forma persistente os registros oficiais de pedidos, transações e estados do sistema. |
| **Réplica de Leitura (Bônus)** | Espelha os dados do banco principal para absorver consultas de leitura e mitigar riscos de indisponibilidade. |

---

## Parte 3 – Fluxo da Ação do Usuário e Resiliência

### Narrativa do Fluxo (Fazer Pedido)
O usuário abre o **App Cliente**, escolhe os itens desejados no cardápio e clica em **"Fazer Pedido"**. O **App Cliente** envia uma requisição HTTPS para o **Load Balancer**, que balanceia a carga e encaminha a chamada ao **API Gateway**. O **API Gateway** valida a requisição e a roteia via REST/JSON para o **Serviço de Catálogo e Pedidos**, que consulta o **Cache (Redis)** para leitura rápida de dados e grava o novo pedido no **Banco de Dados Principal**. Em seguida, o **Serviço de Pagamentos** processa e valida a cobrança; assim que o pagamento é confirmado, o **Serviço de Notificações** envia avisos em tempo real para o **App Cliente** e para o **App Entregador** acompanharem o andamento da entrega.

### Mitigação de Ponto Único de Falha (SPOF – Bônus)
Um **Banco de Dados Principal** isolado representa um ponto único de falha (*Single Point of Failure*): caso sofra queda ou lentidão extrema, todo o fluxo de pedidos e pagamentos é interrompido. Para mitigar esse risco na arquitetura, o diagrama inclui uma **Réplica de Leitura** sincronizada continuamente com o banco principal (garantindo alta disponibilidade e divisão de carga de leitura), além do **Load Balancer** na camada de entrada para distribuir o tráfego.

---

## Parte 4 – Reflexão Arquitetural

Desenhar a arquitetura de um sistema antes de iniciar a codificação funciona exatamente como a **planta de uma casa**: permite validar a divisão de responsabilidades, enxergar dependências entre módulos e prever gargalos de escala ou pontos únicos de falha antes que o código seja escrito, evitando retrabalho caro no futuro. Além disso, o diagrama de componentes atua como uma ponte de comunicação clara entre o time técnico — que alinha contratos de integração, protocolos e resiliência — e os *stakeholders* (gerentes, área de produto e investidores), que conseguem compreender de forma visual como o sistema opera, onde estão os riscos críticos e como a solução está preparada para crescer.

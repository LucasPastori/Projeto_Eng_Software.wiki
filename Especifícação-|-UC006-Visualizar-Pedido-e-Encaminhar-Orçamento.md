## Caso de Uso - Visualizar Pedido

|                     |  Solicitar Conserto |
| ------------------- | ------------------- |
|  Identificador      | UC005               |
|  Atores             | Funcionário         |
|  Sumário            | Possibilita que o funcionário visualize a lista de pedidos disponíveis para maiores detalhamentos |
|  Complexidade       | Baixa               |
|  Regras de Negócio  | Não se aplica       |
|  Pré-condições      | Funcionário logado em sua conta;<br>Solicitação de conserto efetuada pelo cliente|
|  Pós-condições      | Funcionário poderá encaminhar o orçamento|
|  Pontos de Inclusão | Não se aplica       |
|  Pontos de Extensão | Não se aplica       |

## Fluxo principal

| Ações do Ator       | Ações do Sistema    |
| ------------------- | ------------------- |
| 1-Ator acessa a aba Geral dos pedidos. | 2-Sistema mostra na tela todos os pedidos em aberto e aguardando orçamento.
| 3-Entra na aba Problema para analisar o orçamento.| 4-Mostra o problema e prazo de entrega;<br> 5-Permite que o funcionário adicione o orçamento e habilita o botão para envia-lo ao cliente.|
| 6-Clica para enviar o orçamento.| 7-Sistema notifica o cliente sobre o orçamento e permite que ele aceite ou recuse.|  

## Fluxo alternativo

| Ações do Ator       | Ações do Sistema    |
| ------------------- | ------------------- |

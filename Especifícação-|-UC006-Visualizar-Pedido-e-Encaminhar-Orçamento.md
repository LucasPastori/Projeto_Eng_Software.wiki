## Caso de Uso - Visualizar Pedido e Encaminhar Orçamento

|                     |  Solicitar Conserto |
| ------------------- | ------------------- |
|  Identificador      | UC005               |
|  Atores             | Funcionário         |
|  Sumário            | Possibilita que o funcionário visualize a lista de pedidos disponíveis para maiores detalhamentos |
|  Complexidade       | Baixa               |
|  Regras de Negócio  | Não se aplica       |
|  Pré-condições      | Funcionário logado em sua conta;<br>Solicitação de conserto efetuada pelo cliente|
|  Pós-condições      | Orçamento encaminhado para o cliente análizar|
|  Pontos de Inclusão | Não se aplica       |
|  Pontos de Extensão | Não se aplica       |

## Fluxo principal

| Ações do Ator       | Ações do Sistema    |
| ------------------- | ------------------- |
| 1-Funcionário acessa a aba Geral dos pedidos. | 2-Sistema mostra na tela todos os pedidos em aberto e aguardando orçamento. |
| 3-Funcionário seleciona o pedido que deseja visualizar, clicando nele. | 4-Sistema abre a tela com maiores informações sobre o pedido, indo automaticamente para a aba com informações gerais do pedido. |
| 5-Funcionário entra na aba Problema para analisar o orçamento.| 6-Sistema mostra o problema e prazo de entrega;<br> 5-Sistema permite que o funcionário adicione o orçamento e habilita o botão para envia-lo ao cliente.|
| 7-Funcionário clica para enviar o orçamento.| 8-Sistema notifica o cliente sobre o orçamento e permite que ele aceite ou recuse.|  

## Fluxo alternativo

| Ações do Ator       | Ações do Sistema    |
| ------------------- | ------------------- |
| 1-Nesse caso, o funcionário selecionou o pedido errado, então clica em outro pedido. | 2-Sistema atualiza a tela com as informações do chamado selecionado; <br> 3-Sistema mostra automaticamente a aba "Geral" do pedido. |
| 4-Funcionário segue com a lógica do fluxo principal. |
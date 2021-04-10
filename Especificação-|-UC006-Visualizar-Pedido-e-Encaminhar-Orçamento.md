## Caso de Uso - Visualizar Pedido e Encaminhar Orçamento

|                     |  Solicitar Conserto |
| ------------------- | ------------------- |
|  Identificador      | UC006               |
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
| 1-Funcionário solicita a lista dos pedidos. | 2-Sistema mostra a lista com todos os pedidos em aberto e aguardando orçamento. |
| 3-Funcionário seleciona o pedido que deseja visualizar. | 4-Sistema mostra os detalhes do pedido. |
| 5-Funcionário solicita informações sobre o problema informado. | 6-Sistema mostra o problema e prazo de entrega. |
| 7-Funcionário envia o orçamento com valores e datas. | 8-Sistema notifica o cliente. |

## Fluxo alternativo

| Ações do Ator       | Ações do Sistema    |
| ------------------- | ------------------- |
| 1-Nesse caso, o funcionário selecionou o pedido errado, então seleciona o pedido correto. | 2-Sistema mostra as informações do pedido selecionado, retornando ao Fluxo Principal no item 4.  |

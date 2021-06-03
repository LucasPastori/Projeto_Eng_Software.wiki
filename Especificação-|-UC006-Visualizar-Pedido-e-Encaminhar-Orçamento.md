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
| 5-Funcionário envia o orçamento com valores e, caso desejar, um novo prazo. | 6-Sistema notifica o cliente. |

## Diagrama Sequencial

<img src = "https://github.com/LucasPastori/Projeto_Eng_Software/blob/main/wiki_images/1.%20Diagrama%20Sequencial%20UC06%20FINAL.jpg"></img>

## Diagrama de Componentes

<img src = "https://github.com/LucasPastori/Projeto_Eng_Software/blob/main/wiki_images/1.%20Diagrama%20de%20Componentes%20UC6.jpg"></img>


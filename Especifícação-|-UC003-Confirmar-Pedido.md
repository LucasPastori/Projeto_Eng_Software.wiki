## Caso de Uso - Confirmar Pedido

|                     |  Confirmar Pedido |
| ------------------- | ------------------- |
|  Identificador      | UC003               |
|  Atores             | Principal:Cliente<br> Secundário:Funcionário             |
|  Sumário            | Após receber o orçamento, possibilita que o cliente aceite ou recuse-o. Caso aceite permite que o cliente escolha a data para retirada do dispositivo que será consertado  |
|  Complexidade       | Média               |
|  Regras de Negócio  | Não se aplica       |
|  Pré-condições      | Cliente esta logado e já solicitou o orçamento; <br>Funcionário enviou o orçamento.|
|  Pós-condições      | Funcionário poderá informar o recebimento do dispositivo e iniciar o conserto; <br> Novas atualizações para o status do pedido aparecerão para o cliente.|
|  Pontos de Inclusão | Não se aplica       |
|  Pontos de Extensão | Não se aplica       |

## Fluxo principal

| Ações do Ator       | Ações do Sistema    |
| ------------------- | ------------------- |
| 1-Cliente acessa a aba Pedidos. | 2-Sistema mostra informações do orçamento solicitado, valor cotado e prazo estipulado pelo funcionário;<br> 3- Sistema habilita o botão para Solicitar o conserto.|
| 4-Cliente concorda com o orçamento e clica em Solicitar Conserto.| 5- Sistema leva para a página onde o cliente pode selecionar o melhor dia e horário para que o dispositivo seja coletado pela equipe de transporte.|
| 6-Cliente seleciona um dia da semana e um horário. | 7-Sistema habilita o botão para confirmar a seleção de data e horário.|
| 8-Clinte confirma a seleção.| 9-Sistema muda para uma tela onde o cliente pode confirmar se o equipamento foi coletado ou informar caso a coleta não tenha ocorrido. |
| 10-Cliente confirma que a coleta ocorreu.| 11-Sistema informa o funcionário que o pedido esta em transporte e habilita para que ele informe que o dispositivo chegou.|
| 12-Funcionário entra no pedido do cliente na aba Pedidos -> Geral e clica em confirmar recebimento.| 13- Sistema envia o pedido para a aba de pedidos em andamento;<br> 14-Sistema altera o status do pedido para o cliente, informando que o equipamento está com a equipe de manutenção e o atendimento começou.|   

## Fluxo alternativo 1

| Ações do Ator       | Ações do Sistema    |
| ------------------- | ------------------- |
| 1-Cliente não aceita o orçamento dentro de um período de 7 dias.| 2- Sistema cancela o pedido, deletando o dispositivo da aba Pedidos na tela do cliente;<br> 3- Sistema deleta a solicitação dos pedidos na tela do funcionário;<br> 4-Sistema informa o cliente que seu pedido foi cancelado devido a falta de retorno do cliente.|

## Fluxo alternativo 2

| Ações do Ator       | Ações do Sistema    |
| ------------------- | ------------------- |
| 1-Cliente informa na aba pedidos que o pedido não foi retirado na data marcada.| 2- Sistema retorna para a página de seleção de datas|
| 3-Cliente informa novo dia e horário e confirma a seleção.| 4- Sistema mostra página informando dia e horário da nova retirada e retorna ao Fluxo Principal no item 10|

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
| 1-Cliente solicita lista de pedidos. | 2-Sistema mostra lista de pedido. |
| 3-Cliente seleciona pedido. | 4-Sistema mostra informações do pedido, com orçamento.|
| 4-Cliente solicita conserto.| 5-Sistema mostra as opções de dia e horário da coleta. |
| 6-Cliente seleciona um dia da semana e um horário. | 7-Sistema valida os dados;<br> 8-Sistema solicita confirmação. |
| 9-Clinte confirma a seleção do dia e horário. | 10-Sistema solicita confirmação da coleta |
| 11-Cliente confirma que a coleta ocorreu. | 12-Sistema notifica Funcionário sobre o transporte do equipamento;<br> 13-Sistema solicita ao Funcionário confirmação da coleta do equipamento|
| 14-Funcionário confirma coleta do dispositivo. | 15-Sistema notifica cliente que o dispositivo está com o Funcionário.|

## Fluxo alternativo 1

| Ações do Ator       | Ações do Sistema    |
| ------------------- | ------------------- |
| 4-Cliente não aceita o orçamento dentro de um período de 7 dias.| 5-Sistema cancela o pedido;<br> 3-Sistema deleta solicitação enviada ao funcionário;<br> 6-Sistema notifica Funcionário que o pedido foi cancelado;<br> 7-Sistema notifica o cliente que seu pedido foi cancelado;<br> 8 - Encerra caso de uso.|

## Fluxo alternativo 2

| Ações do Ator       | Ações do Sistema    |
| ------------------- | ------------------- |
| 11-Cliente informa que o dispositivo não foi retirado.| 11A-Sistema solicita seleção de datas retornando para etapa 5 do fluxo principal.|

## Diagrama Sequencial

<img src = "https://github.com/LucasPastori/Projeto_Eng_Software/blob/main/wiki_images/1.%20Diagrama%20Sequencial%20UC03%20FINAL.jpg"></img>

## Diagrama de Componentes

<img src = "https://github.com/LucasPastori/Projeto_Eng_Software/blob/main/wiki_images/1.%20Diagrama%20de%20Componentes%20UC3.jpg"></img>



## Caso de Uso - Solicitar Conserto

|                     |  Solicitar Conserto |
| ------------------- | ------------------- |
|  Identificador      |     UC002           |
|  Atores             |  Cliente            |
|  Sumário            | Possibilita que o cliente solicite o concerto do seu dispositivo já cadastrado|
|  Complexidade       |    Média            |
|  Regras de Negócio  |    Não se aplica    |
|  Pré-condições      | Cliente logado em sua conta e dispositivo previamente cadastrado |
|  Pós-condições      | Notifica o funcionário para envio do orçamento |
|  Pontos de Inclusão | Não se aplica       |
|  Pontos de Extensão | Não se aplica       |

## Fluxo principal

| Ações do Ator       | Ações do Sistema    |
| ------------------- | ------------------- |
| 1 - Cliente solicita a lista de DISPOSITIVOS cadastrados. | 2 - Sistema mostra a lista de dispositivos cadastrados. |
| 3 - Cliente seleciona o dispositivo desejado. | 4 - Sistema solicita para o cliente uma descrição do problema e o prazo desejado. |
| 5 - Cliente descreve o problema e, caso desejar, informa o prazo. | 6 - Sistema valida os dados;<br>
                                                                      7 - Sistema solicitação confirmação. |
| 8 - Cliente confirma a solicitação. |  9 - Sistema gera o pedido;<br>
                                         10 - Sistema encaminha o pedido de orçamento para a equipe de manutenção;<br>
                                         11 - Sistema notifica o cliente que o pedido de orçamento foi registrado. |

## Fluxo alternativo

| Ações do Ator       | Ações do Sistema  |
| ------------------- | ----------------- |
| 9 - Cliente solicita alteração foto do dispositivo. | 10 - Sistema permite o UPLOAD de imagens;<br> 11 - Sistema atualiza a imagem. |
                                                               

## Fluxo alternativo

| Ações do Ator       | Ações do Sistema  |
| ------------------- | ----------------- |
| 12 - Cliente não confirma a solicitação. | 13 - Sistema apaga as informações do pedido. |

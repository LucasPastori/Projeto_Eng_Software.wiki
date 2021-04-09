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
| 1 - Cliente solicita a lista de DISPOSITIVOS cadastrados. | 2 - Sistema leva o cliente para a aba dos seus dispositivos cadastrados. |
| 3 - Cliente seleciona o dispositivo desejado e clica em solicitar orçamento; | 4 - Sistema leva o cliente para outra tela, na qual o cliente pode descrever o problema e o prazo desejado. |
| 5 - Cliente descreve o problema e, caso desejar, informa o prazo;<br> | 6 - Sistema libera o botão para confirmar a solicitação. |
| 7 - Cliente confirma a solicitação; |  8 - Sistema gera o pedido e encaminha para a equipe de manutenção. |

## Fluxo alternativo

| Ações do Ator       | Ações do Sistema  |
| ------------------- | ----------------- |
| 9 - Cliente clica na opção de alterar foto do dispositivo. | 10 - Sistema coleta permite o UPLOAD de imagens;<br> 11 - Sistema atualiza a imagem. |
                                                               

## Fluxo alternativo

| Ações do Ator       | Ações do Sistema  |
| ------------------- | ----------------- |
| 12 - Cliente não confirma a solicitação e sai da tela. | 13 - Sistema apaga as informações do pedido. |

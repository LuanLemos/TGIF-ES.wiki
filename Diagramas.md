## - Diagrama de Classe

![](https://github.com/LuanLemos/TGIF-ES/blob/main/Diagrama%20de%20Classe%20-%20Final.png?raw=true)

## - Diagrama de Casos de Uso

![](https://github.com/LuanLemos/TGIF-ES/blob/main/Diagrama%20de%20Casos%20de%20Uso%20-%20FInal.png)

## - Especificação de Caso de Uso

### - Fluxo Principal

|Ações do Ator|Ações do Sistema|
|-------------|----------------|
|1. O usuário seleciona os produtos que deseja ao carrinho| |
|2. O usuário clica em "Finalizar Pedido" no carrinho| |
| |3. O sistema mostra uma página para inserir informações, como endereço, nome do cliente que é destinado o pedido, cupom.|
|4. O usuário insere as informações requisitadas e clica em avançar.| |
| |5. O sistema atualiza a página e leva o usuário para a página de escolher o meio de pagamento.|
|6. O usuário seleciona o meio de pagamento (boleto, PIX, cartão de crédito, cartão de débito) e insere as informações.| |
|7. O usuário clica em "Finalizar Pedido".| |
| |8. O sistema processa informações e aprova a realização do pedido.|

### - Fluxo Alternativo - Endereço inválido.
|Ações do Ator|Ações do Sistema|
|-------------|----------------|
| |1. O sistema não reconhece o endereço inserido pelo usuário. |
| |2. O sistema mostra em qual campo não foi identificado a entrada. |
| |3. O sistema espera o usuário corrigir para um endereço válido para avançar. |

### - Fluxo Alternativo - Sistema recusa forma de pagamento.

|Ações do Ator|Ações do Sistema|
|-------------|----------------|
| |1. O sistema recusa o pagamento, por não reconhecer. |
| |2. Sistema notifica o usuário sobre o erro. |
| |3. Sistema informa o cliente para entrar em contato com o suporte |
| |4. Sistema retorna para a página do carrinho, sem ter finalizado o pedido, e mantém os produtos escolhidos no carrinho. |

## - Diagrama de Sequência

![](https://github.com/LuanLemos/TGIF-ES/blob/main/Diagrama%20de%20Sequencia%20-%20Final.png?raw=true)
# Atores do sistema 

**Passageiro:** Usuário responsável em solicitar o elevador e utiliza-lo.

**Sensor:** Passa as informações necessárias para o controlador, com o objetivo de mostrar se o elevador está adequado para ser utilizado.

**Controlador máster:** Administra o sistema de controle.

**Controlador:** Ativa os protocolos necessários para o elevador. 



![parte1 drawio (1)](https://user-images.githubusercontent.com/78380697/201566891-20838990-4b26-4f78-a47e-aee82c016145.png)


# Especificações de casos de uso

| Identificação  | C001 |
| ------------- | ------------- |
| Função | Funcionalidade que o passageiro tem ao solicitar o elevador  |
| Atores  | Passageiro  |
| Prioridades  |Essencial  |
| Pré-Condição |  Passageiro estar na frente do elevador |
| Pós-condição  |Passageiro chegar no andar solicitado   |
| Ponto de Inclusão |-|
| Ponto de exclusão|-|





| Identificação  | C002 |
| ------------- | ------------- |
| Função |  Selecionar andar comum|
| Atores  | Passageiro  |
| Prioridades  |normal  |
| Pré-Condição |  Passageiro estar dentro do elevador |
| Pós-condição  | informar o controlador  |
| Ponto de Inclusão |- |
| Ponto de exclusão|  - |



| Identificação  | C003|
| ------------- | ------------- |
| Função | Função que o passageiro tem ao selecionar andar VIP |
| Atores  | Passageiro  |
| Prioridades  | |
| Pré-Condição | Passageiro ser reconhecido pelo reconhecimento facial e ser considerado VIP(C007)  |
| Pós-condição  | Comunicar o controlador  |
| Ponto de Inclusão |- |
| Ponto de exclusão| -  |




| Identificação  | C004 |
| ------------- | ------------- |
| Função | Funcionalidade que o sistema informa o fechamento das portas. |
| Atores  | Sensor  |
| Prioridades  | |
| Pré-Condição | Não haver movimentação perto das portas  |
| Pós-condição  |  Comunicar o controlador |
| Ponto de Inclusão | -|
| Ponto de exclusão|  - |


| Identificação  | C005 |
| ------------- | ------------- |
| Função |Funcionalidade que o sistema tem em encaminhar o elevador para o térreo |
| Atores  | Sensor |
| Prioridades  | |
| Pré-Condição |Ocorrer um incêndio|
| Pós-condição  | Comunicar o controlador |
| Ponto de Inclusão |- |
| Ponto de exclusão|  -|

| Identificação  | C006 |
| ------------- | ------------- |
| Função |Funcionalidade que o sistema tem de notificar que o peso do elevador foi excedido, tanto para descer quanto para subir |
| Atores  | Sensor |
| Prioridades  | |
| Pré-Condição |Atingir o peso total para subir ou descer elevador  |
| Pós-condição  | Comunicar o controlador |
| Ponto de Inclusão | -|
| Ponto de exclusão| -  |


| Identificação  | C007 |
| ------------- | ------------- |
| Função |Funcionalidade que o sistema tem em definir se o passageiro é vip |
| Atores  | Sensor |
| Prioridades  | |
| Pré-Condição |Reconhecimento facial considerar passageiro vip |
| Pós-condição  | Comunicar o controlador |
| Ponto de Inclusão | - |
| Ponto de exclusão|-|



| Identificação  | C008 |
| ------------- | ------------- |
| Função |Funcionalidade que o sistema tem em ativar os protocolos de acordo com a necessidade solicitada |
| Atores  | Controladores |
| Prioridades  | |
| Pré-Condição |Controlador máster liberar acesso para realizar os protocolos  |
| Pós-condição  | |
| Ponto de Inclusão | |
| Ponto de exclusão|   |

| Identificação  | C009 |
| ------------- | ------------- |
| Função | Funcionalidade que o controlador master tem em administrar o sistema  |
| Atores  | Controlador master |
| Prioridades  |Essencial  |
| Pré-Condição |   |
| Pós-condição  |   |
| Fluxo Principal | Administra os controladores|
|Fluxo Secundário [FS001] | Content Cell  |

































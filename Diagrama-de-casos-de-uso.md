# Atores do sistema 

**Passageiro:** Usuário responsável em solicitar o elevador e utiliza-lo.

**Sensor:** Passa as informações necessárias para o controlador, com o objetivo de mostrar se o elevador está adequado para ser utilizado.

**Controlador máster:** Administra o sistema de controle.

**Controlador:** Ativa os protocolos necessários para o elevador. 

# Casos de uso:

C001: Passageiro solicita o chamado do elevador no andar em que se encontra.

C002: Passageiro escolhe o andar comum do edifício e tem livre acesso.

C003: Passageiro escolhe um andar VIP e para realizar o acesso será necessário utilizar o reconhecimento facial.

C004: A porta do elevador fecha após não encontrar nenhum movimento perto da porta.

C005: Encaminhamento para o térreo devido a um incêndio.

C006: Alerta no elevador pois o peso recomendado foi ultrapassado.

C007:  Reconhecimento facial solicitado ao escolher um andar restrito(VIP).

C008: Ativa os protocolos de emergência com a autorização do controlador Master.

C009:Registra os logs de acesso dos passageiros no edifício. 



![parte1alterada2 0 drawio (1)](https://user-images.githubusercontent.com/78380697/202056298-a2d782b8-cb04-44ae-818b-fac79dcee940.png)





# Especificações de casos de uso

| Identificação  | C001 |
| ------------- | ------------- |
| Função | Funcionalidade que o passageiro tem ao solicitar o elevador  |
| Atores  | Passageiro  |
| Prioridades  |Essencial  |
| Pré-Condição |  Passageiro estar na frente do elevador |
| Pós-condição  |Passageiro chegar no andar solicitado   |
| Fluxo principal  |   |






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
| Função | Função que o passageiro tem ao selecionar o andar VIP |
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
| Pré-Condição | Controlador pedir acesso e permissão para realizar os protocolos  |
| Pós-condição  |   |
| Fluxo Principal | Administra os controladores|
|Fluxo Secundário [FS001] | Content Cell  |

































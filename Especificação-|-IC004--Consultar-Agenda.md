Especificação feita por **Enzo de Campos Tatiyama**

|| Caso de Uso |
| --- | --- |
| Identificador | IC004  |
| Atores | Principal: Prestador |
| Sumário | O cliente usa o sistema pra ver a disponibilidade da data do serviço |
| Complexidade | Baixa |
| Pré-Condições | O cliente deve estar logado |
| Pós-Condições | O sistema deve armazenar as informações do agendamento |
| Ponto de Inclusão | Ter recebido uma solicitação de serviço |
| Ponto de Extensão | Não há |

|Fluxo principal|
| --- |
|1 - O prestador de serviço recebe uma solicitação de trabalho.|
|2 - O prestador verifica se possui algum serviço na data solicitada.|
|3 - O prestador escolhe sua decisão sobre o serviço. O caso de uso é encerrado.|

|Fluxo Alternativo|
| --- |
|1 - O prestador decide não aceitar o serviço|
|2 - O prestador decide aceitar o serviço|

|Fluxo de Exceção|
| --- |
|1 - Já existir um serviço na data solicitada|
|1.1 - O sistema mostra um mensagem informando ter um serviço na data|
|1.2 - Impossibilita o prestador aceitar o serviço|
![image](https://user-images.githubusercontent.com/91262894/169425037-b722a32e-08ae-459c-afd0-6c592480e565.png)

# Dicionário 

***

## Prestador
A Classe Prestador é a classe-mãe abstrata de Pres_Empresa e Pres_Pessoa.

| Atributo | Descrição |
| --- | --- |
| CPF | Número do cadastro de pessoa física  |
| Avaliação | Avaliação do prestador |
| Telefone | Número de telefone para contato com o prestador |


## Pres_Empresa
É classe-filha da classe-mãe Prestador, herda os atributos.

| Atributo | Descrição |
| --- | --- |
| - | - |

## Pres_Pessoa
É classe-filha da classe-mãe Prestador, herda os atributos.

| Atributo | Descrição |
| --- | --- |
| - | - |

## Serviço 
Classe que apresenta informações sobre o serviço prestado.

| Atributo | Descrição |
| --- | --- |
| Valor | O valor a ser pago pelo serviço prestado  |
| Data | Data na qual é realizada o serviço a ser prestado |
| Endereço | Local onde é realizado o serviço prestado |

## Cliente
A Classe Cliente é classe-mãe abstrata de Cli_Empresa e Cli_Pessoa.

| Atributo | Descrição |
| --- | --- |
| CPF | Número do cadastro de pessoa física |
| Endereço | Local onde é realizado o serviço prestado |
| Telefone | Número de telefone para contato com o cliente |

## Cli_Empresa
É classe-filha da classe-mãe Cliente, herda os atributos.

| Atributo | Descrição |
| --- | --- |
| - | - |

## Cli_Pessoa
É classe-filha da classe-mãe Cliente, herda os atributos.

| Atributo | Descrição |
| --- | --- |
| - | - |

## Pagamento
Classe que apresenta informações sobre o pagamento a ser realizado.

| Atributo | Descrição |
| --- | --- |
| Valor | O valor a ser pago pelo serviço prestado |
| Forma | Método de pagamento escolhido pelo cliente |
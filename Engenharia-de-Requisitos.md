# 1. Engenharia de Requisitos
As estações de trem freqüentemente fornecem máquinas de vender bilhetes que imprimem 
um bilhete quando um cliente insere a quantia correta para pagar a passagem. As 
máquinas mantêm uma soma total da quantidade de dinheiro que coletou durante toda 
sua operação.

## 1.1 Catálogo dos Atores

|**Ator**|**Deescrição**|
|--------|--------------|
|Cliente|Usuário da máquina de vender bilhetes.|

## 1.2 Diagrama dos Casos de Uso

![Captura de tela 2024-04-03 221551](https://github.com/annaplima/GMUD_Ticket_Machine/assets/82329998/9cc2d564-17a2-474a-bcff-598b98d92b3c)

## 1.3 Especificação dos Casos de Uso
### 1.3.1 CSU01 – Inserir dinheiro

| **Identificador**  | **CSU01**                                                    |
|--------------------|--------------------------------------------------------------|
| Nome               | Inserir dinheiro                                             |
| Atores             | Cliente                                                      |
| Sumário            | Uma quantia de dinheiro é inserida na máquina. É importante  |
| Complexidade       | Médio                                                        |
| Regras de Negócio  | N/D                                                          |
| Pré-condições      | N/D                                                          |
| Pós-condição       | O valor inserido é adicionado ao saldo total disponível.     | 
| Pontos de Inclusão | N/D                                                          |
| Pontos de Extensão | N/D                                                          |


| **Fluxo Principal**                         |                                                           |   
|---------------------------------------------|-----------------------------------------------------------|
| **Ações do Ator**                           | **Ações do Sistema**                                      |
| 1. O Cliente insere uma nota de papelmoeda. |                                                           |
|                                             | 2. O Sistema mostra uma mensagem                          |
|                                             | 3. O Sistema valida a nota de papel-moeda                 |   
|                                             | 4. O Sistema adiciona o valor ao saldo                    |  
|                                             | 5. O Sistema informa que a nota de papelmoeda foi aceita. |   
|                                             | 6. O sistema informa o saldo atual. Caso                  |   
|                                             | de Uso é encerrado.                                       |   


|**Fluxo de Exceção 1: 3a. O Sistema não valida a nota de papel-moeda**||
|-------------------|-----|
|**Ações do Ator**|**Ações do Sistema**|
|-|1. O Sistema devolve a nota de papel-moeda.|
|-|2. Enquanto o Cliente não retirar a nota de papel-moeda, o Sistema informa que a nota de papel-moeda é inválida.|
|3. O Cliente retira a nota de papel-moeda.|-|
|-|4. Volta ao passo 6 do Fluxo Principal.|


### 1.3.2 CSU02 - Solicitar bilhete

|**Identificador**|CSU02|
|-|-|
|**Nome**|Solicitar bilhete|
|**Atores**|Cliente|
|**Sumário**|Um único bilhete de transporte é impresso.|
|**Complexidade**|Fácil|
|**Regras de Negócio**|N/D|
|**Pré-condições**|N/D|
|**Pós-condição**|Um bilhete é impresso e seu valor é debitado do saldo disponivel|
|**Pontos de Inclusão**|N/D|
|**Pontos de Extensão** |N/D|

|**Fluxo de Principal**||
|-|-|
|**Ações do Ator**|**Ações do Sistema**|
|1. O Cliente solicita impressão do bilhete de transporte.|-|
|-|3. O sistema informa o saldo atual. Caso de Uso é encerrado.|
|3. O Cliente retira a nota de papel-moeda.|-|
|-|4. Volta ao passo 6 do Fluxo Principal.|

|**Fluxo de Exceção 1: 2a. O saldo é insuficiente para emissão do bilhete**||
|-|-|
|**Ações do Ator**|**Ações do Sistema**|
|-|1. O Sistema informa que o saldo é insuficiente|
|-|2. Volta ao passo 3 do Fluxo Principal.|


### 1.3.3 CSU03 – Solicitar troco

|**Identificador**|CSU03|
|-|-|
|**Nome**|Solicitar troco|
|**Atores**|Cliente|
|**Sumário**|O troco é devolvido. Vale ressaltar que o troco também é em nota de papel-moeda.|
|**Complexidade**|Fácil|
|**Regras de Negócio**|N/D|
|**Pré-condições**|N/D|
|**Pós-condição**|O valor em nota de papel-moeda é devolvido e o saldo disponível é zerado.|
|**Pontos de Inclusão**|N/D|
|**Pontos de Extensão** |N/D|

|**Fluxo de Principal** |-|
|-|-|
|**Ações do Ator**|**Ações do Sistema**|
|1. O Cliente solicita devolução do saldo restante como troco.|-|
|-|2. O Sistema verifica o saldo e devolve a quantidade do saldo em notas de papelmoeda.|
|-|3. O Sistema zera o valor do saldo.|
|-|3. O sistema informa o saldo atual. Caso de Uso é encerrado|

|**Fluxo de Exceção 1: 3a. O saldo da máquina é insuficiente para emissão do troco**||
|-|-|
|**Ações do Ator**|**Ações do Sistema**|
|-|1. O Sistema informa que a máquina não tem saldo o suficiente para dar troco|
|-|2. Volta ao passo 1 do Fluxo Principal.|



## 1.4 Protótipos
### 1.4.1 Tela principal
![image](https://github.com/annaplima/GMUD_Ticket_Machine/assets/131685750/659ced13-fda8-4c92-82d4-8a2b83e301fa)

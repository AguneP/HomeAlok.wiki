Somos uma empresa onde proprietários podem anunciar seus imóveis para alugar por um período de tempo e por um valor, determinado pelo anunciante. Para que uma pessoa possa alugar esse imóvel para sua estada. Nosso modelo negócio é especializado em estadas de curtos períodos voltado para turismo.

## Atores

* **Proprietário**
* **Inquilino**
* **Gerente**
* **Financeiro(meio de cobrança)**

## Atividades de Negócio

* Proprietário: 
> - **Anunciar Imóvel**;
> - **Cancelar Imóvel**;
> - **Confirmar Aluguel**;
> - **Notificação**;
* Inquilino:
> - **Alugar Imóvel**;
> - **Cancelar**;
> - **Notificação**;
* Gerente:
> - **Recebe Notificação**;
> - **Adicionar Anuncio**;
> - **Adicionar Hospedagem**;
> - **Remover Anuncio**;
> - **Remover Hospedagem**;
> - **Analisa**;
* Financeiro:
> - **Recebe Notificação**;
> - **Efetiva Pagamento**;

## Entrada e Saída das Atividades


* Anunciar Imóvel - **(Entrada/Saída)** Condição do imóvel, endereço do imóvel, dados pessoais do proprietário, valor do aluguel e tempo de hospedagem;
* Cancelar Imóvel - **(Entrada/Saída)** Motivos;
* Confirmar Aluguel - **(Entrada/Saída)** Sim ou Não;
* Notificação - **(Entrada/Saída)** Status;
<br>

* Alugar Imóvel - **(Entrada/Saída)** Tempo de hospedagem pretendido, dados para pagamento, dados pessoais;
* Cancelar Hospedagem - **(Entrada/Saída)** Motivos;
* Notificação - **(Entrada/Saída)** Status;
<br>

* Recebe Notificação - **(Entrada/Saída)** Dados de outros atores;
* Analisa - **(Entrada/Saída)** Condição do imóvel, endereço do imóvel, dados pessoais do proprietário, valor do aluguel e tempo de hospedagem | **(Saída)** Decisão;
* Adicionar Anuncio - **(Entrada)** Condição do imóvel, endereço do imóvel, dados pessoais do proprietário, valor do aluguel e tempo de hospedagem | **(Saída)** Confirmação;
* Adicionar Hospedagem - **(Entrada)** ID imóvel e ID inquilino | **(Saída)** Status;
* Remover Anuncio - **(Entrada)** ID imóvel;
* Remover Hospedagem - **(Entrada)** ID imóvel e ID inquilino | **(Saída)** Status;
<br>

* Recebe Notificação - **(Entrada/Saída)** Dados para pagamento e dados pessoais;
* Efetiva Pagamento - **(Entrada)** Dados para pagamento e dados pessoais | **(Saída)** Confirmação;

![Diagrama de Anuncio e Alugamento](https://user-images.githubusercontent.com/47366164/92289331-7f120e80-eee6-11ea-8327-f80ebafbda8e.png)

![Diagrama_BPNM_Remover_Cancelar](https://user-images.githubusercontent.com/47366164/92289334-81746880-eee6-11ea-9a1a-0c77d9d48880.png)
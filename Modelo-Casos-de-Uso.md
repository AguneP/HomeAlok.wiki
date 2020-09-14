![Diagrama_de_Casos_de_Uso](https://user-images.githubusercontent.com/47366164/93106213-6348fe00-f686-11ea-9b06-1aa8f437bb17.png)

## Descrição:
* **Atores**
* Inquilino: Ator primário que realiza o aluguel mediante pagamento. Podendo também cancelá-lo caso seja necessário.
* Proprietário: Ator primário que realiza o anuncio do imóvel. E herda os casos de uso do inquilino.
* Gerente: Ator secundário que fiscaliza os anúncios e os alugueis.
* Financeiro: Ator secundário que fiscaliza os pagamentos referentes aos alugueis.

* **Casos de Uso**
* Alugar imóvel: Ato de fazer a reserva de um imóvel por um período de tempo, mediante pagamento.
* Cancelar reserva: Ato de cancelar a reserva, mediante a devolução do pagamento menos a taxa de cancelamento.
* Anuncia imóvel: Ato de colocar o imóvel para alugar por um determinado período de tempo.
* Cancelar imóvel: Ato de negar a reserva do inquilino e ou de cancelar o anuncio. 
* Fiscalizar: Ato de fiscalizar a legitimidade do anuncio e do inquilino.
* Verificar pagamento: Ato de Fiscalizar o pagamento do inquilino e verificar o envio para o proprietário.

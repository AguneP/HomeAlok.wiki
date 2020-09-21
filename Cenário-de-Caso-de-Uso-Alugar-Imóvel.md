# Henrique Paoletti Rodrigues; TIA: 31910289

## Regras de Negócio

Identificação | Regra
--------------|------
Rn1 | As contas só serão ativadas após a confirmação via e-mail.
Rn2 | Pagamento pode ser efetuado em até 5 dias.
Rn3 | Proprietário não pode ter antecedentes criminais graves.
Rn4 | Inquilino não pode ter antecedentes criminais graves.
Rn5 | O proprietário precisa ter comprovante de residência.
Rn6 | O usuário deve ter uma conta válida no sistema.
Rn7 | O imóvel tem de estar disponível.
Rn8 | O imóvel deve estar em condição regular.

## Casos de Alugar imóvel – Visão inquilino/proprietário

Identificador | UC004
--------------|-------
Nome | Alugar imovel
Atores | -Proprietários<br>-Inquilinos
Sumário | Faz o processo de reserva do imóvel mediante as condições.
Regras de negócio | Rn6, Rn7, Rn8
Pré condição | Anuncio ativo do imóvel na plataforma
Pós condição | Aluguel efetuado
Pontos de inclusão | Não há
Pontos de extensão | Não há

### Fluxo principal:
Ação do autor | Ação do sistema
--------------|-----------------
1- seleciona o imovel que deseja ser alugado. | 2- Mostra as informações do imovel: localização, imagens, a descrição do imovel, o preço diário da estadia e serviços extras disponíveis.<br> 3- Disponibiliza a entrada do o período da estadia.
4- Insere o período da estadia. | 5- Exibe o preço total da estadia, incluindo as diárias e serviços.<br>6- pede a confirmação da reserva para o usuário.
7- Confirma a locação. | 8- salva a locação no sistema como “pagamento pendente”.<br>9- envia a solicitação de pagamento ao usuário.
10- Efetua o pagamento. | 11- Salva o registro da reserva como pago e envia um e-mail de confirmação para o inquilino e o proprietário.

### Fluxos alternativos:
3- o sistema não disponibiliza a seleção de data para locação.
Ação autor | Ação sistema
-----------|-------------
-----------| 4- retorna o usuário para a pagina do imóvel e exibe uma mensagem de erro.

4- inquilino selecionou uma estadia indisponível (tempo de mais ou invadindo a reserva de outro inquilino).
Ação autor | Ação sistema
-----------|--------------
-----------|5- exibe uma mensagem dizendo que a data é inválida e retorna o usuário para a seleção do tempo de estadia.

6- falha ao mandar o pedido de confirmação.
Ação autor | Ação sistema
-----------|-------------
-----------| 7- retorna o usuário para a pagina do imóvel e exibe uma mensagem de erro.

7- usuário não confirma a reserva.
Ação autor | Ação sistema
-----------|--------------
-----------|8- retorna o usuário para a pagina do imóvel com o tempo de estadia e valores salvos.

9- ocorre falha ao enviar a solicitação de cobrança.
Ação autor | Ação sistema
-----------|-------------
-----------| 10- retorna o usuário a confirmação de reserva e exibe uma mensagem de erro.

10- o usuário não efetua o pagamento no período determinado.
Ação autor | Ação sistema
-----------|--------------
-----------| 11- envia uma mensagem a usuário falando que o processo de locação foi cancelado.<br>12- remove a reserva do sistema.

0.1- o usuário sai da pagina do imóvel.
Ação autor | Ação sistema
-----------|--------------
-----------| 1- retorna o usuário para a página de seleção de imóvel.

7.1- o usuário cancela a reserva antes do pagamento.
Ação autor | Ação sistema
-----------|--------------
-----------| 8- envia uma mensagem confirmando o cancelamento da reserva.<br>9- remove a locação do sistema.

10.1- o usuário cancela a reserva após o pagamento.
Ação autor | Ação sistema
-----------|--------------
-----------|11- envia uma mensagem de cancelamento para o usuário e proprietário.<br>12- remove a reserva do sistema.<br>13- estorna o valor pago pela reserva.

14- falha no estorno do valor da locação.
Ação autor | Ação sistema
-----------|--------------
-----------| 15- exibe uma mensagem de erro e o e-mail do responsável pelas transações financeiras, pede para o usuário entrar em contato pelo e-mail e com o seu banco.
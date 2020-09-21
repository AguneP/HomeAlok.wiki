# Nicollas Escobar Mosca; TIA:31969968

## Regras de Negócio
Identificação | Regra
:------------:|:--------------------------------------------------------
Rn1           |As contas só serão ativadas após a confirmação via e-mail.
Rn2           |Pagamento pode ser efetuado em até 5 dias.
Rn3           |Proprietário não pode ter antecedentes criminais graves.
Rn4           |Inquilino não pode ter antecedentes criminais graves.
Rn5           |O proprietário precisa ter comprovante de residência.
Rn6           |O usuário deve ter uma conta válida no sistema.
Rn7           |O imóvel tem de estar disponível.
Rn8           |O imóvel deve estar em condição regular

## Casos de Fiscalização de reserva – Visão Gerente

Identificador | UC003
--------------|------
Nome | Fiscaliza Reserva
Atores | Gerente
Sumario | Fiscalizar a reserva
Regras de negócio | Rn1, Rn2, Rn3, Rn4
Pré-condições | Solicitação de aluguel e confirmação do pagamento
Pós-condições | Confirmação do aluguel
Pontos de inclusão | Não há
Pontos de extensão | Não há 

### Fluxo Principal:
Ações do Ator | Ações do sistema
--------------|-----------------
1-Recebe as notificações de confirmação de pagamento e solicitação de aluguel | 2-Verifica o inquilino (dados pessoais)<br>3-Verifica o proprietário. (dados pessoais)<br>4-Verifica anuncio (dados do imóvel)
5-Verifica Antecedentes criminais inquilino.<br>6-Verifica Antecedentes criminais proprietário.<br>7-Confirma aluguel | 8-Envia notificação de confirmação para o proprietário<br>9-Envia notificação de confirmação para o inquilino
 	
### Fluxos alternativos:

Passo 2- Dados pessoais inquilino faltando ou divergentes:
Ações do ator | Ações do sistema
--------------|-----------------
--------------|2-Sistema pede para o inquilino ou confirmar os dados pessoais<br>3-Sistema retorna para a confirmação.

Passo 3- Dados pessoais do Proprietário faltando ou divergentes:
Ações do ator | Ações do sistema
--------------|-----------------
--------------|3-Sistema pede para o Proprietário inserir ou confirmar os dados pessoais.<br>4-Sistema retorna para a confirmação.

Passo 4- Dados do imóvel faltando ou divergentes:
Ações do ator | Ações do sistema
--------------|-----------------
--------------|4-Sistema pede para o proprietário inserir ou confirmar os dados do imóvel.<br>5-Sistema retorna para a confirmação.

Passo 5- inquilino possui antecedentes:
Ações do ator | Ações do sistema
--------------|-----------------
--------------|5-Envia notificação para o inquilino: “O aluguel não pode ser efetuado pois ele tem antecedentes.”<br>6-Envia notificação para o proprietário: “O aluguel não pode ser efetuado pois o inquilino tem antecedentes.”<br>7-Retorna para o passo 1.

Passo 6- Proprietário possui antecedentes:
Ações do ator | Ações do sistema
--------------|-----------------
--------------|6-Envia notificação para o proprietário, “O aluguel não pode ser efetuado pois ele tem antecedentes.”<br>7-Envia notificação para o inquilino, “O aluguel não pode ser efetuado pois o proprietário tem antecedentes.”<br>8-Retorna para o passo 1.


Passo 8- Notificação não enviada para o proprietário:
Ações do ator | Ações do sistema
--------------|-----------------
--------------|8-Sistema aguarda 24 horas e envia notificação de confirmação novamente.<br>9-Sistema retorna para o passo 8.

Passo 9- Notificação não enviada para o inquilino:
Ações do ator | Ações do sistema
--------------|-----------------
--------------|9-Sistema aguarda 24 horas e envia notificação de confirmação novamente.<br>10-Sistema retorna para o passo 9.



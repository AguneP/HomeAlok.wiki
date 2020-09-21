# Pedro Agune e Rodrigues; TIA: 31926002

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

## Casos de Anunciar imóvel – Visão Proprietário
Identificador | UC001
--------------|-------
Nome | Anunciar Imóvel
Atores | Proprietário
Sumário | Colocar imóvel para aluguel
Regras de negócio | Rn6
Pré-condições | Validação de dados do proprietário
Pós-condições | Adição de endereço no sistema
Pontos de inclusão | Não há
Pontos de extensão | Não há

### Fluxo Principal:
Ações do Ator | Ações do sistema
--------------|-----------------
1-Solicita documento para adicionar imóvel para alugar. | 2-Verifica dados do proprietário<br>3-Manda formulário para preencher com os dados e documentação necessária.
4-Preenche documento. | 5-Confirma os dados e documentos enviados.<br>6-Adicionar imóvel ao banco de dados do sistema.

### Fluxos Alternativos:
Passo 2 - Dados pessoais do proprietário inválidos:
Ações do ator | Ações do sistema
--------------|-----------------
--------------| 2-Pede para o ator preencher novamente os seus dados pessoais

Passo 5 - Dados do endereço inválido:
Ações do ator | Ações do sistema
--------------|----------------
--------------| 5-Pede para inserir o endereço do imóvel novamente.

Passo 0 - Ator cancela o procedimento:
Ações do ator | Ações do sistema
--------------|-----------------
--------------| 0-O sistema não grava nenhum dado.
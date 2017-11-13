# Tema: Conta

## Épico - [EP4] Gerenciar Conta

<p align='justify'>
Como um usuário eu gostaria de gerenciar uma conta.
</p>

### Histórias de Usuário

<a name="us10">

#### Feature: Criar conta
* [US10] Como um membro externo, gostaria de criar uma conta para que eu pertença a um time.

</a>

<a name="us11">

#### Feature: Entrar em um time
* [US11] Como usuário, eu gostaria de entrar em um time para que seja possível interagir e ficar atualizado
sobre assuntos do time.

</a>

<a name="us12">

#### Feature: Atualizar status
* [US12] Como usuário, gostaria de atualizar meu status para que os membros do meu time vejam meu status atual.

</a>

<a name="us13">

#### Feature: Logar no sistema
* [US13] Como usuário, gostaria de logar no sistema para que eu consiga ter acesso aos times no qual eu faço parte.

</a>

### Testes de Aceitação

#### US-10
* O membro externo deve ser capaz de criar uma conta.
* O membro externo deve ser capaz de fornecer o endereço de email para criação da conta.
* O membro externo deve ser capaz de fornecer o nome completo.
* O membro externo deve ser capaz de fornecer seu nome de exibição para outros usuários.

#### US-11
* O usuário deve ser capaz de entrar em um time após ser convidado por um dos atuais membros do time.
* O usuário deve ser capaz de visualizar as mensagens.
* O usuário deve ser capaz de convidar novos membros para o time.
* O usuário deve ser capaz de silenciar as notificações do time.
* O usuário deve ser capaz de deixar o time.

#### US-12
* O usuário deve ser capaz de atualizar seu status.
* O usuário deve ser capaz de setar um status sugerido pelo Slack ou inserir um próprio.
* O usuário deve ser capaz de limpar seu status quando desejar.
* O usuário deve ser capaz de editar seu status quando desejar.

#### US-13
* O usuário deve ser capaz de logar no sistema.
* O usuário deve ser capaz de selecionar entre os times que ele tem acesso.

### Tarefas

#### US-10
* Criar formulário requisitando endereço de email do membro externo.
* Enviar código de confirmação de email para o email do membro externo.
* Criar formulário requisitando nome completo e nome de exibição do membro externo.

#### US-11
* Entrar em um time através de um convite feito por um dos atuais membros do time.
* Visualizar os detalhes do time.
* Silenciar o time.
* Convidar novos membros
* Deixar um time.

#### US-12
* Atualizar status
* Setar status sugerido pelo Slack
* Inserir um status personalizado
* Limpar status.
* Editar status.
* Remover status.

#### US-13
* Inserir email;
* Inserir senha.

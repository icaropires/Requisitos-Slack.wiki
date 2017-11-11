## Diagrama de caso de uso - Versão 1

<img src="https://github.com/icaropires/Requisitos-Slack/wiki/imagens/Use_Case_Diagram.png" width=800></img>

[UC01](#uc02)

## UC01 - Iniciar uma thread

### 1. Breve descrição
  Caso de uso destinado ao início de threads a partir de mensagens enviadas.

### 2. Atores do caso de uso

#### 2.1 AT01 - Usuário

  O usuário retratado no caso de uso é qualquer usuário que faça parte de um time do Slack.

### 3. Pré-condições

#### 3.1 Usuário deve estar cadastrado em algum time
  Para que AT01 possa logar no sistema, ele deve estar cadastrado em algum time.

#### 3.2 Usuário deve estar conectado a internet

  Para que AT01 possa logar no sistema, ele deve ter conexão com a internet no momento do login.

#### 3.3 Usuário deve possuir acesso ao channel no qual ele deseja iniciar a thread

  Para que AT01 consiga iniciar uma thread a partir de uma mensagem ele precisa ter acesso ao channel no qual ele deseja realizar essa ação.

#### 3.4 Usuário deve possuir ou um navegador em seu dispositivo ou o slack instalado
  Para que AT01 possa logar no sistema, ele deve ter ou um navegador para acessar a página do slack ou o slack instalado em seu dispositivo, seja mobile ou desktop.

### 4. Pós-condições
#### 4.1 O sistema deve iniciar a thread e salvar os replies

Ao término do procedimento a thread da mensagem no qual  foi iniciada deve ter registrado os replies do AT01.

### 5. Fluxo Principal

#### 5.1 Fluxo básico

|Ação do ator |Ação do sistema|
|:-----------:|:-------------:|
|1. AT01 seleciona a opção de iniciar uma thread a partir de uma mensagem. [FE01]|2. Sistema abre um menu para que o AT01 escreva um reply.
|3. AT01 escreve um reply para a thread iniciada.[FA01]| 4. Sistema registra o reply realizado pelo AT01 e salva no log das mensagens da thread.|

#### 5.2 Fluxo alternativo

##### [FA01]


|Ação do ator |Ação do sistema|
|:-----------:|:-------------:|
|1. AT01 não escreve um reply e fecha o menu da thread.|2. Sistema não registra o reply e o menu da thread é fechado.|


## 5.3 Fluxo de exceção

##### [FE01]

|Ação do ator |Ação do sistema|
|:-----------:|:-------------:|
|1. Usuário exclui a mensagem no qual AT01 iniciou uma thread.|2. Sistema deleta a mensagem mas os replies registrados na thread iniciada pelo AT01 não são excluídos.|

<a name="uc02"></a>
## UC02 - Criar channel

### 1. Breve descrição
  Caso de uso que descreve os passos para a criação de um channel em um time do Slack.

### 2. Atores do caso de uso

#### 2.1 AT01 - Usuário
  O usuário retratado no caso de uso é qualquer usuário que faça parte de um time do Slack.

### 3. Pré-condições

#### 3.1 Usuário deve estar cadastrado em algum time
  Para que AT01 possa logar no sistema, ele deve estar cadastrado em algum time.

### 3.2 Usuário deve estar conectado a internet
  Para que AT01 possa logar no sistema, ele deve ter conexão com a internet no momento do login.

### 3.3 Usuário deve possuir ou um navegador em seu dispositivo ou o slack instalado
  Para que AT01 possa logar no sistema, ele deve ter ou um navegador para acessar a página do slack ou o slack instalado em seu dispositivo, seja mobile ou desktop.

### 4. Pós-condições

#### 4.1 O sistema deve criar o channel e enviar convites
Ao término do procedimento o channel deve ser exibido no workspace dos usuários que possuem acesso ao channel.


### 5. Fluxo principal

#### 5.1 Fluxo básico

|Ação do ator |Ação do sistema|
|:-----------:|:-------------:|
|1. AT01 seleciona a opção de criar um novo channel.|2. Sistema abre um menu para que o AT01 forneça o nome, propósito, convites e visibilidade do channel.|
|3. AT01 fornece as informações do channel.[FA01]|4. Sistema cria o novo channel e o exibi no workspace de acordo com a visibilidade e convites fornecidos pelo AT01.|

#### 5.2 Fluxo alternativo

|Ação do ator |Ação do sistema|
|:-----------:|:-------------:|
|1. AT01 não fornece as informações de criação do channel e fecha o menu de criação do channel.|2. Sistema não cria o channel e menu para criação do channel é fechado.|

#### 5.3 Fluxo de exceção
  Não se aplica.


## UC03 - Pinar Item
### 1. Breve descrição
  Caso de uso referente a funcionalidade de pinar itens em um channel.

### 2. Atores do caso de uso
#### 2.1 AT01 - Usuário
  O usuário retratado no caso de uso é qualquer usuário que faça parte de um time do Slack e que pertença ao channel no qual ele irá pinar a mensagem.

### 3. Pré-condições
#### 3.1 Usuário deve estar cadastrado em algum time
  Para que AT01 possa logar no sistema, ele deve estar cadastrado em algum time.

#### 3.2 Usuário deve estar conectado a internet
  Para que AT01 possa logar no sistema, ele deve ter conexão com a internet no momento do login.

#### 3.3 Usuário deve possuir acesso ao channel no qual ele deseja pinar o item
  Para que AT01 consiga pinar um item a partir de uma mensagem ele precisa ter acesso ao channel no qual ele deseja realizar essa ação.

#### 3.4 Usuário deve possuir ou um navegador em seu dispositivo ou o slack instalado
  Para que AT01 possa logar no sistema, ele deve ter ou um navegador para acessar a página do slack ou o slack instalado em seu dispositivo, seja mobile ou desktop.

### 4. Pós-condições

#### 4.1 O sistema deve salvar a mensagem no items pinados do channel
Ao término do procedimento o item pinado deve estar visível aos usuários com acesso ao channel no qual ele foi pinado na área “itens pinados” do channel.



#### 5. Fluxo principal
##### 5.1 Fluxo básico

|Ação do ator |Ação do sistema|
|:-----------:|:-------------:|
|1. AT01 seleciona a opção de pinar a mensagem.[FA01] | 2. Sistema abre um menu para que o AT01 confirme a ação. |
|3. AT01 concorda em pinar a mensagem. [FA02] | 4. Sistema salva a mensagem na área “pined items” do channel.|

##### 5.2 Fluxo alternativo

|Ação do ator |Ação do sistema|
|:-----------:|:-------------:|
|1. AT01 seleciona a opção de despinar a mensagem.|2. Sistema abre um menu para que o AT01 confirme a ação.|
|3. AT01 concorda em despinar a mensagem. [FA02]|4. Sistema retira a mensagem da área “pined items” do channel.|

|Ação do ator |Ação do sistema|
|:-----------:|:-------------:|
|1. AT01 não concorda em executar a ação.|2. Sistema fecha o menu de confirmação da ação e ela não é executada.|

##### 5.3 Fluxo de exceção
  Não se aplica.

## UC04 - Entrar em um time

### 1. Breve descrição
  Especificação do caso de uso referente a um usuário que deseja entrar em um time já existente.

### 2. Atores do caso de uso
#### 2.1 AT01 - Convidado
  O convidado retratado no caso de uso é qualquer pessoa que deseja se registrar em um time do Slack.

#### 2.2 AT02 - Usuário
  O usuário retratado no caso de uso é qualquer usuário que faça parte do time no qual o AT01 deseja fazer parte.

### 3. Pré-condições
#### 3.1 Usuário deve possuir uma conta de email
  Para que AT01 possa receber o convite de participar, enviado pelo AT02, em um time ele deve possuir uma conta de email.

#### 3.2 Usuário deve estar conectado a internet
  Para que AT01 consiga entrar no time ele deve possuir acesso a internet.

#### 3.3 Usuário deve possuir ou um navegador em seu dispositivo ou o slack instalado
  Para que AT01 possa entrar em um time, é necessário que ele acesse o slack para fornecer a URL do time ou para se cadastrar no time quando receber um convite.

### 4. Pós-condições
#### 4.1 O sistema deve adicionar o novo membro ao time
Ao término do procedimento um novo membro terá sido cadastrado no time.


### 5. Fluxo principal

#### 5.1 Fluxo básico

|Ação do ator |Ação do sistema|
|:-----------:|:-------------:|
|1. AT01 seleciona a opção de se inscrever em um workspace|2. Sistema abre um menu para que o AT01 forneça a URL do time.|
|3. AT01 fornece a URL do time. [FE01][FA01]|4. Sistema registra que o AT01 faz parte do time através da URL fornecida pelo AT01.|

#### 5.2 Fluxo alternativo

##### 5.2.1 - [FA01] - Receber convite

|Ação do ator |Ação do sistema|
|:-----------:|:-------------:|
|1. AT01 recebe e aceita um convite para fazer parte de um time no Slack. [FA02]|2. Sistema registra que o AT01 faz parte do time através da URL fornecida pelo AT01.|

##### 5.2.2 - [FA01] - Enviar convite

|Ação do ator |Ação do sistema|
|:-----------:|:-------------:|
|1. AT02 seleciona a opção de convidar alguma pessoal para fazer parte do time.|2. Sistema abre um menu para que o AT02 forneça o email e nome da pessoa que deseja convidar.|
|3. AT02 fornece as informações requisitadas.|4. Sistema envia um convite para o email da pessoa convidada.|

#### 5.3 Fluxo de exceção

##### [FE01]

|Ação do ator |Ação do sistema|
|:-----------:|:-------------:|
|1. AT01 fornece uma URL que não está vinculada a nenhum time.|2. Sistema informa que a URL não está vinculada a nenhum time.|

## UC05 - Logar no sistema

### 1. Breve descrição
  Usuário deseja logar em um time a partir de algum dispositivo.

### 2. Atores do caso de uso

#### 2.1 AT01 - Usuário
  O usuário retratado no caso de uso é qualquer usuário que deseja realizar login em um time do Slack.

### 3. Pré-condições
#### 3.1 Usuário deve estar cadastrado em algum time
  Para que AT01 possa logar no sistema, ele deve estar cadastrado em algum time.

#### 3.2 Usuário deve estar conectado a internet
  Para que AT01 possa logar no sistema, ele deve ter conexão com a internet no momento do login.

#### 3.3 Usuário deve possuir ou um navegador em seu dispositivo ou o slack instalado
  Para que AT01 possa logar no sistema, ele deve ter ou um navegador para acessar a página do slack ou o slack instalado em seu dispositivo, seja mobile ou desktop.

### 4. Pós-condições
#### 4.1 O usuário deve estar logado no sistema
Ao término do procedimento o usuário deve estar no logado no sistema, com acesso a todo o time.

### 5. Fluxo principal

#### 5.1 Fluxo básico

|Ação do ator |Ação do sistema|
|:-----------:|:-------------:|
|1. AT01 acessa a url de um time que esteja cadastrado. [FA01]|2. Sistema abre formulário de login, pedindo email e senha.|
|3. AT01 preenche informações de email e senha. [FE01][FE02][FE03]|4. Sistema abre interface do slack já dentro do time.|

#### 5.2 Fluxo alternativo
##### 5.2.1 [FA01] - Acessa por um dispositivo que possui slack instalado

|Ação do ator |Ação do sistema|
|:-----------:|:-------------:|
|1. AT01 seleciona opção “Adicionar workspace”.|2. Sistema abre formulário de login, pedindo email e senha.|

#### 5.3 Fluxo de exceção

##### 5.3.1 - [FE01] Usuário esqueceu a senha

|Ação do ator |Ação do sistema|
|:-----------:|:-------------:|
|1. AT01 clica em botão “Forgot password”.|2. Sistema exibe formulário para usuário preencher com o email.|
|3. AT01 preenche email e submete.|4. Sistema envia email ao AT01 com link para ele recuperar sua senha.|
|5. AT01 clica no link.|6. Sistema redireciona AT01 para um formulário requisitando nova senha e confirmação.|
|7. AT01 preenche o formulário.|8. Sistema redireciona o AT01 de volta passo 1 do fluxo básico.|

##### 5.3.2 - [FE02] Usuário esqueceu o email utilizado

|Ação do ator |Ação do sistema|
|:-----------:|:-------------:|
|1. AT01 clica em botão “which email you used”.|2. Sistema exibe opções para AT01 criar novo time ou encontrar o time.|
|3. AT01 seleciona opção para buscar por email.|4. Sistema exibe formulário com campo para AT01 por email.|
|5. AT01 preenche o formulário e submete.|6. Sistema exibe times para o respectivo email.|
|7. AT01 seleciona o time.|8. Sistema redireciona usuário ao passo 1 do fluxo básico.

##### 5.3.3 - [FE03] Usuário errou alguma das informações no formulário

|Ação do ator |Ação do sistema|
|:-----------:|:-------------:|
|1. AT01 submeteu ou senha ou email inválidos.|2. Sistema exibe mensagem de erro, e pede para usuário tentar novamente.|  

## UC06 - Interagir com slackbot

### 1. Breve descrição
  Usuário deseja tirar dúvidas sobre os recursos do slack.

### 2. Atores do caso de uso

#### 2.1 AT01 - Usuário
  O usuário retratado no caso de uso é qualquer usuário que faz parte de um time do Slack.

#### 3. Pré-condições

### 3.1 Usuário deve estar cadastrado em algum time
  Para que AT01 possa logar no sistema, ele deve estar cadastrado em algum time.

### 3.2 Usuário deve estar conectado a internet
  Para que AT01 possa logar no sistema, ele deve ter conexão com a internet no momento do login.

### 3.3 Usuário deve possuir ou um navegador em seu dispositivo ou o slack instalado
  Para que AT01 possa logar no sistema, ele deve ter ou um navegador para acessar a página do slack ou o slack instalado em seu dispositivo, seja mobile ou desktop.

#### 4. Pós-condições
##### 4.1 O usuário deve conseguir tirar sua dúvida com o auxílio do slackbot

Ao término do procedimento o usuário tem que ter conseguido sanar sua dúvida, ou pelo menos obter pistas, com o auxílio do slackbot.


#### 5. Fluxos
##### 5.1 Fluxo básico

|Ação do ator |Ação do sistema|
|:-----------:|:-------------:|
|1. AT01 seleciona slackbot nas mensagens diretas.|2. Sistema abre chat com o slack.|
|3. AT01 digita dúvida e submete.|4. Slackbot responde a dúvida. [FE01]|

#### 5.2 Fluxo alternativo
Não se aplica.

#### 5.3 Fluxo de exceção

##### 5.3.1 - [FE01] Usuário esqueceu a senha

|Ação do ator |Ação do sistema|
|:-----------:|:-------------:|
|1. AT01 digita dúvida e submete.|2. Slackbot não sabe a resposta e retorna texto se desculpando e oferendo opções de ajuda.|

## UC07 - Criar app personalizado
### 1. Breve descrição
  Um usuário deseja criar um app personalizado.

### 2. Atores do caso de uso

#### 2.1 AT01 - Usuário
  O usuário retratado no caso de uso é qualquer usuário que faz parte de um time do Slack.
### 3. Pré-condições
#### 3.1 Usuário deve estar cadastrado em algum time
  Para que AT01 possa logar no sistema, ele deve estar cadastrado em algum time.

#### 3.2 Usuário deve estar conectado a internet
  Para que AT01 possa logar no sistema, ele deve ter conexão com a internet no momento do login.

#### 3.3 Usuário deve possuir ou um navegador em seu dispositivo ou o slack instalado
  Para que AT01 possa logar no sistema, ele deve ter ou um navegador para acessar a página do slack ou o slack instalado em seu dispositivo, seja mobile ou desktop.

### 4. Pós-condições
#### 4.1 O usuário deve possuir um app personalizado pronto para
Ao término do procedimento o usuário deve possuir um app personalizado pronto para ser integrado no workspace de seu time no slack.

### 5. Fluxos
#### 5.1 Fluxo básico

|Ação do ator |Ação do sistema|
|:-----------:|:-------------:|
|1. AT01 entra página da api do slack pelo navegador.|2. Sistema abre página.|
|3. AT01 seleciona “Start Building”.|4. Sistema abre formulário para AT01 colocar as seguintes informações sobre o app: nome e workspace.|
|5. AT01 preenche o formulário e submete. [FA01] [FE01][FA02]|6. Sistema abre outro formulário para AT01 inserir as funcionalidades e features do app, credenciais e layout. [FA02]|
|7. AT01 salva as informações. [FE02]|8. Sistema salva as informações e volta à página que exibe apps criados. [FE01]|

### 5.2 Fluxos Alternativos
#### 5.2.1 - [FA01] Usuário deseja ver os termos

|Ação do ator |Ação do sistema|
|:-----------:|:-------------:|
|1. AT01 clica em “Slack API Terms of Service.”|2. Sistema redireciona AT01 para página dos termos e licensas|

#### 5.2.2 - [FA02] Usuário deseja ver algum guide

|Ação do ator |Ação do sistema|
|:-----------:|:-------------:|
|1. AT01 clica em na opção de guide correspondente do formulário que está preenchendo.|2. Sistema redireciona AT01 para página de guides relacionados ao formulário que AT01 estava preenchendo.|

### 5.3 Fluxo de exceção
#### 5.3.1 - [FE01] Usuário não preencheu informações suficientes para ativar o botão

|Ação do ator |Ação do sistema|
|:-----------:|:-------------:|
|1. AT01 tenta submeter.|2. Sistema não ativou o botão.|

### 5.3.2 - [FA02] Usuário pode descartar alterações que fez no app

|Ação do ator |Ação do sistema|
|:-----------:|:-------------:|
|1. AT01 clica no botão “Discard changes”.|2. Sistema redireciona AT01 para página de anterior sem salvar as informações.|

## UC08 - Visualizar Estatística Geral

### 1 - Descrição

Caso de uso destinado à análise e observação de estatísticas relacionadas a atividade de um time e seus channels.

### 2 - Atores do Caso de Uso
#### 2.1 - AT01 - Usuário do sistema

O usuário retratado no caso de uso é qualquer usuário que faz parte de um time do Slack.


### 3. Pré-condições
#### 3.1 Usuário deve estar cadastrado em algum time
  Para que AT01 possa visualizar as estatísticas, ele deve estar cadastrado em algum time.

#### 3.2 Usuário deve estar conectado a internet
  Para que AT01 possa visualizar as estatísticas, ele deve ter conexão com a internet.

#### 3.3 Usuário deve possuir um navegador em seu dispositivo
  Para que AT01 possa visualizar as estatísticas, ele deve ter um navegador para acessar a página.

### 4. Pós-condições
#### 4.1 O usuário deve ter visualizado as estatísticas
Ao término do procedimento o usuário deve ter acessado e visualizado todas as estatísticas de um time disponibilizadas pelo Slack.

### 5 - Fluxo principal

#### 5.1 - Fluxo básico

|Ação do ator |Ação do sistema|
|:-----------:|:-------------:|
|1. AT01 seleciona a opção “Analytics” na barra lateral.|2. O sistema abre uma aba no navegador com as estatísticas.|
|3. AT01 tem um visão geral das estatísticas. [FA01][FE01]|-||


### 5.2 - Fluxo alternativo
Não se aplica.

### 5.3 - Fluxo de exceção

#### 5.3.1 - [FE01] O usuário não possui permissão para visualizar as estatísticas.

|Ação do ator |Ação do sistema|
|:-----------:|:-------------:|
|1. AT01 clica, na barra lateral, na opção “Analytics”.|2. O sistema abre uma aba no navegador com as estatísticas.|
|3. AT01 não possui permissão para visualizar as estatísticas pois não é administrador. (Versão paga)|-||

## UC09 - Integrar ferramentas


### 1 - Descrição

Caso de uso referente à integração de outros softwares/ferramentas com o Slack.

### 2 - Atores do Caso de Uso
#### 2.1 - AT01 - Usuário do sistema

O usuário retratado no caso de uso é qualquer usuário que faz parte de um time do Slack.


### 3. Pré-condições
#### 3.1 Usuário deve estar cadastrado em algum time
  Para que AT01 possa integrar ferramentas, ele deve estar cadastrado em algum time.

#### 3.2 Usuário deve estar conectado a internet
  Para que AT01 possa integrar ferramentas,, ele deve ter conexão com a internet.

#### 3.3 Usuário deve possuir um navegador em seu dispositivo
  Para que AT01 possa integrar ferramentas, ele deve ter um navegador para acessar a página.

### 4. Pós-condições
#### 4.1 O usuário deve ter integrado a ferramenta com seu time
Ao término do procedimento o usuário deve ter integrado e configurado a ferramenta de acordo com suas necessidades junto ao seu time no Slack.

### 5 - Fluxo principal
#### 5.1 - Fluxo básico

|Ação do ator |Ação do sistema|
|:-----------:|:-------------:|
|1. AT01 seleciona configurações do channel.|3. O sistema abre uma aba no navegador exibindo as ferramentas que podem ser integradas.|
|2. AT01 seleciona adicionar um app.|8. O sistema instala a ferramenta.|
|4. AT01 seleciona a ferramenta que deseja integrar.|9. A ferramenta é integrada ao Slack.|
|5. AT01 seleciona a opção para instalar a ferramenta. [FA01] [FA02]|-|
|6. AT01 autoriza a ferramenta acessar informações e adicionar comandos no time correspondente no Slack. [FE01]|-|
|7. AT01 seleciona em qual channel ele quer adicionar a integração. [FA03]|-||




### 5.2 - Fluxo alternativo
#### 5.2.1 -  [FA01] O usuário visualiza o site da ferramenta.


|Ação do ator |Ação do sistema|
|:-----------:|:-------------:|
|1. AT01 seleciona visualizar o site da ferramenta.|2. O sistema abre uma aba no navegador exibindo informações sobre a ferramenta.|




#### 5.2.2 -  [FA02] O usuário visualiza as configurações da ferramenta.


|Ação do ator |Ação do sistema|
|:-----------:|:-------------:|
|1. AT01 seleciona visualizar as configurações.|2. O sistema mostra as configurações.|

#### 5.2.3 -  [FA03] O usuário não necessita escolher o channel


|Ação do ator |Ação do sistema|
|:-----------:|:-------------:|
|1. O sistema instala a ferramenta.|-||


### 5.3 - Fluxo de exceção

#### 5.3.1 -  [FA01] O usuário não autoriza a ferramenta acessar as informações do time no Slack.


|Ação do ator |Ação do sistema|
|:-----------:|:-------------:|
|1. AT01 seleciona cancelar|2. O sistema redireciona para a página da ferramenta.|

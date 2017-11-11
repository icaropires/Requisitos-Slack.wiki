## Diagrama de caso de uso - Versão 1

<img src="https://github.com/icaropires/Requisitos-Slack/wiki/imagens/Use_Case_Diagram.png" width=800></img>


## Especificação dos Casos de Uso

+ [UC01](https://github.com/icaropires/Requisitos-Slack/wiki/UC01)
+ [UC02](https://github.com/icaropires/Requisitos-Slack/wiki/UC02)
+ [UC03](https://github.com/icaropires/Requisitos-Slack/wiki/UC03)
+ [UC04](https://github.com/icaropires/Requisitos-Slack/wiki/UC04)
+ [UC05](https://github.com/icaropires/Requisitos-Slack/wiki/UC05)
+ [UC06](https://github.com/icaropires/Requisitos-Slack/wiki/UC06)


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


<a name="uc08"></a>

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


<a name="uc09"></a>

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

<a name="uc10"></a>


## UC10 - Adicionar membro ao time

### 1 - Descrição

Caso de uso referente à adição de um novo membro a um time do Slack.

### 2 - Atores do Caso de Uso

#### 2.1 - ATO1 - Usuário atual do Slack

O ator ATO1 representa um usuário que já faz parte de um time do Slack.

#### 2.2 - AT02 - Candidato a usuário do sistema

O ator AT02 representa qualquer pessoa que possivelmente será integrada a um time do Slack.  


### 3. Pré-condições
#### 3.1 Convidado deve possuir conta de email

Para que o convidado seja integrado a um time do Slack, deve possuir uma conta de email para que possa ser convidado.

#### 3.2

### 4. Pós-condições
#### 4.1 O usuário convidado deve ter integrado ao time
Ao término do procedimento, o membro convidado deve ter sido integrado ao time.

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

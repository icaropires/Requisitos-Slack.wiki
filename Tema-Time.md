# Tema: Time

## Épico - [EP5] Gerenciar um time

<p align='justify'>
Como um usuário eu gostaria de organizar um time.
</p>

### Histórias de usuário

<a name="us14">

#### Feature: Criar Time
* [US14] Como membro externo, eu quero criar time para que eu tenha um local de comunicação com a minha equipe.

</a>

<a name="us15">

#### Feature: Administrar permissões
* [US15] Como gerente, eu quero administrar permissões para que eu controle quem pode realizar algumas ações no time.

</a>

<a name="us16">

#### Feature: Adicionar membro
* [US16] Como usuário, eu quero adicionar membro para que eu consiga integrar mais pessoas a minha equipe.

</a>

<a name="us17">

#### Feature: Visualizar estatísticas
* [US17] Como usuário, eu gostaria de visualizar as estatísticas do time para gerenciar a atividades dos membros.

</a>

<a name="us18">

#### Feature: Criar channels
* [US18] Como usuário, eu quero criar channels para manter as conversas do time organizadas por channel.

</a>

### Testes de Aceitação

#### US-14

* O membro externo deve ser capaz de criar um time.
* O membro externo deve ser capaz de fornecer seu email para criar o time.
* O membro externo deve ser capaz de fornecer seu nome para criar o time.
* O membro externo deve ser capaz de fornecer o nome do time.
* O membro externo deve ser capaz de fornecer o objetivo do time.
* O membro externo deve ser capaz de fornecer o número mínimo e máximo de membros do time.

#### US-15

* O gerente deve ser capaz de escolher qual grupo de usuários pode convidar membros externos para entrar no time.
* O gerente deve ser capaz de escolher qual grupo de usuários pode enviar itens no channel #general.
* O gerente deve ser capaz de escolher qual grupo de usuários pode editar itens enviados.
* O gerente deve ser capaz de escolher qual grupo de usuários pode excluir itens enviados.
* O gerente deve ser capaz de escolher qual grupo de usuários pode criar outros channels.
* O gerente deve ser capaz de escolher qual grupo de usuários pode arquivar channels.
* O gerente deve ser capaz de escolher qual grupo de usuários pode remover membros de algum channel.
* O gerente deve ser capaz de escolher qual grupo de usuários pode ter acesso a estatística do time.

#### US-16

* O usuário deve ser capaz de convidar outros membros enviando convite no email do convidado.
* O usuário deve ser capaz de enviar a URL do time para algum convidado.

#### US-17

* O usuário tem que ser capaz de visualizar as estatísticas do grupo.
* O usuario tem que ser capaz de visualizar as estatísticas individuais.
* O usuário deve ser capaz de visualizar as estatísticas de conversas diretas.
* O usuário deve ser capaz de visualizar as estatísticas dos channels.
* A autorização de acesso a essas estatísticas deve poder ser personalizada.

#### US-18

* O usuário deve ser capaz de criar um novo channel.
* O channel deve poder ser achado por outros usuários.
* Deve ser possível adicionar novos usuários a um channel.
* Adicionar um channel e adicionar usuários ao channel deve ser limitado pelas permissões do usuário.

### Tarefas

#### US-14

* Criar formulário para membro externo fornecer email e nome completo.

* Criar formulário para membro externo fornecer nome, objetivo e número mínimo e máximo do time.

#### US-15

* Criar formulário com seleção do grupo de usuários que pode ter acesso a certas funcionalidades do sistema.

#### US-16

* Criar formulário com endereço de email e nome completo do convidado.

* Criar URL com tempo de expiração para ser usada por um convidado que deseja entrar no time.


#### US-17

* Coletar as estatísticas do time.

* Criar página web para que o usuário possa visualizar as estatísticas.

* Criar aba para "overview".

* Exibir informações sobre "All-Time Usage".

* Exibir informações sobre "active-users", visualização por semana ou por dia dentro de "Overview".

* Exibir informações sobre os "public and private", ou seja, em conversas diretas e channels. Mostrar informações sobre leitura e envio de mensagens.

* Exibir informações sobre "messages-and-files", com visualização de mensagens e arquivos enviados.

* Criar aba para "Channels" que mostrará informações gerais.

* Criar aba para "Members", com informações sobre os membros.

* Adicionar nas diferentes plataformas opções para acessar esse recurso.

* Adicionar configurações de privacidade a qual irá deixar usuários escolherem se querem essas estatísticas ou não.

#### US-18

* Criar formulário para criação de um time.

* Adicionar configurações de permissões para usuários específicos.

* Criar o channel quando o formulário for preenchido corretamente.

* Adicionar opções para criação de times nas diferentes plataformas do slack.

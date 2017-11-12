# Tema: Customização

## Épico - [EP4] Customizar workspace de um time
<p align='justify'>
Como usuário, eu gostaria de customizar o workspace de um time.
</p>

### Histórias de usuário

<a name="us15">

#### Feature: Interagir com o Slackbot


<ul>
<li><p align='justify'>[US15] Como usuário, eu gostaria de interagir com o Slackbot para que eu possa enviar messagens automáticas a membros e/ou channels de um time.</p></li></ul>

</a>

<a name="us16">

#### Feature: Criar messagens  personalizadas para a página de carregamento inicial

<ul>
<li><p align='justify'>[US16] Como usuário, eu gostaria de criar messagens  personalizadas para a página de carregamento inicial para que se possa motivar e animar um time.</p></li></ul>

</a>

<a name="us17">

#### Feature: Ajustar Notificações

<ul>
<li><p align='justify'>[US17] Como usuário, eu gostaria de ajustar notificações para que eu receba alertas personalizados quando eu estiver disponível.</p></li></ul>

</a>


### Testes de Aceitação

#### US-15

* O usuário tem que ser capaz de adicionar uma ou mais respostas personalizadas para cada frase correspondente.
* O usuário tem que ser capaz de editar as respostas adicionadas.
* O usuário tem que ser capaz de apagar as respostas adicionadas.
* O usuário tem que ser capaz de adicionar uma ou mais frases que farão o Slackbot enviar a resposta personalizada correspondente.
* O usuário tem que ser capaz de editar as frases que ativam a reposta do Slackbot.
* O usuário tem que ser capaz de apagar as frases que ativam a reposta do Slackbot.
* O usuário deve ser capaz de visualizar o usuário que realizou a última modificação nas repostas do Slackbot.



#### US-16

* O usuário tem que ser capaz de adicionar mensagens personalizadas que aparecerão na página de carregamento.
* O usuário tem que ser capaz de editar as mensagens personalizadas adicionadas.
* O usuário tem que ser capaz de apagar as mensagens personalizadas adicionadas.
* O usuário deve ser capaz de visualizar o usuário que adicionou cada mensagem.
* O usuário deve ser capaz de selecionar mensagens padrão já cadastradas pelo Slack.
* O usuário deve ser capaz de desativar a exibição de todas mensagens padrão já cadastradas pelo Slack.
* O usuário deve ser capaz de desativar individualmente cada mensagem padrão cadastrada pelo Slack.

#### US-17

* O usuário deve ser capaz de selecionar a opção de receber notificações de todos os itens recebidos.
* O usuário deve ser capaz de selecionar a opção de receber notificações de itens recebidos diretamente ou por menções.
* O usuário deve ser capaz de selecionar a opção de não receber notificações de itens recebidos.
* O usuário deve ser capaz de escolher palavras-chave para as quais ele vai receber notificações de itens recebidos com essas palavras-chave.
* O usuário deve ser capaz de inserir um período no qual ele não receberá nenhuma notificação de itens recebidos.
* O usuário deve ser capaz de selecionar o som da notificação de itens recebidos.
* O usuário deve ser capaz de silenciar o som da notificação de itens recebidos.
* O usuário deve ser capaz de ajustar notificações para diferentes channels do time.

### Tarefa

#### US-15

* Exibir repostas e frases já cadastradas.
* Colocar campo para adicionar frase que ativa resposta(s) padrão.
* Colocar campo para adicionar respostas padrão correspondentes.

#### US-16

* Colocar campo para adicionar novas mensagens.
* Colocar botão para desativar exibição de messagens padrão.
* Colocar checkboxes para desativar mensagens padrão do Slack.
* Exibir mensagens cadastradas.

#### US-17

* Colocar formulário para o usuário selecionar se vai receber notificações de itens recebidos: por menção ou diretamente; todos os itens ou não receber notificações.
* Colocar formulário para o usuário escrever as palavras-chave no qual ele quer receber notificações de itens com essas palavras-chave.
* Colocar formulário para o usuário escolher o período no qual ele não quer receber notificações.
* Colocar formulário para o usuário escolher o som de notificações ou se as notificações devem ser silenciadas.
* Colocar formulário para o usuário escolher o channel com notificações personalizadas, sendo elas: silenciar o channel; notificar todas as mensagens e/ou menções e/ou nenhuma para desktop ou mobile.

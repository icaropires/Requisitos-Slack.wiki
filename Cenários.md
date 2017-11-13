# Cenários e Léxicos

## Cenário 1 - C01

| Título|Adicionar mensagens aos favoritos|
|:-----:|-----|
|**Objetivo**| Favoritar mensagens importantes do Slack para o usuário|
|**Contexto**| usuário deseja marcar determinada [mensagem](#11-mensagem) para fácil localização|
|**Atores**| Membros de um grupo|
|**Recursos**| <ul><li> Estar conectado à internet; </li><li>Possuir uma conta no Slack; </li><li>Mensagens enviadas. </li></ul>|
|**Exceção**| <ul><li>Internet parar de funcionar;</li><li>usuário não estar logado.</li></ul>|
|**Episódios**|  <ul><li>usuário entra no Slack;</li><li>usuário clica no botão em formato de estrela ao lado da [mensagem](#11-mensagem) que deseja favoritar.</li></ul>|

## Cenário 2 - C02

| Título|Adicionar reações as mensagens|
|:-----:|-----|
|**Objetivo**|Reagir à mensagens através de [emojis](#4-emojis)|
|**Contexto**| usuário deseja adicionar uma reação através de [emojis](#4-emojis) a uma determinada [mensagem](#11-mensagem).|
|**Atores**|Membros de uma equipe|
|**Recursos**| <ul><li> Estar conectado à internet; </li><li>Possuir uma conta no Slack; </li><li>Mensagens enviadas. </li></ul>|
|**Exceção**| <ul><li>Internet parar de funcionar;</li><li>[mensagem](#11-mensagem) ser apagada antes de o usuário conseguir reagir.</li></ul>|
|**Episódios**|  <ul><li>usuário clica no símbolo do emoji;</li><li>usuário seleciona um emoji entre as opções disponíveis;</li><li>usuário envia o emoji como res[post](#14-post)a.</li></ul>|

## Cenário 3 - C03

| Título|Compartilhamento de arquivos|
|:-----:|-----|
|**Objetivo**|	Compartilhar arquivos|
|**Contexto**| usuário deseja compartilhar arquivos com os membros de um [time](#22-time).|
|**Atores**|Membros de uma equipe|
|**Recursos**| <ul><li> Estar conectado à internet; </li><li>Possuir uma conta no Slack; </li></ul>|
|**Exceção**| <ul><li>Internet parar de funcionar;</li><li> Limite de 5GB para armazenamento.</li></ul>|
|**Episódios**|  <ul><li>usuário clica em adicionar arquivo;</li><li>usuário seleciona a origem do arquivo;</li><li>usuário envia o arquivo.</li></ul>|

## Cenário 4 - C04

| Título|Acompanhamento das estatísticas sobre a atividade dos membros|
|:-----:|-----|
|**Objetivo**|		Monitorar atividades das pessoas em um determinado canal|
|**Contexto**| 	Monitorar atividades das pessoas em um determinado canal.|
|**Atores**|Membros de uma equipe|
|**Recursos**| <ul><li> Estar conectado à internet; </li><li>Possuir uma conta no Slack; </li>li>Possuir um navegador; </li></ul>|
|**Exceção**| <ul><li>Internet parar de funcionar;</li><li> usuário não possui permissão para visualizar este tipo de informação.</li><li>usuário não estar logado</li></ul>|
|**Episódios**|  <ul><li>usuário entra no Slack;</li><li>usuário clica em "estatísticas" ("Analytics");</li><li>usuário é redirecionado para a página com as estatísticas.</li></ul>|

## Cenário 5 - C05

| Título|Adicionar trecho de código|
|:-----:|-----|
|**Objetivo**|O usuário deseja adicionar um trecho de código a um channel/conversa direta.|
|**Contexto**|Pré-condições:<ul><li>o usuário deve estar logado em um dispositivo que possua navegador ou slack instalado;</li><li>o dispositivo deve possuir acesso a internet no momento em que está adicionando o trecho;</li><li>o usuário deve estar logado no slack;</li><li>A versão em execução não pode ser o app mobile.</li></ul>O usuário deseja adicionar um certo trecho de código em uma certa linguagem a um channel/conversa direta.|
|**Atores**|usuário|
|**Recursos**| <ul><li>Dispositivo com capacidade de se conectar a internet e slack instalado ou dispositivo com capacidade de se conectar a internet e navegador.</li></ul>|
|**Exceção**| <ul><li>O slack não oferece suporte a linguagem de programação do código</li></ul>|
|**Episódios**|  <ul><li>usuário seleciona opção de adicionar novo elemento ao channel/conversa direta;</li><li>usuário seleciona "Code or text snippet";</li><li>usuário define um título (opcional);</li><li>usuário seleciona a linguagem de programação cujo código foi escrito;</li><li>usuário escolhe se quer quebra automática de linha;</li><li>usuário seleciona se quer criar um arquivo compartilhado ou não;</li><li>usuário seleciona em que conversa direta/channel o arquivo será enviado;</li><li>usuário insere comentário sobre o código;</li>usuário envia o código na conversa direta/channel</li></ul>|

## Cenário 6 - C06

| Título | Atualizar status |
|:------:|:------------------------|
|**Objetivo**| usuário deseja atualizar seu status do perfil.  |
|**Contexto**| usuário informa a outros membros da equipe seu status atual.<br>Pré requisitos:<ul><li>usuário deve fazer parte de um time do slack;</li><li>usuário deve ter acesso a internet.</li> |
| **Atores** | usuário. |
|**Recursos**| Dispositivo com acesso a internet e a um navegador web (Desktop) ou o aplicativo do slack instalado (mobile) |
|**Exceção**| Conexão com a internet é perdida.  |
|**Episódios**| <ul><li>usuário visualiza seu perfil;</li><li>usuário seleciona um novo status.</li></ul> |

## Cenário 7 - C07

| Título | Criar app personalizado |
|:------:|:------------------------|
|**Objetivo**| Um usuário deseja criar um app personalizado. |
|**Contexto**| <ul><li>usuário deve possuir um time no slack;</li><li>usuário deve estar conectado à internet;</li><li>usuário deve possui um navegador em seu dispositivo.</li></ul>usuário acredita que um app personalizado irá atender melhor as necessidades de seu time. |
| **Atores** | usuário |
|**Recursos**| Dispositivo com capacidade de acessar a internet e navegador |
|**Exceção**| usuário possui apenas o plano free e já tem 10 apps customizados ou de terceiros no time que desejava instalar o novo app. |
|**Episódios**| <ul><li>usuário entra na página da API do slack no navegador;</li><li>usuário seleciona a opção “start building”;</li><li>usuário seleciona opção “Create an App”;</li><li>usuário insere um nome para o app;</li><li>usuário seleciona o workspace;</li><li>usuário seleciona opção “Create an App”;</li><li>usuário seleciona as features e funcionalidades;</li><li>usuário instala o app no workspace; </li></ul> |

## Cenário 8 - C08

| Título | Dividir time em channels |
|:------:|:------------------------|
|**Objetivo**| Melhorar a organização entre possíveis grupos existentes em subgrupos. |
|**Contexto**| Organizando o time. |
| **Atores** | Membros de uma equipe. |
|**Recursos**| <ul><li>Estar conectado à internet;</li><li>Possuir o slack instalado;</li> |
|**Exceção**| <ul><li>Internet parar de funcionar;</li><li>Não possuir privilégios para criação de channel;</li><li>usuário não estar logado</li></ul> |
|**Episódios**| <ul><li>usuário entra no slack;</li><li>usuário clica no botão para criar um novo canal;</li><li>usuário seleciona uma opção entre público ou privado para o canal;</li><li>usuário atribui um nome para o canal;</li><li>usuário possui a opção de adicionar ou não uma descrição para o canal;</li><li>usuário possui a opção de enviar convites para outros usuários;</li><li>usuário clica no botão de criar canal</li></ul> |

## Cenário 9 - C09

| Título | Entrar em um time |
|:------:|:------------------------|
|**Objetivo**| 	usuário deseja integrar algum time |
|**Contexto**| 	usuário recebe o convite o de algum time. |
| **Atores** | Novo membro de um time |
|**Recursos**| <ul><li>Sinal de internet;</li><li>url do time no qual o usuário irá integrar;</li><li> |
|**Exceção**| usuário não ter recebido convite de um time |
|**Episódios**| <ul><li>usuário digita url do time referente;</li><li>usuário fornece seu email e sua senha.</li></ul> |

## Cenário 10 - C10

| Título | 	Iniciar uma thread  |
|:------:|:------------------------|
|**Objetivo**| Manter assuntos paralelos de forma organizada dentro de um mesmo time. |
|**Contexto**| usuário deseja responder a alguma mensagem já enviada enquanto outras conversas ocorrem. |
| **Atores** | Membro de uma equipe. |
|**Recursos**| <ul><li>Estar conectado à internet;</li><li>Possuir o slack instalado;</li><li>mensagem enviada.</li></ul> |
|**Exceção**| <ul><li>usuário não estar logado;</li><li>Internet parar de funcionar;</li><li>mensagem ser apagada antes de finalizar a criação da thread.</li></ul> |
|**Episódios**| <ul><li>usuário entra no slack;</li><li>usuário clica na opção de iniciar uma nova thread.</li></ul> |

## Cenário 11 - C11

| Título | Integração de outras ferramentas  |
|:------:|:------------------------|
|**Objetivo**| Promover a integração de demais ferramentas possivelmente utilizadas pela equipe para auxiliá-la |
|**Contexto**| 	usuário deseja integrar uma ou mais ferramentas utilizadas pela equipe a fim de facilitar a comunicação e o andamento de um determinado projeto  |
| **Atores** | Membros de uma equipe |
|**Recursos**| <ul><li>Estar conectado à internet;</li><li>Possuir acesso ao navegador;</li><li>Possuir conta para ter acesso às ferramentas integradas.</li></ul> |
|**Exceção**| <ul><li>Internet parar de funcionar;</li><li>Não possuir conta nas ferramentas integradas;</li><li>Limitação do número de ferramentas para integração.</li></ul> |
|**Episódios**| <ul><li>usuário clica na opção browse apps;</li><li>usuário seleciona um app;</li><li>usuário clica em install;</li><li>usuário é direcionado para o browser para confirmar instalação;</li><li>usuário configura o app.</li></ul> |

## Cenário 12 - C12

| Título | 	Interagir com o slackbot  |
|:------:|:------------------------|
|**Objetivo**| Tirar dúvidas sobre os recursos do slack |
|**Contexto**| Pré requisitos:<ul><li>usuário deve possuir um time no slack;</li><li>usuário deve estar conectado à internet;</li><li>usuário deve possui um navegador em seu dispositivo ou slack instalado no dispositivo.</li></ul><br>usuário precisa de auxílio sobre dúvidas relacionadas aos recursos do slack. |
| **Atores** | usuário e slackbot |
|**Recursos**| Dispositivo com capacidade de acessar a internet e navegador ou com slack instalado |
|**Exceção**| slackbot não sabe a resposta para a dúvida  |
|**Episódios**| <ul><li>usuário seleciona conversa com o slackbot nas conversas diretas;</li><li>usuário digita dúvida e envia;</li><li>slackbot responde a dúvida.</li></ul> |

## Cenário 13 - C13

| Título | 	mensagens diretas privadas  |
|:------:|:------------------------|
|**Objetivo**| Tratar de assuntos diretos com outra pessoa |
|**Contexto**| usuário deseja conversar em particular com outra pessoa |
| **Atores** | 	Membro de uma equipe |
|**Recursos**| <ul><li>Estar conectado à internet;</li><li>Possuir o slack instalado;</li><li>Ter pelo menos algum outro usuário no time.</li></ul> |
|**Exceção**| <ul><li>usuário não estar logado;</li><li>Internet parar de funcionar;</li></ul> |
|**Episódios**| <ul><li>usuário entra no slack;</li><li>usuário procura a pessoa para quem deseja enviar a mensagem privada;</li><li>usuário seleciona a pessoa;</li><li>usuário envia uma mensagem privada.</li></ul> |

## Cenário 14 - C14

| Título | Pinar item  |
|:------:|:------------------------|
|**Objetivo**| Manter seleção de itens mais importantes para fácil acesso. |
|**Contexto**| usuário deseja marcar seus itens importantes de modo que seja fácil acessá-los posteriormente. |
| **Atores** | Membro de equipe. |
|**Recursos**| <ul><li>Estar conectado à internet;</li><li>Possuir o slack instalado;</li><li>Item enviado.</li><ul> |
|**Exceção**| <ul><li>usuário não estar logado;</li><li>Internet parar de funcionar;</li><li>Item ser apagado antes de o usuário conseguir marcá-lo.</li></ul> |
|**Episódios**| <ul><li>usuário entra no slack;</li><li>usuário clica na opção de marcar um item.</li></ul> |

## Cenário 15 - C15

| Título | usuário loga no sistema |
|:------:|:------------------------|
|**Objetivo**| Ter acesso ao time, aos channels de uma equipe e aos recursos do slack.  |
|**Contexto**| Pré-condições:<ul><li>usuário deve estar conectado à internet;</li><li>usuário deve possui um navegador em seu dispositivo ou o slack instalado;</li><li>usuário deve ter sido convidade ao time.</li></ul> |
| **Atores** | usuário |
|**Recursos**| Dispositivo com acesso a internet e navegador o slack instalado. |
|**Exceção**| usuário foi removido do time |
|**Episódios**| <ul><li>usuário acessa o slack;</li><li>usuário fornece email cadastrado;</li><li>usuário fornece senha.</li></ul> |

## Cenário 16 - C16

| Título | Adicionar Membro ao Time |
|:------:|:------------------------|
|**Objetivo**| Integrar membro ao time do slack |
|**Contexto**| usuário deseja adicionar um membro no time do slack |
| **Atores** | usuário e convidado |
|**Recursos**| Dispositivo desktop ou mobile com acesso a internet |
|**Exceção**| <ul><li>Email do convidado ser inválido;</li><li>Convidado não receber convite pelo email.</li></ul> |
|**Episódios**| <ul><li>usuário seleciona a opção de adicionar novo membro através de convite pelo email;</li><li>usuário fornece email do convidado;</li><li>usuário fornece nome do convidado.</li></ul> |

## Cenário 17 - C17

| Título | Administrar permissões |
|:------:|:------------------------|
|**Objetivo**| Controlar o acesso a certas funcionalidades do time |
|**Contexto**| O gerente deseja selecionar o grupo de usuários que pode ter acesso a certas funcionalidades do time |
|**Atores**| Gerente |
|**Recursos**| <ul><li>Dispositivo desktop ou mobile com acesso a internet;</li><li>Conta com controle de administrar permissões.</li><ul>|
|**Exceção**|<ul><li>Conexão com a internet ser perdida</li><ul>|
|**Episódios**|<ul><li>Gerente seleciona qual funcionalidade ele deseja gerir as permissões;</li><li>Gerente seleciona o grupo de usuários que pode realizar tal funcionalidade</li></ul>|

## Cenário 18 - C18

| Título | Ajustar Notificações |
|:------:|:------------------------|
|**Objetivo**| Personalizar notificações de itens recebidos |
|**Contexto**| usuário deseja personalizar o formato e o horário de recebimento de notificações |
|**Atores**| usuário |
|**Recursos**| <ul><li>Dispositivo desktop ou mobile com acesso a internet</li></ul> |
|**Exceção**| <ul><li>Conexão com a internet perdida</li></ul> |
|**Episódios**| <ul><li>usuário seleciona o formato da notificação no qual ele deseja receber;</li><li>usuário informa o período no qual ele não quer receber notificações.</li></ul> |

## Cenário 19 - C19

| Título | Criar conta |
|:------:|:------------------------|
|**Objetivo**| Criar conta no slack |
|**Contexto**| Membro externo deseja fazer parte de um time do slack |
|**Atores**| Membro externo |
|**Recursos**| <ul><li>Dispositivo desktop ou mobile com acesso a internet;</li><li>Endereço de email.</li></ul> |
|**Exceção**| <ul><li>Conexão com a internet perdida</li></ul> |
|**Episódios**| <ul><li>Membro externo fornece um endereço de email;</li><li>Membro externo confirma email acessando o link enviado no email fornecido;</li><li>Membro externo fornece nome completo, nome para exibição e senha da conta.</li></ul> |

## Cenário 20 - C20

| Título | Criar time |
|:------:|:------------------------|
|**Objetivo**| Criar time no slack |
|**Contexto**| Membro externo deseja criar um time do slack |
|**Atores**| Membro externo |
|**Recursos**| <ul><li>Dispositivo desktop ou mobile com acesso a internet;</li><li>Endereço de email.</li></ul> |
|**Exceção**| <ul><li>Conexão com a internet perdida</li></ul> |
|**Episódios**| <ul><li>Membro externo fornece um endereço de email;</li><li>Membro externo confirma email acessando o link enviado no email fornecido;</li><li>Membro externo fornece nome completo, nome para exibição e senha da conta;</li><li>Membro externo insere as informações do time.</li></ul> |

## Cenário 21 - C21

| Título | Iniciar Conversa Direta |
|:------:|:------------------------|
|**Objetivo**| Mandar itens privados |
|**Contexto**| usuário deseja mandar itens para outros usuários de maneira privada |
|**Atores**| usuário |
|**Recursos**| <ul><li>Dispositivo desktop ou mobile com acesso a internet</li></ul> |
|**Exceção**| <ul><li>Conexão com a internet perdida</li></ul> |
|**Episódios**| <ul><li>usuário seleciona o usuário que ele deseja enviar item;</li><li>usuário escreve um item e pressiona o botão de enviar.</li></ul> |


[1. channel](#1-channel)</br>

[2. collapse](#2-collapse)</br>

[3. edit](#3-edit)</br>

[4. emojis](#4-emojis)</br>

[5. expand](#5-expand)</br>

[6. feed](#6-feed)</br>

[7. highlight](#7-highlight)</br>

[8. highlatada](#8-highlatada)</br>

[9. jump to date](#9-jump-to-date)</br>

[10. make](#10-make)</br>

[11. mensagem](#11-mensagem)</br>

[12. mention](#12-mention)</br>

[13. pinar mensagens](#13-pinar-mensagens)</br>

[14. post](#14-post)</br>

[15. reminder](#15-reminder)</br>

[16. search](#16-search)</br>

[17. slackbot](#17-slackbot)</br>

[18. snippet](#18-snippet)</br>

[19. snoozar](#19-snoozar)</br>

[20. starrar](#20-starrar)</br>

[21. threads](#21-threads)</br>

[22. time](#22-time)</br>

[23. workspace](#23-workspace)</br>

# C

## 1. Channel
Noção:
[channels](#1-channel) são canais de comunicação de um [time](#22-time) do Slack no qual cada [time](#22-time) pode ter vários [channels](#1-channel) podendo esses serem privados para alguns usuários ou não.

Impacto:
Dividir grupos em subgrupos com objetivos mais específicos.

## 2. Collapse
Sinônimo: estreitar, diminuir
Noção:
Possibilidade de estreitar todos os arquivos de um canal atual.

Impacto:
Arquivos que antes poderiam estar [expand](#5-expand)idos podem ser estreitados na tela de um canal atual.

# E

## 3. Edit message
sinônimo: [edit](#3-edit)ar [mensagem](#11-mensagem)
Noção:
Membros de um [time](#22-time) podem [edit](#3-edit)ar mensagens enviadas por ele anteriormente.

Impacto:
Modificar [mensagem](#11-mensagem) enviada.

## 4. Emojis
Noção:
Símbolos que transmitem uma ideia, palavra ou frase.

Impacto:
Membros de um [time](#22-time) podem expressar ideias, reações, palavras ou frases através de imagens (símbolo).

## 5. Expand
Noção:
Possibilidade de [expand](#5-expand)ir todos os arquivos de um canal atual.

Impacto:
Arquivos que estavam estreitos podem ser [expand](#5-expand)idos na tela de um canal atual.

# F

## 6. Feed
Noção:
Adicionar um [feed](#6-feed) do diretório de aplicativos
impacto:

# H


## 7. Highlight

Noção:
Os [highlight](#7-highlight)s são uma forma de atualizar um usuário de maneira mais rápida sobre assuntos importantes de mensagens que ele ainda não visualizou. Eles se baseiam na atividade individual de cada usuário (na interação com apps, outras pessoas e [channel](#1-channel)s que ocorrem regularmente e nas mensagens starradas) ou na atividade não acompanhada de um [channel](#1-channel), ou seja, quando um usuário não visualiza um [channel](#1-channel) há um tempo razoável e as mensagens importantes enviadas são [highlight](#7-highlight)adas para agilizar a atualização da pessoa acerca dos assuntos já abordados. Individualmente, são mostradas na seção “all unreads” e no contexto de um [channel](#1-channel) no próprio local onde as mensagens são exibidas.

Impactos:
Facilitar acompanhamento de decisões passadas.

## 8. Highlatada
Sinônimo: Destacada

Noção:
Adjetivo usado para descrever mensagens que foram marcadas pois não foram lidas por algum usuário.

Impacto:
Atualizar usuário sobre assuntos passados não lidos.

# J

## 9. Jump to date
Sinônimo: pular para data
Noção:
Ir para uma data específica na linha do tempo do slack.

Impacto:
Usuário vê mensagens do dia para o qual realizou o jump.

# M
## 10. Make Calls
Sinônimo: ligar
Noção:
Membros de um [time](#22-time) realizam chamadas de voz ou vídeo com qualquer membro do seu [time](#22-time), seja dentro de canais ou através de mensagens diretas.

Impacto:
Iniciar uma chamada de voz ou vídeo utilizando o ícone do telefone existente na tela do Slack.

## 11. Mensagem

Noção:
Texto enviado por um membro em um [channel](#1-channel) que transmite uma ideia ou opinião.

Impacto:
Comunicar membro(s) de um [channel](#1-channel).
Debater temas que não possuem um consenso.
Decidir datas/horários para encontros.

## 12. Mention
Sinônimo: menção
Noção:
Membros de um [time](#22-time) podem mencionar outros usuários, [channel](#1-channel)s ou todos do [time](#22-time) fazendo menção a eles através do caractere '@'.

Impacto:
Notificar membros de forma especializada e chamativa.
Registrar menções a algum usuário para [post](#14-post)erior consulta.

# P

## 13. Pinar mensagens
Noção:
Mensagens pinadas ficam salvas na área "pined items" do respectivo [channel](#1-channel) no qual ela foi pinada por algum usuário.

Impacto:
Marcar mensagens importantes para o [time](#22-time).

## 14. Post
Noção: Um [post](#14-post) é uma maneira de criar e compartilhar conteúdos (como planos de projeto, por exemplo) diretamente no Slack. Nele, existem as opções de permitir que outras pessoas colaborem e criar um link público que pode ser visualizado em um navegador.

Impacto:

# R
## 15. Reminder
Sinônimo: lembrete
Noção:
Um usuário utiliza o [slackbot](#17-slackbot) para ele lembrar ele mesmo ou outro usuário de algo importante.

Impacto:
Lembrar membro(s) de alguma atividade ou tarefa a ser realizada.
Lembrar membro(s) de alguma informação importante.

# S
## 16.  Search
Sinônimo: busca
Noção:
Busca de mensagens ou arquivo realizadas por um usuário.

Impacto:
Usuário faz um [search](#16-search) em mensagens/arquivos/contatos enviados.



## 17. Slackbot
Noção:
Definir res[post](#14-post)as padrões enviadas pelo [slackbot](#17-slackbot) a partir mensagens pré-determinadas por um usuário.

Impacto:
Mandar mensagens padrão automaticamente.

## 18. Snippet
Noção:
Mensagens com suporte para sintaxe de códigos e formatação de texto.

Impacto:
Usuário envia um [snippet](#18-snippet) com trecho de código ou texto.

## 19. Snoozar
Sinônimo: cochilar, sonecar  (https://www.conjugacao.com.br/verbo-sonecar/)
Noção:
Membros de um [time](#22-time) podem ativar o modo cochilar no Slack, para quando precisarem de um tempo de inatividade.

Impacto:
Notificações serão desabilitadas enquanto o modo cochilar estiver ativado


## 20. Starrar
Sinônimo: Favoritar
Noção:
[channel](#1-channel)s e mensagens starradas ficam marcadas para um usuário no campo "Starred Items" para [post](#14-post)erior visualização.

Impacto:
Marcar mensagens ou [channel](#1-channel)s como importante pessoalmente, além da possibilidade de marcar em um canal.  

# T

## 21. Threads
Noção:
[threads](#21-threads) são assuntos em paralelo dentro de um [channel](#1-channel) que podem ser iniciadas a partir de alguma [mensagem](#11-mensagem) enviada.

Impacto:
Organizar conversas específicas em assuntos separados.

## 22. Time
Noção:
Grupo no Slack formado de [channel](#1-channel)s, membros do [time](#22-time) e administradores.

Impacto:
Utilizar o Slack.

# W
## 23. Workspace
Noção: área de trabalho que agrupa vários [channel](#1-channel)s de uma equipe.

Impacto: Organizar [channel](#1-channel)s e espaço das mensagens na interface do Slack.

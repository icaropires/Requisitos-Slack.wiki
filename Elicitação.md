# Elicitação dos Requisitos

## Identificação de Fontes de Informação

### Participação ativa dos agentes no universo de informação:
<p align='justify'>
O grupo criou uma conta no slack à partir do zero para exploração da ferramenta.
</p>

### Sobre o Slack

[Documentação oficial do Slack](https://slack.com/about)

#### Tutoriais do Slack

[Uso do Slack](https://www.google.com/url?q=https%3A%2F%2Fget.slack.help%2Fhc%2Fen-us%2Fcategories%2F200111606&sa=D&sntz=1&usg=AFQjCNEp1aQEf3pk6RB7EY1kzucHVEgsQw)

[Administração de times pelo Slack](https://get.slack.help/hc/en-us/categories/200122103)

#### Manual do Slack
[Guia para auxiliar na utilização do Slack ](https://get.slack.help/hc/en-us/categories/202622877-Slack-Guides)

### Agentes
#### Usuários
[Quem usa o Slack](https://tecnoblog.net/179267/slack-motivos-para-usar/)
<p align='justify'>
Visando a priorização de usuários mais relevantes, identificamos através de algumas pesquisas, alguns motivos que levaram usuários que buscavam uma melhoria na comunicação de equipes de trabalho.
</p>

### Possíveis Técnicas a serem adotadas pelo grupo para a Elicitação

#### Entrevista
<p align='justify'>
Após sugestão de um dos membros do grupo, optamos por entrevistar um ex-membro da Orc'hestra, empresa Júnior de Software da FGA, com o intuito de mapear como se dá a comunicação entre os membros da empresa. Além disso, iremos entrevistar uma outra empresa júnior que não utiliza a ferramenta Slack, para, dessa forma, incitar a utilização da mesma.
</p>

#### Questionário
<p align='justify'>
A abordagem do questionário será necessária para que possamos levantar questões acerca da comunicação entre equipes em geral. Sendo assim, para que não limitemos o público que poderá se interessar pela ferramenta, optamos por levantar as questões a serem atacadas no questionário e divulgá-lo no grupo do Facebook da FGA, de modo que possamos resolver problemas de comunicações dentro de grupos e subgrupos das engenharias.
</p>

#### Introspecção

<p align='justify'>
A introspecção pode ser útil para esta fase de elicitação dos requisitos do Slack pois, como os membros do grupo fazem parte de uma área de atuação na qual o slack começou a ser difundido, torna-se mais fácil a reflexão das experiências reais dos interessados.
</p>

<a name="op" >

#### Observação Participativa

<p align='justify'>
Optamos por utilizar o Slack na organização do nosso projeto, aprendendo o máximo de seus recursos e integrando o máximo de ferramentas aplicáveis ao nosso projeto.  
</p>

</a>

## Aplicação da estratégia

<a name="q">

### Perfil das pessoas que usam o Slack

<p align='justify'>
Analisando os dados foi descoberto que, de 67 pessoas que responderam o questionário, 53.7% (36 pessoas) utilizam o slack sendo que, dessas 36 pessoas, 29 cursam Engenharia de Software. Porém, apenas 6 pessoas que cursam Engenharia de Software e usam o Slack relataram que o Slack é/foi a principal ferramenta utilizada pelas equipes no qual participaram.
</p>

<p align='justify'>
Das pessoas que não cursam Engenharia de Software, 1 achou difícil utilizar o Slack, 1 achou de dificuldade média e 5 fácil sendo que nenhuma delas usou o tutorial do Slack.
</p>

### MoSCoW segundo as votações

<p align='justify'>
Baseado na avaliação feita pelas pessoas que responderam o quesitonário, onde era pedido para que elas pontuassem as funcionalidades do Slack entre os níveis: "Pouco importante", "Razoavelmente importante", "Importante" e "Muito importante"; criamos a tabela abaixo:
</p>

|                            | MI      | I         |RI|       PI   |
|:-------------------------- | :-------- | :------------- | :--- | :------------- |
| Divisão do time em channels| 32  | 3 | 2 |        0        |
| Threads                    | 13 |  5     |   8   |    1  |
| "Pinar" mensagens          | 18  |  11       |   3  |    2  |
|Mensagens diretas (privada) |      25     |        9        |   2   |  2    |
|Bot                         |     11      |         11       |    7  |  5   |
|API                         |     8      |        4        |   9   |   4   |
|Adicionar mensagens/channels ao favoritos|8|11|5|8|
|Adicionar reações as mensagens|5|6|11|12|
|Estatística geral|11|8|10|3|
|Compartilhamento de arquivos|32|6|0|0|
|Integração de outras ferramentas|29|8|0|0||
<p align="justify">* Os valores apresentados representam o número de pessoas que votaram em cada nível (MI = "Muito importante", I = "Importante", RI = "Razoavelmente Importante", PI = "Pouco importante")</p>

<p align="justify">
Dessa maneira, a partir desses dados coletados, estabelecemos a prioridade das funcionalidades segundo o método MoSCoW. Assim, foi considerado que o nível de prioridade é decidido pela quantidade de votos em cada grau de importância e que esses graus equivalem as categorias do MoSCoW, ou seja, "Muito importante" equivale a "Must", "Importante" a "Should", "Razoavelmente importante" a "Could" e "Pouco importante" a "Won't".

Como resultado, se obtêm a tabela abaixo:
</p>


|                            | Must      | Should         |Could|       Won't|
|:-------------------------- | :--------: | :-------------: | :---: | :-------------: |
| Divisão do time em channels|  X  | | |                |
| Threads                    | X |       |     |      |
| "Pinar" mensagens          | X |        |      |     |
|Mensagens diretas (privada) |   X    |                |     |     |
|Bot *              |     X      |              |     |    |
|API                       |        |               |   X   |      |
|Adicionar mensagens/channels ao favoritos||X|||
|Adicionar reações as mensagens||||X|
|Estatística geral|X||||
|Compartilhamento de arquivos|X||||
|Integração de outras ferramentas|X|||||

<p align="justify">
* No caso de empate entre níveis de importância, foi decidido que o grau mais alto seria preponderante.
</p>

</a>

<a name="i">

### MoSCoW segundo os problemas

#### Problemas de comunicação de equipes

<p align='justify'>
Através do questionário, foi possível analizar os problemas comuns de comunicação que ocorrem entre membros de equipe. Os dados permitem inferir que esses problemas não dependem do tamanho da equipe e se utilizam ou não o Slack.
</p>

<img src="https://github.com/icaropires/Requisitos-Slack/wiki/imagens/verificacao/problemas.png" width=800></img>

<p align="justify">
Baseado nos principais problemas de comunicação mapeados de acordo com o resultado do questionário fizemos uma relação entre esses problemas e a priorização das funcionalidades. São elas:
</p>

* Divisão dos times em channels: "Acompanhamento dos diálogos", "Vários assuntos em paralelo" e "Desvio de foco";
* Threads: "Dificuldade de rastrear mensagens/decisões" e"Acompanhamento dos diálogos";
* "Pinar" mensagens: "Dificuldade de rastrear mensagens/decisões";
* Mensagens diretas (privadas): "Não conseguir contactar membros do grupo" e "Mistura entre assuntos pessoais e de trabalho";
* Adicionar mensagens/channels ao favoritos:
"Dificuldade de rastrear mensagens/decisões", "Acompanhamento nos diálogos";
* Integração de outras ferramentas: "Falta de opções para gestão do grupo";
<p align="justify">
Dessa forma, de acordo com o mapeamento mostrado acima e as principais reclamações das pessoas segundo o resultado do questionário, montamos a tabela abaixo:
</p>

|                            | Must      | Should         |Could|       Won't|
|:-------------------------- | :--------: | :-------------: | :---: | :-------------: |
| Divisão do time em channels|  X  | | |                |
| Threads                    |  X|       |     |      |
| "Pinar" mensagens          |  |      X  |      |     |
|Mensagens diretas (privada) |   X    |                |     |     |
|Bot *              |       |              |    X     |    |
|API                       |        |               |   X   |      |
|Adicionar mensagens/channels ao favoritos||X|||
|Adicionar reações as mensagens||||X|
|Estatística geral|||X||
|Compartilhamento de arquivos|||X||
|Integração de outras ferramentas|||X|||
</a>

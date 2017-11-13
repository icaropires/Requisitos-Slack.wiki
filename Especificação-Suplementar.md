# Especificação Suplementar

## Introdução
<p align='justify'>A seguir, serão apresentados os atributos de qualidade do sistema, como requisitos de usabilidade, desempenho, suportabilidade, compatibilidade e restrições de design.
</p>

### Finalidade
<p align='justify'>Definir os requisitos do software Slack que não foram explicitados na modelagem inicial em casos de uso, juntando e complementando os requisitos do sistema.
</p>

### Escopo
<p align='justify'>Através desta especificação será possível compreender os requisitos não-funcionais do Slack.
</p>

### Definições, acrônimos e abreviações
#### Slack
<p align='justify'> Nome da ferramenta de comunicação.
</p>

### Referências
<p align='justify'>

http://blog.onedaytesting.com.br/acessibilidade-apps/

</p>

### Visão Geral
<p align='justify'>Este documento apresenta a especificação suplementar dos requisitos descrevendo, em detalhes, requisitos de usabilidade, confiabilidade, desempenho, suportabilidade, suas restrições de design, requisitos de sistema de ajuda, interfaces e os requisitos de licenciamento, além de apresentar uma tabela com os requisitos funcionais.
</p>

## Funcionalidade
<p align='justify'>
</p>

# Usabilidade
## Acessibilidade

### Tamanho de Fonte Variado
* O sistema deve proporcionar a opção de editar o tanho da fonte, proporcionando um tamanho variado, de forma a atender as necessidades visuais de cada usuário.

### Atalhos do Teclado

* O sistema deve proporcionar formas de acessar algumas funcionalidades através de atalhos no teclado, de modo que o usuário consiga acesso rápido sem ter de percorrer muitos passos.

### Esquema de Cores Variados

* O sistema deve proporcionar um esquema de cores variado para que elementos decorativos, como logotipos e ilustrações sejam distinguíveis, especialmente caso possuam funcionalidades do sistema em suas representações.

## Acesso Rápido a Itens Importantes

### Busca Centralizada

* O sistema deve proporcionar uma busca centralizada para que o usuário possa pesquisar por diversos itens em uma barra de busca.

### Marcar Item como Importante

* O sistema deve permitir com que o usuário possa marcar um item como importante, podendo piná-lo ou favoritá-lo.

## Eficiência na Comunicação

### Centralização da Comunicação

* O sistema deve permitir com que o usuário tenha uma centralização da comunicação, proporcionando a criação de times, interação remota entre equipes.

# Desempenho


# Suportabilidade

## Suporte a Múltiplas Plataformas

* O sistema deve proporcionar suporte a múltiplas plataformas de modo que o usuário possa utilizar o sistema por vários meios.

### Requisito de Suportabilidade 1:

* Criação de app desktop para sistemas Windows, distribuições Linux e sistema MacOS

### Requisito de Suportabilidade 2:

* Criação de app mobile para Android e IOS.


# Confiabilidade
## Privacidade e Segurança

### Ocultação do Time a Externos

* O sistema deve ocultar times a pessoas externas para garantir uma maior privacidade dos assuntos discutidos, proporcionando suporte a assuntos privados por meio de canais privados e conversas diretas.

### Ciência do Perfil Completo do usuário

* O sistema deve proporcionar segurança às informações que o usuário deposita, tendo ciência do perfil completo do usuário, mas solicitando apenas informações necessárias ao usuário.

### Criptografia de Dados

* O sistema proporciona a criptografia de dados em trânsito e em repouso.

### SAML-based

* O sistema proporciona segurança e privacidade de dados através da utilização da linguagem de marcação de asserção de segurança (SAML), para que o registro dos usuários sejam feitos com base em suas sessões em outro contexto.

### SSO

* O sistema apresenta um padrão de logon de logon único (SSO), fazendo com que o usuário não precise digitar as credenciais.

### Simplicidade no Gerenciamento de Usuários na Nuvem

* O sistema utiliza o padrão SCIM (Sistema para gerenciamento de identidade entre domínios) para proporcionar a simplicidade no gerenciamento de usuários na nuvem, definindo um esquema para representar usuários e grupos, além de uma API REST para todas as operações CRUD necessárias.

### Integração de Apps de Monitoramento e Segurança

* O sistema deve permitir com que o usuário, através da integração de ferramentas, possa conectar ferramentas de monitoramento e segurança ao Slack, assegurando que o conteúdo compartilhado no Slack seja copiado, arquivado e seguro em todos os momentos usando algumas conformidades disponíveis em formas de apps para equipes do Slack.  

## Compartilhamento de Dados

### Compartilhamento de Diversos tipos de Arquivos

* O sistema deve permitir com que o usuário compartilhe dados como arquivos e trechos de código, proporcionando um limite vasto de armazenamento e uma boa infraestrutura de rede.

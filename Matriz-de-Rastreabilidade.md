# Matriz de Rastreabilidade de Requisitos


## Projeto Slack - Matriz de Rastreabilidade

### Backward-from


| RF/RNF | Requisito | Rich Picture | Argumentação | Documento de Elicitação |
| :----: | :-------: | :----------: | :----------: | :---------------------: |
|RF01| Adicionar Membro ao Time | [RP1], [RP5], [RP6], [RP7], [RP8] | - | [OP], [I] ||
|RF02| Adicionar Reação aos itens |  |  |  |
|RF03| Administrar Permissões | [RP4], [RP8] | [MA4] | [OP],[I] |
|RF04| Ajustar Notificações | [RP2], [RP4] | - | [OP], [I], [E] |  
|RF05| Atualizar Status ||||
|RF06| Criar App Desktop | - | - | [OP], [I], [E] |
|RF07| Criar App Mobile | - | - | [OP], [I], [E] |
|RF08| Criar Channel | [RP1], [RP3], [RP6], [RP7], [RP8] | - | [Q], [OP] |
|RF09| Criar Conta | [RP1], [RP3], [RP6], [RP7], [RP8] | - | [OP], [I] |
|RF10| Criar Time | [RP1], [RP3], [RP6], [RP7], [RP8] | - | [OP] |
|RF11| Criar App Personalizado | - | [MA4] | [OP] |
|RF12| Entrar em um Time | [RP1], [RP3], [RP6], [RP7], [RP8] | - | [OP] |
|RF13| Enviar Item | [RP1], [RP3], [RP6], [RP7], [RP8] | - | [Q], [OP], [I] |
|RF14| Favoritar Item | [RP5] | - | [Q], [OP] |
|RF15| Iniciar Conversa Direta | [RP6] | - | [OP], [I] |
|RF16| Iniciar Thread | [RP6] | - |  [Q], [OP]  |  
|RF17| Integrar Ferramentas | [RP1], [RP3], [RP7] | [MA4] | [Q], [OP], [I], [E] |
|RF18| Interagir com Slackbot | [RP7] | [MA1], [MA2] | [OP], [E] |
|RF19| Logar no Sistema | [RP4], [RP6] | - | [OP], [I] |
|RF20| Pinar Item  | [RP5] | - | [Q], [OP] |
|RF21| Visualizar Estatística Geral | [RP3], [RP6], [RP7] | [MA3], [MA4] | [Q], [OP] |  
|RNF13| Acessibilidade | - | - | [OP], [I] |
|RNF14| Acesso Rápido a Itens Importantes | [RP5] | - | [OP], [I] |
|RNF15| Customização do Workspace | [RP1], [RP3], [RP7] | [MA4], [MA5] | [OP], [I] |
|RNF16| Eficiência na Comunicação | [RP1], [RP3], [RP6], [RP7], [RP8] | [MA1] | [OP], [I], [E] |
|RNF17| Monitorar Time | [RP4], [RP8] | [MA3], [MA4] | [OP] |  
|RNF18| Ocultação dos times a externos  | - | - | [OP] |
|RNF19| Organização do time | [RP1], [RP3], [RP6], [RP7], [RP8] | [MA1] | [OP] |
|RNF20| Solicitação de Formulário Simples | - | - | [OP] |
|RNF21| Suporte a assuntos privados | [RP2], [RP4], [RP6] | - | [Q], [OP] |  |

### Forward-from

| RF/RNF | Requisito | Cenário / Léxico | Casos de Uso | Histórias de Usuário | Especificação Suplementar | i* | NFR |
| :-----: | :-----------------------: | :------------------: |:--:|:---:|:---:|:---:|:---:|
|RF01| Adicionar Membro ao Time | - | - | - | - | X |X |
|RF02| Adicionar reação aos itens | C02 | - | [US03] | X | - | -|
|RF03| Administrar Permissões | - | - | - | - | X  | X |
|RF04| Ajustar Notificações | - | - | - | - | - | X |
|RF05| Atualizar Status | C04 | - | US11 | - | - | - |
|RF06| Criar App Desktop | - | - | - | X | - | X |
|RF07| Criar App Mobile | - | - | - | X | - | X |
|RF08| Criar Channel | C07 | UC02 | [US14] | - | X | X |
|RF09| Criar Conta | - | - | - | - | X | - |
|RF10| Criar Time | - | - | - | - | X | - |
|RF11| Criar App Personalizado | C06 | UC07 | [US08] | - | - | - |
|RF12| Entrar em um Time | C08 | UC04 | US10 | - | - | - |
|RF13| Enviar Item | C03, C05 | - | US05, US06, US07 | - | X | X |
|RF14| Favoritar Item | C01 | - | [US04] | - | X | X |
|RF15| Iniciar Conversa Direta | - | - | - | - | - | X |
|RF16| Iniciar Thread | C09 | UC01 | [US02] | - | - | - |
|RF17| Integrar Ferramentas | C10 | UC09 | [US09] | - | X | X |
|RF18| Interagir com Slackbot | C11 | UC06 | [US15] | - | - | - |
|RF19| Logar no Sistema | C14 | UC05 | US12 | - | - | - |
|RF20| Pinar Item  | C13 | UC03 | [US01] | - | - | X |
|RF21| Visualizar Estatística Geral | C15 | UC08 | [US13] | X |-|X|
|RNF13| Acessibilidade | - | - | - | X | - |X|
|RNF14| Acesso Rápido a Itens Importantes | - | - | - | - |-|X|
|RNF15| Customização do Workspace | - | - | [US16] | - | X |X|
|RNF16| Eficiência na Comunicação | - | - | - | - | X | - |
|RNF17| Monitorar Time | - |- | - | - | X |X|
|RNF18| Ocultação dos times a externos |-| -| - | - | - | X |
|RNF19| Organização do time | - | - | - | - | X |-|
|RNF20| Solicitação de Formulário Simples | - | - | - | - | X |X|
|RNF21| Suporte a assuntos privados | C12 | - | - | - |-|X|

[RP1]: https://github.com/icaropires/Requisitos-Slack/wiki/Pr%C3%A9-Rastreabilidade#rp1

[RP2]: https://github.com/icaropires/Requisitos-Slack/wiki/Pr%C3%A9-Rastreabilidade#rp2

[RP3]: https://github.com/icaropires/Requisitos-Slack/wiki/Pr%C3%A9-Rastreabilidade#rp3

[RP4]: https://github.com/icaropires/Requisitos-Slack/wiki/Pr%C3%A9-Rastreabilidade#rp4

[RP5]: https://github.com/icaropires/Requisitos-Slack/wiki/Pr%C3%A9-Rastreabilidade#rp5

[RP6]: https://github.com/icaropires/Requisitos-Slack/wiki/Pr%C3%A9-Rastreabilidade#rp6

[RP7]: https://github.com/icaropires/Requisitos-Slack/wiki/Pr%C3%A9-Rastreabilidade#rp7

[RP8]: https://github.com/icaropires/Requisitos-Slack/wiki/Pr%C3%A9-Rastreabilidade#rp8

[MA1]: https://github.com/icaropires/Requisitos-Slack/wiki/Pr%C3%A9-Rastreabilidade#ma1

[MA2]: https://github.com/icaropires/Requisitos-Slack/wiki/Pr%C3%A9-Rastreabilidade#ma2

[MA3]: https://github.com/icaropires/Requisitos-Slack/wiki/Pr%C3%A9-Rastreabilidade#ma3

[MA4]: https://github.com/icaropires/Requisitos-Slack/wiki/Pr%C3%A9-Rastreabilidade#ma4

[MA5]: https://github.com/icaropires/Requisitos-Slack/wiki/Pr%C3%A9-Rastreabilidade#ma5

[E]: https://github.com/icaropires/Requisitos-Slack/wiki/Entrevista-com-Membro-da-Empresa-Jr.-Orc'estra

[I]: https://github.com/icaropires/Requisitos-Slack/wiki/Elicita%C3%A7%C3%A3o#i

[Q]: https://github.com/icaropires/Requisitos-Slack/wiki/Elicita%C3%A7%C3%A3o#q

[OP]: https://github.com/icaropires/Requisitos-Slack/wiki/Elicita%C3%A7%C3%A3o#op

[US01]: https://github.com/icaropires/Requisitos-Slack/wiki/Tema-Item#us01

[US02]: https://github.com/icaropires/Requisitos-Slack/wiki/Tema-Item#us02

[US03]: https://github.com/icaropires/Requisitos-Slack/wiki/Tema-Item#us03

[US04]: https://github.com/icaropires/Requisitos-Slack/wiki/Tema-Item#us04

[US08]: https://github.com/icaropires/Requisitos-Slack/wiki/Tema-App#us08

[US09]: https://github.com/icaropires/Requisitos-Slack/wiki/Tema-App#us09

[US13]: https://github.com/icaropires/Requisitos-Slack/wiki/Tema-Time#us13

[US14]: https://github.com/icaropires/Requisitos-Slack/wiki/Tema-Time#us14

[US15]: https://github.com/icaropires/Requisitos-Slack/wiki/Tema-Customiza%C3%A7%C3%A3o#us15

[US16]: https://github.com/icaropires/Requisitos-Slack/wiki/Tema-Customiza%C3%A7%C3%A3o#us16

# Telas

## TL01 - Enviar Item

<img
src="https://github.com/icaropires/Requisitos-Slack/wiki/imagens/enviar_item.png" width=800></img>

<img
src="https://github.com/icaropires/Requisitos-Slack/wiki/imagens/enviar_item_6" width=800></img>

<img
src="https://github.com/icaropires/Requisitos-Slack/wiki/imagens/enviar_item_7" width=800></img>

### Trecho de Código/ Texto

<img
src="https://github.com/icaropires/Requisitos-Slack/wiki/imagens/CreateSnippet.png" width=800></img>


###  Documento Google

<img
src="https://github.com/icaropires/Requisitos-Slack/wiki/imagens/CreateaGoogleDocument.png" width=800></img>

### Planilha Google

<img
src="https://github.com/icaropires/Requisitos-Slack/wiki/imagens/CreateS.png" width=800></img>

### Apresentações Google

<img
src="https://github.com/icaropires/Requisitos-Slack/wiki/imagens/CreateaGooglePresentation.png" width=800></img>

### Documentos Google

<img
src="https://github.com/icaropires/Requisitos-Slack/wiki/imagens/CreateaGoogleDocument.png" width=800></img>

## Favoritar Item  

<img
src="https://github.com/icaropires/Requisitos-Slack/wiki/imagens/favoritar_item.png" width=800></img>


## Iniciar Conversa Direta

<img
src="https://github.com/icaropires/Requisitos-Slack/wiki/imagens/conversa_direta.png" width=800></img>

## Iniciar Thread

<img
src="https://github.com/icaropires/Requisitos-Slack/wiki/imagens/iniciar_thread.png" width=800></img>

## Integrar Ferramentas

<img
src="https://github.com/icaropires/Requisitos-Slack/wiki/imagens/integrar_ferramenta_1.png" width=800></img>

## Interagir com Slackbot

<img
src="https://github.com/icaropires/Requisitos-Slack/wiki/imagens/interagir_com_slackbot_1.png" width=800></img>

<img
src="https://github.com/icaropires/Requisitos-Slack/wiki/imagens/interagir_com_slackbot_2.png" width=800></img>

<img
src="https://github.com/icaropires/Requisitos-Slack/wiki/imagens/interagir_com_slackbot_3.png" width=800></img>

## Logar no Sistema

<img
src="https://github.com/icaropires/Requisitos-Slack/wiki/imagens/logar_no_sistema_" width=800></img>

<img
src="https://github.com/icaropires/Requisitos-Slack/wiki/imagens/logar_no_sistema_2" width=800></img>

## Pinar Item

<img
src="https://github.com/icaropires/Requisitos-Slack/wiki/imagens/pinar_item_1" width=800></img>

<img
src="https://github.com/icaropires/Requisitos-Slack/wiki/imagens/pinar_item_2" width=800></img>

<img
src="https://github.com/icaropires/Requisitos-Slack/wiki/imagens/visualizar_estatistica_geral_1" width=800></img>

<img
src="https://github.com/icaropires/Requisitos-Slack/wiki/imagens/visualizar_estatistica_geral_2" width=800></img>

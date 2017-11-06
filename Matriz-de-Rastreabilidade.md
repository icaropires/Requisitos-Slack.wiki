# Matriz de Rastreabilidade de Requisitos


## Projeto Slack - Matriz de Rastreabilidade

### Backward-from


| Requisito | Rich Picture | Argumentação | Documento de Elicitação |
| :-------: | :----------: | :----------: | :---------------------: |
| Adicionar Membro ao Time | [RP1], [RP5], [RP6], [RP7], [RP8] | - | [OP], [I] |
| Administrar Permissões | [RP4], [RP8] | [MA4] | [OP],[I] |
| Ajustar Notificações | [RP2], [RP4] | - | [OP], [I], [E] |  
| Criar App Desktop | - | - | [OP], [I], [E] |
| Criar App Mobile | - | - | [OP], [I], [E] |
| Criar Channel | [RP1], [RP3], [RP6], [RP7], [RP8] | - | [Q], [OP] |
| Criar Conta | [RP1], [RP3], [RP6], [RP7], [RP8] | - | [OP], [I] |
| Criar Time | [RP1], [RP3], [RP6], [RP7], [RP8] | - | [OP] |
| Criar App Personalizado | - | [MA4] | [OP] |
| Entrar em um Time | [RP1], [RP3], [RP6], [RP7], [RP8] | - | [OP] |
| Enviar Item | [RP1], [RP3], [RP6], [RP7], [RP8] | - | [Q], [OP], [I] |
| Favoritar Item | [RP5] | - | [Q], [OP] |
| Iniciar Conversa Direta | [RP6] | - | [OP], [I] |
| Iniciar Thread | [RP6] | - |  [Q], [OP]  |  
| Integrar Ferramentas | [RP1], [RP3], [RP7] | [MA4] | [Q], [OP], [I], [E] |
| Interagir com Slackbot | [RP7] | [MA1], [MA2] | [OP], [E] |
| Logar no Sistema | [RP4], [RP6] | - | [OP], [I] |
| Pinar Item  | [RP5] | - | [Q], [OP] |
| Visualizar Estatística Geral | [RP3], [RP6], [RP7] | [MA3], [MA4] | [Q], [OP] |  
| Acessibilidade | - | - | [OP], [I] |
| Acesso Rápido a Itens Importantes | [RP5] | - | [OP], [I] |
| Customização do Workspace | [RP1], [RP3], [RP7] | [MA4], [MA5] | [OP], [I] |
| Eficiência na Comunicação | [RP1], [RP3], [RP6], [RP7], [RP8] | [MA1] | [OP], [I], [E] |
| Monitorar Time | [RP4], [RP8] | [MA3], [MA4] | [OP] |  
| Ocultação dos times a externos  | - | - | [OP] |
| Organização do time | [RP1], [RP3], [RP6], [RP7], [RP8] | [MA1] | [OP] |
| Solicitação de Formulário Simples | - | - | [OP] |
| Suporte a assuntos privados | [RP2], [RP4], [RP6] | - | [Q], [OP] |  |

### Forward-from

| Requisito | Cenário / Léxico | Casos de Uso | Histórias de Usuário | Especificação Suplementar | i* | NFR |
| :-----------------------: | :------------------: |:--:|:---:|:---:|:---:|:---:|
| Adicionar Membro ao Time | - | - | - | - | X |X |
| Adicionar reação aos itens | C02 | - | [US03] | X | - | -|
| Administrar Permissões | - | - | - | - | X  | X |
| Ajustar Notificações | - | - | - | - | - | X |
| Atualizar Status | C04 | - | US11 | - | - | - |
| Criar App Desktop | - | - | - | X | - | X |
| Criar App Mobile | - | - | - | X | - | X |
| Criar Channel | C07 | UC02 | [US14] | - | X | X |
| Criar Conta | - | - | - | - | X | - |
| Criar Time | - | - | - | - | X | - |
| Criar App Personalizado | C06 | UC07 | [US08] | - | - | - |
| Entrar em um Time | C08 | UC04 | US10 | - | - | - |
| Enviar Item | C03, C05 | - | US05, US06, US07 | - | X | X |
| Favoritar Item | C01 | - | [US04] | - | X | X |
| Iniciar Conversa Direta | - | - | - | - | - | X |
| Iniciar Thread | C09 | UC01 | [US02] | - | - | - |
| Integrar Ferramentas | C10 | UC09 | [US09] | - | X | X |
| Interagir com Slackbot | C11 | UC06 | [US15] | - | - | - |
| Logar no Sistema | C14 | UC05 | US12 | - | - | - |
| Pinar Item  | C13 | UC03 | [US01] | - | - | X |
| Visualizar Estatística Geral | C15 | UC08 | [US13] | X |-|X|
| Acessibilidade | - | - | - | X | - |X|
| Acesso Rápido a Itens Importantes | - | - | - | - |-|X|
| Customização do Workspace | - | - | [US16] | - | X |X|
| Eficiência na Comunicação | - | - | - | - | X | - |
| Monitorar Time | - |- | - | - | X |X|
| Ocultação dos times a externos |-| -| - | - | - | X |
| Organização do time | - | - | - | - | X |-|
| Solicitação de Formulário Simples | - | - | - | - | X |X|
| Suporte a assuntos privados | C12 | - | - | - |-|X|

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

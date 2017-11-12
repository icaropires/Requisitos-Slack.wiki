# Matriz de Rastreabilidade de Requisitos


## Projeto Slack - Matriz de Rastreabilidade

### Backward-from


| RF/RNF | Requisito | Rich Picture | Argumentação | Documento de Elicitação |
| :----: | :-------: | :----------: | :----------: | :---------------------: |
|RF01| Adicionar Membro ao Time | [RP1], [RP5], [RP6], [RP7], [RP8] | - | [OP], [I] ||
|RF02| Adicionar Reação aos itens |  |  |  |
|RF03| Administrar Permissões | [RP4], [RP8] | [MA4] | [OP],[I] |
|RF04| Ajustar notificações | [RP2], [RP4] | - | [OP], [I], [E] |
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
|RNF16| Eficiência na comunicação | [RP1], [RP3], [RP6], [RP7], [RP8] | [MA1] | [OP], [I], [E] |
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
|RF04| Ajustar notificações | - | - | - | - | - | X |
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
|RNF16| Eficiência na comunicação | - | - | - | - | X | - |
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

## Telas - Desktop/Web

### TL01 - Enviar Item
<Img Src="Https://github.com/icaropires/Requisitos-Slack/wiki/imagens/matriz_rastreabilidade/enviar_item.pngg" width=800></img>

### TL02 - Adicionar Membro ao Time 1
<Img src="https://github.com/icaropires/Requisitos-Slack/wiki/imagens/matriz_rastreabilidade/adicionar_membro_ao_time_1.png" width=800></img>

### TL03 - Administrar Permissoes 1
<Img Src="https://github.com/icaropires/Requisitos-Slack/wiki/imagens/matriz_rastreabilidade/administrar_permissoes_1.png" width=800></img>

### TL04 - Administrar Permissoes 2
<Img Src="https://github.com/icaropires/Requisitos-Slack/wiki/imagens/matriz_rastreabilidade/administrar_permissoes_2.png" width=800></img>

### TL05 - Administrar Permissoes 3
<Img Src="https://github.com/icaropires/Requisitos-Slack/wiki/imagens/matriz_rastreabilidade/administrar_permissoes_3.png" width=800></img>

### TL06 - Administrar Permissoes 4
<Img Src="https://github.com/icaropires/Requisitos-Slack/wiki/imagens/matriz_rastreabilidade/administrar_permissoes_4.png" width=800></img>

### TL07 - Administrar Permissoes 5
<Img Src="https://github.com/icaropires/Requisitos-Slack/wiki/imagens/matriz_rastreabilidade/administrar_permissoes_5.png" width=800></img>

### TL010 - Ajustar Notificacoes 1
<Img Src="https://github.com/icaropires/Requisitos-Slack/wiki/imagens/matriz_rastreabilidade/ajustar_notificacoes_1.png" width=800></img>

### TL011 - Ajustar Notificacoes 2
<Img Src="https://github.com/icaropires/Requisitos-Slack/wiki/imagens/matriz_rastreabilidade/ajustar_notificacoes_2.png" width=800></img>

### TL012 - Ajustar Notificacoes 3
<Img Src="https://github.com/icaropires/Requisitos-Slack/wiki/imagens/matriz_rastreabilidade/ajustar_notificacoes_3.png" width=800></img>

### TL013 - Criar Channel 1
<Img Src="https://github.com/icaropires/Requisitos-Slack/wiki/imagens/matriz_rastreabilidade/criar_channel_1.png" width=800></img>

### TL014 - Criar Conta 1
<Img Src="https://github.com/icaropires/Requisitos-Slack/wiki/imagens/matriz_rastreabilidade/criar_conta_1.png" width=800></img>

### TL015 - Criar Slack App 1
<Img Src="https://github.com/icaropires/Requisitos-Slack/wiki/imagens/matriz_rastreabilidade/criar_slack_app_1.png" width=800></img>

### TL016 - Criar Slack App 2
<Img Src="https://github.com/icaropires/Requisitos-Slack/wiki/imagens/matriz_rastreabilidade/criar_slack_app_2.png" width=800></img>

### TL017 - Criar Slack App 3
<Img Src="https://github.com/icaropires/Requisitos-Slack/wiki/imagens/matriz_rastreabilidade/criar_slack_app_3.png" width=800></img>

### TL020 - Criar Slack App 4
<Img Src="https://github.com/icaropires/Requisitos-Slack/wiki/imagens/matriz_rastreabilidade/criar_slack_app_4.png" width=800></img>

### TL021 - Criar Slack App Lateral
<Img Src="https://github.com/icaropires/Requisitos-Slack/wiki/imagens/matriz_rastreabilidade/criar_slack_app_lateral.png" width=800></img>

### TL022 - Criar Time 1
<Img Src="https://github.com/icaropires/Requisitos-Slack/wiki/imagens/matriz_rastreabilidade/criar_time_1.png" width=800></img>

### TL023 - Enviar Item (Geral)
<Img Src="https://github.com/icaropires/Requisitos-Slack/wiki/imagens/matriz_rastreabilidade/enviar_item_geral.png" width=800></img>

### TL024 - Enviar Item (Google Document)
<Img Src="https://github.com/icaropires/Requisitos-Slack/wiki/imagens/matriz_rastreabilidade/enviar_item_google_document.png" width=800></img>

### TL025 - Enviar Item (Google Presentation)
<Img Src="https://github.com/icaropires/Requisitos-Slack/wiki/imagens/matriz_rastreabilidade/enviar_item_google_presentation.png" width=800></img>

### TL026 - Enviar Item (Google Spreadsheet)
<Img Src="https://github.com/icaropires/Requisitos-Slack/wiki/imagens/matriz_rastreabilidade/enviar_item_google_spreadsheet.png" width=800></img>

### TL027 - Enviar Item (Post 1)
<Img Src="https://github.com/icaropires/Requisitos-Slack/wiki/imagens/matriz_rastreabilidade/enviar_item_post_1.png" width=800></img>

### TL030 - Enviar Item (Post 2)
<Img Src="https://github.com/icaropires/Requisitos-Slack/wiki/imagens/matriz_rastreabilidade/enviar_item_post_2.png" width=800></img>

### TL031 - Enviar Item (Trecho Codigo Texto)
<Img src="https://github.com/icaropires/Requisitos-Slack/wiki/imagens/matriz_rastreabilidade/enviar_item_trecho_codigo_texto.png" width=800></img>

### TL032 - Favoritar Item
<Img Src="Https://github.com/icaropires/Requisitos-Slack/wiki/imagens/matriz_rastreabilidade/favoritar_item.png" width=800></img>

### TL033 - Iniciar Conversa Direta
<Img Src="https://github.com/icaropires/Requisitos-Slack/wiki/imagens/matriz_rastreabilidade/iniciar_conversa_direta.png" width=800></img>

### TL034 - Iniciar Thread
<Img Src="Https://github.com/icaropires/Requisitos-Slack/wiki/imagens/matriz_rastreabilidade/iniciar_thread.png" width=800></img>

### TL035 - Integrar Ferramenta 1
<Img Src="https://github.com/icaropires/Requisitos-Slack/wiki/imagens/matriz_rastreabilidade/integrar_ferramenta_1.png" width=800></img>

### TL036 - Interagir Com Slackbot 1
<Img Src="https://github.com/icaropires/Requisitos-Slack/wiki/imagens/matriz_rastreabilidade/interagir_com_slackbot_1.png" width=800></img>

### TL037 - Logar No Sistema 1
<Img Src="https://github.com/icaropires/Requisitos-Slack/wiki/imagens/matriz_rastreabilidade/logar_no_sistema_1.png" width=800></img>

### TL040 - Logar No Sistema 2
<Img Src="https://github.com/icaropires/Requisitos-Slack/wiki/imagens/matriz_rastreabilidade/logar_no_sistema_2.png" width=800></img>

### TL041 - Manage Apps
<Img Src="Https://github.com/icaropires/Requisitos-Slack/wiki/imagens/matriz_rastreabilidade/manage_apps.png" width=800></img>

### TL042 - Pinar Item 1
<Img Src="https://github.com/icaropires/Requisitos-Slack/wiki/imagens/matriz_rastreabilidade/pinar_item_1.png" width=800></img>

### TL043 - Pinar Item 2
<Img Src="https://github.com/icaropires/Requisitos-Slack/wiki/imagens/matriz_rastreabilidade/pinar_item_2.png" width=800></img>

### TL044 - Pinar Item 3
<Img Src="https://github.com/icaropires/Requisitos-Slack/wiki/imagens/matriz_rastreabilidade/pinar_item_3.png" width=800></img>

### TL045 - Visualizar Estatistica Geral 1
<Img Src="https://github.com/icaropires/Requisitos-Slack/wiki/imagens/matriz_rastreabilidade/visualizar_estatistica_geral_1.png" width=800></img>

### TL046 - Visualizar Estatistica Geral 2
<Img Src="https://github.com/icaropires/Requisitos-Slack/wiki/imagens/matriz_rastreabilidade/visualizar_estatistica_geral_2.png" width=800></img>


## Telas - Mobile

### TLM01 - Adicionar Membro ao Time 1
<img src="https://github.com/icaropires/Requisitos-Slack/wiki/imagens/matriz_rastreabilidade/adicionar_membro_ao_time_1_mobile.png" width=800></img>

### TLM02 - Adicionar Membro ao Time 2
<img src="https://github.com/icaropires/Requisitos-Slack/wiki/imagens/matriz_rastreabilidade/adicionar_membro_ao_time_2_mobile.png" width=800></img>

### TLM03 - Adicionar Membro ao Time 3
<img src="https://github.com/icaropires/Requisitos-Slack/wiki/imagens/matriz_rastreabilidade/adicionar_membro_ao_time_3_mobile.png" width=800></img>

### TLM04 - Ajustar notificacoes 1
<Img src="https://github.com/icaropires/Requisitos-Slack/wiki/imagens/matriz_rastreabilidade/ajustar_notificacoes_mobile_1.png" width=800></img>

### TLM05 - Ajustar notificacoes 2
<Img src="https://github.com/icaropires/Requisitos-Slack/wiki/imagens/matriz_rastreabilidade/ajustar_notificacoes_mobile_2.png" width=800></img>

### TLM06 - Ajustar notificacoes 3
<Img src="https://github.com/icaropires/Requisitos-Slack/wiki/imagens/matriz_rastreabilidade/ajustar_notificacoes_mobile_3.png" width=800></img>

### TLM07 - Criar App
<Img Src="https://github.com/icaropires/Requisitos-Slack/wiki/imagens/matriz_rastreabilidade/criar_app_mobile.png" width=800></img>

### TLM010 - Criar Channel 1
<Img src="https://github.com/icaropires/Requisitos-Slack/wiki/imagens/matriz_rastreabilidade/criar_channel_1_mobile.png" width=800></img>

### TLM011 - Criar Channel 2
<Img src="https://github.com/icaropires/Requisitos-Slack/wiki/imagens/matriz_rastreabilidade/criar_channel_2_mobile.png" width=800></img>

### TLM012 - Criar Conta 1
<Img src="https://github.com/icaropires/Requisitos-Slack/wiki/imagens/matriz_rastreabilidade/criar_conta_1_mobile.png" width=800></img>

### TLM013 - Criar Time 1
<Img src="https://github.com/icaropires/Requisitos-Slack/wiki/imagens/matriz_rastreabilidade/criar_time_1_mobile.png" width=800></img>

### TLM014 - Criar Time 2
<Img src="https://github.com/icaropires/Requisitos-Slack/wiki/imagens/matriz_rastreabilidade/criar_time_2_mobile.png" width=800></img>

### TLM015 - Entrar Em Um Time
<img src="https://github.com/icaropires/Requisitos-Slack/wiki/imagens/matriz_rastreabilidade/entrar_em_um_time_mobile.png" width=800></img>

### TLM016 - Enviar Item
<Img Src="https://github.com/icaropires/Requisitos-Slack/wiki/imagens/matriz_rastreabilidade/enviar_item_mobile.png" width=800></img>

### TLM017 - Favoritar Item 1
<Img src="https://github.com/icaropires/Requisitos-Slack/wiki/imagens/matriz_rastreabilidade/favoritar_item_1_mobile.png" width=800></img>

### TLM020 - Favoritar Item 2
<Img src="https://github.com/icaropires/Requisitos-Slack/wiki/imagens/matriz_rastreabilidade/favoritar_item_2_mobile.png" width=800></img>

### TLM021 - Favoritar Item 3
<Img src="https://github.com/icaropires/Requisitos-Slack/wiki/imagens/matriz_rastreabilidade/favoritar_item_3_mobile.png" width=800></img>

### TLM022 - Iniciar Conversa Direta 1
<img src="https://github.com/icaropires/Requisitos-Slack/wiki/imagens/matriz_rastreabilidade/iniciar_conversa_direta_1_mobile.png" width=800></img>

### TLM023 - Iniciar Conversa Direta 2
<img src="https://github.com/icaropires/Requisitos-Slack/wiki/imagens/matriz_rastreabilidade/iniciar_conversa_direta_2_mobile.png" width=800></img>

### TLM024 - Iniciar Thread
<Img Src="https://github.com/icaropires/Requisitos-Slack/wiki/imagens/matriz_rastreabilidade/iniciar_thread_mobile.png" width=800></img>

### TLM025 - Interagir com Slackbot 1
<img src="https://github.com/icaropires/Requisitos-Slack/wiki/imagens/matriz_rastreabilidade/interagir_com_slackbot_1_mobile.png" width=800></img>

### TLM026 - Interagir com Slackbot 2
<img src="https://github.com/icaropires/Requisitos-Slack/wiki/imagens/matriz_rastreabilidade/interagir_com_slackbot_2_mobile.png" width=800></img>

### TLM027 - Logar no Sistema
<Img src="https://github.com/icaropires/Requisitos-Slack/wiki/imagens/matriz_rastreabilidade/logar_no_sistema_mobile.png" width=800></img>

### TLM030 - Pinar Item
<Img src="https://github.com/icaropires/Requisitos-Slack/wiki/imagens/matriz_rastreabilidade/pinar_item_mobile.png" width=800></img>



## Projeto Slack - Matriz de Rastreabilidade - Primeira versão

### Backward-from

| Requisito | Rich Picture | Argumentação | Documento de Elicitação |
| :-------: | :----------: | :----------: | :---------------------: |
| Adicionar Membro ao Time | [RP1], [RP5], [RP6], [RP7], [RP8] | - | [OP], [I] |
| Adicionar Reação aos itens |  |  |  |
| Administrar Permissões | [RP4], [RP8] | [MA4] | [OP],[I] |
| Ajustar notificações | [RP2], [RP4] | - | [OP], [I], [E] |
| Atualizar Status ||||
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
| Eficiência na comunicação | [RP1], [RP3], [RP6], [RP7], [RP8] | [MA1] | [OP], [I], [E] |
| Monitorar Time | [RP4], [RP8] | [MA3], [MA4] | [OP] |
| Ocultação dos times a externos  | - | - | [OP] |
| Organização do time | [RP1], [RP3], [RP6], [RP7], [RP8] | [MA1] | [OP] |
| Solicitação de Formulário Simples | - | - | [OP] |
| Suporte a assuntos privados | [RP2], [RP4], [RP6] | - | [Q], [OP] |  |

### Forward-from

| Requisito | Cenário / Léxico | Casos de Uso | Histórias de Usuário | Especificação Suplementar | i* | NFR |
| :-------: | :--------------: |:------------:|:--------------------:|:-------------------------:|:--:|:---:|
| Adicionar Membro ao Time | - | - | - | - | X | X |
| Adicionar reação aos itens | C02 | - | [US03] | X | - | -|
| Administrar Permissões | - | - | - | - | X  | X |
| Ajustar notificações | - | - | - | - | - | X |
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
| Eficiência na comunicação | - | - | - | - | X | - |
| Monitorar Time | - |- | - | - | X |X|
| Ocultação dos times a externos |-| -| - | - | - | X |
| Organização do time | - | - | - | - | X |-|
| Solicitação de Formulário Simples | - | - | - | - | X |X|
| Suporte a assuntos privados | C12 | - | - | - |-|X|

## Projeto Slack - Matriz de Rastreabilidade - Versão corrigida

### Backward-from

| RF/RNF | Requisito | Rich Picture | Argumentação | Documento de Elicitação |
| :----: | :-------: | :----------: | :----------: | :---------------------: |
|RF01| Adicionar Membro ao Time | [RP1], [RP5], [RP6], [RP7], [RP8] | - | [OP], [I] |
|RF02| Adicionar Reação aos itens |  |  |  |
|RF03| Administrar Permissões | [RP4], [RP8] | [MA4] | [OP],[I] |
|RF04| Ajustar notificações | [RP2], [RP4] | - | [OP], [I], [E] |
|RF05| Atualizar Status ||||
|RF06| Criar Channel | [RP1], [RP3], [RP6], [RP7], [RP8] | - | [Q], [OP] |
|RF07| Criar Conta | [RP1], [RP3], [RP6], [RP7], [RP8] | - | [OP], [I] |
|RF08| Criar Time | [RP1], [RP3], [RP6], [RP7], [RP8] | - | [OP] |
|RF09| Criar App Personalizado | - | [MA4] | [OP] |
|RF10| Entrar em um Time | [RP1], [RP3], [RP6], [RP7], [RP8] | - | [OP] |
|RF11| Enviar Item | [RP1], [RP3], [RP6], [RP7], [RP8] | - | [Q], [OP], [I] |
|RF12| Favoritar Item | [RP5] | - | [Q], [OP] |
|RF13| Iniciar Conversa Direta | [RP6] | - | [OP], [I] |
|RF14| Iniciar Thread | [RP6] | - |  [Q], [OP]  |
|RF15| Integrar Ferramentas | [RP1], [RP3], [RP7] | [MA4] | [Q], [OP], [I], [E] |
|RF16| Interagir com Slackbot | [RP7] | [MA1], [MA2] | [OP], [E] |
|RF17| Logar no Sistema | [RP4], [RP6] | - | [OP], [I] |
|RF18| Pinar Item  | [RP5] | - | [Q], [OP] |
|RF19| Visualizar Estatística Geral | [RP3], [RP6], [RP7] | [MA3], [MA4] | [Q], [OP] |
|RNF01| Acessibilidade | - | - | [OP], [I] |
|RNF02| Acesso Rápido a Itens Importantes | [RP5] | - | [OP], [I] |
|RNF03| Suporte plataforma Desktop | - | - | [OP], [I], [E] |
|RNF04| Suporte plataforma Mobile | - | - | [OP], [I], [E] |
|RNF05| Customização do Workspace | [RP1], [RP3], [RP7] | [MA4], [MA5] | [OP], [I] |
|RNF06| Eficiência na comunicação | [RP1], [RP3], [RP6], [RP7], [RP8] | [MA1] | [OP], [I], [E] |
|RNF07| Monitorar Time | [RP4], [RP8] | [MA3], [MA4] | [OP] |
|RNF08| Ocultação dos times a externos  | - | - | [OP] |
|RNF09| Organização do time | [RP1], [RP3], [RP6], [RP7], [RP8] | [MA1] | [OP] |
|RNF10| Solicitação de Formulário Simples | - | - | [OP] |
|RNF11| Suporte a assuntos privados | [RP2], [RP4], [RP6] | - | [Q], [OP] |  |

### Forward-from

| RF/RNF | Requisito | Cenário / Léxico | Casos de Uso | Histórias de Usuário | Especificação Suplementar | i* | NFR | Aplicação Desktop | Aplicacação Mobile |
| :-----: | :-----------------------: | :------------------: |:--:|:---:|:---:|:---:|:---:|:---:|:---:|
|RF01| Adicionar Membro ao Time | [C16] | [UC10] | [US16] | - | X | X | [TL01] | [TLM01], [TLM02], [TLM03] |
|RF02| Adicionar reação aos itens | [C02] | [UC11] | [US03] | X | - | -| | |
|RF03| Administrar Permissões | [C17] | [UC12] | [US15] | - | X  | X |[TL02], [TL03] [TL04] [TL05], [TL06] | [TLM04], [TLM05], [TLM06]|
|RF04| Ajustar notificações | [C18] | [UC13] | [US20] | - | - | X | [TL07], [TL08], [TL09]| [TLM04], [TLM05], [TLM06]|
|RF05| Atualizar Status | [C06] | [UC14] | [US12] | - | - | - |||
|RF06| Criar Channel | [C08] | [UC02] | [US18] | - | X | X | [TL10]| [TLM08], [TLM09]|
|RF07| Criar Conta | [C19] | [UC15] | [US10] | - | X | - | [TL11] | [TLM10] |
|RF08| Criar Time | [C20] | [UC16] | [US14] | - | X | - | [TL17] | [TLM11], [TLM12], [TLM13]|
|RF09| Criar App Personalizado | [C07] | [UC07] | [US08] | - | - | - |||
|RF10| Entrar em um Time | [C09] | [UC04] | [US11] | - | - | - |||
|RF11| Enviar Item | [C03], [C05] | [UC17], [UC18], [UC19]| [US05], [US06], [US07] | - | X | X |[TL18], [TL19], [TL20], [TL21], [TL22], [TL23], [TL24]|[TLM14]|
|RF12| Favoritar Item | [C01] | [UC19] | [US04] | - | X | X |[TL25]|[TLM15], [TLM16], [TLM17]|
|RF13| Iniciar Conversa Direta | [C21] | [UC20]| [US07] | - | - | X |[TL26]|[TLM18], [TLM19]|
|RF14| Iniciar Thread | [C10] | [UC01] | [US02] | - | - | - |||
|RF15| Integrar Ferramentas | [C11] | [UC09] | [US09] | - | X | X |[TL27]||
|RF16| Interagir com Slackbot | [C12] | [UC06] | [US19] | - | - | - |[TL28]|[TLM22], [TLM23]|
|RF17| Logar no Sistema | [C15] | [UC05] | [US13] | - | - | - |[TL29], [TL30]|[TLM24]|
|RF18| Pinar Item  | [C14] | [UC03] | [US01] | - | - | X |[TL32], [TL33]|[TLM25], [TLM26]|
|RF19| Visualizar Estatística Geral | [C04] | [UC08] | [US17] | X |-|X|[TL34], [TL35]||
|RNF01| Acessibilidade | - | - | - | X | - |X|||
|RNF02| Acesso Rápido a Itens Importantes | - | - | - | - |-|X|||
|RNF03| Suporte plataforma Desktop | - | - | - | X | - | X |||
|RNF04| Suporte plataforma Mobile | - | - | - | X | - | X ||[TLM07]|
|RNF05| Customização do Workspace | - | - | [US19], [US20], [US21] | - | X |X|||
|RNF06| Eficiência na comunicação | - | - | - | - | X | - |||
|RNF07| Monitorar Time | - |- | - | - | X |X|||
|RNF08| Ocultação dos times a externos |-| -| - | - | - | X |||
|RNF09| Organização do time | - | - | - | - | X |-|||
|RNF10| Solicitação de Formulário Simples | - | - | - | - | X |X|||
|RNF11| Suporte a assuntos privados | [C12] | - | - | - |-|X||||


## Telas - Desktop/Web

### TL01 - Adicionar Membro ao Time 1
<img src="https://github.com/icaropires/Requisitos-Slack/wiki/imagens/matriz_rastreabilidade/adicionar_membro_ao_time_1.png" width=800></img>

### TL02 - Administrar Permissoes 1
<img src="https://github.com/icaropires/Requisitos-Slack/wiki/imagens/matriz_rastreabilidade/administrar_permissoes_1.png" width=800></img>

### TL03 - Administrar Permissoes 2
<img src="https://github.com/icaropires/Requisitos-Slack/wiki/imagens/matriz_rastreabilidade/administrar_permissoes_2.png" width=800></img>

### TL04 - Administrar Permissoes 3
<img src="https://github.com/icaropires/Requisitos-Slack/wiki/imagens/matriz_rastreabilidade/administrar_permissoes_3.png" width=800></img>

### TL05 - Administrar Permissoes 4
<img src="https://github.com/icaropires/Requisitos-Slack/wiki/imagens/matriz_rastreabilidade/administrar_permissoes_4.png" width=800></img>

### TL06 - Administrar Permissoes 5
<img src="https://github.com/icaropires/Requisitos-Slack/wiki/imagens/matriz_rastreabilidade/administrar_permissoes_5.png" width=800></img>

### TL07 - Ajustar Notificacoes 1
<img src="https://github.com/icaropires/Requisitos-Slack/wiki/imagens/matriz_rastreabilidade/ajustar_notificacoes_1.png" width=800></img>

### TL08 - Ajustar Notificacoes 2
<img src="https://github.com/icaropires/Requisitos-Slack/wiki/imagens/matriz_rastreabilidade/ajustar_notificacoes_2.png" width=800></img>

### TL09 - Ajustar Notificacoes 3
<img src="https://github.com/icaropires/Requisitos-Slack/wiki/imagens/matriz_rastreabilidade/ajustar_notificacoes_3.png" width=800></img>

### TL10 - Criar Channel 1
<img src="https://github.com/icaropires/Requisitos-Slack/wiki/imagens/matriz_rastreabilidade/criar_channel_1.png" width=800></img>

### TL11 - Criar Conta 1
<img src="https://github.com/icaropires/Requisitos-Slack/wiki/imagens/matriz_rastreabilidade/criar_conta_1.png" width=800></img>

### TL12 - Criar Slack App 1
<img src="https://github.com/icaropires/Requisitos-Slack/wiki/imagens/matriz_rastreabilidade/criar_slack_app_1.png" width=800></img>

### TL13 - Criar Slack App 2
<img src="https://github.com/icaropires/Requisitos-Slack/wiki/imagens/matriz_rastreabilidade/criar_slack_app_2.png" width=800></img>

### TL14 - Criar Slack App 3
<img src="https://github.com/icaropires/Requisitos-Slack/wiki/imagens/matriz_rastreabilidade/criar_slack_app_3.png" width=800></img>

### TL15 - Criar Slack App 4
<img src="https://github.com/icaropires/Requisitos-Slack/wiki/imagens/matriz_rastreabilidade/criar_slack_app_4.png" width=800></img>

### TL16 - Criar Slack App Lateral
<img src="https://github.com/icaropires/Requisitos-Slack/wiki/imagens/matriz_rastreabilidade/criar_slack_app_lateral.png" width=800></img>

### TL17 - Criar Time 1
<img src="https://github.com/icaropires/Requisitos-Slack/wiki/imagens/matriz_rastreabilidade/criar_time_1.png" width=800></img>

### TL18 - Enviar Item (Geral)
<img src="https://github.com/icaropires/Requisitos-Slack/wiki/imagens/matriz_rastreabilidade/enviar_item_geral.png" width=800></img>

### TL19 - Enviar Item (Google Document)
<img src="https://github.com/icaropires/Requisitos-Slack/wiki/imagens/matriz_rastreabilidade/enviar_item_google_document.png" width=800></img>

### TL20 - Enviar Item (Google Presentation)
<img src="https://github.com/icaropires/Requisitos-Slack/wiki/imagens/matriz_rastreabilidade/enviar_item_google_presentation.png" width=800></img>

### TL21 - Enviar Item (Google Spreadsheet)
<img src="https://github.com/icaropires/Requisitos-Slack/wiki/imagens/matriz_rastreabilidade/enviar_item_google_spreadsheet.png" width=800></img>

### TL22 - Enviar Item (Post) 1
<img src="https://github.com/icaropires/Requisitos-Slack/wiki/imagens/matriz_rastreabilidade/enviar_item_post_1.png" width=800></img>

### TL23 - Enviar Item (Post) 2
<img src="https://github.com/icaropires/Requisitos-Slack/wiki/imagens/matriz_rastreabilidade/enviar_item_post_2.png" width=800></img>

### TL24 - Enviar Item (Trecho Codigo Texto)
<img src="https://github.com/icaropires/Requisitos-Slack/wiki/imagens/matriz_rastreabilidade/enviar_item_trecho_codigo_texto.png" width=800></img>

### TL25 - Favoritar Item
<img src="https://github.com/icaropires/Requisitos-Slack/wiki/imagens/matriz_rastreabilidade/favoritar_item.png" width=800></img>

### TL26 - Iniciar Conversa Direta
<img src="https://github.com/icaropires/Requisitos-Slack/wiki/imagens/matriz_rastreabilidade/iniciar_conversa_direta.png" width=800></img>

### TL27 - Integrar Ferramenta 1
<img src="https://github.com/icaropires/Requisitos-Slack/wiki/imagens/matriz_rastreabilidade/integrar_ferramenta_1.png" width=800></img>

### TL28 - Interagir com Slackbot 1
<img src="https://github.com/icaropires/Requisitos-Slack/wiki/imagens/matriz_rastreabilidade/interagir_com_slackbot_1.png" width=800></img>

### TL29 - Logar no Sistema 1
<img src="https://github.com/icaropires/Requisitos-Slack/wiki/imagens/matriz_rastreabilidade/logar_no_sistema_1.png" width=800></img>

### TL30 - Logar no Sistema 2
<img src="https://github.com/icaropires/Requisitos-Slack/wiki/imagens/matriz_rastreabilidade/logar_no_sistema_2.png" width=800></img>

### TL31 - Manage Apps
<img src="https://github.com/icaropires/Requisitos-Slack/wiki/imagens/matriz_rastreabilidade/manage_apps.png" width=800></img>

### TL32 - Pinar Item 1
<img src="https://github.com/icaropires/Requisitos-Slack/wiki/imagens/matriz_rastreabilidade/pinar_item_1.png" width=800></img>

### TL33 - Pinar Item 2
<img src="https://github.com/icaropires/Requisitos-Slack/wiki/imagens/matriz_rastreabilidade/pinar_item_2.png" width=800></img>

### TL34 - Visualizar Estatistica Geral 1
<img src="https://github.com/icaropires/Requisitos-Slack/wiki/imagens/matriz_rastreabilidade/visualizar_estatistica_geral_1.png" width=800></img>

### TL35 - Visualizar Estatistica Geral 2
<img src="https://github.com/icaropires/Requisitos-Slack/wiki/imagens/matriz_rastreabilidade/visualizar_estatistica_geral_2.png" width=800></img>


## Telas - Mobile

### TLM01 - Adicionar Membro ao Time 1
<img src="https://github.com/icaropires/Requisitos-Slack/wiki/imagens/matriz_rastreabilidade/adicionar_membro_ao_time_1_mobile.png" width=400></img>

### TLM02 - Adicionar Membro ao Time 2
<img src="https://github.com/icaropires/Requisitos-Slack/wiki/imagens/matriz_rastreabilidade/adicionar_membro_ao_time_2_mobile.png" width=400></img>

### TLM03 - Adicionar Membro ao Time 3
<img src="https://github.com/icaropires/Requisitos-Slack/wiki/imagens/matriz_rastreabilidade/adicionar_membro_ao_time_3_mobile.png" width=400></img>

### TLM04 - Ajustar Notificacoes 1
<img src="https://github.com/icaropires/Requisitos-Slack/wiki/imagens/matriz_rastreabilidade/ajustar_notificacoes_mobile_1.png" width=400></img>

### TLM05 - Ajustar Notificacoes 2
<img src="https://github.com/icaropires/Requisitos-Slack/wiki/imagens/matriz_rastreabilidade/ajustar_notificacoes_mobile_2.png" width=400></img>

### TLM06 - Ajustar Notificacoes 3
<img src="https://github.com/icaropires/Requisitos-Slack/wiki/imagens/matriz_rastreabilidade/ajustar_notificacoes_mobile_3.png" width=400></img>

### TLM07 - Criar App
<img src="https://github.com/icaropires/Requisitos-Slack/wiki/imagens/matriz_rastreabilidade/criar_app_mobile.png" width=400></img>

### TLM08 - Criar Channel 1
<img src="https://github.com/icaropires/Requisitos-Slack/wiki/imagens/matriz_rastreabilidade/criar_channel_1_mobile.png" width=400></img>

### TLM09 - Criar Channel 2
<img src="https://github.com/icaropires/Requisitos-Slack/wiki/imagens/matriz_rastreabilidade/criar_channel_2_mobile.png" width=400></img>

### TLM10 - Criar Conta 1
<img src="https://github.com/icaropires/Requisitos-Slack/wiki/imagens/matriz_rastreabilidade/criar_conta_1_mobile.png" width=400></img>

### TLM11 - Criar Time 1
<img src="https://github.com/icaropires/Requisitos-Slack/wiki/imagens/matriz_rastreabilidade/criar_time_1_mobile.png" width=400></img>

### TLM12 - Criar Time 2
<img src="https://github.com/icaropires/Requisitos-Slack/wiki/imagens/matriz_rastreabilidade/criar_time_2_mobile.png" width=400></img>

### TLM13 - Entrar em um Time
<img src="https://github.com/icaropires/Requisitos-Slack/wiki/imagens/matriz_rastreabilidade/entrar_em_um_time_mobile.png" width=400></img>

### TLM14 - Enviar Item
<img src="https://github.com/icaropires/Requisitos-Slack/wiki/imagens/matriz_rastreabilidade/enviar_item_mobile.png" width=400></img>

### TLM15 - Favoritar Item 1
<img src="https://github.com/icaropires/Requisitos-Slack/wiki/imagens/matriz_rastreabilidade/favoritar_item_1_mobile.png" width=400></img>

### TLM16 - Favoritar Item 2
<img src="https://github.com/icaropires/Requisitos-Slack/wiki/imagens/matriz_rastreabilidade/favoritar_item_2_mobile.png" width=400></img>

### TLM17 - Favoritar Item 3
<img src="https://github.com/icaropires/Requisitos-Slack/wiki/imagens/matriz_rastreabilidade/favoritar_item_3_mobile.png" width=400></img>

### TLM18 - Iniciar Conversa Direta 1
<img src="https://github.com/icaropires/Requisitos-Slack/wiki/imagens/matriz_rastreabilidade/iniciar_conversa_direta_1_mobile.png" width=400></img>

### TLM19 - Iniciar Conversa Direta 2
<img src="https://github.com/icaropires/Requisitos-Slack/wiki/imagens/matriz_rastreabilidade/iniciar_conversa_direta_2_mobile.png" width=400></img>

### TLM20 - Iniciar Thread 1
<img src="https://github.com/icaropires/Requisitos-Slack/wiki/imagens/matriz_rastreabilidade/iniciar_thread_1_mobile.png" width=400></img>

### TLM21 - Iniciar Thread 2
<img src="https://github.com/icaropires/Requisitos-Slack/wiki/imagens/matriz_rastreabilidade/iniciar_thread_2_mobile.png" width=400></img>

### TLM22 - Interagir com Slackbot 1
<img src="https://github.com/icaropires/Requisitos-Slack/wiki/imagens/matriz_rastreabilidade/interagir_com_slackbot_1_mobile.png" width=400></img>

### TLM23 - Interagir com Slackbot 2
<img src="https://github.com/icaropires/Requisitos-Slack/wiki/imagens/matriz_rastreabilidade/interagir_com_slackbot_2_mobile.png" width=400></img>

### TLM24 - Logar no Sistema
<img src="https://github.com/icaropires/Requisitos-Slack/wiki/imagens/matriz_rastreabilidade/logar_no_sistema_mobile.png" width=400></img>

### TLM25 - Pinar Item 1
<img src="https://github.com/icaropires/Requisitos-Slack/wiki/imagens/matriz_rastreabilidade/pinar_item_1_mobile.png" width=400></img>

### TLM26 - Pinar Item 2
<img src="https://github.com/icaropires/Requisitos-Slack/wiki/imagens/matriz_rastreabilidade/pinar_item_2_mobile.png" width=400></img>

[TL01]: https://github.com/icaropires/Requisitos-Slack/wiki/Matriz-de-Rastreabilidade/#user-content-tl01---adicionar-membro-ao-time-1
[TL02]: https://github.com/icaropires/Requisitos-Slack/wiki/Matriz-de-Rastreabilidade/#user-content-tl02---administrar-permissoes-1
[TL03]: https://github.com/icaropires/Requisitos-Slack/wiki/Matriz-de-Rastreabilidade/#user-content-tl03---administrar-permissoes-2
[TL04]: https://github.com/icaropires/Requisitos-Slack/wiki/Matriz-de-Rastreabilidade/#user-content-tl04---administrar-permissoes-3
[TL05]: https://github.com/icaropires/Requisitos-Slack/wiki/Matriz-de-Rastreabilidade/#user-content-tl05---administrar-permissoes-4
[TL06]:-https://github.com/icaropires/Requisitos-Slack/wiki/Matriz-de-Rastreabilidade/#user-content-tl06---administrar-permissoes-5
[TL07]: https://github.com/icaropires/Requisitos-Slack/wiki/Matriz-de-Rastreabilidade/#user-content-tl07---ajustar-notificacoes-1
[TL08]: https://github.com/icaropires/Requisitos-Slack/wiki/Matriz-de-Rastreabilidade/#user-content-tl08---ajustar-notificacoes-2
[TL09]: https://github.com/icaropires/Requisitos-Slack/wiki/Matriz-de-Rastreabilidade/#user-content-tl09---ajustar-notificacoes-3||||||
[TL10]: https://github.com/icaropires/Requisitos-Slack/wiki/Matriz-de-Rastreabilidade/#user-content-tl10---criar-channel-1
[TL11]: https://github.com/icaropires/Requisitos-Slack/wiki/Matriz-de-Rastreabilidade/#user-content-tl11---criar-conta-1
[TL12]: https://github.com/icaropires/Requisitos-Slack/wiki/Matriz-de-Rastreabilidade/#user-content-tl12---criar-slack-app-1
[TL13]: https://github.com/icaropires/Requisitos-Slack/wiki/Matriz-de-Rastreabilidade/#user-content-tl13---criar-slack-app-2
[TL14]: https://github.com/icaropires/Requisitos-Slack/wiki/Matriz-de-Rastreabilidade/#user-content-tl14---criar-slack-app-3
[TL15]: https://github.com/icaropires/Requisitos-Slack/wiki/Matriz-de-Rastreabilidade/#user-content-tl15---criar-slack-app-4
[TL16]: https://github.com/icaropires/Requisitos-Slack/wiki/Matriz-de-Rastreabilidade/#user-content-tl16---criar-slack-app-lateral
[TL17]: https://github.com/icaropires/Requisitos-Slack/wiki/Matriz-de-Rastreabilidade/#user-content-tl17---criar-time-1
[TL18]: https://github.com/icaropires/Requisitos-Slack/wiki/Matriz-de-Rastreabilidade/#user-content-tl18---enviar-item-(geral)
[TL19]: https://github.com/icaropires/Requisitos-Slack/wiki/Matriz-de-Rastreabilidade/#user-content-tl19---enviar-item-(google-document)
[TL20]: https://github.com/icaropires/Requisitos-Slack/wiki/Matriz-de-Rastreabilidade/#user-content-tl20---enviar-item-(google-presentation)
[TL21]: https://github.com/icaropires/Requisitos-Slack/wiki/Matriz-de-Rastreabilidade/#user-content-tl21---enviar-item-(google-spreadsheet)
[TL22]: https://github.com/icaropires/Requisitos-Slack/wiki/Matriz-de-Rastreabilidade/#user-content-tl22---enviar-item-(post)-1
[TL23]: https://github.com/icaropires/Requisitos-Slack/wiki/Matriz-de-Rastreabilidade/#user-content-tl23---enviar-item-(post)-2
[TL24]: https://github.com/icaropires/Requisitos-Slack/wiki/Matriz-de-Rastreabilidade/#user-content-tl24---enviar-item-(trecho-codigo-texto)
[TL25]: https://github.com/icaropires/Requisitos-Slack/wiki/Matriz-de-Rastreabilidade/#user-content-tl25---favoritar-item
[TL26]: https://github.com/icaropires/Requisitos-Slack/wiki/Matriz-de-Rastreabilidade/#user-content-tl26---iniciar-conversa-direta
[TL27]: https://github.com/icaropires/Requisitos-Slack/wiki/Matriz-de-Rastreabilidade/#user-content-tl27---integrar-ferramenta-1
[TL28]: https://github.com/icaropires/Requisitos-Slack/wiki/Matriz-de-Rastreabilidade/#user-content-tl28---interagir-com-slackbot-1
[TL29]: https://github.com/icaropires/Requisitos-Slack/wiki/Matriz-de-Rastreabilidade/#user-content-tl29---logar-no-sistema-1
[TL30]: https://github.com/icaropires/Requisitos-Slack/wiki/Matriz-de-Rastreabilidade/#user-content-tl30---logar-no-sistema-2
[TL31]: https://github.com/icaropires/Requisitos-Slack/wiki/Matriz-de-Rastreabilidade/#user-content-tl31---manage-apps
[TL32]: https://github.com/icaropires/Requisitos-Slack/wiki/Matriz-de-Rastreabilidade/#user-content-tl32---pinar-item-1
[TL33]: https://github.com/icaropires/Requisitos-Slack/wiki/Matriz-de-Rastreabilidade/#user-content-tl33---pinar-item-2
[TL34]: https://github.com/icaropires/Requisitos-Slack/wiki/Matriz-de-Rastreabilidade/#user-content-tl34---visualizar-estatistica-geral-1
[TL35]: https://github.com/icaropires/Requisitos-Slack/wiki/Matriz-de-Rastreabilidade/#user-content-tl35---visualizar-estatistica-geral-2

[TLM01]: https://github.com/icaropires/Requisitos-Slack/wiki/Matriz-de-Rastreabilidade/#user-content-tlm01---adicionar-membro-ao-time-1
[TLM02]: https://github.com/icaropires/Requisitos-Slack/wiki/Matriz-de-Rastreabilidade/#user-content-tlm02---adicionar-membro-ao-time-2
[TLM03]: https://github.com/icaropires/Requisitos-Slack/wiki/Matriz-de-Rastreabilidade/#user-content-tlm03---adicionar-membro-ao-time-3
[TLM04]: https://github.com/icaropires/Requisitos-Slack/wiki/Matriz-de-Rastreabilidade/#user-content-tlm04---ajustar-notificacoes-1
[TLM05]: https://github.com/icaropires/Requisitos-Slack/wiki/Matriz-de-Rastreabilidade/#user-content-tlm05---ajustar-notificacoes-2
[TLM06]: https://github.com/icaropires/Requisitos-Slack/wiki/Matriz-de-Rastreabilidade/#user-content-tlm06---ajustar-notificacoes-3
[TLM07]: https://github.com/icaropires/Requisitos-Slack/wiki/Matriz-de-Rastreabilidade/#user-content-tlm07---criar-app
[TLM08]: https://github.com/icaropires/Requisitos-Slack/wiki/Matriz-de-Rastreabilidade/#user-content-tlm08---criar-channel-1
[TLM09]: https://github.com/icaropires/Requisitos-Slack/wiki/Matriz-de-Rastreabilidade/#user-content-tlm09---criar-channel-2
[TLM10]: https://github.com/icaropires/Requisitos-Slack/wiki/Matriz-de-Rastreabilidade/#user-content-tlm10---criar-conta-1
[TLM11]: https://github.com/icaropires/Requisitos-Slack/wiki/Matriz-de-Rastreabilidade/#user-content-tlm11---criar-time-1
[TLM12]: https://github.com/icaropires/Requisitos-Slack/wiki/Matriz-de-Rastreabilidade/#user-content-tlm12---criar-time-2
[TLM13]: https://github.com/icaropires/Requisitos-Slack/wiki/Matriz-de-Rastreabilidade/#user-content-tlm13---entrar-em-um-time
[TLM14]: https://github.com/icaropires/Requisitos-Slack/wiki/Matriz-de-Rastreabilidade/#user-content-tlm14---enviar-item
[TLM15]: https://github.com/icaropires/Requisitos-Slack/wiki/Matriz-de-Rastreabilidade/#user-content-tlm15---favoritar-item-1
[TLM16]: https://github.com/icaropires/Requisitos-Slack/wiki/Matriz-de-Rastreabilidade/#user-content-tlm16---favoritar-item-2
[TLM17]: https://github.com/icaropires/Requisitos-Slack/wiki/Matriz-de-Rastreabilidade/#user-content-tlm17---favoritar-item-3
[TLM18]: https://github.com/icaropires/Requisitos-Slack/wiki/Matriz-de-Rastreabilidade/#user-content-tlm18---iniciar-conversa-direta-1
[TLM19]: https://github.com/icaropires/Requisitos-Slack/wiki/Matriz-de-Rastreabilidade/#user-content-tlm19---iniciar-conversa-direta-2
[TLM20]: https://github.com/icaropires/Requisitos-Slack/wiki/Matriz-de-Rastreabilidade/#user-content-tlm20---iniciar-thread-1
[TLM21]: https://github.com/icaropires/Requisitos-Slack/wiki/Matriz-de-Rastreabilidade/#user-content-tlm21---iniciar-thread-2
[TLM22]: https://github.com/icaropires/Requisitos-Slack/wiki/Matriz-de-Rastreabilidade/#user-content-tlm22---interagir-com-slackbot-1
[TLM23]: https://github.com/icaropires/Requisitos-Slack/wiki/Matriz-de-Rastreabilidade/#user-content-tlm23---interagir-com-slackbot-2
[TLM24]: https://github.com/icaropires/Requisitos-Slack/wiki/Matriz-de-Rastreabilidade/#user-content-tlm24---logar-no-sistema
[TLM25]: https://github.com/icaropires/Requisitos-Slack/wiki/Matriz-de-Rastreabilidade/#user-content-tlm25---pinar-item-1
[TLM26]: https://github.com/icaropires/Requisitos-Slack/wiki/Matriz-de-Rastreabilidade/#user-content-tlm26---pinar-item-2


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
[US05]: https://github.com/icaropires/Requisitos-Slack/wiki/Tema-Item#us05
[US06]: https://github.com/icaropires/Requisitos-Slack/wiki/Tema-Item#us06
[US07]: https://github.com/icaropires/Requisitos-Slack/wiki/Tema-Item#us07
[US08]: https://github.com/icaropires/Requisitos-Slack/wiki/Tema-App#us08
[US09]: https://github.com/icaropires/Requisitos-Slack/wiki/Tema-App#us09
[US10]: https://github.com/icaropires/Requisitos-Slack/wiki/Tema-Conta#us10
[US11]: https://github.com/icaropires/Requisitos-Slack/wiki/Tema-Conta#us11
[US12]: https://github.com/icaropires/Requisitos-Slack/wiki/Tema-Conta#us12
[US13]: https://github.com/icaropires/Requisitos-Slack/wiki/Tema-Conta#us13
[US14]: https://github.com/icaropires/Requisitos-Slack/wiki/Tema-Time#us14
[US15]: https://github.com/icaropires/Requisitos-Slack/wiki/Tema-Time#us15
[US16]: https://github.com/icaropires/Requisitos-Slack/wiki/Tema-Time#us16
[US17]: https://github.com/icaropires/Requisitos-Slack/wiki/Tema-Time#us17
[US18]: https://github.com/icaropires/Requisitos-Slack/wiki/Tema-Time#us18
[US19]: https://github.com/icaropires/Requisitos-Slack/wiki/Tema-Customiza%C3%A7%C3%A3o#us19
[US20]: https://github.com/icaropires/Requisitos-Slack/wiki/Tema-Customiza%C3%A7%C3%A3o#us20
[US21]: https://github.com/icaropires/Requisitos-Slack/wiki/Tema-Customiza%C3%A7%C3%A3o#us21

[UC01]: https://github.com/icaropires/Requisitos-Slack/wiki/UC01
[UC02]: https://github.com/icaropires/Requisitos-Slack/wiki/UC02
[UC03]: https://github.com/icaropires/Requisitos-Slack/wiki/UC03
[UC04]: https://github.com/icaropires/Requisitos-Slack/wiki/UC04
[UC05]: https://github.com/icaropires/Requisitos-Slack/wiki/UC05
[UC06]: https://github.com/icaropires/Requisitos-Slack/wiki/UC06
[UC07]: https://github.com/icaropires/Requisitos-Slack/wiki/UC07
[UC08]: https://github.com/icaropires/Requisitos-Slack/wiki/UC08
[UC09]: https://github.com/icaropires/Requisitos-Slack/wiki/UC09
[UC10]: https://github.com/icaropires/Requisitos-Slack/wiki/UC10
[UC11]: https://github.com/icaropires/Requisitos-Slack/wiki/UC11
[UC12]: https://github.com/icaropires/Requisitos-Slack/wiki/UC12
[UC13]: https://github.com/icaropires/Requisitos-Slack/wiki/UC13
[UC14]: https://github.com/icaropires/Requisitos-Slack/wiki/UC14
[UC15]: https://github.com/icaropires/Requisitos-Slack/wiki/UC15
[UC16]: https://github.com/icaropires/Requisitos-Slack/wiki/UC16
[UC17]: https://github.com/icaropires/Requisitos-Slack/wiki/UC17
[UC18]: https://github.com/icaropires/Requisitos-Slack/wiki/UC18
[UC19]: https://github.com/icaropires/Requisitos-Slack/wiki/UC19
[UC20]: https://github.com/icaropires/Requisitos-Slack/wiki/UC19
[UC21]: https://github.com/icaropires/Requisitos-Slack/wiki/UC19

[C01]: https://github.com/icaropires/Requisitos-Slack/wiki/Cen%C3%A1rios#cen%C3%A1rio-1---c01
[C02]: https://github.com/icaropires/Requisitos-Slack/wiki/Cen%C3%A1rios#cen%C3%A1rio-2---c02
[C03]: https://github.com/icaropires/Requisitos-Slack/wiki/Cen%C3%A1rios#cen%C3%A1rio-3---c03
[C04]: https://github.com/icaropires/Requisitos-Slack/wiki/Cen%C3%A1rios#cen%C3%A1rio-4---c04
[C05]: https://github.com/icaropires/Requisitos-Slack/wiki/Cen%C3%A1rios#cen%C3%A1rio-5---c05
[C06]: https://github.com/icaropires/Requisitos-Slack/wiki/Cen%C3%A1rios#cen%C3%A1rio-6---c06
[C07]: https://github.com/icaropires/Requisitos-Slack/wiki/Cen%C3%A1rios#cen%C3%A1rio-7---c07
[C08]: https://github.com/icaropires/Requisitos-Slack/wiki/Cen%C3%A1rios#cen%C3%A1rio-7---c08
[C09]: https://github.com/icaropires/Requisitos-Slack/wiki/Cen%C3%A1rios#cen%C3%A1rio-9---c09
[C10]: https://github.com/icaropires/Requisitos-Slack/wiki/Cen%C3%A1rios#cen%C3%A1rio-10---c10
[C11]: https://github.com/icaropires/Requisitos-Slack/wiki/Cen%C3%A1rios#cen%C3%A1rio-11---c11
[C12]: https://github.com/icaropires/Requisitos-Slack/wiki/Cen%C3%A1rios#cen%C3%A1rio-12---c12
[C13]: https://github.com/icaropires/Requisitos-Slack/wiki/Cen%C3%A1rios#cen%C3%A1rio-13---c13
[C14]: https://github.com/icaropires/Requisitos-Slack/wiki/Cen%C3%A1rios#cen%C3%A1rio-14---c14
[C15]: https://github.com/icaropires/Requisitos-Slack/wiki/Cen%C3%A1rios#cen%C3%A1rio-15---c15
[C16]: https://github.com/icaropires/Requisitos-Slack/wiki/Cen%C3%A1rios#cen%C3%A1rio-16---c16
[C17]: https://github.com/icaropires/Requisitos-Slack/wiki/Cen%C3%A1rios#cen%C3%A1rio-17---c17
[C18]: https://github.com/icaropires/Requisitos-Slack/wiki/Cen%C3%A1rios#cen%C3%A1rio-18---c18
[C19]: https://github.com/icaropires/Requisitos-Slack/wiki/Cen%C3%A1rios#cen%C3%A1rio-19---c19
[C20]: https://github.com/icaropires/Requisitos-Slack/wiki/Cen%C3%A1rios#cen%C3%A1rio-20---c20
[C21]: https://github.com/icaropires/Requisitos-Slack/wiki/Cen%C3%A1rios#cen%C3%A1rio-21---c21

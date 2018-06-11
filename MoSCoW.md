### Histórico
|Data|Autor(es)|Descrição|Versão|
|--|--|--|--|
|29/03/2018|Andrew Lucas|Criação modelo da tabela do MoSCoW e adicionando primeiras funcionalidades|0.1|
|31/03/2018|Gabriela Moraes|Separação em tópicos e adicionando funcionalidades|0.2|
|31/03/2018|Maria Luiza e Natalia|Refatoração do Moscow|0.3|
|01/04/2018|Andrew Lucas|Classificação de prioridades|0.4|
|04/04/2018|Andrew Lucas|Adicionando novas funcionalidade e classificação de prioridade|0.5|
|10/05/2018|Kamilla Costa|Adicionando Moscow : Funcionalidades de 'Editar Perfil' dá página de Perfil do usuário,Funcionalidades de  'Convite' da página 'Opções',Funcionalidades do tópico 'Conta' da página 'Opções'; Funcionalidades do tópico 'Configurações' da página 'Opções'; Funcionalidades do tópico 'Suporte' da página 'Opções'; Funcionalidades do tópico 'Sobre' da página 'Opções',Funcionalidades gerais da página 'Opções'; Funcionalidades da página 'Perfil';|0.6|
|11/05/2018|Kamilla Costa|Adicionando Propósito|0.7|
|19/05/2018|Natália Rodrigues|Adicionando tópicos restantes na Introdução e Objetivos, Metodologia, Resultados e Conclusão|0.8|
|20/05/2018|Maria Luiza|Adicionando tabela de requisitos elicitados em Resultados|0.9|
|07/06/2018|Gabriela Moraes|Adicionando Moscow de Shopping|1.0|
|08/06/2018|Lucas Penido|Adicionando mais priorizações no Moscow de Interação (ações relacionadas às publicações) e de Stories|1.1|
10/06/2018|Natália Rodrigues|Refatorando Resultados|1.2

# Sumário
1. [Introdução](#1-introdução)  
1.1. [Propósito](#11-propósito)  
1.2. [Escopo](#12-escopo)  
2. [Objetivos](#2-objetivos)  
3. [Metodologia](#3-metodologia)  
4. [MoScoW](#4-moscow)  
5. [Resultados](#5-resultados)  
6. [Conclusão](#6-conclusão)  

## 1. Introdução
### 1.1. Propósito
<p align="justify">O documento presente tem a finalidade de apresentar e estabelecer uma visão ampla sobre priorização de requisitos por meio da técnica 'MoSCoW' realizada em cima das funcionalidades identificadas no aplicativo Instagram.</p>

### 1.2. Escopo
<p align="justify">Será apresentada aqui a análise de priorização feita em cima das funcionalidades identificadas, divididas em módulos, dentro da aplicação do Instagram. As marcações de "must", "should", "could" e "would", indicadas pela técnica de priorização estudada, serão utilizadas para priorizar tais funcionalidades.</p>

## 2. Objetivos
<p align="justify">Com a realização da técnica de priorização 'MoSCoW', pretende-se identificar e estabelecer funcionalidades mais necessárias na aplicação do Instagram, aquelas que possuem maior valor do ponto do vista do usuário e também aquelas que são básicas (necessárias antes de mais nada) do ponto de vista dos desenvolvedores e dos donos da aplicação.</p>

## 3. Metodologia
<p align="justify">Para a realização da priorização de funcionalidades utilizando a técnica 'MoSCoW', utilizamos as funcionalidades elicitadas anteriormente pela equipe na realização de artefatos como o 
<a href="https://github.com/Instagram-Requisitos-2018-1/Instagram/wiki/Question%C3%A1rio">Questionário</a> e a <a href="https://github.com/Instagram-Requisitos-2018-1/Instagram/wiki/An%C3%A1lise-de-Protocolo">Análise de Protocolo</a>. Dividimos tais funcionalidades em módulos (partes da aplicação) e isso nos permitiu a identificação de outras funcionalidades, a análise de priorização de todas elas está apresentada a seguir.


## 4. MoSCoW

#### Social
|ID|Descrição|Must|Should|Could|Would|
|--|--|--|--|--|--|
|1|Seguir usuários|x||||
|2|Deixar de seguir usuários|x||||
|3|Solicitar autorização para seguir usuários (perfil privado)||x|||
|3|Aprovar solicitação de seguir (perfil privado)||x|||
|4|Bloquear usuários|||x||
|5|Convidar para o Instagram||||x|


#### Perfis
|ID|Descrição|Must|Should|Could|Would|
|--|--|--|--|--|--|
|1|Mudar tipo de perfil(comercial/normal)|||x||
|2|Visualizar perfis de outros usuários|x||||
|3|Exibir número de seguidores/seguindo||||x|
|4|Exibir número de publicações||||x|
|5|Mostrar publicações arquivadas||||x|
|6|Mostrar stories arquivados||||x|
|7|Mostrar publicações colocadas em destaque||||x|
|8|Mostrar publicações que o usuário foi marcado|||x||
|9|Adicionar/Editar autodescrição (Bio)|x||||
|10|Adicionar foto de perfil|x||||
|11|Vincular stories/live||||x|
|12|Visualizar publicações salvas na coleção||||x|
|13|Denunciar perfil||x|||
|14|Ordenar publicações por ordem cronológica||x|||
|15|Sincronizar com contatos e Facebook||||x|
|16|Mostrar sugestões de amigos|||x||
|17|Visualizar seguidores em comum||||x|
|18|Visualizar todos os seguidores||||x|
|19|Visualizar os perfis que o usuário segue||||x||

#### Publicações
|ID|Descrição|Must|Should|Could|Would|
|--|--|--|--|--|--|
|1|Postar fotos/vídeos|x||||
|2|Escolher (fotos/vídeos)|x||||
|3|Editar (fotos/vídeos)||x|||
|4|Marcar usuários|||x||
|5|Marcar lugares|||x||
|6|Marcar hashtag|||x||
|7|Adicionar legenda||x|||
|8|Direcionar para site (perfil comercial)|||x||
|9|Compartilhar em outras rede sociais|||x||
|10|Postar mais de uma foto em uma publicação||||x|

#### Interação (ações relacionadas às publicações)
|ID|Descrição|Must|Should|Could|Would|
|--|--|--|--|--|--|
|1|Curtir Publicações|x||||
|2|Compartilhar Publicações|x||||
|3|Comentar Publicações|x||||
|4|Salvar Publicações||x|||
|5|Patrocinar publicações||x|||
|6|Mostrar total de likes, visualizações, comentários|x||||
|7|Denunciar publicação||x|||
|8|Copiar link da publicação|||x||
|9|Ativar/Desativar notificação de publicação|||x||
|10|Traduzir publicação||||x|
|11|Arquivar publicação||||x|
|12|Curtir um comentário|||x||
|13|Responder comentário||||x||
|14|Bloquear comentários ofensivos|||x||
|15|Manter pressionado o nome de um usuário para adicioná-lo ao comentário||||x|
|16|Transformar postagem em rascunho||||x|
|17|Gerenciar Filtros|||x||
|18|Ações usando o Force Touch (iPhone 6 +)||||x|

#### Direct
|ID|Descrição|Must|Should|Could|Would|
|--|--|--|--|--|--|
|1|Mandar mensagens|x||||
|2|Mandar fotos (câmera/galeria)|x||||
|3|Curtir mensagem||||x|
|4|Ver se a mensagem foi visualizada|||x||
|5|Ver se a pessoa está digitando||||x|
|6|Silenciar notificações||x|||
|7|Visualizar os participantes da conversa||x|||
|8|Bloquear usuário|||x||
|9|Reportar||x|||
|10|Criar grupos|||x||
|11|Ver sugestões de pessoas para conversar||||x|
|12|Procurar usuário|||x||
|13|Selecionar usuário para iniciar chat|x||||
|14|Receber mensagem de marcação nos stories|||x||


#### Stories
|ID|Descrição|Must|Should|Could|Would|
|--|--|--|--|--|--|
|1|Publicar stories|x||||
|2|Personalizar stories||x|||
|3|Permitir visualização dentro de 24 horas|x||||
|4|Comentar stories|||x||
|5|Escolher stories favoritos||||x|
|6|Ver pessoas que visualizaram|||x||
|7|Selecionar usuários que podem responder||||x||
|8|Ocultar stories para usuários||||x||
|9|Arquivar stories||||x||
|10|Colocar como destaque||||x|
|11|Acessar fotos e vídeos tiradas pelo celular nas últimas 24 horas|||x||
|12|Mencionar pessoas|||x||
|13|Enviar Stories para pessoas específicas|||x||
|14|Silenciar Stories||||x|

#### Live
|ID|Descrição|Must|Should|Could|Would|
|--|--|--|--|--|--|
|1|Permitir visualização dentro de 24 horas|||x||
|2|Realizar transmissão ao vivo|x||||
|3|Comentar lives||x|||
|4|Reagir (dar like)||x|||
|5|Notificar seguidores|||x||
|6|Fazer transmissão compartilhada com mais usuários||||x|
|7|Mostrar quem está assistindo a live||x|||
|8|Mostrar total de pessoas que estão assistindo||x||||

#### Explorar
|ID|Descrição|Must|Should|Could|Would|
|--|--|--|--|--|--|
|1|Pesquisar usuário|x||||
|2|Pesquisar hashtag||x|||
|3|Pesquisar lugar||x|||
|4|Visualizar publicações sugeridas|||x||
|5|Visualizar stories sugeridos||||x||

#### Atividade
|ID|Descrição|Must|Should|Could|Would|
|--|--|--|--|--|--|
|1|Visualizar atividade dos seguidores||x|||
|2|Visualizar própria atividade||x||||
|3|Receber notificações||x||||

#### Funcionalidades de 'Editar Perfil' dá página de Perfil do usuário
|ID|Descrição|Must|Should|Could|Would|
|--|--|--|--|--|--|
|1|Alterar Foto|x||||
|2|Alterar Nome||x||||
|3|Adicionar/Alterar Site|||x|||
|4|Adicionar/Alterar Biografia||||x|
|5|Experimentar Ferramentas de negócio (Perfil Comercial)|||x|||
|6|Editar Email||x||||
|7|Editar número de telefone||x|||
|8|Editar Gênero|x|||||

#### Funcionalidades de  'Convite' da página 'Opções'
|ID|Descrição|Must|Should|Could|Would|
|--|--|--|--|--|--|
|1|Convidar amigos do Facebook||x|||
|2|Convidar amigos de outras redes sociais por meio de link|||x|||
|3|Seguir pessoas por meio do Facebook||x||||
|4|Seguir pessoas por meio da agenda de contatos ||x|||

#### Funcionalidades do tópico 'Conta' da página 'Opções'
|ID|Descrição|Must|Should|Could|Would|
|--|--|--|--|--|--|
|1|Modo de Permissão para adicionar fotos ao perfil do usuário que foi marcado|x||||
|2|Postagens Salvas|x|||||
|3|Ocultar histórias de pessoas específicas||x||||
|4|Modo de Permissão para recebimento de mensagens por Direct|x||||
|5|Modo de Salvar publicações|x|||||
|6|Mode de compartilhar história com seguidores e Facebook||x||||
|7|Editar perfil|x||||
|8|Alterar Senha|x|||||
|9|Autenticação de dois fatores (código para confirmação de login)||x|||
|10|Publicações que o usuário curtiu|x|||||
|11|Usuários bloqueados|x|||||
|12|Mudar para perfil comercial|x||||
|13|Conta Privada x Conta Publica|x|||||

#### Funcionalidades do tópico 'Configurações' da página 'Opções'
|ID|Descrição|Must|Should|Could|Would|
|--|--|--|--|--|--|
|1|Contas Vinculadas||x|||
|2|Contatos|||x|||
|3|Idioma|x|||||
|4|Notificações push|x||||
|5|Notificação por email e sms||||x|
|6|Uso de dados de celular|x|||||
|7|Comentários|x||||
|8|Atualização de aplicativos||x||||
|9|salvar fotos originais|x||||
|10|salvar fotos publicadas|x||||
|11|Salvar vídeos após publicar|x||||
|12|Mostrar status da atividade|x||||

#### Funcionalidades do tópico 'Suporte' da página 'Opções'
|ID|Descrição|Must|Should|Could|Would|
|--|--|--|--|--|--|
|1|Central de Ajuda|x||||
|2|Relatar um problema|x||||


#### Funcionalidades do tópico 'Configurações' da página 'Opções'
|ID|Descrição|Must|Should|Could|Would|
|--|--|--|--|--|--|
|1|Anúncios||x|||
|2|Blogue||x||||
|3|Política de Privacidade|x||||
|4|Termos|x||||
|5|Bibliotecas de código aberto||x|||

#### Funcionalidades gerais da página 'Opções'
|ID|Descrição|Must|Should|Could|Would|
|--|--|--|--|--|--|
|1|Limpar Histórico de pesquisa|x||||
|2|Adicionar conta|x||||
|3|Sair da conta do usuário|x||||
|4|Sair de todas as contas||x|||

#### Funcionalidades da página 'Perfil'
|ID|Descrição|Must|Should|Could|Would|
|--|--|--|--|--|--|
|1|Seguidores|x||||
|2|Seguindo|x||||
|3|Visualizar Todas as Publicações|x||||
|4|Visualizar Publicações em forma de lista||x|||
|5|Visualizar publicações em que usuário foi marcado|x||||
|6|Visualizar Publicações que o usuário salvou|x||||
|7|Visualizar Stories antigos|||x||
|8|Procurar usuários|x||||
|9|Adicionar stories por 24h|x||||
|10|Fixar stories no perfil||x||||
|11|Alterar conta de usuário||x|||

#### Shopping
|ID|Descrição|Comentários|Must|Should|Could|Would|Justificativa|
|--|--|--|--|--|--|--|--|
|1|Marcar produtos na publicação|-|x||||Marcar o produto é algo crítico para a funcionalidade|
|2|Exibir caixa de texto com nome e preço dos produtos na publicação|-|x||||A proposta do Shopping é: funcionar como um catálogo, fazendo dessa funcionalidade crítica.|
|3|Exibir detalhes do produto|Exibir por meio de fotos e por meio de texto, mais detalhes sobre o produto||x|||É importante para a funcionalidade, mas a prioridade é menor.|
|4|Exibir outros produtos marcados na publicação por meio da seção “Mais desta publicação”|Na página de detalhes do produto é exibida uma seção com os outros da publicação, caso haja mais de um.|||x||É uma funcionalidade que seria interessante, mas não é de fato crítica.|
|5|Exibir outras publicações com produtos marcados deste perfil|-|||x||É uma funcionalidade que seria interessante, mas não é de fato crítica.|
|6|Direcionar para o site pelo botão “Comprar agora”|-|x||||Como o propósito da função é auxiliar nas vendas, torna-se extremamente necessário direcionar o usuário para o site da loja.|
|7|Mostrar no perfil uma seção com todos os posts que tem produtos marcados|-||||x|Ajuda a organizar os posts, mas não é algo essencial.|

## 5. Resultados
<p align="justify"> Ao todo, foram analisadas 146 funcionalidades, divididas em 17 módulos. Cada uma delas foi classificada em "must", "should", "could" ou "would", de acordo com o nível considerado de necessidade e importância delas para o sistema. É importante ressaltar que, com a realização do MoSCoW, identificamos a necessidade de elicitação de requisitos que ainda não tinham sido detectados pelo grupo, são eles:</p>

Requisito|Tipo
-|-
Solicitar autorização para seguir usuários (perfil privado)|Funcional
Privacidade|Não Funcional
Aprovar solicitação de seguir (perfil privado)|Funcional
Bloquear usuários|Funcional
Convidar amigos de outras redes sociais por meio de link|Funcional
Mudar tipo de perfil(comercial/normal)|Funcional
Visualizar perfis de outros usuários|Funcional
Exibir número de seguidores/seguindo|Funcional
Exibir número de publicações|Funcional
Mostrar publicações arquivadas|Funcional
Mostrar stories arquivados|Funcional
Mostrar publicações colocadas em destaque|Funcional
Mostrar publicações que o usuário foi marcado|Funcional
Adicionar/Editar autodescrição (Bio)|Funcional
Sincronizar com contatos e Facebook|Funcional
Mostrar sugestões de amigos        |Funcional
Visualizar seguidores em comum|Funcional
Visualizar perfis dos seguidores|Funcional
Denunciar perfil|Funcional
Ordenar publicações por ordem cronológica|Funcional
Visualizar todos os seguidores|Funcional
Editar Postagem|Funcional
Excluir Postagem|Funcional
Direcionar para site (perfil comercial)|Funcional
Postar mais de uma foto em uma publicação|Funcional
Mostrar total de likes, visualizações, comentários|Funcional
Denunciar publicação|Funcional
Copiar link da publicação|Funcional
Ativar/Desativar notificação de publicação|Funcional
Traduzir legenda da publicação|Funcional
Arquivar publicação|Funcional
Responder comentário|Funcional
Ver se a mensagem foi visualizada|Funcional
Ver se a pessoa está digitando|Funcional
Silenciar notificações do direct|Funcional
Visualizar os participantes da conversa|Funcional
Reportar  Mensagem|Funcional
Ver sugestões de pessoas para conversar|Funcional
Procurar usuário para enviar mensagem|Funcional
Selecionar usuário para iniciar chat|Funcional
Receber mensagem de marcação nos stories        |Funcional
Permitir visualização do stories dentro de 24 horas|Funcional
Comentar stories|Funcional
Escolher stories favoritos|Funcional
Ver pessoas que visualizaram o stories|Funcional
Selecionar usuários que podem responder|Funcional
Ocultar stories para usuários|Funcional
Arquivar stories|Funcional
Colocar stories como destaque|Funcional
Fixar stories no perfil|Funcional
Permitir visualização da live dentro de 24 horas|Funcional
Comentar lives|Funcional
Reagir lives (dar like)|Funcional
Notificar seguidores da live       |Funcional
Fazer transmissão compartilhada com mais usuários|Funcional
Mostrar quem está assistindo a live|Funcional
Mostrar total de pessoas que estão assistindo|Funcional
Pesquisar usuário|Funcional
Pesquisar hashtag|Funcional
Pesquisar lugar|Funcional
Visualizar publicações sugeridas|Funcional
Visualizar stories sugeridos|Funcional
Visualizar atividade dos seguidores|Funcional
Visualizar própria atividade|Funcional
Receber notificações|Funcional
Alterar Foto|Funcional
Alterar Nome|Funcional
Adicionar/Alterar Site|Funcional
Experimentar Ferramentas de negócio (Perfil Comercial)|Funcional
Editar Email|Funcional
Editar número de telefone|Funcional
Editar Gênero|Funcional
Convidar amigos do Facebook|Funcional
Convidar amigos de outras redes sociais por meio de link|Funcional
Seguir pessoas por meio do Facebook|Funcional
Seguir pessoas por meio da agenda de contatos|Funcional
Limpar Histórico de pesquisa|Funcional
Adicionar conta|Funcional
Sair da conta do usuário|Funcional
Sair de todas as contas|Funcional
Exibir anúncios|Funcional
Opção blogue|Funcional
Política de Privacidade|Não funcional
Termos|Não funcional
Bibliotecas de código aberto|Não funcional
Gerenciar Contas Vinculadas|Funcional
Gerenciar Contatos|Funcional
Alterar idioma|Não funcional
Receber Notificações push|Funcional
Receber Notificação por email e sms|Funcional
Gerenciar Uso de dados de celular|Funcional
Visualizar Atualização de aplicativos|Funcional
Salvar fotos originais|Funcional
Salvar fotos publicadas|Funcional
Salvar vídeos após publicar|Funcional
Mostrar status da atividade|Funcional
Visualizar todos os Comentários|Funcional
Central de Ajuda|Não funcional
Relatar um problema|Funcional
Modo de Permissão para adicionar fotos ao perfil do usuário que foi marcado|Funcional
Modo de Permissão para recebimento de mensagens por Direct|Funcional
Modo de Salvar publicações|Funcional
Modo de compartilhar stories com seguidores e Facebook|Funcional
Alterar Senha|Funcional
Autenticação de dois fatores (código para confirmação de login)|Funcional
Visualizar publicações que o usuário curtiu|Funcional
Visualizar usuários bloqueados|Funcional

## 6. Conclusão
<p align="justify">Com a priorização de requisitos feita com a técnica 'MoSCoW', pudemos, além de identificar funcionalidades até então não identificadas, classificar as mesmas de acordo com uma ordem de necessidade que elas apresentam para o sistema. Podemos, assim, definir quais funcionalidades devem ser antepostas nos estudos sobre a aplicação Instagram e direcionar os esforços do grupo para aquelas que foram consideradas com maior importância para o sistema.</p>
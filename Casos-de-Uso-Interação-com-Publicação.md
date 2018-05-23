# Casos de Uso - Publicação

## Diagrama

![imagem](https://uploaddeimagens.com.br/images/001/431/193/original/Casos_de_uso_-_Publica%C3%A7%C3%A3o_%283%29.png?1527046571)

## Especificação de casos de uso
#### Sumário
- [UC01 - Ativar/Desativar notificação de publicação](https://github.com/Instagram-Requisitos-2018-1/Instagram/wiki/Casos-de-Uso-Interação-com-Publicação#uc01---ativardesativar-notifica%C3%A7%C3%A3o-de-publica%C3%A7%C3%A3o)
- [UC02 - Visualizar Postagem](https://github.com/Instagram-Requisitos-2018-1/Instagram/wiki/Casos-de-Uso-Interação-com-Publicação#uc02---visualizar-postagem)
- [UC03 - Copiar link da publicação](https://github.com/Instagram-Requisitos-2018-1/Instagram/wiki/Casos-de-Uso-Interação-com-Publicação#uc03---copiar-link-da-publica%C3%A7%C3%A3o)
- [UC04 - Curtir um comentário](https://github.com/Instagram-Requisitos-2018-1/Instagram/wiki/Casos-de-Uso-Interação-com-Publicação#uc04---curtir-um-coment%C3%A1rio)
- [UC05 - Denunciar publicação](https://github.com/Instagram-Requisitos-2018-1/Instagram/wiki/Casos-de-Uso-Interação-com-Publicação#uc05---denunciar-publica%C3%A7%C3%A3o)
- [UC06 - Arquivar publicação](https://github.com/Instagram-Requisitos-2018-1/Instagram/wiki/Casos-de-Uso-Interação-com-Publicação#uc06---arquivar-publica%C3%A7%C3%A3o)
- [UC07 - Compartilhar Publicação](https://github.com/Instagram-Requisitos-2018-1/Instagram/wiki/Casos-de-Uso-Interação-com-Publicação#uc07---compartilhar-publica%C3%A7%C3%A3o)
- [UC08 - Traduzir legenda da publicação](https://github.com/Instagram-Requisitos-2018-1/Instagram/wiki/Casos-de-Uso-Interação-com-Publicação#uc08---traduzir-legenda-da-publica%C3%A7%C3%A3o)
- [UC09 - Salvar publicação](https://github.com/Instagram-Requisitos-2018-1/Instagram/wiki/Casos-de-Uso-Interação-com-Publicação#uc09---salvar-publica%C3%A7%C3%A3o)

---

## UC01 - Ativar/Desativar notificação de publicação
|||
|--|--|
|**Descrição**|Este caso de uso permite ao usuário ativar ou desativar o recebimento de notificação sobre publicações|
|**Atores**|Usuário|
|**Pré-condições**|O usuário deve estar logado na aplicação|
|**Pós-condições**|Dependendo a opção escolhida o usuário passará a receber ou não notificações sobre postagens|
|**Fluxo principal**|1. O usuário abre a página do seu perfil<br>2. Seleciona o ícone de Opções<br>3. Seleciona a opção “Ajustes de notificações Push”<br>4. O usuário deve escolher se deseja receber as notificações determinada em cada seção. Aciona caso de uso UC01 - Ativar/Desativar notificação de publicação.|

## UC02 - Visualizar Postagem
|||
|--|--|
|**Descrição**|Este caso de uso permite ao usuário visualizar uma publicação.|
|**Atores**|Usuário|
|**Pré-condições**|O usuário deve estar logado na aplicação e ter acesso a internet|
|**Pós-condições**|O usuário passa a visualizar uma postagem e pode interagir com ela.|
|**Fluxo principal**|[FP01] Este fluxo se inicia quando o usuário deseja visualizar uma publicação:<br>1. O usuário abre o aplicativo<br>2. Postagens são carregadas e exibidas automaticamente no Feed.|

## UC03 - Copiar link da publicação
|||
|--|--|
|**Descrição**|Este caso de uso permite ao usuário copiar o link da publicação|
|**Atores**|Usuário|
|**Pré-condições**|O usuário deve estar logado na aplicação, deve ter acesso a internet e deve estar visualizando uma postagem.|
|**Pós-condições**|O link para a postagem no instagram será copiado para a área de transferência|
|**Fluxo principal**|[FP01] Este fluxo se inicia quando o usuário deseja copiar o link de uma publicação:<br>1. O usuário clica no ícone de três pontinhos que fica em cima da publicação no lado direito<br>2. Seleciona a opção “Copiar Link”. Aciona o caso de uso UC02 - Copiar link da publicação<br>3. O link é copiado para a área de transferência e a mensagem “Link copiado para a área de transferência” é mostrada|

## UC04 - Curtir um comentário
|||
|--|--|
|**Descrição**|Este caso de uso permite ao usuário curta um comentário|
|**Atores**|Usuário|
|**Pré-condições**|O usuário deve estar logado na aplicação, deve ter acesso a internet e deve estar visualizando uma postagem|
|**Pós-condições**|O comentário fica curtido pelo usuário|
|**Fluxo principal**|[FP01] Este fluxo se inicia quando o usuário deseja curtir uma publicação:<br>1. O usuário clica em “Ver todos os comentários” em uma publicação<br>2. Aperta no coração que fica do lado direito da publicação que deseja curtir. Aciona o caso de uso UC03 - Curtir um comentário<br>3. O comentário recebe uma curtida.|

## UC05 - Denunciar publicação
|||
|--|--|
|**Descrição**|Este caso de uso permite ao usuário denunciar uma publicação|
|**Atores**|Usuário|
|**Pré-condições**|O usuário deve estar logado na aplicação, deve ter acesso a internet e deve estar visualizando uma postagem|
|**Pós-condições**|A publicação será denunciada para a equipe de suporte do Instagram|
|**Fluxo principal**|[FP01] Este fluxo se inicia quando o usuário deseja denunciar uma publicação:<br>1. O usuário clica no ícone de três pontinhos que fica em cima da publicação no lado direito.<br>2. Escolhe a opção “Denunciar”|

## UC06 - Arquivar publicação
|||
|--|--|
|**Descrição**|Este caso de uso permite ao usuário arquivar uma publicação|
|**Atores**|Usuário|
|**Pré-condições**|O usuário deve estar logado na aplicação e já deve ter postado uma publicação|
|**Pós-condições**|A publicação será arquivada no perfil do usuário, deve ter acesso a internet e deve estar visualizando uma postagem|
|**Fluxo principal**|[FP01] Este fluxo se inicia quando o usuário deseja arquivar uma publicação:<br>1. O usuário clica em uma postagem de sua autoria.<br>2. Clica no ícone de três pontinhos que fica em cima da publicação no lado direito.<br>3. Seleciona a opção “Arquivar”. Aciona o caso de uso UC05 - Arquivar publicação.<br>4. A postagem é retirada das postagens públicas do perfil e enviada para uma aba onde somente o usuário tem acesso.|


## UC07 - Compartilhar Publicação
|||
|--|--|
|**Descrição**|Este caso de uso permite ao usuário compartilhar uma publicação|
|**Atores**|Usuário|
|**Pré-condições**|O usuário deve estar logado na aplicação, deve ter acesso a internet e deve estar visualizando uma postagem|
|**Pós-condições**|A publicação será compartilhado pelo usuário|
|**Fluxo principal**|[FP01] Este fluxo se inicia quando o usuário deseja compartilhar uma publicação:<br>1. O usuário clica no ícone de três pontinhos que fica em cima da publicação no lado direito.<br>2. O usuário escolhe onde deseja compartilhar a postagem clicando em “Compartilhar no Facebook” ou em “Compartilhar com o Messenger”.<br>3. Após isso o usuário faz as edições desejadas e confirma a publicação. Acionando o caso de uso UC06 - Compartilhar publicação.|

## UC08 - Traduzir legenda da publicação
|||
|--|--|
|**Descrição**|Este caso de uso permite ao usuário traduzir a legenda de uma publicação que está em uma linguagem diferente da do sistema para uma semelhante a este.|
|**Atores**|Usuário|
|**Pré-condições**|O usuário deve estar logado na aplicação, deve ter acesso a internet e ele deve estar visualizando uma postagem cuja legenda esteja em uma linguagem diferente da linguagem configurada no sistema.|
|**Pós-condições**|A legenda da publicação será traduzida para a linguagem definida no sistema do celular.|
|**Fluxo principal**|[FP01] Este fluxo se inicia quando o usuário deseja traduzir a legenda de uma publicação:<br>1. O usuário clica em “Ver Tradução”. O caso de uso UC07 - Traduzir legenda da publicação é acionado.<br>2. O texto é traduzido para a linguagem do sistema.<br>|

## UC09 - Salvar publicação
|||
|--|--|
|**Descrição**|Este caso de uso permite ao usuário salvar uma publicação..|
|**Atores**|Usuário|
|**Pré-condições**|O usuário deve estar logado na aplicação e deve estar conectado à internet.|
|**Pós-condições**|A publicação fica salva no perfil do usuário.|
|**Fluxo principal**|[FP01] Este fluxo se inicia quando o usuário deseja salvar uma publicação:<br>1. O usuário clica no ícone de bandeira situado no lado direito da postagem. O caso de uso UC08 - Salvar publicação é acionado.<br>2. A publicação é salva na aba “Salvo” no perfil do usuário.<br>|


## UC10 - Curtir Publicação
|||
|--|--|
|**Descrição**|Este caso de uso permite ao usuário curtir uma publicação.|
|**Atores**|Usuário|
|**Pré-condições**|O usuário deve estar logado na aplicação e deve estar conectado à internet.|
|**Pós-condições**|A curtida é contabilizada na postagem e o usuário aparece na lista de pessoas que curtiram a postagem.|
|**Fluxo principal**|[FP01] Este fluxo se inicia quando o usuário deseja curtir uma publicação:<br>1. O usuário clica no ícone de coração no canto esquerdo inferior à imagem. O caso de uso UC10 - Curtir Publicação é acionado.<br>2. O sistema verifica e contabiliza a curtida.<br>|

## UC11 - Comentar Publicação
|||
|--|--|
|**Descrição**|Este caso de uso permite ao usuário comentar uma publicação.|
|**Atores**|Usuário|
|**Pré-condições**|O usuário deve estar logado na aplicação e deve estar conectado à internet.|
|**Pós-condições**|Um comentário é adicionado à publicação.|
|**Fluxo principal**|[FP01] Este fluxo se inicia quando o usuário deseja comentar uma publicação:<br>1. O usuário clica no ícone do balão de fala no canto esquerdo inferior à imagem. O caso de uso UC10 - Comentar Publicação é acionado.<br>2. O sistema abre a página de comentários da publicação com o campo de texto selecionado.<br>3. O usuário escreve um texto.<br>4. O usuário clica no botão de postar.<br>|

## UC12 - Visualizar Comentário
|||
|--|--|
|**Descrição**|Este caso de uso permite ao usuário visualizar um comentário.|
|**Atores**|Usuário|
|**Pré-condições**|O usuário deve estar logado na aplicação, deve estar conectado à internet e um comentário deve existir em alguma publicação.|
|**Fluxo principal**|[FP01] Este fluxo se inicia quando o usuário deseja ver um comentário:<br>1. O usuário clica no botão de ver mais comentários. O caso de uso UC10 - Visualizar Comentário é acionado.<br>2. O sistema mostra todos os comentários relacionados àquela postagem.<br>|

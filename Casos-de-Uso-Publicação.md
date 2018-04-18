# Casos de Uso - Publicação

## Diagrama

![imagem](https://uploaddeimagens.com.br/images/001/378/649/original/Casos_de_uso_-_Publica%C3%A7%C3%A3o.png?1524031957)

## Especificação de casos de uso
#### Sumário
- [UC01 - Ativar/Desativar notificação de publicação](https://github.com/Instagram-Requisitos-2018-1/Instagram/wiki/Casos-de-Uso-Publica%C3%A7%C3%A3o#uc01---ativardesativar-notifica%C3%A7%C3%A3o-de-publica%C3%A7%C3%A3o)
- [UC02 - Copiar link da publicação](https://github.com/Instagram-Requisitos-2018-1/Instagram/wiki/Casos-de-Uso-Publica%C3%A7%C3%A3o#uc02---copiar-link-da-publica%C3%A7%C3%A3o)
- [UC03 - Curtir um comentário](https://github.com/Instagram-Requisitos-2018-1/Instagram/wiki/Casos-de-Uso-Publica%C3%A7%C3%A3o#uc03---curtir-um-coment%C3%A1rio)
- [UC04 - Denunciar publicação](https://github.com/Instagram-Requisitos-2018-1/Instagram/wiki/Casos-de-Uso-Publica%C3%A7%C3%A3o#uc04---denunciar-publica%C3%A7%C3%A3o)
- [UC05 - Arquivar publicação](https://github.com/Instagram-Requisitos-2018-1/Instagram/wiki/Casos-de-Uso-Publica%C3%A7%C3%A3o#uc05---arquivar-publica%C3%A7%C3%A3o)
- [UC06 - Compartilhar Publicação](https://github.com/Instagram-Requisitos-2018-1/Instagram/wiki/Casos-de-Uso-Publica%C3%A7%C3%A3o#uc06---compartilhar-publica%C3%A7%C3%A3o)

---

## UC01 - Ativar/Desativar notificação de publicação
|||
|--|--|
|**Descrição**|Este caso de uso permite ao usuário ativar ou desativar o recebimento de notificação sobre publicações|
|**Atores**|Usuário|
|**Pré-condições**|O usuário deve estar logado na aplicação|
|**Pós-condições**|Dependendo a opção escolhida o usuário passará a receber ou não notificações sobre postagens|
|**Fluxo principal**|O usuário abre a página do seu perfil<br>Seleciona o ícone de Opções<br>Seleciona a opção “Ajustes de notificações Push”<br>O usuário deve escolher se deseja receber as notificações determinada em cada seção. Aciona caso de uso UC01 - Ativar/Desativar notificação de publicação.|

## UC02 - Copiar link da publicação
|||
|--|--|
|**Descrição**|Este caso de uso permite ao usuário copiar o link da publicação|
|**Atores**|Usuário|
|**Pré-condições**|O usuário deve estar logado na aplicação.|
|**Pós-condições**|O link para a postagem no instagram será copiado para a área de transferência|
|**Fluxo principal**|O usuário clica no ícone de três pontinhos que fica em cima da publicação no lado direito<br>Seleciona a opção “Copiar Link”. Aciona o caso de uso UC02 - Copiar link da publicação<br>O link é copiado para a área de transferência e a mensagem “Link copiado para a área de transferência” é mostrada|

## UC03 - Curtir um comentário
|||
|--|--|
|**Descrição**|Este caso de uso permite ao usuário curta um comentário|
|**Atores**|Usuário|
|**Pré-condições**|O usuário deve estar logado na aplicação|
|**Pós-condições**|O comentário fica curtido pelo usuário|
|**Fluxo principal**|O usuário clica em “Ver todos os comentários” em uma publicação<br>Aperta no coração que fica do lado direito da publicação que deseja curtir. Aciona o caso de uso UC03 - Curtir um comentário<br>O comentário recebe uma curtida.|

## UC04 - Denunciar publicação
|||
|--|--|
|**Descrição**|Este caso de uso permite ao usuário denunciar uma publicação|
|**Atores**|Usuário|
|**Pré-condições**|O usuário deve estar logado na aplicação|
|**Pós-condições**|A publicação será denunciada para a equipe de suporte do Instagram|
|**Fluxo principal**|O usuário clica no ícone de três pontinhos que fica em cima da publicação no lado direito.<br>Escolhe a opção “Denunciar”|

## UC05 - Arquivar publicação
|||
|--|--|
|**Descrição**|Este caso de uso permite ao usuário arquivar uma publicação|
|**Atores**|Usuário|
|**Pré-condições**|O usuário deve estar logado na aplicação e já deve ter postado uma publicação|
|**Pós-condições**|A publicação será arquivada no perfil do usuário|
|**Fluxo principal**|O usuário clica em uma postagem de sua autoria.<br>Clica no ícone de três pontinhos que fica em cima da publicação no lado direito.<br>Seleciona a opção “Arquivar”. Aciona o caso de uso UC05 - Arquivar publicação.<br><br>A postagem é retirada das postagens públicas do perfil e enviada para uma aba onde somente o usuário tem acesso.|


## UC06 - Compartilhar Publicação
|||
|--|--|
|**Descrição**|Este caso de uso permite ao usuário compartilhar uma publicação|
|**Atores**|Usuário|
|**Pré-condições**|O usuário deve estar logado na aplicação|
|**Pós-condições**|A publicação será compartilhado pelo usuário|
|**Fluxo principal**|O usuário clica no ícone de três pontinhos que fica em cima da publicação no lado direito.<br>O usuário escolhe onde deseja compartilhar a postagem clicando em “Compartilhar no Facebook” ou em “Compartilhar com o Messenger”.<br>Após isso o usuário faz as edições desejadas e confirma a publicação. Acionando o caso de uso UC06 - Compartilhar publicação.|


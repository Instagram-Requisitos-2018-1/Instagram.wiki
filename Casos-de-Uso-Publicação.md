# Diagrama
![Diagrama](http://uploaddeimagens.com.br/images/001/379/021/original/CasoDeUso_Postagem.jpg?1524064863)




# Especificações de casos de uso
- [UC01 - Publicar foto/vídeo](https://github.com/Instagram-Requisitos-2018-1/Instagram/wiki/Casos-de-Uso-Publica%C3%A7%C3%A3o#uc01---publicar-fotov%C3%ADdeo)
- [UC02 - Escolher Foto/Vídeo](https://github.com/Instagram-Requisitos-2018-1/Instagram/wiki/Casos-de-Uso-Publica%C3%A7%C3%A3o#uc02---escolher-fotov%C3%ADdeo)
- [UC03 - Tirar Foto/Vídeo](https://github.com/Instagram-Requisitos-2018-1/Instagram/wiki/Casos-de-Uso-Publica%C3%A7%C3%A3o#uc03---tirar-fotov%C3%ADdeo)
- [UC04 - Selecionar Foto/Vídeo da Galeria](https://github.com/Instagram-Requisitos-2018-1/Instagram/wiki/Casos-de-Uso-Publica%C3%A7%C3%A3o#uc04---selecionar-fotov%C3%ADdeo-da-galeria)
- [UC05 - Editar Foto/Vídeo](https://github.com/Instagram-Requisitos-2018-1/Instagram/wiki/Casos-de-Uso-Publica%C3%A7%C3%A3o#uc05---editar-fotov%C3%ADdeo)
- [UC06 - Adicionar legenda](https://github.com/Instagram-Requisitos-2018-1/Instagram/wiki/Casos-de-Uso-Publica%C3%A7%C3%A3o#uc06---adicionar-legenda)
- [UC07 - Marcar usuário/lugares](https://github.com/Instagram-Requisitos-2018-1/Instagram/wiki/Casos-de-Uso-Publica%C3%A7%C3%A3o#uc07---marcar-usu%C3%A1riolugares)
- [UC08 - Compartilhar com outras redes sociais](https://github.com/Instagram-Requisitos-2018-1/Instagram/wiki/Casos-de-Uso-Publica%C3%A7%C3%A3o#uc08---compartilhar-com-outras-redes-sociais)


## UC01 - Publicar foto/vídeo
 |||
|--|--|
|**Descrição**|Este caso de uso descreve o fluxo seguido pelo usuário para postar uma foto ou vídeo.|
|**Atores**|Usuário|
|**Pré-condições**|Usuário deve estar logado na aplicação <br> Usuário deve estar conectado à internet|
|**Pós-condições**|O usuário terá sua foto ou vídeo publicada em seu feed.|
|**Fluxo principal**|**[FP01] Este fluxo se inicia quando o usuário deseja deixar de seguir outro usuário:**<br>1.Usuário clica no ‘+’ na página principal<br>2.Usuário escolhe uma foto ou vídeo de sua galeria<br>3.Usuário edita foto escolhendo filtros e efeitos **[UC05]**<br>Usuário clica em “Postar”**[FE01]**|
|**Fluxo Alternativo**|**[FA01]Usuário tira foto ou grava um vídeo[UC03]**<br>No passo 2 do fluxo principal o usuário tem a opção de tirar uma foto ou gravar um vídeo e retorna ao fluxo principal no passo 3.<br>**[FA02] Usuário adiciona uma legenda[UC06]**<br>No passo 4 do fluxo principal o usuário tem a opção de adicionar uma legenda e retorna ao fluxo principal no passo 4 para finalizar a postagem.<br>**[FA03] Usuário marca pessoas ou lugares[UC07]**<br>No passo 4 do fluxo principal o usuário tem a opção de marcar uma pessoa ou um lugar associado aquela postagem e retorna ao fluxo principal no passo 4 para finalizar a postagem.<br>**[FA04] Usuário compartilha com outras redes sociais (Facebook, Tumblr e Twitter)[UC08]**<br>No passo 4 do fluxo principal o usuário tem a opção de compartilhar a postagem com outras redes sociais (Facebook, Tumblr e Twitter) e retorna ao fluxo principal no passo 4 para finalizar a postagem.|
|**Fluxo de exceção**|**[FE01] Verificação de conexão à internet**<br>No passo 3 do fluxo principal, a aplicação verificará se o usuário está conectado a internet, se não, o sistema não permitirá que um usuário poste uma foto ou vídeo|

## UC02 - Escolher Foto/Vídeo
 |||
|--|--|
|**Descrição**|Este caso de uso permite ao usuário escolher uma foto ou gravar um vídeo para publicar em seu feed.|
|**Atores**|Usuário|
|**Pré-condições**|Usuário deve estar logado na aplicação|
|**Pós-condições**|O usuário terá uma foto/vídeo disponível.|
|**Fluxo principal**|**[FP01] Este fluxo se inicia quando o usuário deseja deixar de seguir outro usuário:**<br>1.Usuário clica no ‘+’ na página principal<br>2.Usuário escolhe uma foto ou vídeo de sua galeria|
|**Fluxo Alternativo**|**[FA01]Usuário tira foto ou grava um vídeo [UC03]**<br>No passo 2 do fluxo principal o usuário tem a opção de tirar uma foto ou gravar um vídeo e retorna ao fluxo principal no passo 2.|

## UC03 - Tirar Foto/Vídeo
 |||
|--|--|
|**Descrição**|Este caso de uso permite ao usuário tirar uma foto ou gravar um vídeo, utilizando a câmera do seu celular, para publicar uma postagem.|
|**Atores**|Usuário|
|**Pré-condições**|Usuário deve estar logado na aplicação|
|**Pós-condições**|O usuário terá uma foto/vídeo disponível.|
|**Fluxo principal**|**[FP01] Este fluxo se inicia quando o usuário deseja deixar de seguir outro usuário:**<br>1.Usuário clica no ‘+’ na página principal<br>2.Usuário clica em foto/vídeo|



## UC04 - Selecionar Foto/Vídeo da Galeria
 |||
|--|--|
|**Descrição**|Este caso de uso permite ao usuário selecionar uma foto/vídeo para publicar foto/vídeo a partir da sua galeria.|
|**Atores**|Usuário|
|**Pré-condições**|Usuário deve estar logado na aplicação e deve ter ao menos uma foto/vídeo na galeria para ser selecionada.|
|**Pós-condições**|O usuário deve ter uma foto/vídeo da sua galeria disponível.|
|**Fluxo principal**|**[FP01] Este fluxo se inicia quando o usuário deseja deixar de seguir outro usuário:**<br>1.Usuário clica no ‘+’ na página principal<br>2.Usuário escolhe a sua foto ou o seu vídeo para publicar|

## UC05 - Editar Foto/Vídeo
 |||
|--|--|
|**Descrição**|Este caso de uso permite ao usuário editar uma foto/vídeo|
|**Atores**|Usuário|
|**Pré-condições**|O usuário deve estar logado na aplicação e deve ter ao menos uma foto/vídeo.|
|**Pós-condições**|O usuário deve ter uma foto/vídeo editada, para compartilhar ou salvar.|
|**Fluxo principal**|**FP01 - Fluxo Principal**<br>Usuário clica no ‘+’ na página principal <br>Usuário clica em foto/vídeo<br>Usuário tira foto ou grava um vídeo<br>Usuário pode aplicar efeitos na foto/vídeo<br>Usuário pode aplicar filtros na foto/vídeo<br>Usuário finaliza edição|
|**Fluxo Alternativo**|**FA01 - Fluxo Alternativo**<br>No passo 2 o usuário pode escolher uma foto da galeria, e retorna ao fluxo no passo 4.|

## UC06 - Adicionar legenda
 |||
|--|--|
|**Descrição**|Este caso de uso permite ao usuário adicionar legenda a uma foto/vídeo|
|**Atores**|Usuário|
|**Pré-condições**|O usuário deve estar logado na aplicação e deve ter ao menos uma foto/vídeo.<br>O usuário deve estar na tela de edição de foto|
|**Pós-condições**|O usuário deve ter uma foto/vídeo publicado com legenda.|
|**Fluxo principal**|**FP01 - Fluxo Principal**<br>Usuário avança para próxima etapa<br>Usuário digita a legenda que deseja<br>Usuário publica a foto|
|**Fluxo de exceção**|**[FE01] Verificação de conexão à internet**<br>No passo 3 do fluxo principal, a aplicação verificará se o usuário está conectado a internet, se não, o sistema não permitirá que um usuário poste uma foto ou vídeo.|

## UC07 - Marcar usuário/lugares
 |||
|--|--|
|**Descrição**|Este caso de uso permite ao usuário referenciar usuários/lugares em uma foto/vídeo|
|**Atores**|Usuário|
|**Pré-condições**|O usuário deve estar logado na aplicação e deve ter ao menos uma foto/vídeo.<br>O usuário deve estar na tela de edição de foto|
|**Pós-condições**|O usuário deve ter uma foto/vídeo publicado com marcação de pessoas e/ou lugar|
|**Fluxo principal**|**FP01 - Fluxo Principal**<br>Usuário avança para próxima etapa<br>Usuário pode selecionar adicionar localização<br>Usuário digita o nome do local<br>Usuário  pode selecionar “Marcar Pessoas”<br>Usuário seleciona o local da foto onde se encontra a pessoa<br>Usuário digita quem é aquela pessoa<br>Usuário compartilhar foto/vídeo|
|**Fluxo alternativos**|**FA01 - Fluxo Alternativo**<br>No passo 2 e 3 o usuário pode escolher não adicionar um local, e retornar ao fluxo principal no passo 4.<br>**FA02 - Fluxo Alternativo**<br>No passo 2 e 3 o usuário pode escolher não marcar uma pessoa, e retornar ao fluxo no passo 7.|
|**Fluxo de exceção**|**[FE01] Verificação de conexão à internet**<br>No passo 3 e 6 do fluxo principal, a aplicação verificará se o usuário está conectado a internet, se não, o sistema não permitirá que um usuário localize o local ou pessoa.<br>**[FE02] Verificação de conexão à internet**<br>No passo 7 do fluxo principal, a aplicação verificará se o usuário está conectado a internet, se não, o sistema não permitirá que um usuário publique a foto ou vídeo|

## UC08 - Compartilhar com outras redes sociais
 |||
|--|--|
|**Descrição**|Este caso de uso permite ao usuário compartilhar  uma foto/vídeo em suas outras redes sociais|
|**Atores**|Usuário|
|**Pré-condições**|O usuário deve estar logado na aplicação e deve ter ao menos uma foto/vídeo.<br>O usuário deve estar na tela de edição de foto|
|**Pós-condições**|O usuário deve ter uma foto/vídeo publicado em suas outras redes sociais|
|**Fluxo principal**|**FP01 - Fluxo Principal**<br>Usuário avança para próxima etapa<br>Usuário clica nas redes sociais que deseja compartilhar a foto/vídeo<br>Usuário compartilha foto/vídeo|
|**Fluxo alternativos**|**FA01 - Fluxo Alternativo**<br>No passo 2 caso o usuário ainda não tenha vinculado sua conta instagram aquela rede social selecionada, uma tela de autorização/vinculação será exibida para o usuário se autorizar, e retornar ao fluxo principal no passo 3.|
|**Fluxo de exceção**|**[FE01] Verificação de conexão à internet**<br>No passo 3 do fluxo principal, a aplicação verificará se o usuário está conectado a internet, se não, o sistema não permitirá que um usuário poste uma foto ou vídeo.|
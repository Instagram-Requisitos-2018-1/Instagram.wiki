![Diagrama](http://uploaddeimagens.com.br/images/001/378/817/original/CasoDeUso_Postagem.png?1524055848)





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
## UC03 - Tirar Foto/Vídeo
 |||
|--|--|
|**Descrição**|Este caso de uso permite ao usuário selecionar uma foto/vídeo para publicar foto/vídeo a partir da sua galeria.|
|**Atores**|Usuário|
|**Pré-condições**|Usuário deve estar logado na aplicação e deve ter ao menos uma foto/vídeo na galeria para ser selecionada.|
|**Pós-condições**|O usuário deve ter uma foto/vídeo da sua galeria disponível.|
|**Fluxo principal**|**[FP01] Este fluxo se inicia quando o usuário deseja deixar de seguir outro usuário:**<br>1.Usuário clica no ‘+’ na página principal<br>2.Usuário escolhe a sua foto ou o seu vídeo para publicar|



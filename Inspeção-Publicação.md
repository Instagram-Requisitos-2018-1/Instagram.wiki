## [UC01 - Publicar Foto/Vídeo](https://github.com/Instagram-Requisitos-2018-1/Instagram/wiki/Casos-de-Uso-Publica%C3%A7%C3%A3o#uc01---publicar-fotov%C3%ADdeo)

### UC01 - Publicar foto/vídeo
 |||
|--|--|
|**Descrição**|Este caso de uso descreve o fluxo seguido pelo usuário para postar uma foto ou vídeo.|
|**Atores**|Usuário|
|**Pré-condições**|Usuário deve estar logado na aplicação <br> Usuário deve estar conectado à internet|
|**Pós-condições**|O usuário terá sua foto ou vídeo publicada em seu feed.|
|**Fluxo principal**|**[FP01] Este fluxo se inicia quando o usuário deseja deixar de seguir outro usuário:**<br>1.Usuário clica no ‘+’ na página principal<br>2.Usuário escolhe uma foto ou vídeo de sua galeria<br>3.Usuário edita foto escolhendo filtros e efeitos **[UC05]**<br>Usuário clica em “Postar”**[FE01]**|
|**Fluxo Alternativo**|**[FA01]Usuário tira foto ou grava um vídeo[UC03]**<br>No passo 2 do fluxo principal o usuário tem a opção de tirar uma foto ou gravar um vídeo e retorna ao fluxo principal no passo 3.<br>**[FA02] Usuário adiciona uma legenda[UC06]**<br>No passo 4 do fluxo principal o usuário tem a opção de adicionar uma legenda e retorna ao fluxo principal no passo 4 para finalizar a postagem.<br>**[FA03] Usuário marca pessoas ou lugares[UC07]**<br>No passo 4 do fluxo principal o usuário tem a opção de marcar uma pessoa ou um lugar associado aquela postagem e retorna ao fluxo principal no passo 4 para finalizar a postagem.<br>**[FA04] Usuário compartilha com outras redes sociais (Facebook, Tumblr e Twitter)[UC08]**<br>No passo 4 do fluxo principal o usuário tem a opção de compartilhar a postagem com outras redes sociais (Facebook,Tumblr e Twitter) e retorna ao fluxo principal no passo 4 para finalizar a postagem.|
|**Fluxo de exceção**|**[FE01] Verificação de conexão à internet**<br>No passo 3 do fluxo principal, a aplicação verificará se o usuário está conectado a internet, se não, o sistema não permitirá que um usuário poste uma foto ou vídeo|

### Registro da Inspeção
[![](https://uploaddeimagens.com.br/images/001/431/555/original/uc01registroPostagem.png?1527083282)](https://uploaddeimagens.com.br/images/001/431/555/original/uc01registroPostagem.png?1527083282)

### Medição da Inspeção
[![](https://uploaddeimagens.com.br/images/001/431/560/original/uc01Medicao.png?1527083349)](https://uploaddeimagens.com.br/images/001/431/560/original/uc01Medicao.png?1527083349)
----------------------------------------------------------------------------------------------------------------
## [UC05 - Editar Foto/Vídeo](https://github.com/Instagram-Requisitos-2018-1/Instagram/wiki/Casos-de-Uso-Publica%C3%A7%C3%A3o#uc05---editar-fotov%C3%ADdeo)

### Registro da Inspeção
[![](https://uploaddeimagens.com.br/images/001/431/563/original/uc05registroPostagem.png?1527083388)](https://uploaddeimagens.com.br/images/001/431/563/original/uc05registroPostagem.png?1527083388)

### Medição da Inspeção
[![](https://uploaddeimagens.com.br/images/001/431/564/original/uc05Medi%C3%A7aoPostagem.png?1527083434)](https://uploaddeimagens.com.br/images/001/431/564/original/uc05Medi%C3%A7aoPostagem.png?1527083434)
----------------------------------------------------------------------------------------------------------------
## [UC07 - Marcar Usuários/Lugares](https://github.com/Instagram-Requisitos-2018-1/Instagram/wiki/Casos-de-Uso-Publica%C3%A7%C3%A3o#uc07---marcar-usu%C3%A1riolugares)

### Registro da Inspeção
[![](https://uploaddeimagens.com.br/images/001/431/566/original/uc07RegistroPostagem.png?1527083478)](https://uploaddeimagens.com.br/images/001/431/566/original/uc07RegistroPostagem.png?1527083478)

### Medição da Inspeção
[![](https://uploaddeimagens.com.br/images/001/431/569/original/uc07Medi%C3%A7%C3%A3oPostagem.png?1527083521)](https://uploaddeimagens.com.br/images/001/431/569/original/uc07Medi%C3%A7%C3%A3oPostagem.png?1527083521)
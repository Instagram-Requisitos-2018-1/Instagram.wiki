# Casos de Uso - Geral

## Diagrama

![imagem](https://uploaddeimagens.com.br/images/001/378/627/original/Caso_de_Uso_Geral.png?1524028241)

## Especificação de casos de uso
#### Sumário
- [UC01 - Realizar cadastro](#uc01---realizar-cadastro)
- [UC02 - Realizar login](#uc02---realizar-login)
- [UC03 - Editar perfil](#uc03---editar-perfil)
- [UC04 - Seguir usuário](#uc04---seguir-usuário)
- [UC05 - Deixar de seguir usuário](#uc05---deixar-de-seguir-usuário)
- [UC06 - Postar fotos ou vídeos](#uc06---postar-fotos-ou-vídeos)
- [UC07 - Salvar publicação](#uc07---salvar-publicação)
- [UC08 - Compartilhar publicação](#uc08---compartilhar-publicação)
- [UC09 - Comentar publicação](#uc09---comentar-publicação)
- [UC10 - Curtir publicação](#uc10---curtir-publicação)
- [UC11 - Mandar Direct](#uc11---mandar-direct)
- [UC12 - Postar stories](#uc12---postar-stories)
- [UC13 - Realizar transmissão ao vivo](#uc13---realizar-transmissao-ao-vivo)
- [UC14 - Pesquisar usuário/hashtag/lugar](#uc14---pesquisar-usuario/hashtag/lugar)
- [UC15 - Visualizar atividades](#uc15---visualizar-atividades)
-----------------------------------------------------------------------------------------
#### Sumário - Atualização de acordo com Registro de inspeção
- [UC01 - Realizar cadastro - Atualização](#uc01---realizar-cadastro---atualização)
- [UC02 - Realizar login - Atualização](#uc02---realizar-login---atualização)
- [UC03 - Editar perfil - Atualização](#uc03---editar-perfil---atualização)

## UC01 - Realizar cadastro
|||
|--|--|
|**Descrição**|Esta funcionalidade é responsável por realizar cadastro.|
|**Atores**|Usuário|
|**Pré-condições**|Usuário deve estar conectado à internet|
|**Pós-condições**| Aplicação permitirá que o usuário possua um cadastro na aplicação<br>A aplicação dará como resposta de sucesso no cadastro ao usuário o acesso às funcionalidades|
|**Fluxo principal**| **[FP01]** Este fluxo se inicia quando o usuário deseja realizar cadastro na aplicação:<br>Usuário insere seu e-mail ou telefone<br> Usuário insere seu nome completo<br>Usuário insere seu nome de usuário (username)<br>Usuário insere sua senha<br>Usuário clica “Cadastre-se”"**[FE01]**|
|**Fluxo Alternativo**|**[FA01] Usuário associa-se com sua conta do Facebook[FE01]**<br>No passo 1 do fluxo principal o usuário tem a opção de associar sua conta com a conta do seu Facebook e retorna ao fluxo principal no passo 3.|
|**Fluxo de exceção**|**[FE01] Verificação de conexão à internet**<br>No passo 5 do fluxo principal e no 1 do fluxo alternativo, a aplicação verifica se o usuário está conectado a internet, se não, o sistema não permitirá o cadastro na aplicação|

## UC02 - Realizar login
|||
|--|--|
|**Descrição**|Esta funcionalidade é responsável por realizar login na aplicação.|
|**Atores**|Usuário|
|**Pré-condições**|Usuário deve estar conectado à internet|
|**Pós-condições**|Usuário estará logado na aplicação<br>Usuário terá acesso às funcionalidades da aplicação|
|**Fluxo principal**| **[FP01]** Este fluxo se inicia quando o usuário deseja realizar login na aplicação:<br>1. Usuário deve inserir o seu e-mail<br>2. Usuário deve inserir sua senha<br>3. Usuário deve clicar “Entrar” **[FE01]**|
|**Fluxo Alternativo**|**[FA01] Usuário pode entrar com sua conta do Facebook [FE01]**<br>No passo 1 do fluxo principal o usuário tem a opção de entrar com a conta do seu Facebook.|
|**Fluxo de exceção**|**[FE01] Verificação de conexão à internet**<br>No passo 5 do fluxo principal e no 1 do fluxo alternativo, a aplicação verificará se o usuário está conectado a internet, se não, o sistema não permitirá o login|	  	

## UC03 - Editar perfil
|||
|--|--|
|**Descrição**|Esta funcionalidade é responsável por editar o perfil do usuário na aplicação.|
|**Atores**|Usuário|
|**Pré-condições**|Usuário deve estar logado na aplicação <br> Usuário deve estar conectado à internet<br>Usuário deve estar em seu perfil|
|**Pós-condições**|Usuário terá seus dados atualizados|
|**Fluxo principal**| **[FP01]Este fluxo se inicia quando o usuário deseja editar seu perfil:**<br>1. Usuário clica em “Editar Perfil”<br>2. Usuário é redirecionado para página de informações do seu perfil<br>3. Usuário pode alterar foto do seu perfil<br>4. Usuário pode alterar seu nome<br>5. Usuário pode alterar nome de usuário<br>6. Usuário pode adicionar/alterar site e biografia<br>7. Usuário pode alterar endereço de e-mail<br>8. Usuário pode adicionar/alterar número de telefone<br>9. Usuário pode alterar gênero e escolher entre “Feminino”, “Masculino” e “Não especificado”<br>10. Usuário deve clicar “Enviar”**[FE01]**|
|**Fluxo de exceção**|**[FE01] Verificação de conexão à internet**<br>No passo 10 do fluxo principal, a aplicação verificará se o usuário está conectado a internet, se não, o sistema não permitirá a edição do perfil do usuário|

## UC04 - Seguir usuário
|||
|--|--|
|**Descrição**|Esta funcionalidade é responsável por seguir outro usuário na aplicação.|
|**Atores**|Usuário|
|**Pré-condições**|Usuário deve estar logado na aplicação <br> Usuário deve estar conectado à internet|
|**Pós-condições**|Usuário estará seguindo o usuário que deseja, caso este seja um perfil público, e caso seja um perfil privado, uma solicitação será enviada|
|**Fluxo principal**| **[FP01]Este fluxo se inicia quando o usuário deseja seguir outro usuário:**<br>1. Usuário deve entrar no perfil do usuário que deseja seguir<br>2. Usuário clica em “Seguir”**[FE01]**|
|**Fluxo Alternativo**|**[FA01] Usuário pode seguir a partir das sugestões**<br>No passo 1 do fluxo principal o usuário tem a opção de seguir usuário a partir das sugestões dadas ao usuário quando segue um outro usuário e retorna ao fluxo principal no passo 2.<br>**[FA02] Usuário que começa a te seguir ou um contato que entrou no Instagram**<br>No passo 1 do fluxo principal o usuário tem a opção de seguir usuário a partir das sugestões dadas ao usuário quando um contato entra no Instagram e retorna ao fluxo principal no passo 2.|
|**Fluxo de exceção**|**[FE01] Verificação de conexão à internet**<br>No passo 2 do fluxo principal, a aplicação verificará se o usuário está conectado a internet, se não, o sistema não permitirá que um usuário siga outro usuário|

## UC05 - Deixar de seguir usuário
 |||
|--|--|
|**Descrição**|Este caso de uso descreve o fluxo seguido pelo usuário para deixar de seguir um outro usuário.|
|**Atores**|Usuário|
|**Pré-condições**|Usuário deve estar logado na aplicação <br> Usuário deve estar conectado à internet<br>Usuário deve estar em seu perfil<br>Usuário deve seguir o usuário que deseja deixar de seguir<br>Usuário deve estar no perfil do usuário que quer deixar de seguir|
|**Pós-condições**|O usuário não seguirá mais aquele usuário.|
|**Fluxo principal**|**[FP01] Este fluxo se inicia quando o usuário deseja deixar de seguir outro usuário:**<br>1. Usuário clica no ícone que se encontra ao lado de mensagem<br>2. Usuário clica em “Deixar de seguir”**[FE01]**|
|**Fluxo de exceção**|**[FE01] Verificação de conexão à internet**<br>No passo 5 do fluxo principal e no 1 do fluxo alternativo, a aplicação verificará se o usuário está conectado a internet, se não, o sistema não permitirá que um usuário deixe de seguir outro usuário|


## UC06 - Postar fotos ou vídeos 
 |||
|--|--|
|**Descrição**|Este caso de uso descreve o fluxo seguido pelo usuário para postar uma foto ou vídeo.|
|**Atores**|Usuário|
|**Pré-condições**|Usuário deve estar logado na aplicação <br> Usuário deve estar conectado à internet|
|**Pós-condições**|O usuário terá sua foto ou vídeo publicada em seu feed.|
|**Fluxo principal**|**[FP01] Este fluxo se inicia quando o usuário deseja deixar de seguir outro usuário:**<br>1. Usuário clica no ‘+’ na página principal<br>2. Usuário escolhe uma foto ou vídeo de sua galeria<br>3. Usuário edita foto escolhendo filtros e efeitos<br>Usuário clica em “Postar”**[FE01]**|
|**Fluxo Alternativo**|**[FA01]Usuário tira foto ou grava um vídeo**<br>No passo 2 do fluxo principal o usuário tem a opção de tirar uma foto ou gravar um vídeo e retorna ao fluxo principal no passo 3.<br>**[FA02] Usuário adiciona uma legenda**<br>No passo 4 do fluxo principal o usuário tem a opção de adicionar uma legenda e retorna ao fluxo principal no passo 4 para finalizar a postagem.<br>**[FA03] Usuário marca pessoas ou lugares**<br>No passo 4 do fluxo principal o usuário tem a opção de marcar uma pessoa ou um lugar associado aquela postagem e retorna ao fluxo principal no passo 4 para finalizar a postagem.<br>**[FA04] Usuário compartilha com outras redes sociais (Facebook, Tumblr e Twitter)**<br>No passo 4 do fluxo principal o usuário tem a opção de compartilhar a postagem com outras redes sociais (Facebook, Tumblr e Twitter) e retorna ao fluxo principal no passo 4 para finalizar a postagem.|
|**Fluxo de exceção**|**[FE01] Verificação de conexão à internet**<br>No passo 3 do fluxo principal, a aplicação verificará se o usuário está conectado a internet, se não, o sistema não permitirá que um usuário poste uma foto ou vídeo|

## UC07 - Salvar publicação
 |||
|--|--|
|**Descrição**|Este caso de uso descreve o fluxo seguido pelo usuário para salvar uma publicação.|
|**Atores**|Usuário|
|**Pré-condições**|Usuário deve estar logado na aplicação <br> Usuário deve estar conectado à internet<br>Deve haver uma postagem para salvar e receber o idPostagem|
|**Pós-condições**|O usuário terá salvo uma postagem.|
|**Fluxo principal**|**[FP01]Este fluxo se inicia quando o usuário deseja salvar uma publicação:**<br>1. Usuário deve clicar no ícone de salvar abaixo da postagem do lado direito **[FE01]**|
|**Fluxo de exceção**|**[FE01] Verificação de conexão à internet**<br>No passo 1 do fluxo principal, a aplicação verificará se o usuário está conectado a internet, se não, o sistema não permitirá que um usuário consiga salvar uma publicação|



## UC08 - Compartilhar publicação
 |||
|--|--|
|**Descrição**|Este caso de uso descreve o fluxo seguido pelo usuário para compartilhar uma publicação.|
|**Atores**|Usuário|
|**Pré-condições**|Usuário deve estar logado na aplicação <br> Usuário deve estar conectado à internet<br>Deve haver uma postagem para compartilhar e receber o idPostagem|
|**Pós-condições**|O usuário terá compartilhado uma postagem.|
|**Fluxo principal**|**[FP01] Este fluxo se inicia quando o usuário deseja compartilhar uma publicação:**<br>1. Usuário deve clicar no ícone ‘papel’ abaixo da postagem **[FE01]**|
|**Fluxo de exceção**|**[FE01] Verificação de conexão à internet**<br>No passo 1 do fluxo principal, a aplicação verificará se o usuário está conectado a internet, se não, o sistema não permitirá que um usuário possa compartilhar uma publicação| 

## UC09 - Comentar publicação 
 |||
|--|--|
|**Descrição**|Este caso de uso descreve o fluxo seguido pelo usuário para comentar uma publicação.|
|**Atores**|Usuário|
|**Pré-condições**|Usuário deve estar logado na aplicação <br> Usuário deve estar conectado à internet<br>Deve haver uma postagem para comentar e receber o idPostagem|
|**Pós-condições**|O usuário terá comentado uma postagem.|
|**Fluxo principal**|**[FP01] Este fluxo se inicia quando o usuário deseja comentar uma publicação:**<br>1. Usuário deve clicar no ícone de conversa abaixo da postagem **[FE01]**|
|**Fluxo de exceção**|**[FE01] Verificação de conexão à internet**<br>No passo 1 do fluxo principal, a aplicação verificará se o usuário está conectado a internet, se não, o sistema não permitirá que um usuário possa comentar uma publicação| 

## UC10 - Curtir publicação 
 |||
|--|--|
|**Descrição**|Este caso de uso descreve o fluxo seguido pelo usuário para curtir uma publicação.|
|**Atores**|Usuário|
|**Pré-condições**|Usuário deve estar logado na aplicação <br> Usuário deve estar conectado à internet<br>Deve haver uma postagem para curtir e receber o idPostagem|
|**Pós-condições**|O usuário terá curtido uma postagem.|
|**Fluxo principal**|**[FP01] Este fluxo se inicia quando o usuário deseja curtir uma publicação:**<br>1. Usuário deve clicar no ícone de coração abaixo da postagem **[FE01]**|
|**Fluxo de exceção**|**[FE01] Verificação de conexão à internet**<br>No passo 1 do fluxo principal, a aplicação verificará se o usuário está conectado a internet, se não, o sistema não permitirá que um usuário possa curtir uma publicação| 


## UC11 - Mandar Direct
 |||
|--|--|
|**Descrição**|Este caso de uso descreve o fluxo seguido pelo usuário para mandar uma mensagem a outro usuário pela aplicação.|
|**Atores**|Usuário|
|**Pré-condições**|Usuário deve estar logado na aplicação <br> Usuário deve estar conectado à internet|
|**Pós-condições**|O usuário terá mandado um direct.|
|**Fluxo principal**|**[FP01]Este fluxo se inicia quando o usuário deseja mandar um direct:**<br>1. O Usuário deve clicar no ícone do direct<br>2.O Usuário deve pesquisar pelo usuário que deseja enviar mensagem<br>3.O Usuário digita e envia a mensagem a outro usuário **[FE01]**|
|**Fluxo Alternativo**|**[FA01] Usuário clica em um outro usuário que deseja enviar mensagem**<br>No passo 2 do fluxo principal o usuário tem a opção de clicar em um outro usuário para enviar uma mensagem e retorna ao fluxo principal no passo 3.<br>**[FA02] Usuário deve deslizar para a esquerda quando se encontra no feed**<br>No passo 1 do fluxo principal o usuário tem a opção de deslizar para a esquerda para enviar uma mensagem e retorna ao fluxo principal no passo 2.|
|**Fluxo de exceção**|**[FE01] Verificação de conexão à internet**<br>No passo 3 do fluxo principal, a aplicação verificará se o usuário está conectado a internet, se não, o sistema não permitirá que um usuário possa enviar uma mensagem a outro usuário.|
		
## UC12 - Postar stories
 |||
|--|--|
|**Descrição**|Este caso de uso descreve o fluxo seguido pelo usuário para postar um stories.|
|**Atores**|Usuário|
|**Pré-condições**|Usuário deve estar logado na aplicação <br> Usuário deve estar conectado à internet|
|**Pós-condições**|O usuário terá um stories publicado na parte superior do feed.|
|**Fluxo principal**|**[FP01]Este fluxo se inicia quando o usuário deseja pesquisar por um usuário/hashtag/lugar:**<br>1.O usuário captura uma foto/vídeo<br>2.O usuário clica em “Sua história”  no canto inferior esquerdo da página<br>3.Stories é publicado **[FE01]**|
|**Fluxo de exceção**|**[FE01] Verificação de conexão à internet**<br>No passo 3 do fluxo principal, a aplicação verificará se o usuário está conectado a internet, se não, o sistema não terá um stories publicado.|


## UC13 - Realizar transmissão ao vivo
 |||
|--|--|
|**Descrição**|Este caso de uso descreve o fluxo seguido pelo usuário para realizar uma transmissão ao vivo.|
|**Atores**|Usuário|
|**Pré-condições**|Usuário deve estar logado na aplicação <br> Usuário deve estar conectado à internet|
|**Pós-condições**|Transmissão é iniciada<br>Seguidores são notificados<br>Transmissão aparece na parte superior do feed|
|**Fluxo principal**|**[FP01] Este fluxo se inicia quando o usuário deseja iniciar uma transmissão ao vivo:**<br>1.O Usuário deve clicar no ícone da câmera no canto superior esquerdo<br>2.Usuário deve escolher a opção “Live”<br>3.Usuário deve clicar em “Iniciar vídeo ao vivo” **[FE01]**|
|**Fluxo Alternativo**|**[FA01] Usuário deve deslizar para a direita quando se encontra no feed**<br>No passo 1 do fluxo principal o usuário tem a opção de deslizar para a direita e retorna ao fluxo principal no passo 2.|
|**Fluxo de exceção**|**[FE01] Verificação de conexão à internet**<br>No passo 3 do fluxo principal, a aplicação verificará se o usuário está conectado a internet, se não, o sistema não realizará uma transmissão ao vivo.|		


## UC14 - Pesquisar usuário/hashtag/lugar
 |||
|--|--|
|**Descrição**|Este caso de uso descreve o fluxo seguido pelo usuário para pesquisar um usuário/hashtag/lugar.|
|**Atores**|Usuário|
|**Pré-condições**|Usuário deve estar logado na aplicação <br> Usuário deve estar conectado à internet|
|**Pós-condições**|O usuário irá visualizar os resultados da pesquisa.|
|**Fluxo principal**|**[FP01] Este fluxo se inicia quando o usuário deseja pesquisar por um usuário/hashtag/lugar:**<br>1.Usuário deve clicar no ícone de pesquisar na barra inferior do aplicativo<br>2.Usuário deve digitar na caixa de pesquisa o que ele deseja buscar **[FE01]**<br>3.Usuário pode navegar entre os resultados|
|**Fluxo de exceção**|**[FE01] Verificação de conexão à internet**<br>No passo 2 do fluxo principal, a aplicação verificará se o usuário está conectado a internet, se não, o sistema não carregará os resultados|		


## UC15 - Visualizar atividades
 |||
|--|--|
|**Descrição**|Este caso de uso descreve o fluxo seguido pelo usuário para visualizar a suas notificações ou atividades dos usuários que ela segue.|
|**Atores**|Usuário|
|**Pré-condições**|Usuário deve estar logado na aplicação <br> Usuário deve estar conectado à internet|
|**Pós-condições**|O usuário irá visualizar as atividades|
|**Fluxo principal**|**[FP01]Este fluxo se inicia quando o usuário deseja visualizar suas atividades ou a dos usuários que ele segue:**<br>1. Usuário deve clicar no ícone de coração na barra inferior do aplicativo.<br>2. Usuário pode navegar entre a suas atividades recentes, e a dos usuários que ele segue **[FE01]**|
|**Fluxo de exceção**|**[FE01] Verificação de conexão à internet**<br>No passo 2 do fluxo principal, a aplicação verificará se o usuário está conectado a internet, se não, o sistema não carregará as atividades|

----------------------------------------------------------------------------------------------------------------

## Evolução baseado no Registro de Inspeção

## UC01 - Realizar cadastro - Atualização
|||
|--|--|
|**Descrição**|Esta funcionalidade é responsável por permitir que o usuário realize cadastro na aplicação.|
|**Tipo de Requisito**|Não funcional
|**Atores**|Usuário|
|**Pré-condições**|Usuário conecta-se à internet|
|**Pós-condições**| Aplicação permiti que o usuário possua um cadastro na aplicação<br>A aplicação apresenta como resposta de sucesso no cadastro ao usuário o acesso às funcionalidades|
|**Fluxo principal**| **[FP01]** Este fluxo se inicia quando o usuário deseja realizar cadastro na aplicação:<br>1-Usuário insere seu e-mail ou telefone<br>2-Usuário recebe mensagem "e-mail já cadastrado" caso o e-mail já tenha sido cadastrado na aplicação<br>3-Usuário insere seu nome completo<br>4-Usuário insere seu nome de usuário (username)<br>5-Usuário recebe mensagem "Nome já existente" caso nome de usuário já exista na aplicação<br>6-Usuário insere sua senha<br>7-Usuário clica “Cadastre-se”"**[FE01]**<br>8-Usuário é cadastrado na aplicação.|
|**Fluxo Alternativo**|**[FA01] Usuário associa-se com sua conta do Facebook por meio do botão 'Conectar-se com o Facebook'[FE01]**|**<br>No passo 1 do fluxo principal o usuário tem a opção de associar sua conta com a conta do seu Facebook e retorna ao fluxo principal no passo 3.|
|**Fluxo de exceção**|**[FE01] Verificação de conexão à internet**<br>No passo 5 do fluxo principal e no 1 do fluxo alternativo, a aplicação verifica se o usuário está conectado a internet, se não, o sistema não permiti o cadastro na aplicação|

## UC02 - Realizar login - Atualização
|||
|--|--|
|**Descrição**|Esta funcionalidade é responsável por permitir que o usuário possa fazer login à aplicação|
|Tipo de Requisito|Não Funcional|
|**Atores**|Usuário|
|**Pré-condições**|Usuário estar conectado à internet|
|**Pós-condições**|Usuário estar logado na aplicação<br>Usuário tem acesso às funcionalidades da aplicação|
|**Fluxo principal**| **[FP01]** Este fluxo se inicia quando o usuário deseja realizar login na aplicação:<br>1. Usuário insere o seu e-mail<br>2. Usuário insere sua senha<br>3. Usuário clica “Entrar” **[FE01]**<br>Usuário é direcionado para o feed inicial do aplicação.|
|**Fluxo Alternativo**|**[FA01] Usuário entra com sua conta do Facebook [FE01]**<br>No passo 1 do fluxo principal o usuário tem a opção de entrar com a conta do seu Facebook.<br>Usuário clica no botão "Conectar-se pelo Facebook".|
|**Fluxo de exceção**|**[FE01] Verificação de conexão à internet**<br>No passo 5 do fluxo principal e no 1 do fluxo alternativo, a aplicação verificará se o usuário está conectado a internet, se não, o sistema não permitirá o login|

## UC03 - Editar perfil - Atualização
|||
|--|--|
|**Descrição**|Esta funcionalidade é responsável por permitir que o usuário possa editar seu perfil na aplicação.|
|**Tipo de Requisito**|Não Funcional|
|**Atores**|Usuário|
|**Pré-condições**|Usuário estar logado na aplicação <br> Usuário estar conectado à internet<br>Usuário estar em seu perfil|
|**Pós-condições**|Usuário tem seus dados de perfil atualizados na aplicação.|
|**Fluxo principal**| **[FP01]Este fluxo se inicia quando o usuário deseja editar seu perfil:**<br>1. Usuário clica em “Editar Perfil”<br>2. Usuário é redirecionado para página de informações do seu perfil<br>3. Usuário pode alterar foto do seu perfil<br>4. Usuário pode alterar seu nome<br>5. Usuário pode alterar nome de usuário<br>6. Usuário pode adicionar/alterar site e biografia<br>7. Usuário pode alterar endereço de e-mail<br>8. Usuário pode adicionar/alterar número de telefone<br>9. Usuário pode alterar gênero e escolher entre “Feminino”, “Masculino” e “Não especificado”<br>10. Usuário deve clicar “Enviar”**[FE01]**<br>Usuário consegue editar seus dados de perfil.|
|**Fluxo de exceção**|**[FE01] Verificação de conexão à internet**<br>No passo 10 do fluxo principal, a aplicação verifica se o usuário está conectado a internet, se não, o sistema não permiti a edição do perfil do usuário|

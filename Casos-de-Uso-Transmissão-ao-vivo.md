# **Transmissão ao vivo**
## Diagrama

![]()

|||
|--|--|
|**Descrição**| |
|**Atores**|Usuário|
|**Pré-condições**||
|**Pós-condições**||
|**Fluxo principal**||
|**Fluxo Alternativo**||
|**Fluxo de exceção**||


## Especificação de caso de uso

### **UC01 - Realizar transmissão ao vivo**
|||
|--|--|
|**Descrição**| Esta funcionalidade é responsável por iniciar uma transmissão ao vivo na aplicação.|
|**Atores**|Usuário|
|**Pré-condições**|Usuário deve estar logado na aplicação <br> Usuário deve estar conectado à internet|
|**Pós-condições**|Transmissão é iniciada<br>Seguidores são notificados<br> Transmissão aparece na parte superior do feed|
|**Fluxo principal**|  Este fluxo se inicia quando o usuário deseja iniciar uma transmissão ao vivo:<br>O Usuário deve clicar no ícone da câmera no canto superior esquerdo<br>Usuário deve clicar em Live<br>Usuário deve clicar em "Iniciar vídeo ao vivo"**[FE01]**|
|**Fluxo Alternativo**|Este fluxo se inicia quando o usuário deseja iniciar uma transmissão ao vivo:<br>Usuário deve deslizar para a direita quando se encontra no feed;<br>Usuário deve clicar em Live<br>Usuário deve clicar em &quot;Iniciar vídeo ao vivo&quot;**[FE01]**|
|**Fluxo de exceção**|**[FE01] Verificação de conexão à internet**<br>No passo 3 de ambos os fluxos, a aplicação verificará se o usuário está conectado a internet, se não, o sistema não permitirá o início da transmissão ao vivo|

## **UC02 - Visualizar transmissão ao vivo**
|||
|--|--|
|**Descrição**| Esta funcionalidade é realizada quando o usuário deseja visualizar uma transmissão ao vivo de outro usuário.|
|**Atores**|Usuário|
|**Pré-condições**|Usuário deve estar logado na aplicação<br> Usuário deve estar conectado à internet|
|**Pós-condições**|O usuário conseguirá assistir a transmissão ao vivo de outro usuário|
|**Fluxo principal**|  Este fluxo se inicia quando o usuário deseja visualizar uma transmissão ao vivo:<br> Usuário visualiza na parte superior do feed que algum usuário está realizando uma transmissão ao vivo<br> Usuário clica na foto do perfil do usuário que está realizando a transmissão**[FE01]**<br> Usuário começa a assistir a transmissão ao vivo|
|**Fluxo Alternativo**|Usuário recebe notificação de início de transmissão ao vivo de um usuário que ele segue<br> Usuário clica na notificação**[FE01]**<br> Usuário é direcionado para transmissão ao vivo|
|**Fluxo de exceção**|**[FE01] Verificação de conexão à internet** <br>No passo 2 de ambos os fluxos, a aplicação verificará se o usuário está conectado a internet, se não, o sistema não permitirá a visualização da transmissão ao vivo|



## **UC03 - Reagir (dar like)**
|||
|--|--|
|**Descrição**| Esta funcionalidade é realizada quando o usuário está assistindo uma transmissão ao vivo e deseja interagir, ou seja, curtir (dar like) a live.|
|**Atores**|Usuário|
|**Pré-condições**|Usuário deve estar logado na aplicação<br> Usuário deve estar conectado à internet<br> Usuário deve estar assistindo uma transmissão ao vivo|
|**Pós-condições**|O usuário conseguirá reagir (dar like) na transmissão ao vivo que ele está assistindo|
|**Fluxo principal**|Este fluxo se inicia quando o usuário deseja curtir uma transmissão ao vivo:<br> Usuário deve clicar no ícone de coração na parte inferior da tela|


## **UC04 - Comentar transmissão ao vivo**
|||
|--|--|
|**Descrição**| Esta funcionalidade é realizada quando o usuário está assistindo uma transmissão ao vivo e deseja interagir com outros usuários por meio de comentários.|
|**Atores**|Usuário|
|**Pré-condições**|Usuário deve estar logado na aplicação<br> Usuário deve estar conectado à internet<br> Usuário deve estar assistindo uma transmissão ao vivo|
|**Pós-condições**|<br> O usuário conseguirá interagir com outros usuários por meio de comentário na transmissão ao vivo que ele está assistindo|
|**Fluxo principal**|Este fluxo se inicia quando o usuário deseja comentar em uma transmissão ao vivo:<br> Usuário deve clicar na barra de &quot;Comentar&quot; localizada no canto inferior da tela<br> Usuário deve digitar mensagem<br> Para enviar, o usuário deve clicar em &quot;Enviar&quot;  |
|**Fluxo Alternativo**|Usuário recebe notificação de início de transmissão ao vivo de um usuário que ele segue<br> Usuário clica na notificação**[FE01]**<br> Usuário é direcionado para transmissão ao vivo|
|**Fluxo de exceção**|**[FE01] Verificação de conexão à internet** <br>No passo 2 de ambos os fluxos, a aplicação verificará se o usuário está conectado a internet, se não, o sistema não permitirá a visualização da transmissão ao vivo|

## **UC05 -  Solicitar participação na transmissão ao vivo**
|||
|--|--|
|**Descrição**| Esta funcionalidade é realizada quando o usuário está assistindo uma transmissão ao vivo e deseja participar da mesma com o usuário que está realizando a transmissão.|
|**Atores**|Usuário|
|**Pré-condições**|Usuário deve estar logado na aplicação<br> Usuário deve estar conectado à internet<br> Usuário deve estar assistindo uma transmissão ao vivo|
|**Pós-condições**|Usuário participará da live de outro usuário|
|**Fluxo principal**|Este fluxo se inicia quando o usuário deseja participar de uma transmissão ao vivo que ele está assistindo:<br> Usuário deve clicar em &quot;Solicitar&quot;<br> Usuário deve clicar em &quot;Enviar Solicitação&quot;<br> Usuário receberá notificação informando que participará da transmissão ao vivo se o pedido for aceito **[FE01]**|
|**Fluxo de exceção**|**[FE01] Solicitação recusada** <br>No passo 3 do fluxo principal, se o pedido não for aceito, o usuário será informado do declínio da solicitação.|


## **UC06 -  Desativar notificação de início de transmissão ao vivo**
|||
|--|--|
|**Descrição**|Esta funcionalidade é realizada quando o usuário que está iniciando a transmissão ao vivo não deseja notificar seus seguidores.|
|**Atores**|Usuário|
|**Pré-condições**|Usuário deve estar logado na aplicação<br> Usuário deve estar conectado à internet<br> Usuário deve iniciar uma transmissão ao vivo|
|**Pós-condições**|Seguidores não serão notificados do início da transmissão|
|**Fluxo principal**|Este fluxo se inicia quando o usuário que está iniciando uma transmissão ao vivo não deseja notificar seus seguidores:<br> Usuário deve clicar em &quot;Ao vivo&quot; na parte inferior da tela<br> Usuário deve clicar no símbolo de sino na parte inferior da tela|

## **UC07 -  Compartilhar transmissão ao vivo nos stories**
|||
|--|--|
|**Descrição**| Esta funcionalidade é realizada quando o usuário que realizou uma transmissão ao vivo deseja compartilhar essa transmissão nos stories.|
|**Atores**|Usuário|
|**Pré-condições**|Usuário deve estar logado na aplicação<br> Usuário deve estar conectado à internet<br> Usuário deve ter realizado uma transmissão ao vivo|
|**Pós-condições**|A transmissão ao vivo será compartilhada nos stories|
|**Fluxo principal**|Este fluxo se inicia quando o usuário que realizou uma transmissão ao vivo deseja compartilhar essa transmissão nos stories:<br> Usuário deve terminar sua transmissão ao vivo<br> Usuário deve clicar em &quot;Compartilhar&quot; na parte inferior da tela|

## **UC08 -  Descartar transmissão ao vivo**
|||
|--|--|
|**Descrição**|Esta funcionalidade é realizada quando o usuário que realizou uma transmissão ao vivo não deseja compartilhar ou salvar a transmissão ao vivo.|
|**Atores**|Usuário|
|**Pré-condições**|Usuário deve estar logado na aplicação<br> Usuário deve estar conectado à internet<br> Usuário deve ter realizado uma transmissão ao vivo|
|**Pós-condições**|A transmissão ao vivo será descartada|
|**Fluxo principal**|Este fluxo se inicia quando o usuário que realizou uma transmissão ao vivo deseja descartar essa transmissão:<br> Usuário deve terminar sua transmissão ao vivo<br> Usuário deve clicar no ícone de rolagem<br> Usuário deve selecionar a opção &quot;Descartar&quot;|

## **UC09 -  Salvar transmissão ao vivo na galeria**
|||
|--|--|
|**Descrição**| Esta funcionalidade é realizada quando o usuário que realizou uma transmissão ao vivo deseja salvar a live na galeria.|
|**Atores**|Usuário|
|**Pré-condições**|Usuário deve estar logado na aplicação<br> Usuário deve estar conectado à internet<br> Usuário deve ter realizado uma transmissão ao vivo|
|**Pós-condições**|A transmissão ao vivo será salva na galeria do dispositivo|
|**Fluxo principal**|Este fluxo se inicia quando o usuário que realizou uma transmissão ao vivo deseja salvar essa transmissão em sua galeria:<br> Usuário deve terminar sua transmissão ao vivo<br> Usuário deve clicar em &quot;Salvar&quot; na parte superior direita|

## **UC10 -  Fazer transmissão compartilhada com outros usuários**
|||
|--|--|
|**Descrição**|Esta funcionalidade é responsável por iniciar uma transmissão ao vivo com outro usuário na aplicação.|
|**Atores**|Usuário|
|**Pré-condições**| Usuário deve estar logado na aplicação<br> Usuário deve estar conectado à internet<br> Usuário deve ter iniciado uma transmissão ao vivo<br> Deve ter algum usuário visualizando a transmissão ao vivo|
|**Pós-condições**|Será feita uma transmissão ao vivo em conjunto com o usuário convidado|
|**Fluxo principal**|Este fluxo se inicia quando o usuário deseja iniciar uma transmissão ao vivo com outro usuário:<br> O Usuário deve clicar no ícone da câmera no canto superior esquerdo<br> Usuário deve clicar em Live<br> Usuário deve clicar em &quot;Iniciar vídeo ao vivo&quot;**[FE01]**<br> Usuário deve clicar no ícone com dois emojis<br>  Usuário deve selecionar o usuário que deseja convidar, esse usuário convidado deve estar visualizando a transmissão ao vivo<br> Usuário convidado aceita o convite<br> A tela é dividida|
|**Fluxo Alternativo**|Usuário deve deslizar para a direita quando se encontra no feed;<br> Usuário deve clicar em Live<br> Usuário deve clicar em &quot;Iniciar vídeo ao vivo&quot;**[FE01]**<br> Usuário deve clicar no ícone com dois emojis<br> Usuário deve selecionar o usuário que deseja convidar, esse usuário convidado deve estar visualizando a transmissão ao vivo<br> Usuário convidado recusa o convite<br> Usuário será informado do declínio do convite|
|**Fluxo de exceção**|**[FE01] Verificação de conexão à internet**<br>No passo 3 de ambos os fluxos, a aplicação verificará se o usuário está conectado a internet, se não, o sistema não permitirá o início da transmissão ao vivo|

## **UC11 - Remover usuário da transmissão compartilhada**
|||
|--|--|
|**Descrição**| |
|**Atores**|Usuário|
|**Pré-condições**||
|**Pós-condições**||
|**Fluxo principal**||
|**Fluxo Alternativo**||
|**Fluxo de exceção**||

## **UC12 - Notificar seguidores**
|||
|--|--|
|**Descrição**|A aplicação notifica os seguidores do início de uma transmissão ao vivo de determinado usuário que ela segue.|
|**Atores**|Instagram|
|**Pré-condições**|Usuário deve estar com o dispositivo ligado<br> Usuário deve estar conectado à internet|
|**Pós-condições**|Usuário será notificado do início de uma transmissão ao vivo de alguém que ele segue|
|**Fluxo principal**| Este fluxo se inicia quando o Instagram envia uma notificação de início de transmissão ao vivo:<br> Instagram verifica o início da live<br> Instagram busca os seguidores<br> Instagram envia notificação **[FE01]**|
|**Fluxo de exceção**|**[FE01] Verificação de conexão à internet**<br>No passo 3, a aplicação verificará se o usuário está conectado a internet, se não, a notificação fica pendente.|
 
## **UC13 - Permitir visualização dentro de 24h**
|||
|--|--|
|**Descrição**|A aplicação permite a visualização da transmissão ao vivo por 24 horas.|
|**Atores**|Instagram|
|**Pré-condições**|Usuário deve ter postado uma transmissão|
|**Pós-condições**|A visualização dessa postagem só poderá ser feita durante 24 horas.|
|**Fluxo principal**|Este fluxo se inicia quando o Instagram permite a visualização apenas por 24 horas:<br> Instagram verifica o horário que o usuário postou a transmissão<br> Após 24 horas, o Instagram retira a publicação, não podendo ser mais vista pelos seguidores|

## **UC14 - Mostrar quem está assistindo a transmissão ao vivo**
|||
|--|--|
|**Descrição**| A aplicação exibe os nomes dos usuários que estão assistindo a transmissão ao vivo.|
|**Atores**|Instagram|
|**Pré-condições**|Usuário deve estar realizando uma transmissão ao vivo|
|**Pós-condições**|Será mostrado quem está assistindo a transmissão ao vivo|
|**Fluxo principal**|Este fluxo se inicia quando o Instagram mostra para o usuário que está transmitindo ao vivo quem está assistindo:<br> Instagram verifica quem começou a assistir a transmissão ao vivo<br> Instagram mostra o nome do usuário que começou a assistir|
 
## **UC15 - Mostrar total de pessoas que estão assistindo**
|||
|--|--|
|**Descrição**| A aplicação exibe durante a transmissão ao vivo a quantidade total de usuários que estão assistindo.|
|**Atores**|Instagram|
|**Pré-condições**|Usuário deve estar realizando uma transmissão ao vivo|
|**Pós-condições**|Será mostrado a quantidade total de pessoas que estão assistindo a transmissão ao vivo|
|**Fluxo principal**|Este fluxo se inicia quando o Instagram mostra para o usuário que está transmitindo ao vivo o total de pessoas que estão assistindo:<br> Instagram verifica quem começou a assistir a transmissão ao vivo<br> Instagram conta quantas pessoas estão assistindo a transmissão<br> Instagram mostra a quantidade de pessoas assistindo|


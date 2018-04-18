# **Transmissão ao vivo**
## Diagrama de casos de uso

![Imagem]()

## Especificação de casos de uso
#### **UC01 - Realizar transmissão ao vivo**

**1 - Descrição**

 Esta funcionalidade é responsável por iniciar uma transmissão ao vivo na aplicação.

**2 - Atores**

 Usuário

**3 - Condições**

**3.1 Pré - condições**

1.  Usuário deve estar logado na aplicação
2.  Usuário deve estar conectado à internet

**3.2 Pós - condições**

1.  Transmissão é iniciada
2.  Seguidores são notificados
3.  Transmissão aparece na parte superior do feed

**4 - Fluxo de eventos**

**4.1 Fluxo principal**

  Este fluxo se inicia quando o usuário deseja iniciar uma transmissão ao vivo:

1.  O Usuário deve clicar no ícone da câmera no canto superior esquerdo
2.  Usuário deve clicar em Live
3.  Usuário deve clicar em "Iniciar vídeo ao vivo"**[FE01]**

**4.2 Fluxo alternativo**

  Este fluxo se inicia quando o usuário deseja iniciar uma transmissão ao vivo:

1. Usuário deve deslizar para a direita quando se encontra no feed;
2. Usuário deve clicar em Live
3. Usuário deve clicar em &quot;Iniciar vídeo ao vivo&quot;**[FE01]**

**4.3 Fluxo de exceção**  
  **[FE01] Verificação de conexão à internet**

No passo 3 de ambos os fluxos, a aplicação verificará se o usuário está conectado a internet, se não, o sistema não permitirá o início da transmissão ao vivo

#### **UC02 - Visualizar transmissão ao vivo**

**1 - Descrição**

 Esta funcionalidade é realizada quando o usuário deseja visualizar uma transmissão ao vivo de outro usuário.

**2 - Atores**

 Usuário

**3 - Condições**

**3.1 Pré - condições**

1.  Usuário deve estar logado na aplicação
2.  Usuário deve estar conectado à internet

**3.2 Pós - condições**

1.  O usuário conseguirá assistir a transmissão ao vivo de outro usuário

**4 - Fluxo de eventos**

**4.1 Fluxo principal**

  Este fluxo se inicia quando o usuário deseja visualizar uma transmissão ao vivo:

1.  Usuário visualiza na parte superior do feed que algum usuário está realizando uma transmissão ao vivo
2.  Usuário clica na foto do perfil do usuário que está realizando a transmissão**[FE01]**
3.  Usuário começa a assistir a transmissão ao vivo

**4.2 Fluxo alternativo**

1.  Usuário recebe notificação de início de transmissão ao vivo de um usuário que ele segue
2.  Usuário clica na notificação**[FE01]**
3.  Usuário é direcionado para transmissão ao vivo

**4.3 Fluxo de exceção**

**[FE01] Verificação de conexão à internet**  
No passo 2 de ambos os fluxos, a aplicação verificará se o usuário está conectado a internet, se não, o sistema não permitirá a visualização da transmissão ao vivo

#### **UC03 - Reagir (dar like)**

**1 - Descrição**

 Esta funcionalidade é realizada quando o usuário está assistindo uma transmissão ao vivo e deseja interagir, ou seja, curtir (dar like) a live.

**2 - Atores**

 Usuário

**3 - Condições**

**3.1 Pré - condições**

1.  Usuário deve estar logado na aplicação
2.  Usuário deve estar conectado à internet
3.  Usuário deve estar assistindo uma transmissão ao vivo

**3.2 Pós - condições**

1.  O usuário conseguirá reagir (dar like) na transmissão ao vivo que ele está assistindo

**4 - Fluxo de eventos**

**4.1 Fluxo principal**

  Este fluxo se inicia quando o usuário deseja curtir uma transmissão ao vivo:

1.  Usuário deve clicar no ícone de coração na parte inferior da tela

#### **UC04 - Comentar transmissão ao vivo**

**1 - Descrição**

 Esta funcionalidade é realizada quando o usuário está assistindo uma transmissão ao vivo e deseja interagir com outros usuários por meio de comentários.

**2 - Atores**

 Usuário

**3 - Condições**

  **3.1 Pré - condições**

1.  Usuário deve estar logado na aplicação
2.  Usuário deve estar conectado à internet
3.  Usuário deve estar assistindo uma transmissão ao vivo

**3.2 Pós - condições**

1.  O usuário conseguirá interagir com outros usuários por meio de comentário na transmissão ao vivo que ele está assistindo

**4 - Fluxo de eventos**

**4.1 Fluxo principal**

  Este fluxo se inicia quando o usuário deseja comentar em uma transmissão ao vivo:

1.  Usuário deve clicar na barra de &quot;Comentar&quot; localizada no canto inferior da tela
2.  Usuário deve digitar mensagem
3.  Para enviar, o usuário deve clicar em &quot;Enviar&quot;

**5 - Regras de negócio**

| **Nome do campo** | **Formato** | **Obrigatoriedade** | **Descrição** |
| --- | --- | --- | --- |
| Comentário | Texto com no mínimo 1 caracter | Sim | - |



#### **UC05 -  Solicitar participação na transmissão ao vivo**

**1 - Descrição**

 Esta funcionalidade é realizada quando o usuário está assistindo uma transmissão ao vivo e deseja participar da mesma com o usuário que está realizando a transmissão.

**2 - Atores**

 Usuário

**3 - Condições**

**3.1 Pré - condições**

1.  Usuário deve estar logado na aplicação
2.  Usuário deve estar conectado à internet
3.  Usuário deve estar assistindo uma transmissão ao vivo

**3.2 Pós - condições**

1.  Usuário participará da live de outro usuário

**4 - Fluxo de eventos**

**4.1 Fluxo principal**

 Este fluxo se inicia quando o usuário deseja participar de uma transmissão ao vivo que ele está assistindo:

1.  Usuário deve clicar em &quot;Solicitar&quot;
2.  Usuário deve clicar em &quot;Enviar Solicitação&quot;
3.  Usuário receberá notificação informando que participará da transmissão ao vivo se o pedido for aceito **[FE01]**

**4.2 Fluxo de exceção**

  **[FE01] Solicitação recusada**  
No passo 3 do fluxo principal, se o pedido não for aceito, o usuário será informado do declínio da solicitação.



#### **UC06 -  Desativar notificação de início de transmissão ao vivo**

**1 - Descrição**

Esta funcionalidade é realizada quando o usuário que está iniciando a transmissão ao vivo não deseja notificar seus seguidores.

**2 - Atores**

 Usuário

**3 - Condições**

**3.1 Pré - condições**

1.  Usuário deve estar logado na aplicação
2.  Usuário deve estar conectado à internet
3.  Usuário deve iniciar uma transmissão ao vivo

**3.2 Pós - condições**

1.  Seguidores não serão notificados do início da transmissão

**4 - Fluxo de eventos**

**4.1 Fluxo principal**

Este fluxo se inicia quando o usuário que está iniciando uma transmissão ao vivo não deseja notificar seus seguidores:

1.  Usuário deve clicar em &quot;Ao vivo&quot; na parte inferior da tela
2.  Usuário deve clicar no símbolo de sino na parte inferior da tela



#### **UC07 -  Compartilhar transmissão ao vivo nos stories**

**1 - Descrição**

 Esta funcionalidade é realizada quando o usuário que realizou uma transmissão ao vivo deseja compartilhar essa transmissão nos stories.

**2 - Atores**

 Usuário

**3 - Condições**

**3.1 Pré - condições**

1.  Usuário deve estar logado na aplicação
2.  Usuário deve estar conectado à internet
3.  Usuário deve ter realizado uma transmissão ao vivo

**3.2 Pós - condições**

1.  A transmissão ao vivo será compartilhada nos stories

**4 - Fluxo de eventos**

**4.1 Fluxo principal**

Este fluxo se inicia quando o usuário que realizou uma transmissão ao vivo deseja compartilhar essa transmissão nos stories:

1.  Usuário deve terminar sua transmissão ao vivo
2.  Usuário deve clicar em &quot;Compartilhar&quot; na parte inferior da tela

#### **UC08 -  Descartar transmissão ao vivo**

**1 - Descrição**

Esta funcionalidade é realizada quando o usuário que realizou uma transmissão ao vivo não deseja compartilhar ou salvar a transmissão ao vivo.

**2 - Atores**

 Usuário

**3 - Condições**

**3.1 Pré - condições**

1.  Usuário deve estar logado na aplicação
2.  Usuário deve estar conectado à internet
3.  Usuário deve ter realizado uma transmissão ao vivo

**3.2 Pós - condições**

1.  A transmissão ao vivo será descartada

**4 - Fluxo de eventos**

**4.1 Fluxo principal**

Este fluxo se inicia quando o usuário que realizou uma transmissão ao vivo deseja descartar essa transmissão:

1.  Usuário deve terminar sua transmissão ao vivo
2.  Usuário deve clicar no ícone de rolagem
3.  Usuário deve selecionar a opção &quot;Descartar&quot;

#### **UC09 -  Salvar transmissão ao vivo na galeria**

**1 - Descrição**

 Esta funcionalidade é realizada quando o usuário que realizou uma transmissão ao vivo deseja salvar a live na galeria.

**2 - Atores**

 Usuário

**3 - Condições**

**3.1 Pré - condições**

1.  Usuário deve estar logado na aplicação
2.  Usuário deve estar conectado à internet
3.  Usuário deve ter realizado uma transmissão ao vivo

**3.2 Pós - condições**

1.  A transmissão ao vivo será salva na galeria do dispositivo

**4 - Fluxo de eventos**

**4.1 Fluxo principal**

Este fluxo se inicia quando o usuário que realizou uma transmissão ao vivo deseja salvar essa transmissão em sua galeria:

1.  Usuário deve terminar sua transmissão ao vivo
2.  Usuário deve clicar em &quot;Salvar&quot; na parte superior direita



#### **UC10 -  Fazer transmissão compartilhada com outros usuários**

**1 - Descrição**

 Esta funcionalidade é responsável por iniciar uma transmissão ao vivo com outro usuário na aplicação.

**2 - Atores**

 Usuário

**3 - Condições**

**3.1 Pré - condições**

1.  Usuário deve estar logado na aplicação
2.  Usuário deve estar conectado à internet
3.  Usuário deve ter iniciado uma transmissão ao vivo
4.  Deve ter algum usuário visualizando a transmissão ao vivo

**3.2 Pós - condições**

1.  Será feita uma transmissão ao vivo em conjunto com o usuário convidado

**4 - Fluxo de eventos**

**4.1 Fluxo principal**

Este fluxo se inicia quando o usuário deseja iniciar uma transmissão ao vivo com outro usuário:

1.  O Usuário deve clicar no ícone da câmera no canto superior esquerdo
2.  Usuário deve clicar em Live
3.  Usuário deve clicar em &quot;Iniciar vídeo ao vivo&quot;**[FE01]**
4.  Usuário deve clicar no ícone com dois emojis
5.  Usuário deve selecionar o usuário que deseja convidar, esse usuário convidado deve estar visualizando a transmissão ao vivo
6.  Usuário convidado aceita o convite
7.  A tela é dividida

**4.2 Fluxo alternativo**

  Este fluxo se inicia quando o usuário deseja iniciar uma transmissão ao vivo com outro usuário:

1.  Usuário deve deslizar para a direita quando se encontra no feed;
2.  Usuário deve clicar em Live
3.  Usuário deve clicar em &quot;Iniciar vídeo ao vivo&quot;**[FE01]**
4.  Usuário deve clicar no ícone com dois emojis
5.  Usuário deve selecionar o usuário que deseja convidar, esse usuário convidado deve estar visualizando a transmissão ao vivo
6.  Usuário convidado recusa o convite
7.  Usuário será informado do declínio do convite

**4.3 Fluxo de exceção**

**[FE01] Verificação de conexão à internet**

No passo 3 de ambos os fluxos, a aplicação verificará se o usuário está conectado a internet, se não, o sistema não permitirá o início da transmissão ao vivo

#### **UC11 - Remover usuário da transmissão compartilhada**

#### **UC12 - Notificar seguidores**

**1 - Descrição**

 A aplicação notifica os seguidores do início de uma transmissão ao vivo de determinado usuário que ela segue.

**2 - Atores**

 Instagram

**3 - Condições**

**3.1 Pré - condições**

1.  Usuário deve estar com o dispositivo ligado
2.  Usuário deve estar conectado à internet

**3.2 Pós - condições**

1.  Usuário será notificado do início de uma transmissão ao vivo de alguém que ele segue

**4 - Fluxo de eventos**

**4.1 Fluxo principal**

  Este fluxo se inicia quando o Instagram envia uma notificação de início de transmissão ao vivo:

1.  Instagram verifica o início da live
2.  Instagram busca os seguidores
3.  Instagram envia notificação **[FE01]**

**4.2 Fluxo de exceção**

**[FE01] Verificação de conexão à internet**

No passo 3, a aplicação verificará se o usuário está conectado a internet, se não, a notificação fica pendente.

#### **UC13 - Permitir visualização dentro de 24h**

**1 - Descrição**

 A aplicação permite a visualização da transmissão ao vivo por 24 horas.

**2 - Atores**

 Instagram

**3 - Condições**

**3.1 Pré - condições**

1.  Usuário deve ter postado uma transmissão

**3.2 Pós - condições**

1.  A visualização dessa postagem só poderá ser feita durante 24 horas.

**4 - Fluxo de eventos**

**4.1 Fluxo principal**

 Este fluxo se inicia quando o Instagram permite a visualização apenas por 24 horas:

1.  Instagram verifica o horário que o usuário postou a transmissão
2.  Após 24 horas, o Instagram retira a publicação, não podendo ser mais vista pelos seguidores

#### **UC14 - Mostrar quem está assistindo a transmissão ao vivo**

**1 - Descrição**

 A aplicação exibe os nomes dos usuários que estão assistindo a transmissão ao vivo.

**2 - Atores**

 Instagram

**3 - Condições**

**3.1 Pré - condições**

1.  Usuário deve estar realizando uma transmissão ao vivo

**3.2 Pós - condições**

1.  Será mostrado quem está assistindo a transmissão ao vivo

**4 - Fluxo de eventos**

**4.1 Fluxo principal**

Este fluxo se inicia quando o Instagram mostra para o usuário que está transmitindo ao vivo quem está assistindo:

1.  Instagram verifica quem começou a assistir a transmissão ao vivo
2.  Instagram mostra o nome do usuário que começou a assistir

#### **UC15 - Mostrar total de pessoas que estão assistindo**

**1 - Descrição**

 A aplicação exibe durante a transmissão ao vivo a quantidade total de usuários que estão assistindo.

**2 - Atores**

 Instagram

**3 - Condições**

**3.1 Pré - condições**

1.  Usuário deve estar realizando uma transmissão ao vivo

**3.2 Pós - condições**

1.  Será mostrado a quantidade total de pessoas que estão assistindo a transmissão ao vivo

**4 - Fluxo de eventos**

**4.1 Fluxo principal**

Este fluxo se inicia quando o Instagram mostra para o usuário que está transmitindo ao vivo o total de pessoas que estão assistindo:

1.  Instagram verifica quem começou a assistir a transmissão ao vivo
2.  Instagram conta quantas pessoas estão assistindo a transmissão
3.  Instagram mostra a quantidade de pessoas assistindo

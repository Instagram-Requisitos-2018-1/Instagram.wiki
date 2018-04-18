# Casos de Uso - Direct

## Diagrama



## Especificação de casos de uso
#### Sumário
- [UC01](https://github.com/Instagram-Requisitos-2018-1/Instagram/wiki/Casos-de-Uso-Direct#UC01)
- [UC02](https://github.com/Instagram-Requisitos-2018-1/Instagram/wiki/Casos-de-Uso-Direct#UC02)
- [UC03](https://github.com/Instagram-Requisitos-2018-1/Instagram/wiki/Casos-de-Uso-Direct#UC03)
- [UC04](https://github.com/Instagram-Requisitos-2018-1/Instagram/wiki/Casos-de-Uso-Direct#UC04)
- [UC05](https://github.com/Instagram-Requisitos-2018-1/Instagram/wiki/Casos-de-Uso-Direct#UC05)
- [UC06](https://github.com/Instagram-Requisitos-2018-1/Instagram/wiki/Casos-de-Uso-Direct#UC06)
- [UC07](https://github.com/Instagram-Requisitos-2018-1/Instagram/wiki/Casos-de-Uso-Direct#UC07)
- [UC08](https://github.com/Instagram-Requisitos-2018-1/Instagram/wiki/Casos-de-Uso-Direct#UC08)
- [UC09](https://github.com/Instagram-Requisitos-2018-1/Instagram/wiki/Casos-de-Uso-Direct#UC09)
- [UC10](https://github.com/Instagram-Requisitos-2018-1/Instagram/wiki/Casos-de-Uso-Direct#UC10)
- [UC11](https://github.com/Instagram-Requisitos-2018-1/Instagram/wiki/Casos-de-Uso-Direct#UC11)
- [UC12](https://github.com/Instagram-Requisitos-2018-1/Instagram/wiki/Casos-de-Uso-Direct#UC12)
- [UC13](https://github.com/Instagram-Requisitos-2018-1/Instagram/wiki/Casos-de-Uso-Direct#UC13)
- [UC14](https://github.com/Instagram-Requisitos-2018-1/Instagram/wiki/Casos-de-Uso-Direct#UC14)

---

## UC01 - Criar grupo no Direct
- **1. Descrição:** Esta funcionalidade é responsável por criar um grupo no direct da aplicação.
- **2. Atores:** Usuário
- **3. Condições:**
   - **3.1 Pré-condições:**
      - Usuário deve estar logado na aplicação
      - Usuário deve estar conectado à internet
   - **3.2 Pós-condições:**
      - Grupo é criado.
      - Usuário e outros usuários podem conversar em uma mesma aba de conversa.
- **4. Fluxo de eventos:**

   - **4.1 Fluxo principal:**
      - [FP01]Este fluxo se inicia quando o usuário deseja criar um grupo no direct:  
           1. O Usuário deve clicar no ícone do direct.
           2. Usuário deve clicar no ícone de adicionar usuários ( + ).  
           3. Usuário seleciona os usuários que deseja que façam parte do grupo.
           4. Usuário escreve a mensagem que deseja e envia ao grupo criado [FE01]  

   - **4.2 Fluxo alternativo:**	
      - [FA01]Este fluxo se inicia quando o usuário deseja criar um grupo no direct:
           1. Usuário deve deslizar para a esquerda quando se encontra no feed;
           O próximo passo é retornado ao passo 2 do fluxo principal.

   - **4.3 Fluxo de exceção:**
      - [FE01] Verificação de conexão à internet
		No passo 4 do fluxo principal, a aplicação verificará se o usuário está conectado a internet, se 
                não, a mensagem não é enviada e o grupo não é criado.


## UC02 - Alterar nome do grupo
- **1. Descrição:** Esta funcionalidade é responsável por alterar nome do grupo criado no direct da aplicação.
- **2. Atores:** Usuário
- **3. Condições:**
   - **3.1 Pré-condições:**
      - Usuário deve estar logado na aplicação
      - Usuário deve estar conectado à internet
   - **3.2 Pós-condições:**
      - Nome do grupo é alterado.
- **4. Fluxo de eventos:**

   - **4.1 Fluxo principal:**
      - [FP01]Este fluxo se inicia quando o usuário deseja alterar nome do grupo no direct: 
           1. O Usuário deve clicar no ícone de configurações de grupo (i).
           2. Usuário deve inserir novo nome referente ao grupo na primeira linha existente na página de 
           configurações [FE01]   

   - **4.3 Fluxo de exceção:**
      - [FE01] Verificação de conexão à internet
		No passo 2 do fluxo principal, a aplicação verificará se o usuário está conectado a internet, se 
                não, o nome do grupo só poderá ser alterado no momento em que o usuário obtiver conexão com a 
                internet.


## UC03 - Adicionar pessoas
- **1. Descrição:** Esta funcionalidade é responsável por adicionar pessoas ao grupo no direct da aplicação.
- **2. Atores:** Usuário
- **3. Condições:**
   - **3.1 Pré-condições:**
      - Usuário deve estar logado na aplicação
      - Usuário deve estar conectado à internet
      - Usuário deve estar inserido em um grupo na aplicação.
   - **3.2 Pós-condições:**
      - Pessoas são adicionadas ao grupo.
      - Usuário e outras pessoas podem conversar na mesma aba do chat.
- **4. Fluxo de eventos:**

   - **4.1 Fluxo principal:**
      - [FP01]Este fluxo se inicia quando o usuário deseja adicionar pessoas ao grupo no direct:  
           1. O Usuário deve clicar no ícone do direct.
           2. O Usuário deve clicar no ícone de configurações de grupo (i). 
           3. Usuário seleciona os usuários que deseja que façam parte do grupo.
           4. Usuário é notificado antes de concluir a ação de que o novo usuário inserido poderá ter acesso a 
           todas as mensagens anteriores. 
           5. Usuário adiciona novas pessoas ao grupo [FE01]

   - **4.2 Fluxo alternativo:**	
      - [FA01]Este fluxo se inicia quando o usuário deseja adicionar pessoas ao grupo no direct:
           1. Usuário deve deslizar para a esquerda quando se encontra no feed.
           O próximo passo é retornado ao passo 2 do fluxo principal.

   - **4.3 Fluxo de exceção:**
      - [FE01] Verificação de conexão à internet
		No passo 5 do fluxo principal, a aplicação verificará se o usuário está conectado a internet, se 
                não, não será possível adicionar uma nova pessoa ao grupo.


## UC04 - Sair da conversa
- **1. Descrição:** Esta funcionalidade é responsável por sair de um grupo criado no direct da aplicação.
- **2. Atores:** Usuário
- **3. Condições:**
   - **3.1 Pré-condições:**
      - Usuário deve estar logado na aplicação
      - Usuário deve estar conectado à internet
      - Usuário deve estar inserido em um grupo na aplicação.
   - **3.2 Pós-condições:**
      - Usuário sai do grupo.
- **4. Fluxo de eventos:**

   - **4.1 Fluxo principal:**
      - [FP01]Este fluxo se inicia quando o usuário deseja sair de um grupo no direct: 
           1. O Usuário deve clicar no ícone do direct.
           2. Usuário entra na aba de conversa. 
           3. O Usuário deve clicar no ícone de configurações de grupo (i).
           4. O Usuário deve clicar no botão ‘Sair da conversa’. [FE01]

   - **4.2 Fluxo alternativo:**	
      - [FA01]Este fluxo se inicia quando o usuário deseja sair de um grupo no direct:
           1. Usuário deve deslizar para a esquerda quando se encontra no feed.
           O próximo passo é retornado ao passo 2 do fluxo principal.

   - **4.3 Fluxo de exceção:**
      - [FE01] Verificação de conexão à internet
		No passo 4 do fluxo principal, a aplicação verificará se o usuário está conectado a internet, se 
                não, a ação de sair do grupo não será realizada.


## UC05 - Mandar Direct
- **1. Descrição:** Esta funcionalidade é responsável por mandar mensagens a outro usuário da aplicação.
- **2. Atores:** Usuário
- **3. Condições:**
   - **3.1 Pré-condições:**
      - Usuário deve estar logado na aplicação
      - Usuário deve estar conectado à internet
   - **3.2 Pós-condições:**
      - Usuário consegue se comunicar com outro usuário.
- **4. Fluxo de eventos:**

   - **4.1 Fluxo principal:**
      - [FP01]Este fluxo se inicia quando o usuário deseja enviar uma mensagem no direct:
           1. O Usuário deve clicar no ícone do direct.
           2. O Usuário deve clicar na conversa do usuário no qual possui conversas anteriores.
           3. O Usuário digita e envia a mensagem a outro usuário. [FE01]

   - **4.2 Fluxo alternativo:**	
      - [FA01] Este fluxo se inicia quando o usuário deseja enviar uma mensagem no direct:
           1. Usuário deve deslizar para a esquerda quando se encontra no feed.
           O próximo passo retorna ao passo 2 do Fluxo Principal.
      - [FA02] Este fluxo se inicia quando o usuário deseja enviar uma mensagem no direct:
           1. O Usuário deve clicar no ícone do direct.
           2. Usuário pesquisa pelo usuário que deseja iniciar conversa.

   - **4.3 Fluxo de exceção:**
      - [FE01] Verificação de conexão à internet
		No passo 3 do fluxo principal, a aplicação verificará se o usuário está conectado a internet, se 
                não, a mensagem só será enviada a outro usuário quando o mesmo estiver conectado à internet.


## UC06 -  Enviar foto
- **1. Descrição:** Esta funcionalidade é responsável por enviar foto a outro usuário por meio do direct na aplicação.
- **2. Atores:** Usuário
- **3. Condições:**
   - **3.1 Pré-condições:**
      - Usuário deve estar logado na aplicação
      - Usuário deve estar conectado à internet
   - **3.2 Pós-condições:**
      - Usuário consegue enviar uma foto a outro usuário.
- **4. Fluxo de eventos:**

   - **4.1 Fluxo principal:**
      - [FP01]Este fluxo se inicia quando o usuário deseja enviar uma foto a outro usuário  pelo direct:
           1. O Usuário deve clicar ou pesquisar pelo usuário que deseja enviar a foto na página do direct.
           2. O Usuário clica no ícone de foto. 
           3. O Usuário tira a foto e envia diretamente ao usuário escolhido [FE01]

   - **4.2 Fluxo alternativo:**	
      - [FA01] Este fluxo se inicia quando o usuário deseja enviar uma foto a outro usuário  pelo direct:
           1. Usuário entra na aba de direct.
           2. Usuário clica no ícone de enviar foto ao lado do nome do usuário que deseja encaminhar foto.
           O próximo passo retorna ao passo 3 do fluxo principal.

   - **4.3 Fluxo de exceção:**
      - [FE01] Verificação de conexão à internet
		No passo 3 do fluxo principal, a aplicação verificará se o usuário está conectado a internet, se 
                não, a foto não será enviada.


## UC07 -  Enviar mensagem pela foto
- **1. Descrição:** Esta funcionalidade é responsável por enviar mensagem em uma foto a outro usuário da aplicação no direct.
- **2. Atores:** Usuário
- **3. Condições:**
   - **3.1 Pré-condições:**
      - Usuário deve estar logado na aplicação
      - Usuário deve estar conectado à internet
   - **3.2 Pós-condições:**
      - Usuário consegue enviar mensagem em uma foto a outro usuário.
- **4. Fluxo de eventos:**

   - **4.1 Fluxo principal:**
      - [FP01]Este fluxo se inicia quando o usuário deseja enviar mensagem em  uma foto a outro usuário  pelo 
      direct:
           1. O Usuário deve clicar ou pesquisar pelo usuário que deseja enviar mensagem em uma foto na página 
           do direct.
           2. O Usuário clica no ícone de foto com texto.
           3. O Usuário tira a foto e envia diretamente ao usuário escolhido [FE01]

   - **4.3 Fluxo de exceção:**
      - [FE01] Verificação de conexão à internet
		No passo 3 do fluxo principal, a aplicação verificará se o usuário está conectado a internet, se 
                não, a foto com texto não será enviada.

## UC08 - Enviar imagem da galeria
- **1. Descrição:** Esta funcionalidade é responsável por enviar imagem da galeria a outro usuário da aplicação no direct.
- **2. Atores:** Usuário
- **3. Condições:**
   - **3.1 Pré-condições:**
      - Usuário deve estar logado na aplicação
      - Usuário deve estar conectado à internet
   - **3.2 Pós-condições:**
      - Usuário consegue enviar imagem de sua galeria a outro usuário.
- **4. Fluxo de eventos:**

   - **4.1 Fluxo principal:**
      -  [FP01]Este fluxo se inicia quando o usuário deseja enviar imagem de sua galeria a outro usuário  pelo direct:
           1. O Usuário deve clicar ou pesquisar pelo usuário que deseja enviar mensagem em uma foto na página 
           do direct.
           2. O Usuário clica no ícone de imagem.
           3. O Usuário escolhe imagem que deseja enviar e encaminha [FE01]

   - **4.3 Fluxo de exceção:**
      - [FE01] Verificação de conexão à internet
		No passo 3 do fluxo principal, a aplicação verificará se o usuário está conectado a internet, se 
                não, a imagem não será enviada.

## UC09 - Curtir mensagem no direct
- **1. Descrição:** Esta funcionalidade é responsável por curtir comentário de outro usuário da aplicação no direct.
- **2. Atores:** Usuário
- **3. Condições:**
   - **3.1 Pré-condições:**
      - Usuário deve estar logado na aplicação
      - Usuário deve estar conectado à internet
   - **3.2 Pós-condições:**
      - Usuário consegue curtir o comentário de outro usuário.
- **4. Fluxo de eventos:**

   - **4.1 Fluxo principal:**
      -  [FP01]Este fluxo se inicia quando o usuário deseja curtir o comentário de outro usuário  no chat do direct:
           1. O Usuário deve estar conversando com outro usuário pelo direct.
           2. O Usuário clica no ícone de curtir que possui a forma de um coração e interage com o comentário do 
           outro usuário [FE01]

   - **4.3 Fluxo de exceção:**
      - [FE01] Verificação de conexão à internet
		No passo 2 do fluxo principal, a aplicação verificará se o usuário está conectado a internet, se 
                não, o usuário não conseguirá curtir o comentário do outro usuário no chat. 

## UC10 - Bloquear usuário.
- **1. Descrição:** Esta funcionalidade é responsável por bloquear outro usuário no direct da aplicação.
- **2. Atores:** Usuário
- **3. Condições:**
   - **3.1 Pré-condições:**
      - Usuário deve estar logado na aplicação
      - Usuário deve estar conectado à internet
   - **3.2 Pós-condições:**
      - Usuário consegue bloquear outro usuário no direct.
- **4. Fluxo de eventos:**

   - **4.1 Fluxo principal:**
      -  [FP01]Este fluxo se inicia quando o usuário deseja bloquear outro usuário  no chat do direct:
           1. O Usuário deve entrar no chat do usuário que deseja bloquear.
           2. O Usuário deve clicar no ícone de configurações (i).
           3. Em seguida o usuário deve clicar em ‘Bloquear usuário’. Logo o usuário estará bloqueado. [FE01]

   - **4.3 Fluxo de exceção:**
      - [FE01] Verificação de conexão à internet
		No passo 3 do fluxo principal, a aplicação verificará se o usuário está conectado a internet, se 
                não, o usuário não conseguirá bloquear outro usuário no chat. 


## UC11 - Denunciar Usuário.
- **1. Descrição:** Esta funcionalidade é responsável por denunciar outro usuário no direct da aplicação.
- **2. Atores:** Usuário
- **3. Condições:**
   - **3.1 Pré-condições:**
      - Usuário deve estar logado na aplicação
      - Usuário deve estar conectado à internet
   - **3.2 Pós-condições:**
      - Usuário recebe uma notificação perguntando se é Spam ou Impróprio.
      - Usuário denuncia outro usuário.
- **4. Fluxo de eventos:**

   - **4.1 Fluxo principal:**
      -  [FP01]Este fluxo se inicia quando o usuário deseja denunciar outro usuário no chat do direct:
           1. O Usuário deve entrar no chat do usuário que deseja denunciar.
           2. O Usuário deve clicar no ícone de configurações de grupo (i).
           3. Em seguida o usuário deve clicar em ‘Denunciar...’. 
           4. Usuário é notificado perguntando se a denúncia é em relação a spam ou conteúdo impróprio.
           5. Denuncia é realizada  [FE01]

   - **4.3 Fluxo de exceção:**
      - [FE01] Verificação de conexão à internet
		No passo 5 do fluxo principal, a aplicação verificará se o usuário está conectado a internet, se 
                não, o usuário não conseguirá denunciar outro usuário no chat. 


## UC12 - Selecionar usuário para iniciar chat.
- **1. Descrição:** Esta funcionalidade é responsável selecionar usuário no direct da aplicação para iniciar conversa.
- **2. Atores:** Usuário
- **3. Condições:**
   - **3.1 Pré-condições:**
      - Usuário deve estar logado na aplicação
      - Usuário deve estar conectado à internet
   - **3.2 Pós-condições:**
      - É aberta uma aba de chat entre os dois usuários.
- **4. Fluxo de eventos:**

   - **4.1 Fluxo principal:**
      -  [FP01]Este fluxo se inicia quando o usuário deseja selecionar outro usuário no chat do direct para iniciar conversa:
           1. O Usuário deve selecionar uma das opções de usuários ou realizar uma pesquisa de usuário na barra 
           de pesquisa superior.
           2.  É aberta uma aba de chat entre os dois usuários.

## UC13 - Silenciar notificação.
- **1. Descrição:** Esta funcionalidade é responsável por silenciar notificação de outro usuário no direct da aplicação.
- **2. Atores:** Usuário
- **3. Condições:**
   - **3.1 Pré-condições:**
      - Usuário deve estar logado na aplicação
      - Usuário deve estar conectado à internet
   - **3.2 Pós-condições:**
      - Usuário consegue silenciar notificações de outro usuário no chat do direct.
- **4. Fluxo de eventos:**

   - **4.1 Fluxo principal:**
      -  [FP01]Este fluxo se inicia quando o usuário deseja silenciar notificações de outro usuário no chat do direct:
           1. O Usuário deve entrar no chat do usuário que deseja silenciar notificações.
           2. O Usuário deve clicar no ícone de configurações de grupo (i).
           3. Em seguida deve ativar a barra ‘Silenciar notificações’ e assim a ação é concluída [FE01]

   - **4.3 Fluxo de exceção:**
      - [FE01] Verificação de conexão à internet
		No passo 3 do fluxo principal, a aplicação verificará se o usuário está conectado a internet, se 
                não, o usuário não conseguirá denunciar outro usuário no chat. 
 


## UC14 - Compartilhar Publicação
- **1. Descrição:** Esta funcionalidade é responsável por compartilhar publicação com outro usuário pelo direct da aplicação.
- **2. Atores:** Usuário
- **3. Condições:**
   - **3.1 Pré-condições:**
      - Usuário deve estar logado na aplicação
      - Usuário deve estar conectado à internet
   - **3.2 Pós-condições:**
      - Usuário consegue compartilhar publicação com outro usuário no chat do direct.
- **4. Fluxo de eventos:**

   - **4.1 Fluxo principal:**
      -  [FP01]Este fluxo se inicia quando o usuário deseja compartilhar publicação com outro usuário no chat do direct:
           1. O Usuário deve clicar no ícone de encaminhamento de publicação.
           2. Usuário seleciona o usuário para quem deseja enviar publicação.
           3. Usuário pode escolher escrever ou não uma mensagem antes de encaminhar publicação.
           4. Usuário envia publicação.[FE01]

   - **4.3 Fluxo de exceção:**
      - [FE01] Verificação de conexão à internet
		No passo 4 do fluxo principal, a aplicação verificará se o usuário está conectado a internet, se 
                não, o usuário não compartilha publicação com outro usuário no chat.
## [UC01 - Criar Grupo no Direct](https://github.com/Instagram-Requisitos-2018-1/Instagram/wiki/Casos-de-Uso-Direct#uc01---criar-grupo-no-direct)

### UC01 - Criar grupo no Direct
|||
|--|--|
|**Descrição**|Esta funcionalidade é responsável por criar um grupo no direct da aplicação Instagram|
|**Atores**|Usuário|
|**Pré-condições**|Usuário deve estar logado na aplicação <br> Usuário deve estar conectado à internet|
|**Pós-condições**|Grupo é criado <br> Usuário e outros usuários podem conversar em uma mesma aba de conversa|
|**Fluxo principal**|**[FP01] Este fluxo se inicia quando o usuário deseja criar um grupo no direct**<br>1. O Usuário deve clicar no ícone do direct<br>2. Usuário deve clicar no ícone de adicionar usuários ( + )<br>3. Usuário seleciona os usuários que deseja que façam parte do grupo<br>4. Usuário escreve a mensagem que deseja e envia ao grupo criado **[FE01]**|
|**Fluxo Alternativo**|**[FA01] Usuário deve deslizar para a esquerda quando se encontra no feed**<br>O próximo passo é retornado ao passo 2 do fluxo principal.|
|**Fluxo de exceção**|**[FE01] Verificação de conexão à internet**<br>No passo 4 do fluxo principal, a aplicação verificará se o usuário está conectado a internet, se não, a mensagem não é enviada e o grupo não é criado|

### Registro da Inspeção
[![](https://uploaddeimagens.com.br/images/001/431/580/original/uc01RegistroDirect.png?1527083822)](https://uploaddeimagens.com.br/images/001/431/580/original/uc01RegistroDirect.png?1527083822)

### Medição da Inspeção
[![](https://uploaddeimagens.com.br/images/001/431/581/original/uc01MedicaoDirect.png?1527083892)](https://uploaddeimagens.com.br/images/001/431/581/original/uc01MedicaoDirect.png?1527083892)
----------------------------------------------------------------------------------------------------------------
## [UC05 - Mandar Direct](https://github.com/Instagram-Requisitos-2018-1/Instagram/wiki/Casos-de-Uso-Direct#uc05---mandar-direct)

### UC05 - Mandar Direct
 |||
|--|--|
|**Descrição**|Esta funcionalidade é responsável por mandar mensagens a outro usuário da aplicação Instagram|
|**Atores**|Usuário|
|**Pré-condições**|Usuário deve estar logado na aplicação <br> Usuário deve estar conectado à internet <br> Usuário deve estar inserido em um grupo na aplicação|
|**Pós-condições**|Usuário consegue se comunicar com outro usuário|
|**Fluxo principal**|**[FP01] Este fluxo se inicia quando o usuário deseja enviar uma mensagem no direct:**<br>1. O Usuário deve clicar no ícone do direct<br>2. O Usuário deve clicar na conversa do usuário no qual possui conversas anteriores<br>3. O Usuário digita e envia a mensagem a outro usuário **[FE01]**|
|**Fluxo Alternativo**|**[FA01] Este fluxo se inicia quando o usuário deseja enviar uma mensagem no direct:**<br>1. Usuário deve deslizar para a esquerda quando se encontra no feed<br>O próximo passo retorna ao passo 2 do Fluxo Principal<br>**[FA02] Este fluxo se inicia quando o usuário deseja enviar uma mensagem no direct:**<br>1. O Usuário deve clicar no ícone do direct<br>2. Usuário pesquisa pelo usuário que deseja iniciar conversa|
|**Fluxo de exceção**|**[FE01] Verificação de conexão à internet:**<br>No passo 3 do fluxo principal, a aplicação verificará se o usuário está conectado a internet, se não, a mensagem só será enviada a outro usuário quando o mesmo estiver conectado à internet|

### Registro da Inspeção
[![](https://uploaddeimagens.com.br/images/001/431/583/original/uc05RegistroDirect.png?1527083937)](https://uploaddeimagens.com.br/images/001/431/583/original/uc05RegistroDirect.png?1527083937)

### Medição da Inspeção
[![](https://uploaddeimagens.com.br/images/001/431/585/original/uc05MedicaoDirect.png?1527083988)](https://uploaddeimagens.com.br/images/001/431/585/original/uc05MedicaoDirect.png?1527083988)

### UC05 - Mandar Direct - Atualizado
|||
|--|--|
|**Descrição**|Esta funcionalidade é responsável por mandar mensagens a outro usuário da aplicação Instagram|
|**Tipo de Requisito**|Não Funcional|
|**Atores**|Usuário|
|**Pré-condições**|Usuário estar logado na aplicação <br> Usuário estar conectado à internet <br> Usuário estar inserido em um grupo na aplicação|
|**Pós-condições**|Usuário consegue se comunicar com outro usuário|
|**Fluxo principal**|**[FP01] Este fluxo é iniciado quando o usuário deseja enviar uma mensagem no direct:**<br>1. O Usuário clica no ícone do direct<br>2.O sistema direciona o usuário para a aba de mensagens.<br>3.O Usuário clica na conversa do usuário no qual possui conversas anteriores<br>4. O Usuário digita e envia a mensagem a outro usuário **[FE01]**.<br>5.O sistema encaminha mensagem ao usuário selecionado.|
|**Fluxo Alternativo**|**[FA01] Este fluxo é iniciado quando o usuário deseja enviar uma mensagem no direct:**<br>1. Usuário desliza tela para a esquerda quando se encontra no feed<br>2.O próximo passo retorna ao passo 2 do Fluxo Principal<br>**[FA02] Este fluxo se inicia quando o usuário deseja enviar uma mensagem no direct:**<br>1. O Usuário clica no ícone do direct<br>2. Usuário pesquisa pelo usuário que deseja iniciar conversa|
|**Fluxo de exceção**|**[FE01] Verificação de conexão à internet:**<br>No passo 3 do fluxo principal, a aplicação verifica se o usuário está conectado a internet e então a mensagem só é enviada a outro usuário quando o mesmo estiver conectado à internet.|

## Análise da atualização de inspeção realizada
Ao aplicar o método gerencial de reunião(Inspeção) ou seja uma estratégia de verificação,foi possível realizar a avaliação para descobrir defeitos existentes antes do sistema ser testado, definindo assim quais pontos estavam inconsistentes e como foram solucionados.  

**Soluções implementadas:** <br>
- Alteração da utilização de voz passiva para voz ativa e do futuro para o presente no fluxo principal, alternativo, pré e pós condições nas frases: <br>
Usuário deve estar logado na aplicação -> Usuário estar logado na aplicação <br>
Usuário deve estar conectado à internet -> Usuário estar conectado à internet <br>
Usuário deve estar inserido em um grupo na aplicação -> Usuário estar inserido em um grupo na aplicação <br>
O Usuário deve clicar no ícone do direct -> O Usuário clica no ícone do direct <br>
O Usuário deve clicar na conversa do usuário no qual possui conversas anteriores -> O Usuário clica na conversa do usuário no qual possui conversas anteriores.<br>
O Usuário digita e envia a mensagem a outro usuário [FE01] -> O Usuário digita e envia a mensagem a outro usuário <br>
Usuário deve deslizar para a esquerda quando se encontra no feed ->  Usuário desliza tela para a esquerda quando se encontra no feed <br>
O Usuário deve clicar no ícone do direct -> O Usuário clica no ícone do direct <br>
- Evidenciando respostas do sistema no fluxo Principal:<br>
2.O sistema direciona o usuário para a aba de mensagens.<br>
5.O sistema encaminha mensagem ao usuário selecionado.<br>
- Retirando uso de termos 'se' e 'se não'.
- Numerando passos do fluxo.
- Implementado indicação de requisito não funcional na tabela: <br>
**Tipo de Requisito**: Não Funcional.

----------------------------------------------------------------------------------------------------------------
## [UC06 - Enviar Foto/Vídeo](https://github.com/Instagram-Requisitos-2018-1/Instagram/wiki/Casos-de-Uso-Direct#uc06----enviar-foto)

### UC06 -  Enviar foto
|||
|--|--|
|**Descrição**|Esta funcionalidade é responsável por enviar foto a outro usuário por meio do direct na aplicação Instagram|
|**Atores**|Usuário|
|**Pré-condições**|Usuário deve estar logado na aplicação <br> Usuário deve estar conectado à internet|
|**Pós-condições**|Usuário consegue enviar uma foto a outro usuário|
|**Fluxo principal**|**[FP01] Este fluxo se inicia quando o usuário deseja enviar uma foto a outro usuário  pelo direct:**<br>1. O Usuário deve clicar ou pesquisar pelo usuário que deseja enviar a foto na página do direct<br>2. O Usuário clica no ícone de foto<br>3. O Usuário tira a foto e envia diretamente ao usuário escolhido **[FE01]**|
|**Fluxo Alternativo**|**[FA01] Este fluxo se inicia usuário deseja enviar uma foto a outro usuário  pelo direct:**<br>1. Usuário entra na aba de direct<br>2. Usuário clica no ícone de enviar foto ao lado do nome do usuário que deseja encaminhar foto<br>O próximo passo retorna ao passo 3 do fluxo principal|
|**Fluxo de exceção**|**[FE01] Verificação de conexão à internet:**<br>No passo 3 do fluxo principal, a aplicação verificará se o usuário está conectado a internet, se não, a foto não será enviada.|

### Registro da Inspeção
[![](https://uploaddeimagens.com.br/images/001/431/589/original/uc06RegistroDirect.png?1527084051)](https://uploaddeimagens.com.br/images/001/431/589/original/uc06RegistroDirect.png?1527084051)

### Medição da Inspeção
[![](https://uploaddeimagens.com.br/images/001/431/592/original/uc06MedicaoDirect.png?1527084098)](https://uploaddeimagens.com.br/images/001/431/592/original/uc06MedicaoDirect.png?1527084098)

### UC06 -  Enviar foto - Atualizado
|||
|--|--|
|**Descrição**|Esta funcionalidade é responsável por enviar foto a outro usuário por meio do direct na aplicação Instagram|
|**Tipo de Requisito**|Não Funcional|
|**Atores**|Usuário|
|**Pré-condições**|Usuário estar logado na aplicação <br> Usuário estar conectado à internet|
|**Pós-condições**|Usuário consegue enviar uma foto a outro usuário|
|**Fluxo principal**|**[FP01] Este fluxo se inicia quando o usuário deseja enviar uma foto a outro usuário  pelo direct:**<br>1. O Usuário clica/pesquisar pelo usuário que deseja enviar a foto na página do direct<br>2.O sistema exibe a página a aba de conversa entre os usuários.<br>3.O Usuário clica no ícone de foto<br>4.O Usuário tira a foto e envia diretamente ao usuário selecionado **[FE01]**<br>5.O sistema envia ao usuário selecionado a foto capturada.|
|**Fluxo Alternativo**|**[FA01] Este fluxo se inicia usuário deseja enviar uma foto a outro usuário  pelo direct:**<br>1. Usuário entra na aba de direct<br>2. Usuário clica no ícone de enviar foto ao lado do nome do usuário que deseja encaminhar foto<br>O próximo passo retorna ao passo 3 do fluxo principal|
|**Fluxo de exceção**|**[FE01] Verificação de conexão à internet:**<br>No passo 3 do fluxo principal, a aplicação verifica se o usuário está conectado a internet, caso não esteja a foto não será enviada.|

## Análise da atualização de inspeção realizada
Ao aplicar o método gerencial de reunião(Inspeção) ou seja uma estratégia de verificação,foi possível realizar a avaliação para descobrir defeitos existentes antes do sistema ser testado, definindo assim quais pontos estavam inconsistentes e como foram solucionados.  

**Soluções implementadas:** <br>
- Evidência nas respostas do sistema no fluxo Principal: <br>
O sistema exibe a página a aba de conversa entre os usuários. <br>
O sistema envia ao usuário selecionado a foto capturada.<br>
- Alteração da utilização de voz passiva para voz ativa no fluxo principal e pré condições nas frases: <br>
Usuário deve estar logado na aplicação -> Usuário estar logado na aplicação. <br>
Usuário deve estar conectado à internet -> Usuário deve estar conectado à internet. <br>
O Usuário deve clicar ou pesquisar pelo usuário que deseja enviar a foto na página do direct -> O Usuário clica/pesquisar pelo usuário que deseja enviar a foto na página do direct. <br>
- Implementação de um passo de finalização no caso de uso: 4 - Usuário é direcionado para o feed inicial do aplicação.
- Retirado uso de termos 'se' e 'se não': <br>
- Numerando passos do fluxo.<br>
- Implementado indicação de requisito não funcional na tabela: <br>
**Tipo de Requisito**: Não Funcional.



## [UC02 - Visualizar Postagem](https://github.com/Instagram-Requisitos-2018-1/Instagram/wiki/Casos-de-Uso-Intera%C3%A7%C3%A3o-com-Publica%C3%A7%C3%A3o#uc02---visualizar-postagem)

### UC02 - Visualizar Postagem
|||
|--|--|
|**Descrição**|Este caso de uso permite ao usuário visualizar uma publicação.|
|**Atores**|Usuário|
|**Pré-condições**|O usuário deve estar logado na aplicação e ter acesso a internet|
|**Pós-condições**|O usuário passa a visualizar uma postagem e pode interagir com ela.|
|**Fluxo principal**|[FP01] Este fluxo se inicia quando o usuário deseja visualizar uma publicação:<br>1. O usuário abre o aplicativo<br>2. Postagens são carregadas e exibidas automaticamente no Feed.|

### Registro da Inspeção
[![](http://uploaddeimagens.com.br/images/001/431/401/original/1_interacao.jpg?1527078280)](http://uploaddeimagens.com.br/images/001/431/401/original/1_interacao.jpg?1527078280)

### Medição da Inspeção
[![](http://uploaddeimagens.com.br/images/001/431/405/original/1_med_interacao.jpg?1527078453)](http://uploaddeimagens.com.br/images/001/431/405/original/1_med_interacao.jpg?1527078453)

### UC02 - Visualizar Postagem - Atualizado
|||
|--|--|
|**Descrição**|Este caso de uso permite ao usuário visualizar uma publicação.|
|**Tipo de Requisito**|Não Funcional|
|**Atores**|Usuário|
|**Pré-condições**|O usuário estar logado na aplicação e ter acesso a internet|
|**Pós-condições**|O usuário vizualiza uma postagem e pode interagir com ela.|
|**Fluxo principal**|[FP01] Este fluxo se inicia quando o usuário deseja visualizar uma publicação:<br>1. O usuário abre o aplicativo<br>2.Postagens são exibidas no Feed por meio do sistema.|
|**Fluxo Alternativo**|**[FA01] - Usuário vizualiza postagem por meio de uma notificação.<br>[FA02] - Usuário vizualiza postagem por meio do Explorar.<br> [FE01] - Caso usuário não esteja conectado a internet não será possivel que o sistema exiba as novas postagens uma vez que não poderá ser atualizado.|

## Análise da atualização de inspeção realizada
Ao aplicar o método gerencial de reunião(Inspeção) ou seja uma estratégia de verificação,foi possível realizar a avaliação para descobrir defeitos existentes antes do sistema ser testado, definindo assim quais pontos estavam inconsistentes e como foram solucionados.  

**Soluções implementadas:** <br>
- Alteração da utilização de voz passiva para voz ativa em pré condições na frase: <br>
O usuário deve estar logado na aplicação e ter acesso a internet -> O usuário estar logado na aplicação e ter acesso a internet.<br>
- Implementação do fluxo Alternativo quando se deseja vizualizar uma postagem por meio do explorar: <br>
[FA02] - Usuário vizualiza postagem por meio do Explorar.<br>
- Implementado indicação de requisito não funcional na tabela: <br>
**Tipo de Requisito**: Não Funcional.

----------------------------------------------------------------------------------------------------------------

## [UC09 - Salvar publicação](https://github.com/Instagram-Requisitos-2018-1/Instagram/wiki/Casos-de-Uso-Intera%C3%A7%C3%A3o-com-Publica%C3%A7%C3%A3o#uc09---salvar-publica%C3%A7%C3%A3o)

### UC09 - Salvar publicação
|||
|--|--|
|**Descrição**|Este caso de uso permite ao usuário salvar uma publicação..|
|**Atores**|Usuário|
|**Pré-condições**|O usuário deve estar logado na aplicação e deve estar conectado à internet.|
|**Pós-condições**|A publicação fica salva no perfil do usuário.|
|**Fluxo principal**|[FP01] Este fluxo se inicia quando o usuário deseja salvar uma publicação:<br>1. O usuário clica no ícone de bandeira situado no lado direito da postagem. O caso de uso UC08 - Salvar publicação é acionado.<br>2. A publicação é salva na aba “Salvo” no perfil do usuário.<br>|

### Registro da Inspeção
[![](http://uploaddeimagens.com.br/images/001/431/412/original/2_interacao.jpg?1527078633)](http://uploaddeimagens.com.br/images/001/431/412/original/2_interacao.jpg?1527078633)

### Medição da Inspeção
[![](https://uploaddeimagens.com.br/images/001/458/552/original/Captura_de_tela_de_2018-06-09_23-11-15.png?1528596690)](https://uploaddeimagens.com.br/images/001/458/552/original/Captura_de_tela_de_2018-06-09_23-11-15.png?1528596690)
----------------------------------------------------------------------------------------------------------------
## [UC07 - Compartilhar Publicação](https://github.com/Instagram-Requisitos-2018-1/Instagram/wiki/Casos-de-Uso-Intera%C3%A7%C3%A3o-com-Publica%C3%A7%C3%A3o#uc07---compartilhar-publica%C3%A7%C3%A3o)

### UC07 - Compartilhar Publicação
|||
|--|--|
|**Descrição**|Este caso de uso permite ao usuário compartilhar uma publicação|
|**Atores**|Usuário|
|**Pré-condições**|O usuário deve estar logado na aplicação, deve ter acesso a internet e deve estar visualizando uma postagem|
|**Pós-condições**|A publicação será compartilhado pelo usuário|
|**Fluxo principal**|[FP01] Este fluxo se inicia quando o usuário deseja compartilhar uma publicação:<br>1. O usuário clica no ícone de três pontinhos que fica em cima da publicação no lado direito.<br>2. O usuário escolhe onde deseja compartilhar a postagem clicando em “Compartilhar no Facebook” ou em “Compartilhar com o Messenger”.<br>3. Após isso o usuário faz as edições desejadas e confirma a publicação. Acionando o caso de uso UC06 - Compartilhar publicação.|

### Registro da Inspeção
[![](http://uploaddeimagens.com.br/images/001/431/420/original/3_interacao.jpg?1527079040)](http://uploaddeimagens.com.br/images/001/431/420/original/3_interacao.jpg?1527079040)

### Medição da Inspeção
[![](http://uploaddeimagens.com.br/images/001/431/425/original/3_med_interacao.jpg?1527079149)](http://uploaddeimagens.com.br/images/001/431/425/original/3_med_interacao.jpg?1527079149)

### UC07 - Compartilhar Publicação - Atualizado
|||
|--|--|
|**Descrição**|Este caso de uso permite ao usuário compartilhar uma publicação|
|**Tipo de Requisito**|
|**Atores**|Usuário|
|**Pré-condições**|O usuário estar logado na aplicação,ter acesso a internet estar visualizando uma postagem|
|**Pós-condições**|A publicação será compartilhado pelo usuário|
|**Fluxo principal**|[FP01] Este fluxo se inicia quando o usuário deseja compartilhar uma publicação:<br>1. O usuário clica no ícone de três pontinhos que fica em cima da publicação no lado direito.<br>2. O usuário escolhe onde deseja compartilhar a postagem clicando em “Compartilhar no Facebook” ou em “Compartilhar com o Messenger”.<br>3.O sistema compartilha a publicação selecionada.<br>4.Após isso o usuário faz as edições desejadas e confirma a publicação. Acionando o caso de uso UC06 - Compartilhar publicação.|
|**Fluxo de Exceção**|**[FE01] - Caso o usuário não tenha conexão com a internet, não será possível compartilhar a publicação.|

## Análise da atualização de inspeção realizada
Ao aplicar o método gerencial de reunião(Inspeção) ou seja uma estratégia de verificação,foi possível realizar a avaliação para descobrir defeitos existentes antes do sistema ser testado, definindo assim quais pontos estavam inconsistentes e como foram solucionados.  

**Soluções implementadas:** <br>
- Alteração da utilização de voz passiva para voz ativa em pré-condições nas frases: <br>
O usuário deve estar logado na aplicação, deve ter acesso a internet e deve estar visualizando uma postagem -> O usuário estar logado na aplicação,ter acesso a internet estar visualizando uma postagem <br>
- Evidência de resposta do sistema no fluxo principal:<br>
O sistema compartilha a publicação selecionada.<br>
- Implementação de fluxo de exceção caso o usuário não tenha conexão com a internet :<br>
[FE01] - Caso o usuário não tenha conecção co a internet, não será possível compartilhar a publicação.
- Implementado indicação de requisito não funcional na tabela: <br>
**Tipo de Requisito**: Não Funcional.

## Histórico de Versões

Data|Autor(es)|Descrição|Versão
-|-|-|-
31/03/2018|Maria Luiza e Natália|<p align="justify">Criação do FTF baseado no Moscow</p>|0.1
01/04/2018|Lucas Lermen|<p align="justify">Inserção do FTF na Wiki</p>|0.2
02/04/2018|Maria Luiza e Natália|<p align="justify">Refatoração do FTF</p>|0.3
10/05/2018|Maria Luiza|<p align="justify">Tabela de metodologia</p>|0.4
19/05/2018|Natália Rodrigues|<p align="justify">Adicionando tópicos de Introdução, Objetivos, Resultados e Conclusão</p>|0.5
19/05/2018|Natália Rodrigues|<p align="justify">Modificando apresentação do FTF</p>|0.6
09/06/2018|Maria Luiza|<p align="justify">Adicionando argumentação do FTF</p>|0.7

## Sumário

1. [Introdução](#1-introdução)<br />
1.1. [Propósito](#11-propósito)<br />
1.2. [Escopo](#12-escopo)
2. [Objetivos](#2-objetivos)  
3. [Metodologia](#3-metodologia)<br />
3.1. [Argumentação](#31-argumentação)  
4. [First Things Fisrt](#4-first-things-first)<br/>
5. [Resultados](#5-resultados)
6. [Conclusão](#6-conclusão)

## 1. Introdução

### 1.1. Propósito
<p align="justify">O presente documento tem como finalidade a apresentação da análise feita com o auxílio da técnica de priorização 'First Things First' em cima das funcionalidades do Instagram.</p>

### 1.2. Escopo
<p align="justify">Será apresentada aqui a análise das funcionalidades do Instagram, divididas em módulos, que, inicialmente, não possuem dependências de outras (além das funcionalidades básicas de CRUD), assim como os cálculos de benefício, penalidade, custo e risco relativos a tais funcionalidades, indicados pela técnica de priorização utilizada (FTF).</p>

## 2. Objetivos
<p align="justify">A realização da priorização de requisitos com a técnica do FTF aplicada sobre as funcionalidades do Instagram tem como objetivo o estabelecimento de uma ordem de prioridade em relação à implementação de tais funcionalidades, levando em consideração alguns fatores que impactam na disponibilização delas aos usuários da aplicação.<p/> 

## 3. Metodologia 
<p align="justify">Inicialmente, utilizamos as funcionalidades do <a href="https://github.com/Instagram-Requisitos-2018-1/Instagram/wiki/MoSCoW">Moscow</a> para a realização do FTF. Como o FTF não permite funcionalidades que dependem de outras, fomos analisando uma a uma para deixar somente as que não possuem dependência. Com o objetivo de simplificar a análise, consideramos que o cadastro de usuário (CRUD) já estaria pronto. Na tabela abaixo são apresentadas todas as funcionalidades analisadas e a justificativas por estar ou não na tabela.

|Funcionalidades|Estado|Justificativa
|--|--|--
|**SOCIAL**|||
|Seguir usuários|Permanece||
|Deixar de seguir usuários|Permanece||
|Solicitar autorização para seguir (perfil privado)|Não permanece|Depende de "Seguir usuário"|
|Aprovar solicitação de seguir (perfil privado)|Não permanece|Depende de "Mudar tipo de perfil"|
|Bloquear usuários|Permanece||
|Convidar para o Instagram|Não permanece|Depende de "Associar com outras redes sociais"|
|**PERFIS**|||
|Mudar tipo de perfil|Permanece||
|Visualizar perfis de outros usuários|Permanece||
|Exibir número de seguidores/seguindo|Não permanece|Depende de "Seguir usuário"|
|Exibir número de publicações|Não permanece|Depende de "Postar foto/vídeo"|
|Mostrar publicações arquivadas|Não permanece|Depende de "Arquivar publicação"|
|Mostrar stories arquivados|Não permanece|Depende de "Arquivar stories"|
|Mostrar publicação colocadas em destaque|Não permanece|Depende de "Colocar publicação em destaque"|
|Mostrar publicações que o usuário foi marcado|Não permanece|Depende de "Marcar usuário"|
|Adicionar/Editar autodescrição (Bio)|Permanece||
|Adicionar foto de perfil|Permanece||
|Vincular stories/live|Não permanece|Depende de "Postar stories"|
|Visualizar publicações salvas na coleção|Não permanece|Depende de "Salvar publicação"|
|Denunciar perfil|Permanece||
|Ordenar publicações por ordem cronológica|Não permanece|Depende de "Postar foto/vídeo"|
|Sincronizar com contatos e Facebook|Permanece||
|Mostrar sugestões de amigos|Não permanece||
|Visualizar seguidores em comum|Não permanece|Depende de "Vincular com outras redes sociais" e de "Seguir usuários".|
|Visualizar todos os seguidores|Não permanece|Depende de "Seguir usuário"|
|Visualizar os perfis que o usuário segue|Não permanece|Depende de "Seguir usuário"|
|**PUBLICAÇÃO**|||
|Publicar fotos/vídeos|Permanece||
|Escolher (fotos/vídeos)|Permanece||
|Editar (fotos/vídeos)|Permanece||
|Marcar usuários|Permanece||
|Marcar lugares|Permanece||
|Adicionar hashtags|Permanece||
|Adicionar legenda|Permanece||
|Compartilhar em outras redes sociais|Não permanece|Depende de "Sincronizar com outras redes sociais"|
|Direcionar para site (perfil comercial)|Não permanece|Depende de "Sincronizar com o Facebook"|
|**INTERAÇÃO**|||
|Curtir Publicações|Não permanece|Depende da "Publicação"|
|Compartilhar Publicações|Não permanece|Depende da "Publicação"|
|Comentar Publicações|Não permanece|Depende da "Publicação"|
|Salvar Publicações|Não permanece|Depende da "Publicação"|
|Patrocinar publicações|Não permanece|Depende da "Publicação"|
|Mostrar total de curtidas, visualizações, comentários|Não permanece|Depende da "Publicação"|
|Denunciar publicação|Não permanece|Depende da "Publicação"|
|Copiar link da publicação|Não permanece|Depende da "Publicação"|
|Ativar/Desativar notificação de publicação|Não permanece|Depende da "Publicação"|
|Traduzir publicação|Não permanece|Depende da "Publicação"|
|Arquivar publicação|Não permanece|Depende da "Publicação"|
|Curtir um comentário|Não permanece|Depende da "Publicação"|
|Responder comentário|Não permanece|Depende da "Publicação"|
|**DIRECT**|||
|Mandar mensagens|Permanece||
|Mandar fotos (câmera/galeria)|Permanece||
|Curtir mensagem|Não permanece|Depende de "Mandar mensagens"|
|Ver se a mensagem foi visualizada|Não permanece|Depende de "Mandar mensagens"|
|Ver se a pessoa está digitando|Não permanece|Depende de "Mandar mensagens"|
|Silenciar notificações|Permanece||
|Visualizar os participantes da conversa|Permanece||
|Criar grupos|Permanece||
|Selecionar usuário para iniciar chat|Permanece||
|Receber mensagem de marcação no stories|Não permanece|Depende de "Comentar stories"|
|**STORIES**|||
|Publicar stories|Permanece||
|Personalizar stories|Permanece||
|Permitir visualização dentro de 24h|Permanece||
|Comentar stories|Não permanece|Depende de "Postar stories"|
|Escolher stories favoritos|Não permanece|Depende de "Postar stories"|
|Ver pessoas que visualizaram|Não permanece|Depende de "Postar stories"|
|Selecinar usuários que podem responder stories|Permanece||
|Ocultar stories para usuários|Permanece||
|**LIVE**|||
|Permitir visualização dentro de 24h|Não permanece|Depende da "Stories"|
|Realizar transmissão ao vivo|Não permanece|Depende da "Stories"|
|Comentar lives|Não permanece|Depende da "Stories"|
|Reagir (dar like)|Não permanece|Depende da "Stories"|
|Notificar seguidores|Não permanece|Depende da "Stories"|
|Fazer transmissão compartilhada com mais usuários|Não permanece|Depende da "Stories"|
|Mostrar quem está assistindo a live|Não permanece|Depende da "Stories"|
|Mostrar total de pessoas que estão assistindo|Não permanece|Depende da "Stories"|
|**EXPLORAR**|||
|Pesquisar usuário|Permanece||
|Pesquisar hashtag|Não permanece|Depende da "Publicação"|
|Pesquisar lugar|Permanece||
|Visualizar publicações sugeridas|Não permanece|Depende da "Publicação"|
|Visualizar stories sugeridos|Não permanece|Depende da "Stories"|
|**ATIVIDADE**|||
|Visualizar atividade dos seguidores|Não permanece|Depende de "Seguir usuário" e "Postar foto/vídeo"|
|Visualizar própria atividade|Não permanece|Depende de "Seguir usuário" e "Postar foto/vídeo"|
|Receber notificações|Não permanece|Depende de "Seguir usuário" e "Postar foto/vídeo"|


### 3.1. Argumentação

i(p1): Para a técnica de priorização First Things First é necessário eliminar funcionalidade que são dependentes de outras.<br />
i(p2): Deixar apenas as funcionalidades que não possuem dependência. <br />
i(p3): No caso de postagem, tudo será dependente de “Escolher foto”.<br />
i(p4): Há a necessidade de agrupar as funcionalidades que permitem a postagem.<br />
i(p5): Fica mais fácil pensar nas funcionalidades em um nível mais alto, pois o sistema já existe e as funcionalidades já estão implementadas.<br />

[![](https://uploaddeimagens.com.br/images/001/458/261/original/arg.jpg?1528573607)](https://uploaddeimagens.com.br/images/001/458/261/original/arg.jpg?1528573607)



## 4. First Things First

|ID|Funcionalidades|Benefício Relativo|Penalidade Relativa|Valor Total|Valor %|Custo Relativo|Custo %|Risco Relativo|Risco %|Prioridade|
|--|--|--|--|--|--|--|--|--|--|--|
|**SOCIAL**|||||||||||
|1|Seguir usuários|8|9|25|5|4|2,63|4|2,86|1,23|
|2|Deixar de seguir usuários|6|7|19|3,8|4|2,63|4|2,86|0,94|
|3|Bloquear usuários|4|4|12|2,4|6|3,95|4|2,86|0,45|
|**PERFIL**|||||||||||
|1|Visualizar perfis de outros usuários|9|9|27|5,4|3|1,97|4|2,86|1,59|
|2|Adicionar foto de perfil|6|6|18|3,6|3|1,97|3|2,14|1,18|
|3|Denunciar perfil|6|6|18|3,6|4|2,63|3|2,14|0,97|
|4|Adicionar/Editar autodescrição (Bio)|6|4|16|3,2|5|3,29|3|2,14|0,73|
|5|Mudar tipo de perfil|7|5|19|3,8|6|3,95|4|2,86|0,70|
|6|Sincronizar com contatos e Facebook|5|3|13|2,6|7|4,60|6|4,29|0,39|
|**PUBLICAÇÕES**|||||||||||
|1|Escolher (fotos/vídeos)|9|9|27|5,4|5|3,29|5|3,57|1,06|
|2|Adicionar legenda|6|6|18|3,6|3|1,97|4|2,86|1,05|
|3|Finalizar postagem|9|9|27|5,24|7|4,61|7|5|0,76|
|4|Marcar usuários|5|5|15|3|4|2,63|5|3,57|0,68|
|5|Marcar hashtag|5|3|13|2,6|4|2,63|4|2,86|0,64|
|6|Editar (fotos/vídeos)|8|8|24|4,8|8|5,26|7|5|0,62|
|7|Marcar lugares|5|5|15|3|7|4,60|7|5|0,42|
|**DIRECT**|||||||||||
|1|Selecionar usuário para iniciar chat|4|6|14|2,8|4|2,63|4|2,86|0,69|
|2|Visualizar os participantes da conversa|2|3|7|1,4|3|1,97|3|2,14|0,46|
|3|Mandar mensagens|4|4|12|2,4|5|3,29|6|4,29|0,44|
|4|Criar grupos|2|4|8|1,6|4|2,63|4|2,86|0,40|
|5|Silenciar notificações|2|3|7|1,4|4|2,63|4|2,86|0,35|
|6|Mandar fotos (câmera/galeria)|3|1|7|1,4|6|3,95|7|5|0,22|
|**STORIES**|||||||||||
|1|Permitir visualização dentro de 24 horas|8|8|24|4,8|7|4,60|5|3,57|0,75|
|2|Ocultar stories para usuários|6|4|16|3,2|5|3,29|4|2,86|0,68|
|3|Publicar stories|8|8|24|4,8|7|4,61|7|5|0,68|
|4|Selecionar usuários que podem responder|6|4|16|3,2|6|3,95|4|2,86|0,60|
|5|Personalizar stories|6|7|19|3,8|9|5,92|8|5,71|0,43|
|**EXPLORAR**|||||||||||
|1|Pesquisar usuário|9|9|27|5,4|5|3,29|4|2,86|1,14|
|2|Pesquisar lugar|5|3|13|2,7|7|4,61|6|4,29|0,39|
|**TOTAL**||169|162|500|100|152|100|140|100|

## 5. Resultados
<p align="justify">Ao todo, foram analisadas 29 funcionalidades, divididas em 6 módulos. Cada uma delas recebeu uma atribuição de benefício (agregação de valor), penalidade (perda de valor com a falta da funcionalidade), custo (custo de desenvolvimento) e risco (viabilidade de implementação), o que, pela utilização da técnica fornecida pelo FTF, possibilitou o cálculo da prioridade de cada uma.<p />

## 6. Conclusão
<p align="justify">A realização da técnica 'First Things First' possibilitou a definição de funcionalidades que devem ser priorizadas no que diz respeito à implementação das mesmas. Isso ajudou a equipe a entender fatores que podem influenciar no momento de decisão e planejamento do que deve ser feito primeiro em um sistema e a utilizar uma técnica mais elaborada para definir ordens de prioridade de atendimento de requisitos.<p/>
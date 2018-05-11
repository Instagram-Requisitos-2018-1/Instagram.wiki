## Histórico de Versões

Data|Autor(es)|Descrição|Versão
-|-|-|-
31/03/2018|Maria Luiza e Natália|<p align="justify">Criação do FTF baseado no Moscow</p>|0.1
01/04/2018|Lucas Lermen|<p align="justify">Inserção do FTF na Wiki</p>|0.2
02/04/2018|Maria Luiza e Natália|<p align="justify">Refatoração do FTF</p>|0.3

## Sumário

1. [Introdução](#1-introdução)  
2. [Objetivos](#2-objetivos)  
3. [Metodologia](#3-metodologia)  
4. [RichPicture](#4-richpicture)<br/>
4.1. [Social](#41-social)<br/> 
4.2. [Perfil](#42-perfil)<br />
4.3. [Publicações](#43-publicações)<br />
4.4. [Direct](#44-direct)<br />
4.5. [Stories](#45-stories)<br />
4.6. [Explorar](#46-explorar)<br />
4.7. [Total](#47-total)
5. [Resultados](#5-resultados)
6. [Conclusão](#6-conclusão)

## 1. Introdução
<p align="justify"><p/>

## 2. Objetivos
<p align="justify"><p /> 

## 3. Metodologia 
<p align="justify">Inicialmente, utilizamos as funcionalidades do Moscow para a realização do FTF. Como o FTF não permite funcionalidades que dependem de outras, fomos analisando uma a uma para deixar somente as que não possuem dependência.Com o objetivo de simplificar a análise, consideramos que o cadastro de usuário (CRUD) já estaria pronto. Na tabela abaixo são apresentadas todas as funcionalidades analisadas e a justificativas por estar ou não na tabela.<p />

|Funcionalidades|Estado|Justificativa
|--|--|--
|**SOCIAL**|||
|Seguir usuários|Permanece||
|Deixar de seguir usuários|Permanece||
|Solicitar autorização para seguir (perfil privado)|||
|Aprovar solicitação de seguir (perfil privado)|||
|Bloquear usuários|Permanece||
|Convidar para o Instagram|||
|**PERFIS**|||
|Mudar tipo de perfil|Permanece||
|Visualizar perfis de outros usuários|Permanece||
|Exibir número de seguidores/seguindo|||
|Exibir número de publicações|||
|Mostrar publicações arquivadas|||
|Mostrar stories arquivados|||
|Mostrar publicação colocadas em destaque|||
|Mostrar publicações que o usuário foi marcado|||
|Adicionar/Editar autodescrição (Bio)|Permanece||
|Adicionar foto de perfil|Permanece||
|Vincular stories/live|||
|Visualizar publicações salvas na coleção|||
|Denunciar perfil|Permanece||
|Ordenar publicações por ordem cronológica|||
|Sincronizar com contatos e Facebook|Permanece||
|Mostrar sugestões de amigos|||
|Visualizar seguidores em comum|||
|Visualizar todos os seguidores|||
|Visualizar os perfis que o usuário segue|||
|**PUBLICAÇÃO**|||
|Publicar fotos/vídeos|||
|Escolher (fotos/vídeos)|||
|Editar (fotos/vídeos)|||
|Marcar usuários|||
|Marcar lugares|||
|Adicionar hashtags|||
|Adicionar legenda|||
|Compartilhar em outras redes sociais|||
|Direcionar para site (perfil comercial)|||
|**INTERAÇÃO**|||
|Curtir Publicações|||
|Compartilhar Publicações|||
|Comentar Publicações|||
|Salvar Publicações|||
|Patrocinar publicações|||
|Mostrar total de curtidas, visualizações, comentários|||
|Denunciar publicação|||
|Copiar link da publicação|||
|Ativar/Desativar notificação de publicação|||
|Traduzir publicação|||
|Arquivar publicação|||
|Curtir um comentário|||
|Responder comentário|||
|**DIRECT**|||
|Mandar mensagens|||
|Mandar fotos (câmera/galeria)|||
|Curtir mensagem|||
|Ver se a mensagem foi visualizada|||
|Ver se a pessoa está digitando|||
|Silenciar notificações|||
|Visualizar os participantes da conversa|||
|Criar grupos|||
|Selecionar usuário para iniciar chat|||
|Receber mensagem de marcação no stories|||
|**STORIES**|||
|Publicar stories|||
|Personalizar stories|||
|Permitir visualização dentro de 24h|||
|Comentar stories|||
|Escolher stories favoritos|||
|Ver pessoas que visualizaram|||
|Selecinar usuários que podem responder stories|||
|Ocultar stories para usuários|||
|**LIVE**|||
|Permitir visualização dentro de 24h|||
|Realizar transmissão ao vivo|||
|Comentar lives|||
|Reagir (dar like)|||
|Notificar seguidores|||
|Fazer transmissão compartilhada com mais usuários|||
|Mostrar quem está assistindo a live|||
|Mostrar total de pessoas que estão assistindo|||
|**EXPLORAR**|||
|Pesquisar usuário|||
|Pesquisar hashtag|||
|Pesquisar lugar|||
|Visualizar publicações sugeridas|||
|Visualizar stories sugeridos|||
|**ATIVIDADE**|||
|Visualizar atividade dos seguidores|||
|Visualizar própria atividade|||
|Receber notificações|||

## 4. First Things First

### 4.1. Social

|ID|Funcionalidades|Benefício Relativo|Penalidade Relativa|Valor Total|Valor %|Custo Relativo|Custo %|Risco Relativo|Risco %|Prioridade|
|--|--|--|--|--|--|--|--|--|--|--|
|1|Seguir usuários|8|9|25|5|4|2,63|4|2,86|1,23|
|2|Deixar de seguir usuários|6|7|19|3,8|4|2,63|4|2,86|0,94|
|3|Bloquear usuários|4|4|12|2,4|6|3,95|4|2,86|0,45|

### 4.2. Perfil
|ID|Funcionalidades|Benefício Relativo|Penalidade Relativa|Valor Total|Valor %|Custo Relativo|Custo %|Risco Relativo|Risco %|Prioridade|
|--|--|--|--|--|--|--|--|--|--|--|
|1|Visualizar perfis de outros usuários|9|9|27|5,4|3|1,97|4|2,86|1,59|
|2|Adicionar foto de perfil|6|6|18|3,6|3|1,97|3|2,14|1,18|
|3|Denunciar perfil|6|6|18|3,6|4|2,63|3|2,14|0,97|
|4|Adicionar/Editar autodescrição (Bio)|6|4|16|3,2|5|3,29|3|2,14|0,73|
|5|Mudar tipo de perfil|7|5|19|3,8|6|3,95|4|2,86|0,70|
|6|Sincronizar com contatos e Facebook|5|3|13|2,6|7|4,60|6|4,29|0,39|

### 4.3. Publicações
|ID|Funcionalidades|Benefício Relativo|Penalidade Relativa|Valor Total|Valor %|Custo Relativo|Custo %|Risco Relativo|Risco %|Prioridade|
|--|--|--|--|--|--|--|--|--|--|--|
|1|Escolher (fotos/vídeos)|9|9|27|5,4|5|3,29|5|3,57|1,06|
|2|Adicionar legenda|6|6|18|3,6|3|1,97|4|2,86|1,05|
|3|Finalizar postagem|9|9|27|5,24|7|4,61|7|5|0,76|
|4|Marcar usuários|5|5|15|3|4|2,63|5|3,57|0,68|
|5|Marcar hashtag|5|3|13|2,6|4|2,63|4|2,86|0,64|
|6|Editar (fotos/vídeos)|8|8|24|4,8|8|5,26|7|5|0,62|
|7|Marcar lugares|5|5|15|3|7|4,60|7|5|0,42|

### 4.4. Direct
|ID|Funcionalidades|Benefício Relativo|Penalidade Relativa|Valor Total|Valor %|Custo Relativo|Custo %|Risco Relativo|Risco %|Prioridade|
|--|--|--|--|--|--|--|--|--|--|--|
|1|Selecionar usuário para iniciar chat|4|6|14|2,8|4|2,63|4|2,86|0,69|
|2|Visualizar os participantes da conversa|2|3|7|1,4|3|1,97|3|2,14|0,46|
|3|Mandar mensagens|4|4|12|2,4|5|3,29|6|4,29|0,44|
|4|Criar grupos|2|4|8|1,6|4|2,63|4|2,86|0,40|
|5|Silenciar notificações|2|3|7|1,4|4|2,63|4|2,86|0,35|
|6|Mandar fotos (câmera/galeria)|3|1|7|1,4|6|3,95|7|5|0,22|

### 4.5. Stories
|ID|Funcionalidades|Benefício Relativo|Penalidade Relativa|Valor Total|Valor %|Custo Relativo|Custo %|Risco Relativo|Risco %|Prioridade|
|--|--|--|--|--|--|--|--|--|--|--|
|1|Permitir visualização dentro de 24 horas|8|8|24|4,8|7|4,60|5|3,57|0,75|
|2|Ocultar stories para usuários|6|4|16|3,2|5|3,29|4|2,86|0,68|
|3|Publicar stories|8|8|24|4,8|7|4,61|7|5|0,68|
|4|Selecionar usuários que podem responder|6|4|16|3,2|6|3,95|4|2,86|0,60|
|5|Personalizar stories|6|7|19|3,8|9|5,92|8|5,71|0,43|

### 4.6. Explorar
|ID|Funcionalidades|Benefício Relativo|Penalidade Relativa|Valor Total|Valor %|Custo Relativo|Custo %|Risco Relativo|Risco %|Prioridade|
|--|--|--|--|--|--|--|--|--|--|--|
|1|Pesquisar usuário|9|9|27|5,4|5|3,29|4|2,86|1,14|
|2|Pesquisar lugar|5|3|13|2,7|7|4,61|6|4,29|0,39|

### 4.7. Total
|Benefício Relativo|Penalidade Relativa|Valor Total|Valor %|Custo Relativo|Custo %|Risco Relativo|Risco %|
|--|--|--|--|--|--|--|--|
|169|162|500|100|152|100|140|100|

## 5. Resultados
<p align="justify"><p />

## 6. Conclusão
<p align="justify"><p />
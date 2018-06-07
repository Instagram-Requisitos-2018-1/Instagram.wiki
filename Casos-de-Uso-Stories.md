# Casos de Uso - Stories

## Diagrama

![imagem](http://uploaddeimagens.com.br/images/001/386/973/original/Casos_de_Uso_-_Stories.png?1524572691)

## Especificação de casos de uso
#### Sumário
- [UC01 - Publicar Stories](https://github.com/Instagram-Requisitos-2018-1/Instagram/wiki/Casos-de-Uso-Stories#uc01---publicar-stories)
- [UC02 - Enviar Stories](https://github.com/Instagram-Requisitos-2018-1/Instagram/wiki/Casos-de-Uso-Stories#uc02---enviar-stories)
- [UC03 - Capturar Foto/Vídeo](https://github.com/Instagram-Requisitos-2018-1/Instagram/wiki/Casos-de-Uso-Stories#uc03---capturar-fotov%C3%ADdeo)
- [UC04 - Selecionar Foto/Vídeo da Galeria](https://github.com/Instagram-Requisitos-2018-1/Instagram/wiki/Casos-de-Uso-Stories#uc04---selecionar-fotov%C3%ADdeo-da-galeria)
- [UC05 - Tirar Foto/Vídeo](https://github.com/Instagram-Requisitos-2018-1/Instagram/wiki/Casos-de-Uso-Stories#uc05---tirar-fotov%C3%ADdeo)
- [UC06 - Personalizar Foto/Vídeo](https://github.com/Instagram-Requisitos-2018-1/Instagram/wiki/Casos-de-Uso-Stories#uc06---personalizar-fotov%C3%ADdeo)
- [UC07 - Salvar Foto/Vídeo na Galeria](https://github.com/Instagram-Requisitos-2018-1/Instagram/wiki/Casos-de-Uso-Stories#uc07---salvar-fotov%C3%ADdeo-na-galeria)
- [UC08 - Visualizar Stories Publicado](https://github.com/Instagram-Requisitos-2018-1/Instagram/wiki/Casos-de-Uso-Stories#uc08---visualizar-stories-publicado)
- [UC09 - Ver Quem Visualizou Stories Publicado](https://github.com/Instagram-Requisitos-2018-1/Instagram/wiki/Casos-de-Uso-Stories#uc09---ver-quem-visualizou-stories-publicado)
- [UC10 - Destacar Stories Publicado](https://github.com/Instagram-Requisitos-2018-1/Instagram/wiki/Casos-de-Uso-Stories#uc10---destacar-stories-publicado)
- [UC11 - Compartilhar Stories Publicado Como Publicação](https://github.com/Instagram-Requisitos-2018-1/Instagram/wiki/Casos-de-Uso-Stories#uc11---compartilhar-stories-publicado-como-publica%C3%A7%C3%A3o)
- [UC12 - Enviar Stories Publicado](https://github.com/Instagram-Requisitos-2018-1/Instagram/wiki/Casos-de-Uso-Stories#uc12---enviar-stories-publicado)
- [UC13 - Excluir Stories Publicado](https://github.com/Instagram-Requisitos-2018-1/Instagram/wiki/Casos-de-Uso-Stories#uc13---excluir-stories-publicado)
- [UC14 - Visualizar Stories](https://github.com/Instagram-Requisitos-2018-1/Instagram/wiki/Casos-de-Uso-Stories#uc14---visualizar-stories)
- [UC15 - Compartilhar Stories (Via Direct)](https://github.com/Instagram-Requisitos-2018-1/Instagram/wiki/Casos-de-Uso-Stories#uc15---compartilhar-stories-via-direct)
- [UC16 - Responder Stories (Via Direct)](https://github.com/Instagram-Requisitos-2018-1/Instagram/wiki/Casos-de-Uso-Stories#uc16---responder-stories-via-direct)
- [UC17 - Denunciar Stories](https://github.com/Instagram-Requisitos-2018-1/Instagram/wiki/Casos-de-Uso-Stories#uc17---denunciar-stories)
- [UC18 - Visualizar Arquivo de Stories](https://github.com/Instagram-Requisitos-2018-1/Instagram/wiki/Casos-de-Uso-Stories#uc18---visualizar-arquivo-de-stories)
- [UC19 - Permitir Respostas aos Stories](https://github.com/Instagram-Requisitos-2018-1/Instagram/wiki/Casos-de-Uso-Stories#uc19---permitir-respostas-aos-stories)
- [UC20 - Ocultar Stories Para Usuários](https://github.com/Instagram-Requisitos-2018-1/Instagram/wiki/Casos-de-Uso-Stories#uc20---ocultar-stories-para-usu%C3%A1rios)
----------------------------------------------------------------------------------------------------------------
#### Sumário - Atualização de acordo com Registro de inspeção
- [UC01 - Publicar Stories - Atualização](#uc01---publicar-stories---atualização)
- [UC06 - Personalizar Foto/Vídeo - Atualização](#uc06---personalizar-foto/video-login---atualização)
- [UC08 -  Visualizar Stories Publicado - Atualização](#uc08---visualizar-stories---atualização)

## UC01 - Publicar Stories
|||
|--|--|
|**Descrição**|	Este caso de uso permite ao usuário publicar um stories.|
|**Atores**|Usuário|
|**Pré-condições**|O usuário deve estar logado na aplicação e ter conexão com a internet|
|**Pós-condições**|O usuário deverá ter um stories publicado|
|**Fluxo principal**|1. O usuário captura uma foto/vídeo [UC03]<br>2. O usuário clica em “Sua história”  no canto inferior esquerdo da página<br>3. Stories é publicado [FE01]|
|**Fluxo de exceção**|**FE01 - Conexão com a Internet**<br>Se não houver conexão com a internet, o sistema deverá mostrar uma mensagem de erro|

## UC02 - Enviar Stories
|||
|--|--|
|**Descrição**|Este caso de uso permite ao usuário enviar um stories a outro(s) usuário(s)|
|**Atores**|Usuário|
|**Pré-condições**|O usuário deve estar logado na aplicação|
|**Pós-condições**|O usuário deverá ter enviado um stories a outro(s) usuário(s)|
|**Fluxo principal**|1. O usuário captura uma foto/vídeo [UC03]<br>2. O usuário clica em “Enviar para” no canto inferior direito da página<br>3. O usuário seleciona para quem ele deseja enviar o stories [FA01][FA02]<br>4. O usuário clica em “Concluir” [FE01]<br>5. Stories é enviado|


## UC03 - Capturar Foto/Vídeo
|||
|--|--|
|**Descrição**|Este caso de uso permite ao usuário capturar uma foto/vídeo para o Stories|
|**Atores**|Usuário|
|**Pré-condições**|O usuário deve estar logado na aplicação|
|**Pós-condições**|O usuário deve ter capturado uma foto/vídeo|
|**Fluxo principal**|1. O usuário entra na página de captura de foto/vídeo para stories<br>2. Usuário captura uma foto/vídeo [FA01][FA02][FA04]<br>3. Foto/vídeo capturado fica disponível para usuário [FA03][FA04]|
|**Fluxos Alternativos**|**FA01 - Selecionar Foto/Vídeo da Galeria** [UC04]<br>**FA02 - Tirar Foto/Vídeo** [UC05]<br>**FA03 - Personalizar Foto/Vídeo** [UC06]<br>**FA04 - Salvar Foto/Vídeo na Galeria** [UC07]|

## UC04 - Selecionar Foto/Vídeo da Galeria
|||
|--|--|
|**Descrição**|Este caso de uso permite ao usuário selecionar uma foto/vídeo para o stories a partir da sua galeria|
|**Atores**|Usuário|
|**Pré-condições**|O usuário deve estar logado na aplicação e deve ter ao menos uma foto/vídeo na galeria para ser selecionada|
|**Pós-condições**|O usuário deve ter uma foto/vídeo da sua galeria disponível|
|**Fluxo principal**|1. O usuário clica no ícone de galeria no canto inferior esquerdo da página<br>2. O usuário seleciona pasta onde deseja procurar foto/vídeo<br>3. O usuário seleciona foto/vídeo<br>4. Foto/Vídeo fica disponível para usuário|

## UC05 - Tirar Foto/Vídeo
|||
|--|--|
|**Descrição**|Este caso de uso permite ao usuário tirar uma foto ou gravar um vídeo, utilizando a câmera do seu celular, para o stories|
|**Atores**|Usuário|
|**Pré-condições**|O usuário deve estar logado na aplicação|
|**Pós-condições**|O usuário deve ter uma foto/vídeo disponível|
|**Fluxo principal**|1. O usuário clica no botão redondo na parte inferior da página para tirar uma foto ou pressiona o mesmo para gravar um vídeo<br>2. Foto/vídeo fica disponível para usuário|

## UC06 - Personalizar Foto/Vídeo
|||
|--|--|
|**Descrição**|Este caso de uso permite ao usuário personalizar foto/vídeo capturado para stories|
|**Atores**|Usuário|
|**Pré-condições**|O usuário deve estar logado na aplicação e deve ter capturado uma foto/vídeo|
|**Pós-condições**|O usuário deverá ter personalizado a foto/vídeo capturado|
|**Fluxo principal**|1. O usuário pode clicar no ícone de adesivos para adicionar à foto/vídeo adesivos, localizações, enquetes, gifs, hashtags, datas, temperaturas e/ou fotos<br>2. O usuário pode clicar no ícone de texto ou em qualquer parte da foto/vídeo para adicionar textos<br>3. O usuário pode escolher uma cor para o texto<br>4. O usuário pode aumentar ou diminuir o texto<br>5. O usuário pode mudar o estilo do texto<br>6. O usuário pode escolher o posicionamento do texto<br>7. O usuário pode adicionar o texto<br>8. O usuário pode mover e redimensionar itens adicionados na foto/vídeo<br>9. O usuário pode mover itens adicionados para a lixeira para removê-los<br>10. O usuário pode escolher um efeito para a foto/vídeo<br>11. O usuário conclui e personalização|

## UC07 - Salvar Foto/Vídeo na Galeria
|||
|--|--|
|**Descrição**|Este caso de uso permite ao usuário salvar foto/vídeo capturado para stories na galeria|
|**Atores**|Usuário|
|**Pré-condições**|O usuário deve estar logado na aplicação e deve ter capturado uma foto/vídeo|
|**Pós-condições**|O usuário deverá a foto/vídeo capturado salvo na sua galeria|
|**Fluxo principal**|1. O usuário clica em “Salvar” no canto inferior direito da página<br>2. Foto/vídeo é salvo na galeria|

## UC08 - Visualizar Stories Publicado
|||
|--|--|
|**Descrição**|Este caso de uso permite ao usuário visualizar seus stories publicados nas últimas 24h|
|**Atores**|Usuário|
|**Pré-condições**|O usuário deve estar logado na aplicação e deve ter publicado um stories|
|**Pós-condições**|O usuário deverá ter visualizado os stories publicados nas últimas 24h|
|**Fluxo principal**|1. O usuário clica no ícone de stories, na página inicial ou no seu perfil<br>2. O usuário visualiza seus stories publicados nas últimas 24h [FA01][FA02][FA03][FA04][FA05]|
|**Fluxos Alternativos**|**FA01 - Ver Quem Visualizou Stories Publicado** [UC09]<br>**FA02 - Destacar Stories Publicado** [UC10]<br>**FA03 - Compartilhar Stories Publicado Como Publicação** [UC11]<br>**FA04 - Enviar Stories Publicado** [UC12]<br>**FA05 - Excluir Stories Publicado** [UC13]|

## UC09 - Ver Quem Visualizou Stories Publicado
|||
|--|--|
|**Descrição**|Este caso de uso permite ao usuário ver quem visualizou stories publicado|
|**Atores**|Usuário|
|**Pré-condições**|O usuário deve estar logado na aplicação e deve ter visualizado um stories publicado.|
|**Pós-condições**|O usuário deverá ter visto quem visualizou seu stories|
|**Fluxo principal**|1. O usuário navega até stories desejado<br>3. O usuário clica em “Visualizado por…” no canto inferior esquerdo da página<br>4. O usuário vê quem visualizou seu stories|


## UC10 - Destacar Stories Publicado
|||
|--|--|
|**Descrição**|Este caso de uso permite ao usuário destacar um stories publicado|
|**Atores**|Usuário|
|**Pré-condições**|O usuário deve estar logado na aplicação, deve ter visualizado um stories publicado e deve ter conexão com a internet|
|**Pós-condições**|O usuário deverá ter o stories destacado, visível no seu perfil pelo tempo desejado por ele|
|**Fluxo principal**|1. O usuário navega até stories desejado<br>2. O usuário clica em “Destacar” no canto inferior esquerdo da página<br>3. O usuário seleciona o destaque que quer colocar o stories ou cria um novo destaque [FE01]<br>4. O stories é colocado no destaque selecionado<br>5. O stories fica disponível no perfil do usuário|
|**Fluxo de exceção**|**FE01 - Conexão com a Internet**<br>Se não houver conexão com a internet, o sistema deverá mostrar uma mensagem de erro|

## UC11 - Compartilhar Stories Publicado Como Publicação
|||
|--|--|
|**Descrição**|Este caso de uso permite ao usuário compartilhar um stories publicado como publicação no seu perfil|
|**Atores**|Usuário|
|**Pré-condições**|O usuário deve estar logado na aplicação, deve ter visualizado um stories publicado e deve ter conexão com a internet.|
|**Pós-condições**|O usuário deverá ter o stories compartilhado como uma publicação no seu perfil|
|**Fluxo principal**|1. O usuário navega até stories desejado<br>2. O usuário clica em “Mais” no canto inferior direito da página<br>3. O usuário clica em “Compartilhar como publicação…” [FE01]<br>4. O usuário publica stories em seu perfil|
|**Fluxo de exceção**|**FE01 - Conexão com a Internet**<br>Se não houver conexão com a internet, o sistema deverá mostrar uma mensagem de erro|

## UC12 - Enviar Stories Publicado
|||
|--|--|
|**Descrição**|Este caso de uso permite ao usuário enviar um stories publicado como mensagem pelo direct|
|**Atores**|Usuário|
|**Pré-condições**|O usuário deve estar logado na aplicação, deve ter visualizado um stories publicado e deve ter conexão com a internet|
|**Pós-condições**|O usuário deverá ter o enviado aos usuários que ele selecionar como mensagem no chat do direct|
|**Fluxo principal**|1. O usuário navega até stories desejado<br>2. O usuário clica em “Mais” no canto inferior direito da página<br>3. O usuário clica em “Enviar para…”<br>4. O usuário seleciona para quem ele deseja enviar stories<br>5. O usuário clica em “Enviar” [FE01]<br>6. Stories é enviado como mensagem no chat do direct para usuários selecionados|
|**Fluxo de exceção**|**FE01 - Conexão com a Internet**<br>Se não houver conexão com a internet, o sistema deverá mostrar uma mensagem de erro|

## UC13 - Excluir Stories Publicado
|||
|--|--|
|**Descrição**|Este caso de uso permite ao usuário excluir um stories publicado.|
|**Atores**|Usuário|
|**Pré-condições**|O usuário deve estar logado na aplicação, deve ter visualizado um stories publicado e deve ter conexão com a internet.
|**Pós-condições**|O usuário deverá ter o stories excluído.|
|**Fluxo principal**|1. O usuário navega até stories desejado<br>2. O usuário clica em “Mais” no canto inferior direito da página<br>3. O usuário clica em “Excluir”<br>4. O usuário confirma a exlcusão [FE01]<br>5. Stories é excluído|
|**Fluxo de exceção**|**FE01 - Conexão com a Internet**<br>Se não houver conexão com a internet, o sistema deverá mostrar uma mensagem de erro|

## UC14 - Visualizar Stories
|||
|--|--|
|**Descrição**|Este caso de uso permite ao usuário visualizar stories publicados por outro usuário|
|**Atores**|Usuário|
|**Pré-condições**|O usuário deve estar logado na aplicação e deve ter conexão com a internet|
|**Pós-condições**|O usuário deverá ter denunciado o stories de outro usuário|
|**Fluxo principal**|1. O usuário clica no ícone de stories do outro usuário<br>2. O usuário visualiza stories [FE01][FA01][FA02][FA03]|
|**Fluxos Alternativos**|**FA01 - Compartilhar Stories (Via Direct)** [UC15]<br>**FA02 - Responder Stories (Via Direct)** [UC16]<br>**FA03 - Denunciar Stories** [UC17]| 
|**Fluxo de exceção**|**FE01 - Conexão com a Internet**<br>Se não houver conexão com a internet, o sistema deverá mostrar uma mensagem de erro|

## UC15 - Compartilhar Stories (Via Direct)
|||
|--|--|
|**Descrição**|Este caso de uso permite ao usuário compartilhar um stories com outro(s) usuário(s) como mensagem pelo direct|
|**Atores**|Usuário|
|**Pré-condições**|O usuário deve estar logado na aplicação, deve ter visualizado stories e deve ter conexão com a internet|
|**Pós-condições**|O usuário deverá ter compartilhado stories com outro(s) usuário(s) como mensagem pelo direct|
|**Fluxo principal**|1. O usuário navega até o stories desejado<br>2. O usuário clica no ícone de compartilhar<br>3. O usuário seleciona com quem ele deseja compartilhar stories<br>4. O usuário clica em “Enviar” [FE01]<br>5. Stories é compartilhado como mensagem no chat do direct|
|**Fluxo de exceção**|**FE01 - Conexão com a Internet**<br>Se não houver conexão com a internet, o sistema deverá mostrar uma mensagem de erro|

## UC16 - Responder Stories (Via Direct)
|||
|--|--|
|**Descrição**|Este caso de uso permite ao usuário responder um stories de outro usuário com mensagem pelo direct|
|**Atores**|Usuário|
|**Pré-condições**|O usuário deve estar logado na aplicação, deve ter visualizado stories e deve ter conexão com a internet|
|**Pós-condições**|O usuário deverá ter respondido o stories do outro usuário como mensagem pelo direct|
|**Fluxo principal**|1. O usuário navega até stories desejado<br>2. O usuário clica em “Escrever uma mensagem...”<br>3. O usuário escreve a mensagem<br>4. O usuário clica em “Enviar” para responder stories [FE01]<br>5. Stories é respondido e mensagem é enviada no direct do usuário autor do stories|
|**Fluxo de exceção**|**FE01 - Conexão com a Internet**<br>Se não houver conexão com a internet, o sistema deverá mostrar uma mensagem de erro|

## UC17 - Denunciar Stories
|||
|--|--|
|**Descrição**|Este caso de uso permite ao usuário denunciar um stories de outro usuário.|
|**Atores**|Usuário|
|**Pré-condições**|O usuário deve estar logado na aplicação, deve ter visualizado stories e deve ter conexão com a internet.|
|**Pós-condições**|O usuário deverá ter denunciado o stories de outro usuário|
|**Fluxo principal**|1. O usuário navega até stories desejado<br>2. O usuário clica no ícone de opções no canto inferior direito da página<br>3. O usuário clica em “Denunciar...” [FE01]<br>4. O usuário seleciona motivo da denúncia<br>5. Stories é denunciado|
|**Fluxo de exceção**|**FE01 - Conexão com a Internet**<br>Se não houver conexão com a internet, o sistema deverá mostrar uma mensagem de erro|

## UC18 - Visualizar Arquivo de Stories
|||
|--|--|
|**Descrição**|Este caso de uso permite ao usuário visualizar seu arquivo de stories publicados.|
|**Atores**|Usuário|
|**Pré-condições**|O usuário deve estar logado na aplicação e deve ter conexão com a internet|
|**Pós-condições**|O usuário deverá ter visualizado seu arquivo de stories publicados|
|**Fluxo principal**|1. O usuário clica no ícone de arquivo (relógio) na parte superior da página do seu perfil<br>2. O usuário é redirecionado para a página de arquivos<br>3. O usuário seleciona a opção “Arquivo de histórias” na parte superior da página<br>4. O usuário visualiza todos os seus stories já publicados [FE01]|
|**Fluxo de exceção**|**FE01 - Conexão com a Internet**<br>Se não houver conexão com a internet, o sistema deverá mostrar uma mensagem de erro|

## UC19 - Permitir Respostas aos Stories
|||
|--|--|
|**Descrição**|Este caso de uso permite ao usuário permitir respostas aos seus stories|
|**Atores**|Usuário|
|**Pré-condições**|O usuário deve estar logado na aplicação e deve ter conexão com a internet|
|**Pós-condições**|O usuário deverá ter permitido respostas aos seus stories.|
|**Fluxo principal**|1. O usuário entra nas configurações de stories<br>2. O usuário seleciona opção de permissão de respostas aos stories (seus seguidores, seguidores que ele também segue e desativado) [FE01]|
|**Fluxo de exceção**|**FE01 - Conexão com a Internet**<br>Se não houver conexão com a internet, o sistema deverá mostrar uma mensagem de erro|

## UC20 - Ocultar Stories Para Usuários
|||
|--|--|
|**Descrição**|Este caso de uso permite ao usuário ocultar seus stories a outro(s) usuário(s)|
|**Atores**|Usuário|
|**Pré-condições**|O usuário deve estar logado na aplicação e deve ter conexão com a internet|
|**Pós-condições**|O usuário deverá ter ocultado seus stories para outro(s) usuário(s), selecionado(s) por ele|
|**Fluxo principal**|1. O usuário entra nas configurações de stories<br>2. O usuário clica em “Ocultar história de” [FE01]<br>3. O usuário seleciona para quem ele quer ocultar seus stories|
|**Fluxo de exceção**|**FE01 - Conexão com a Internet**<br>Se não houver conexão com a internet, o sistema deverá mostrar uma mensagem de erro|

----------------------------------------------------------------------------------------------------------------

## Evolução baseado no Registro de Inspeção
## UC01 - Publicar Stories - Atualização
|||
|--|--|
|**Descrição**|	Este caso de uso permite ao usuário publicar um stories.|
|**Tipo de Requisito**|Não Funcional|
|**Atores**|Usuário|
|**Pré-condições**|O usuário estar logado na aplicação e ter conexão com a internet|
|**Pós-condições**|O usuário recebe como resposta da aplicação a postagem do storie realizado|
|**Fluxo principal**|1. O usuário captura uma foto/vídeo [UC03]<br>2. O usuário clica em “Sua história”  no canto inferior esquerdo da página<br>3. Usuário tem a possibilidade de editar a foto/vídeo<br>4. Stories é publicado pelo usuário[FE01]|
|**Fluxo de exceção**|**FE01 - Conexão com a Internet**<br>Caso o usuário não possua conexão com a internet, o sistema deverá mostrar uma mensagem de erro|

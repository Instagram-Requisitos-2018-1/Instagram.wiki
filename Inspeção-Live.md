## [UC01 - Realizar transmisão ao vivo](https://github.com/Instagram-Requisitos-2018-1/Instagram/wiki/Casos-de-Uso-Transmiss%C3%A3o-ao-vivo#uc01---realizar-transmiss%C3%A3o-ao-vivo)

### **UC01 - Realizar transmissão ao vivo**
|||
|--|--|
|**Descrição**| Esta funcionalidade é responsável por iniciar uma transmissão ao vivo na aplicação.|
|**Atores**|Usuário|
|**Pré-condições**|Usuário deve estar logado na aplicação <br> Usuário deve estar conectado à internet|
|**Pós-condições**|Transmissão é iniciada<br>Seguidores são notificados<br> Transmissão aparece na parte superior do feed|
|**Fluxo principal**|  Este fluxo se inicia quando o usuário deseja iniciar uma transmissão ao vivo:<br>O Usuário deve clicar no ícone da câmera no canto superior esquerdo**[FA01]**<br>Usuário deve clicar em Live<br>Usuário deve clicar em "Iniciar vídeo ao vivo"**[FE01]**|
|**Fluxo Alternativo**|**[FA01]**Este fluxo se inicia quando o usuário deseja iniciar uma transmissão ao vivo:<br>Usuário deve deslizar para a direita quando se encontra no feed;<br>Usuário deve clicar em Live<br>Usuário deve clicar em &quot;Iniciar vídeo ao vivo&quot;**[FE01]**|
|**Fluxo de exceção**|**[FE01] Verificação de conexão à internet**<br>No passo 3 de ambos os fluxos, a aplicação verificará se o usuário está conectado a internet, se não, o sistema não permitirá o início da transmissão ao vivo|

### Registro da Inspeção
[![](https://raw.githubusercontent.com/Instagram-Requisitos-2018-1/Instagram/master/images/inspecao/Registro%20de%20inspe%C3%A7%C3%A3o%20-%20Transmiss%C3%A3o%20ao%20vivo/Registro%20de%20inspe%C3%A7%C3%A3o%20-%20Transmiss%C3%A3o%20ao%20vivo-01.jpg)](https://raw.githubusercontent.com/Instagram-Requisitos-2018-1/Instagram/master/images/inspecao/Registro%20de%20inspe%C3%A7%C3%A3o%20-%20Transmiss%C3%A3o%20ao%20vivo/Registro%20de%20inspe%C3%A7%C3%A3o%20-%20Transmiss%C3%A3o%20ao%20vivo-01.jpg)

### Medição da Inspeção
[![](https://raw.githubusercontent.com/Instagram-Requisitos-2018-1/Instagram/master/images/inspecao/Medi%C3%A7%C3%A3o%20da%20Inspe%C3%A7%C3%A3o%20%20-%20Transmiss%C3%A3o%20ao%20vivo/Medi%C3%A7%C3%A3o%20da%20Inspe%C3%A7%C3%A3o%20%20-%20Transmiss%C3%A3o%20ao%20vivo-1.jpg)](https://raw.githubusercontent.com/Instagram-Requisitos-2018-1/Instagram/master/images/inspecao/Medi%C3%A7%C3%A3o%20da%20Inspe%C3%A7%C3%A3o%20%20-%20Transmiss%C3%A3o%20ao%20vivo/Medi%C3%A7%C3%A3o%20da%20Inspe%C3%A7%C3%A3o%20%20-%20Transmiss%C3%A3o%20ao%20vivo-1.jpg)
----------------------------------------------------------------------------------------------------------------

## [UC02 - Vizualizar transmissão ao vivo](https://github.com/Instagram-Requisitos-2018-1/Instagram/wiki/Casos-de-Uso-Transmiss%C3%A3o-ao-vivo#uc02---visualizar-transmiss%C3%A3o-ao-vivo)

### **UC02 - Visualizar transmissão ao vivo**
|||
|--|--|
|**Descrição**| Esta funcionalidade é realizada quando o usuário deseja visualizar uma transmissão ao vivo de outro usuário.|
|**Atores**|Usuário|
|**Pré-condições**|Usuário deve estar logado na aplicação<br> Usuário deve estar conectado à internet|
|**Pós-condições**|O usuário conseguirá assistir a transmissão ao vivo de outro usuário|
|**Fluxo principal**| **[FP01]** Este fluxo se inicia quando o usuário deseja visualizar uma transmissão ao vivo:<br> Usuário visualiza na parte superior do feed que algum usuário está realizando uma transmissão ao vivo<br> Usuário clica na foto do perfil do usuário que está realizando a transmissão**[FE01]**<br> Usuário começa a assistir a transmissão ao vivo|
|**Fluxo Alternativo**|<b>[FA01] Usuário recebe notificação de início de transmissão ao vivo</b><br>No passo 1 do fluxo principal o usuário recebe notificação de início de transmissão ao vivo de um usuário que ele segue, clica nessa notificação e é direcionado para transmissão ao vivo retornando para o fluxo principal no passo 3|
|**Fluxo de exceção**|**[FE01] Verificação de conexão à internet** <br>No passo 2 de ambos os fluxos, a aplicação verificará se o usuário está conectado a internet, se não, o sistema não permitirá a visualização da transmissão ao vivo|

### Registro da Inspeção
[![](https://raw.githubusercontent.com/Instagram-Requisitos-2018-1/Instagram/master/images/inspecao/Registro%20de%20inspe%C3%A7%C3%A3o%20-%20Transmiss%C3%A3o%20ao%20vivo/Registro%20de%20inspe%C3%A7%C3%A3o%20-%20Transmiss%C3%A3o%20ao%20vivo-02.jpg)](https://raw.githubusercontent.com/Instagram-Requisitos-2018-1/Instagram/master/images/inspecao/Registro%20de%20inspe%C3%A7%C3%A3o%20-%20Transmiss%C3%A3o%20ao%20vivo/Registro%20de%20inspe%C3%A7%C3%A3o%20-%20Transmiss%C3%A3o%20ao%20vivo-02.jpg)

### Medição da Inspeção
[![](https://raw.githubusercontent.com/Instagram-Requisitos-2018-1/Instagram/master/images/inspecao/Medi%C3%A7%C3%A3o%20da%20Inspe%C3%A7%C3%A3o%20%20-%20Transmiss%C3%A3o%20ao%20vivo/Medi%C3%A7%C3%A3o%20da%20Inspe%C3%A7%C3%A3o%20%20-%20Transmiss%C3%A3o%20ao%20vivo-2.jpg)](https://raw.githubusercontent.com/Instagram-Requisitos-2018-1/Instagram/master/images/inspecao/Medi%C3%A7%C3%A3o%20da%20Inspe%C3%A7%C3%A3o%20%20-%20Transmiss%C3%A3o%20ao%20vivo/Medi%C3%A7%C3%A3o%20da%20Inspe%C3%A7%C3%A3o%20%20-%20Transmiss%C3%A3o%20ao%20vivo-2.jpg)
----------------------------------------------------------------------------------------------------------------
## [UC10 - Fazer transmissão compartilhada com outros usuários](https://github.com/Instagram-Requisitos-2018-1/Instagram/wiki/Casos-de-Uso-Transmiss%C3%A3o-ao-vivo#uc10----fazer-transmiss%C3%A3o-compartilhada-com-outros-usu%C3%A1rios)


### **UC10 -  Fazer transmissão compartilhada com outros usuários**
|||
|--|--|
|**Descrição**|Esta funcionalidade é responsável por iniciar uma transmissão ao vivo com outro usuário na aplicação.|
|**Atores**|Usuário|
|**Pré-condições**| Usuário deve estar logado na aplicação<br> Usuário deve estar conectado à internet<br> Usuário deve ter iniciado uma transmissão ao vivo<br> Deve ter algum usuário visualizando a transmissão ao vivo|
|**Pós-condições**|Será feita uma transmissão ao vivo em conjunto com o usuário convidado|
|**Fluxo principal**|Este fluxo se inicia quando o usuário deseja iniciar uma transmissão ao vivo com outro usuário:<br> O Usuário deve clicar no ícone da câmera no canto superior esquerdo<br> Usuário deve clicar em Live<br> Usuário deve clicar em &quot;Iniciar vídeo ao vivo&quot;**[FE01]**<br> Usuário deve clicar no ícone com dois emojis<br>  Usuário deve selecionar o usuário que deseja convidar, esse usuário convidado deve estar visualizando a transmissão ao vivo<br> Usuário convidado aceita o convite<br> A tela é dividida|
|**Fluxo Alternativo**|Usuário deve deslizar para a direita quando se encontra no feed;<br> Usuário deve clicar em Live<br> Usuário deve clicar em &quot;Iniciar vídeo ao vivo&quot;**[FE01]**<br> Usuário deve clicar no ícone com dois emojis<br> Usuário deve selecionar o usuário que deseja convidar, esse usuário convidado deve estar visualizando a transmissão ao vivo<br> Usuário convidado recusa o convite<br> Usuário será informado do declínio do convite|
|**Fluxo de exceção**|**[FE01] Verificação de conexão à internet**<br>No passo 3 de ambos os fluxos, a aplicação verificará se o usuário está conectado a internet, se não, o sistema não permitirá o início da transmissão ao vivo<br>***[FE02] Usuário convidado recusa o convite**<br> No passo 6, o convidado recusa o convite e o usuário que convidou é informado do declínio do convite|

### Registro da Inspeção
[![](https://raw.githubusercontent.com/Instagram-Requisitos-2018-1/Instagram/master/images/inspecao/Registro%20de%20inspe%C3%A7%C3%A3o%20-%20Transmiss%C3%A3o%20ao%20vivo/Registro%20de%20inspe%C3%A7%C3%A3o%20-%20Transmiss%C3%A3o%20ao%20vivo-03.jpg)](https://raw.githubusercontent.com/Instagram-Requisitos-2018-1/Instagram/master/images/inspecao/Registro%20de%20inspe%C3%A7%C3%A3o%20-%20Transmiss%C3%A3o%20ao%20vivo/Registro%20de%20inspe%C3%A7%C3%A3o%20-%20Transmiss%C3%A3o%20ao%20vivo-03.jpg)

### Medição da Inspeção
[![](https://raw.githubusercontent.com/Instagram-Requisitos-2018-1/Instagram/master/images/inspecao/Medi%C3%A7%C3%A3o%20da%20Inspe%C3%A7%C3%A3o%20%20-%20Transmiss%C3%A3o%20ao%20vivo/Medi%C3%A7%C3%A3o%20da%20Inspe%C3%A7%C3%A3o%20%20-%20Transmiss%C3%A3o%20ao%20vivo-3.jpg)](https://raw.githubusercontent.com/Instagram-Requisitos-2018-1/Instagram/master/images/inspecao/Medi%C3%A7%C3%A3o%20da%20Inspe%C3%A7%C3%A3o%20%20-%20Transmiss%C3%A3o%20ao%20vivo/Medi%C3%A7%C3%A3o%20da%20Inspe%C3%A7%C3%A3o%20%20-%20Transmiss%C3%A3o%20ao%20vivo-3.jpg)
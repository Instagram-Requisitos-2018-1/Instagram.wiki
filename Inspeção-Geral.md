## Histórico de Versões

Data|Autor(es)|Descrição|Versão
-|-|-|-
08/06/2018|Kamilla Costa|<p align="justify">Refatorando e atualizando Casos de Uso baseado na inspeção já realizada|0.1
## [UC01 - Realizar cadastro](https://github.com/Instagram-Requisitos-2018-1/Instagram/wiki/Casos-de-Uso-Geral#uc01---realizar-cadastro)

### UC01 - Realizar cadastro
|||
|--|--|
|**Descrição**|Esta funcionalidade é responsável por realizar cadastro.|
|**Atores**|Usuário|
|**Pré-condições**|Usuário deve estar conectado à internet|
|**Pós-condições**| Aplicação permitirá que o usuário possua um cadastro na aplicação<br>A aplicação dará como resposta de sucesso no cadastro ao usuário o acesso às funcionalidades|
|**Fluxo principal**| **[FP01]** Este fluxo se inicia quando o usuário deseja realizar cadastro na aplicação:<br>Usuário insere seu e-mail ou telefone<br> Usuário insere seu nome completo<br>Usuário insere seu nome de usuário (username)<br>Usuário insere sua senha<br>Usuário clica “Cadastre-se”"**[FE01]**|
|**Fluxo Alternativo**|**[FA01] Usuário associa-se com sua conta do Facebook[FE01]**<br>No passo 1 do fluxo principal o usuário tem a opção de associar sua conta com a conta do seu Facebook e retorna ao fluxo principal no passo 3.|
|**Fluxo de exceção**|**[FE01] Verificação de conexão à internet**<br>No passo 5 do fluxo principal e no 1 do fluxo alternativo, a aplicação verifica se o usuário está conectado a internet, se não, o sistema não permitirá o cadastro na aplicação|

### Registro da Inspeção
[![](https://github.com/Instagram-Requisitos-2018-1/Instagram/blob/master/images/inspecao/Registro%20de%20inspe%C3%A7%C3%A3o%20-%20Geral/Registro%20de%20inspe%C3%A7%C3%A3o%20-%20Geral-1.jpg)](https://raw.githubusercontent.com/Instagram-Requisitos-2018-1/Instagram/master/images/inspecao/Registro%20de%20inspe%C3%A7%C3%A3o%20-%20Geral/Registro%20de%20inspe%C3%A7%C3%A3o%20-%20Geral-1.jpg)

### Medição da Inspeção
[![](https://raw.githubusercontent.com/Instagram-Requisitos-2018-1/Instagram/master/images/inspecao/Medi%C3%A7%C3%A3o%20da%20Inspe%C3%A7%C3%A3o%20%20-%20Geral/Medi%C3%A7%C3%A3o%20da%20Inspe%C3%A7%C3%A3o%20%20-%20Geral-1.jpg)](https://raw.githubusercontent.com/Instagram-Requisitos-2018-1/Instagram/master/images/inspecao/Medi%C3%A7%C3%A3o%20da%20Inspe%C3%A7%C3%A3o%20%20-%20Geral/Medi%C3%A7%C3%A3o%20da%20Inspe%C3%A7%C3%A3o%20%20-%20Geral-1.jpg)

### UC01 - Realizar cadastro - Atualizado
|||
|--|--|
|**Descrição**|Esta funcionalidade é responsável por permitir que o usuário realize cadastro na aplicação.|
|**Tipo de Requisito**|Não funcional
|**Atores**|Usuário|
|**Pré-condições**|Usuário estar conectado à internet|
|**Pós-condições**| Aplicação permiti que o usuário possua um cadastro na aplicação<br>A aplicação apresenta como resposta de sucesso no cadastro ao usuário o acesso às funcionalidades|
|**Fluxo principal**| **[FP01]** Este fluxo se inicia quando o usuário deseja realizar cadastro na aplicação:<br> 1-Usuário insere seu e-mail ou telefone<br> 2-Usuário insere seu nome completo<br>3-Usuário insere seu nome de usuário (username)<br>4-Usuário insere sua senha<br>5-Usuário clica “Cadastre-se”"**[FE01]**<br>6-Usuário é cadastrado na aplicação.|
|**Fluxo Alternativo**|**[FA01] Usuário associa-se com sua conta do Facebook por meio do botão 'Conectar-se com o Facebook'[FE01]** <br> **[FA02] Usuário recebe mensagem "e-mail já cadastrado" caso o e-mail já tenha sido cadastrado na aplicação'[FE01]** <br> **[FA03] Usuário recebe mensagem "Nome já existente" caso nome de usuário já exista na aplicação'[FE01]**|**<br>No passo 1 do fluxo principal o usuário tem a opção de associar sua conta com a conta do seu Facebook e retorna ao fluxo principal no passo 3.|
|**Fluxo de exceção**|**[FE01] Verificação de conexão à internet**<br>No passo 5 do fluxo principal e no 1 do fluxo alternativo, a aplicação verifica se o usuário está conectado a internet, se não, o sistema não permiti o cadastro na aplicação|

## Análise da atualização de inspeção realizada
Ao aplicar o método gerencial de reunião(Inspeção) ou seja uma estratégia de verificação,foi possível realizar a avaliação para descobrir defeitos existentes antes do sistema ser testado, definindo assim quais pontos estavam inconsistentes e como foram solucionados.  

**Soluções implementadas:** <br>
- Alteração na descrição do caso de uso no qual é especificado que o responsável por realizar o cadastro na aplicação é a funcionalidade e não o usuário. <br>
Esta funcionalidade é responsável por realizar cadastro -> Esta funcionalidade é responsável por permitir que o usuário realize cadastro na aplicação.
- Alteração da utilização de voz passiva para voz ativa na frase: <br>
Usuário deve estar conectado à internet -> Usuário estar conectado à internet.
- Implementação de um passo de finalização no caso de uso: <br>
8 - Usuário é cadastrado na aplicação.
- Implementação do fluxo Alternativo quando o username já está cadastro e quando o email já está cadastro ou é inválido: <br>
[FA02] Usuário recebe mensagem "e-mail já cadastrado" caso o e-mail já tenha sido cadastrado na aplicação'[FE01] <br>
[FA03] Usuário recebe mensagem "Nome já existente" caso nome de usuário já exista na aplicação'[FE01]
- Alteração de passo no fluxo Alternativo de como o usuário pode se cadastrar por meio da vinculação com o Faceook:<br>
[FA01] Usuário associa-se com sua conta do Facebook por meio do botão 'Conectar-se com o Facebook'[FE01] 
- Implementação de numeração nos passos existentes nos fluxo principal.
- Implementado indicação de requisito não funcional na tabela: <br>
**Tipo de Requisito**: Não Funcional.
----------------------------------------------------------------------------------------------------------------
## [UC02 - Realizar Login](https://github.com/Instagram-Requisitos-2018-1/Instagram/wiki/Casos-de-Uso-Geral#uc02---realizar-login)

### UC02 - Realizar login
|||
|--|--|
|**Descrição**|Esta funcionalidade é responsável por realizar login na aplicação.|
|**Atores**|Usuário|
|**Pré-condições**|Usuário deve estar conectado à internet|
|**Pós-condições**|Usuário estará logado na aplicação<br>Usuário terá acesso às funcionalidades da aplicação|
|**Fluxo principal**| **[FP01]** Este fluxo se inicia quando o usuário deseja realizar login na aplicação:<br>1. Usuário deve inserir o seu e-mail<br>2. Usuário deve inserir sua senha<br>3. Usuário deve clicar “Entrar” **[FE01]**|
|**Fluxo Alternativo**|**[FA01] Usuário pode entrar com sua conta do Facebook [FE01]**<br>No passo 1 do fluxo principal o usuário tem a opção de entrar com a conta do seu Facebook.|
|**Fluxo de exceção**|**[FE01] Verificação de conexão à internet**<br>No passo 5 do fluxo principal e no 1 do fluxo alternativo, a aplicação verificará se o usuário está conectado a internet, se não, o sistema não permitirá o login|

### Registro da Inspeção
[![](https://raw.githubusercontent.com/Instagram-Requisitos-2018-1/Instagram/master/images/inspecao/Registro%20de%20inspe%C3%A7%C3%A3o%20-%20Geral/Registro%20de%20inspe%C3%A7%C3%A3o%20-%20Geral-2.jpg)](https://raw.githubusercontent.com/Instagram-Requisitos-2018-1/Instagram/master/images/inspecao/Registro%20de%20inspe%C3%A7%C3%A3o%20-%20Geral/Registro%20de%20inspe%C3%A7%C3%A3o%20-%20Geral-2.jpg)

### Medição da Inspeção
[![](https://raw.githubusercontent.com/Instagram-Requisitos-2018-1/Instagram/master/images/inspecao/Medi%C3%A7%C3%A3o%20da%20Inspe%C3%A7%C3%A3o%20%20-%20Geral/Medi%C3%A7%C3%A3o%20da%20Inspe%C3%A7%C3%A3o%20%20-%20Geral-2.jpg)](https://raw.githubusercontent.com/Instagram-Requisitos-2018-1/Instagram/master/images/inspecao/Medi%C3%A7%C3%A3o%20da%20Inspe%C3%A7%C3%A3o%20%20-%20Geral/Medi%C3%A7%C3%A3o%20da%20Inspe%C3%A7%C3%A3o%20%20-%20Geral-2.jpg)

### UC02 - Realizar login - Atualizado
|||
|--|--|
|**Descrição**|Esta funcionalidade é responsável por permitir que o usuário possa fazer login à aplicação|
|**Tipo de Requisito**|Não Funcional|
|**Atores**|Usuário|
|**Pré-condições**|Usuário estar conectado à internet|
|**Pós-condições**|Usuário estar logado na aplicação<br>Usuário tem acesso às funcionalidades da aplicação|
|**Fluxo principal**| **[FP01]** Este fluxo se inicia quando o usuário deseja realizar login na aplicação:<br>1. Usuário insere o seu e-mail<br>2. Usuário insere sua senha<br>3. Usuário clica “Entrar” **[FE01]**<br>Usuário é direcionado para o feed inicial do aplicação.|
|**Fluxo Alternativo**|**[FA01] Usuário entra com sua conta do Facebook [FE01]**<br>No passo 1 do fluxo principal o usuário tem a opção de entrar com a conta do seu Facebook.<br>Usuário clica no botão "Conectar-se pelo Facebook".|
|**Fluxo de exceção**|**[FE01] Verificação de conexão à internet**<br>No passo 5 do fluxo principal e no 1 do fluxo alternativo, a aplicação verificará se o usuário está conectado a internet, se não, o sistema não permitirá o login|

## Análise da atualização de inspeção realizada
Ao aplicar o método gerencial de reunião(Inspeção) ou seja uma estratégia de verificação,foi possível realizar a avaliação para descobrir defeitos existentes antes do sistema ser testado, definindo assim quais pontos estavam inconsistentes e como foram solucionados.  

**Soluções implementadas:** <br>
- Alteração na descrição do caso de uso no qual é especificado que o responsável por realizar o login na aplicação é a funcionalidade e não o usuário. <br>
Esta funcionalidade é responsável por realizar login na aplicação -> Esta funcionalidade é responsável por permitir que o usuário possa fazer login à aplicação <br>
- Alteração da utilização de voz passiva para voz ativa e do futuro para o presente no fluxo principal, pré e pós condições nas frases: <br>
Usuário deve estar conectado à internet -> Usuário estar conectado à internet.<br>
Usuário estará logado na aplicação -> Usuário estar logado na aplicação <br>
Usuário terá acesso às funcionalidades da aplicação -> Usuário tem acesso às funcionalidades da aplicação. <br>
Usuário deve inserir o seu e-mail -> Usuário insere o seu e-mail <br>
Usuário deve inserir sua senha -> Usuário insere sua senha <br>
Usuário deve clicar “Entrar” [FE01] -> Usuário clica “Entrar” [FE01] <br>
- Implementação de um passo de finalização no caso de uso: <br>
4 - Usuário é direcionado para o feed inicial do aplicação.
- Implementação do fluxo Alternativo quando o username já está cadastro e quando o email já está cadastro ou é inválido: <br>
[FA02] Usuário recebe mensagem "e-mail já cadastrado" caso o e-mail já tenha sido cadastrado na aplicação'[FE01] <br>
[FA03] Usuário recebe mensagem "Nome já existente" caso nome de usuário já exista na aplicação'[FE01]
- Alteração de passo no fluxo Alternativo de como o usuário pode se logar com o Faceook:<br>
Usuário clica no botão "Conectar-se pelo Facebook".
- Implementado indicação de requisito não funcional na tabela: <br>
**Tipo de Requisito**: Não Funcional.
----------------------------------------------------------------------------------------------------------------
## [UC03 - Editar Perfil](https://github.com/Instagram-Requisitos-2018-1/Instagram/wiki/Casos-de-Uso-Geral#uc03---editar-perfil)

### UC03 - Editar perfil
|||
|--|--|
|**Descrição**|Esta funcionalidade é responsável por editar o perfil do usuário na aplicação.|
|**Atores**|Usuário|
|**Pré-condições**|Usuário deve estar logado na aplicação <br> Usuário deve estar conectado à internet<br>Usuário deve estar em seu perfil|
|**Pós-condições**|Usuário terá seus dados atualizados|
|**Fluxo principal**| **[FP01]Este fluxo se inicia quando o usuário deseja editar seu perfil:**<br>1. Usuário clica em “Editar Perfil”<br>2. Usuário é redirecionado para página de informações do seu perfil<br>3. Usuário pode alterar foto do seu perfil<br>4. Usuário pode alterar seu nome<br>5. Usuário pode alterar nome de usuário<br>6. Usuário pode adicionar/alterar site e biografia<br>7. Usuário pode alterar endereço de e-mail<br>8. Usuário pode adicionar/alterar número de telefone<br>9. Usuário pode alterar gênero e escolher entre “Feminino”, “Masculino” e “Não especificado”<br>10. Usuário deve clicar “Enviar”**[FE01]**|
|**Fluxo de exceção**|**[FE01] Verificação de conexão à internet**<br>No passo 10 do fluxo principal, a aplicação verificará se o usuário está conectado a internet, se não, o sistema não permitirá a edição do perfil do usuário|

### Registro da Inspeção
[![](https://github.com/Instagram-Requisitos-2018-1/Instagram/blob/master/images/inspecao/Registro%20de%20inspe%C3%A7%C3%A3o%20-%20Geral/Registro%20de%20inspe%C3%A7%C3%A3o%20-%20Geral-3.jpg?raw=true)](https://github.com/Instagram-Requisitos-2018-1/Instagram/blob/master/images/inspecao/Registro%20de%20inspe%C3%A7%C3%A3o%20-%20Geral/Registro%20de%20inspe%C3%A7%C3%A3o%20-%20Geral-3.jpg?raw=true)

### Medição da Inspeção
[![](https://raw.githubusercontent.com/Instagram-Requisitos-2018-1/Instagram/master/images/inspecao/Medi%C3%A7%C3%A3o%20da%20Inspe%C3%A7%C3%A3o%20%20-%20Geral/Medi%C3%A7%C3%A3o%20da%20Inspe%C3%A7%C3%A3o%20%20-%20Geral-3.jpg)](https://raw.githubusercontent.com/Instagram-Requisitos-2018-1/Instagram/master/images/inspecao/Medi%C3%A7%C3%A3o%20da%20Inspe%C3%A7%C3%A3o%20%20-%20Geral/Medi%C3%A7%C3%A3o%20da%20Inspe%C3%A7%C3%A3o%20%20-%20Geral-3.jpg)

### UC03 - Editar perfil - Atualizado
|||
|--|--|
|**Descrição**|Esta funcionalidade é responsável por permitir que o usuário possa editar seu perfil na aplicação.|
|**Tipo de Requisito**|Não Funcional|
|**Atores**|Usuário|
|**Pré-condições**|Usuário estar logado na aplicação <br> Usuário estar conectado à internet<br>Usuário estar em seu perfil|
|**Pós-condições**|Usuário tem seus dados de perfil atualizados na aplicação.|
|**Fluxo principal**| **[FP01]Este fluxo se inicia quando o usuário deseja editar seu perfil:**<br>1. Usuário clica em “Editar Perfil”<br>2. Usuário é redirecionado para página de informações do seu perfil<br>3. Usuário pode alterar foto do seu perfil<br>4. Usuário pode alterar seu nome<br>5. Usuário pode alterar nome de usuário<br>6. Usuário pode adicionar/alterar site e biografia<br>7. Usuário pode alterar endereço de e-mail<br>8. Usuário pode adicionar/alterar número de telefone<br>9. Usuário pode alterar gênero e escolher entre “Feminino”, “Masculino” e “Não especificado”<br>10. Usuário clica em “Enviar”**[FE01]**<br>Usuário edita seus dados de perfil.|
|**Fluxo de exceção**|**[FE01] Verificação de conexão à internet**<br>No passo 10 do fluxo principal, a aplicação verifica se o usuário está conectado a internet, se não, o sistema não permiti a edição do perfil do usuário|

## Análise da atualização de inspeção realizada
Ao aplicar o método gerencial de reunião(Inspeção) ou seja uma estratégia de verificação,foi possível realizar a avaliação para descobrir defeitos existentes antes do sistema ser testado, definindo assim quais pontos estavam inconsistentes e como foram solucionados.  

**Soluções implementadas:** <br>
- Alteração na descrição do caso de uso no qual é especificado que o responsável por editar perfil do usuário na aplicação é a funcionalidade e não o usuário. <br>
Esta funcionalidade é responsável por editar o perfil do usuário na aplicação -> Esta funcionalidade é responsável por permitir que o usuário possa editar seu perfil na aplicação <br>
- Alteração da utilização de voz passiva para voz ativa e do futuro para o presente no pré e pós condições nas frases: <br>
Usuário deve estar logado na aplicação -> Usuário estar logado na aplicação <br>
Usuário deve estar conectado à internet -> Usuário estar conectado à internet <br>
Usuário deve estar em seu perfil -> Usuário estar em seu perfil <br>
Usuário terá seus dados atualizados -> Usuário tem seus dados de perfil atualizados na aplicação <br>
Usuário deve clicar “Enviar”[FE01] -> Usuário clica em 'Envar'. <br>
- Implementação de um passo de finalização no caso de uso:<br> 
11 - Usuário edita seus dados de perfil.
- Implementado indicação de requisito não funcional na tabela: <br>
**Tipo de Requisito**: Não Funcional.


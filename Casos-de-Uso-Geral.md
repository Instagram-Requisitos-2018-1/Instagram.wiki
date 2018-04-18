# Casos de Uso - Geral

## Diagrama

![imagem]()

## Especificação de casos de uso
#### Sumário
- [UC01](https://github.com/Instagram-Requisitos-2018-1/Instagram/wiki/Casos-de-Uso-Geral#UC01)
- [UC02](https://github.com/Instagram-Requisitos-2018-1/Instagram/wiki/Casos-de-Uso-Geral#UC02)
- [UC03](https://github.com/Instagram-Requisitos-2018-1/Instagram/wiki/Casos-de-Uso-Geral#UC03)
- [UC04](https://github.com/Instagram-Requisitos-2018-1/Instagram/wiki/Casos-de-Uso-Geral#UC04)
- [UC05](https://github.com/Instagram-Requisitos-2018-1/Instagram/wiki/Casos-de-Uso-Geral#UC05)
- [UC06](https://github.com/Instagram-Requisitos-2018-1/Instagram/wiki/Casos-de-Uso-Geral#UC06)

---

## UC01 - Realizar cadastro
- **1. Descrição:** Esta funcionalidade é responsável por realizar cadastro na aplicação.
- **2. Atores:** Usuário
- **3. Condições:**
   - **3.1 Pré-condições:**
      - Usuário deve estar conectado à internet
   - **3.2 Pós-condições:**
      - Usuário estará cadastrado na aplicação
      - Usuário terá acesso às funcionalidades da aplicação
- **4. Fluxo de eventos:**
   - **4.1 Fluxo principal:**
      - [FP01] Este fluxo se inicia quando o usuário deseja realizar cadastro na aplicação:   
           1. Usuário deve inserir o seu e-mail ou telefone
           2. Usuário deve inserir seu nome completo  
           3. Usuário deve inserir seu nome de usuário (username)  
           4. Usuário deve inserir sua senha  
           5. Usuário deve clicar “Cadastre-se”[FE01]	  

   - **4.2 Fluxo alternativo:**	
      - [FA01] Usuário pode associar com sua conta do Facebook
           1. Usuário deve associar sua conta com o a do seu Facebook
           2. Usuário deve inserir seu nome de usuário (username)
           3. Usuário deve inserir sua senha
           4. Usuário deve clicar “Cadastre-se”[FE01]	

   - **4.3 Fluxo de exceção:**
      - [FE01] Verificação de conexão à internet
	    1. No passo 5 do fluxo principal e no 1 do fluxo alternativo, a aplicação verificará se o usuário está conectado a internet, se não, o sistema não permitirá o cadastro na aplicação



## UC02 - Realizar login
- **1. Descrição:** Esta funcionalidade é responsável por realizar login na aplicação.
- **2. Atores:** Usuário
- **3. Condições**
   - **3.1 Pré - condições:**
      1. Usuário deve estar conectado à internet
   - **3.2 Pós - condições:**
      1. Usuário estará logado na aplicação
      2. Usuário terá acesso às funcionalidades da aplicação
- **4. Fluxo de eventos**
   - **4.1 Fluxo principal:**
      - [FP01] Este fluxo se inicia quando o usuário deseja realizar login na aplicação:  
           1. Usuário deve inserir o seu e-mail  
           2. Usuário deve inserir sua senha  
           3. Usuário deve clicar “Entrar”[FE01]	  	

   - **4.2 Fluxo alternativo:**
       - [FA01] Usuário pode entrar com sua conta do Facebook [FE01]  
           1. Usuário deve clicar “Entrar com Facebook”[FE01].
    - **4.3 Fluxo de exceção:**
         - [FE01] Verificação de conexão à internet  
           1. No passo 3 do fluxo principal, a aplicação verificará se o usuário está conectado a internet, se não, o sistema não permitirá o login

UC03 - Editar perfil
1 - Descrição
	Esta funcionalidade é responsável por editar o perfil do usuário.
2 - Atores
	Usuário
3 - Condições
3.1 Pré - condições
1.Usuário deve estar conectado à internet
2. Usuário deve estar logado na aplicação
3. Usuário deve estar em seu perfil
3.2 Pós - condições
Usuário terá seus dados atualizados
4 - Fluxo de eventos
4.1 Fluxo principal
		[FP01]Este fluxo se inicia quando o usuário deseja editar seu perfil:
Usuário clica em “Editar Perfil”
Usuário é redirecionado para página de informações do seu perfil
Usuário pode alterar foto do seu perfil
Usuário pode alterar seu nome
Usuário pode alterar nome de usuário
Usuário pode adicionar/alterar site e biografia
Usuário pode alterar endereço de e-mail
Usuário pode adicionar/alterar número de telefone
Usuário pode alterar gênero e escolher entre “Feminino”, “Masculino” e “Não especificado”
Usuário deve clicar “Enviar”[FE01]

4.2 Fluxo de exceção
		[FE01] Verificação de conexão à internet
		No passo 10 do fluxo principal, a aplicação verificará se o usuário está conectado a internet, se não, o sistema não permitirá a edição do perfil do usuário


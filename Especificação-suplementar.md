## Histórico de Versões

Data|Autor(es)|Descrição|Versão
-|-|-|-
18/04/2018|Lucas Lermen|<p align="justify">Iniciando documento|0.1
18/04/2018|Gabriela Moraes, Lucas Lermen, Maria Luiza |<p align="justify">Elaborando documento|0.2
10/06/2018|Lucas Lermen|<p align="justify">Ajustando requisitos de confiabilidade|0.3
10/06/2018|Lucas Lermen|<p align="justify">Ajustando requisitos de usabilidade, confiabilidade, desempenho e interface|0.4
10/06/2018|Natália Rodrigues|Adicionando Resultados e Conclusão|0.5

1. [Introdução](#1-introdução)    
1.1. [Finalidade](#11-finalidade)    
1.2. [Escopo](#12-escopo)  
1.3. [Definições, Acrônimos e Abreviações](#13-definições-acrônimos-e-abreviações)  
1.4. [Referências](#14-referências)  
1.5. [Visão Geral](#15-visão-geral)  
2. [Funcionalidades](#2-funcionalidades)  
3. [Usabilidade](#3-usabilidade)  
3.1. [Requisito de Usabilidade Um](#31-requisito-de-usabilidade-um)  
3.2. [Requisito de Usabilidade Dois](#32-requisito-de-usabilidade-dois)  
3.3. [Requisito de Usabilidade Três](#33-requisito-de-usabilidade-três)  
3.4. [Requisito de Usabilidade Quatro](#34-requisito-de-usabilidade-quatro)  
4. [Confiabilidade](#4-confiabilidade)  
4.1. [Requisito de Confiabilidade Um](#41-requisito-de-confiabilidade-um)  
4.2. [Requisito de Confiabilidade Dois](#42-requisito-de-confiabilidade-dois)  
4.3. [Requisito de Confiabilidade Três](#43-requisito-de-confiabilidade-três)  
4.4. [Requisito de Confiabilidade Quatro](#44-requisito-de-confiabilidade-quatro)  
4.5. [Requisito de Confiabilidade Cinco](#45-requisito-de-confiabilidade-cinco)  
5. [Desempenho](#5-desempenho)  
5.1. [Requisito de Desempenho Um](#51-requisito-de-desempenho-um)  
5.2. [Requisito de Desempenho Dois](#52-requisito-de-desempenho-dois)  
5.3. [Requisito de Desempenho Três](#53-requisito-de-desempenho-três)  
5.4. [Requisito de Desempenho Quatro](#54-requisito-de-desempenho-quatro)  
5.5. [Requisito de Desempenho Cinco](#55-requisito-de-desempenho-cinco)  
6. [Suportabilidade](#6-suportabilidade)  
6.1. [Requisito de Suportabilidade Um](#61-requisito-de-suportabilidade-um)  
7. [Requisitos de Sistema de Ajuda e de Documentação de Usuário On-line](#7-requisitos-de-sistema-de-ajuda-e-de-documentação-de-usuário-on-line)  
8. [Interfaces](#8-interfaces)  
8.1. [Interfaces de Usuário](#81-interfaces-de-usuário)  
8.2. [Interfaces de Hardware](#82-interfaces-de-hardware)  
8.3. [Interfaces de Software](#83-interfaces-de-software)
9. [Resultados](#9-resultados)
10. [Conclusão](#10-conclusão)

## 1. Introdução
<p align="justify">O presente busca identificar requisitos que não são tratados diretamente nas especificações de caso de uso, como requisitos não funcionais, requisitos legais e reguladores, atributos de qualidade, requisitos de compatibilidade e restrições de design entre outros requisitos do aplicativo Instagram.

### 1.1. Finalidade
<p align="justify">Este documento tem como finalidade definir os requisitos do Instagram que não são imediatamente identificados nas Especificação de Casos de Uso. Esses dois documentos, unidos,  agrupam todo o conjunto de requisitos do sistema.

### 1.2. Escopo
<p align="justify">O Instagram é uma rede social online com foco no compartilhamento de fotos e vídeos entre seus usuários.

### 1.3. Definições, Acrônimos e Abreviações
- IOS - Sistema operacional móvel da Apple Inc.

### 1.4. Referências
- [Instagram-Requisitos-2018-1/Casos de uso](https://github.com/Instagram-Requisitos-2018-1/Instagram/wiki/Casos-de-Uso)  

### 1.5. Visão Geral
O documento está organizado da seguinte maneira:
- Funcionalidade
- Usabilidade
- Confiabilidade
- Desempenho
- Suportabilidade
- Requisitos de Sistema de Ajuda e de Documentação de Usuário On-line
- Interface

## 2. Funcionalidades
<p align="justify">Os requisitos funcionais são capturados através dos casos de uso definidos.

## 3. Usabilidade
<p align="justify">O sistema deve facilitar a utilização e compreensão de sua interface por parte dos usuário, além de buscar facilitar que o utilizador tem em alcançar os seus objetivos por meio da simplicidade no uso, da utilização de ícones intuitivos que facilitam o entendimento de seus significados além de fluxos fáceis de aprender e memorizar.

### 3.1. Requisito de Usabilidade Um
<p align="justify">Para que o usuário realize interação com outros usuários cadastrados na aplicação é necessário que ele realize um cadastro.

### 3.2. Requisito de Usabilidade Dois
<p align="justify">Para que o usuário realize uma postagem é necessário que ele esteja utilizando um dispositivo mobile.

### 3.3. Requisito de Usabilidade Três
<p align="justify">O aplicativo deve possuir uma identidade visual que cause uma maior familiaridade do usuário com o sistema, resultando em uma navegação simples, facilitada pelo uso de uma linguagem mais simplificada.

### 3.4. Requisito de Usabilidade Quatro
<p align="justify">O sistema deve possuir vários idiomas, bem como adaptar-se de acordo com o país onde é distribuído, facilitando sua internacionalização

## 4. Confiabilidade
<p align="justify">O sistema deve deixar o usuário mais confortável ao utilizá-lo, evitando complicações desnecessárias. Para isso, as informações pessoais adicionadas pelos usuários não devem ser divulgadas sem autorização prévia desse mesmo usuário. Além disso o sistema tenta ao máximo estar disponível para o usuário

### 4.1. Requisito de Confiabilidade Um 
<p align="justify">Informações não serão alugadas nem vendidas a terceiros fora do Instagram (ou do grupo de empresas do qual o Instagram faz parte) a autorização do usuário.

### 4.2. Requisito de Confiabilidade Dois
<p align="justify">Quando inseridos dados pessoais do usuário, o sistema deve mantê-los protegidos de qualquer influência externa.

### 4.3. Requisito de Confiabilidade Três
<p align="justify">Deve existir um sistema de autenticação de contas, por meio do uso de e-mail e senha ou telefone e senha ou ainda número de usuário e senha.

### 4.4. Requisito de Confiabilidade Quatro
<p align="justify">Para garantir uma maior privacidade para o usuário, devem ser permitidas ao usuário configurações acerca dessa privacidade. Isso envolve permitir um controle de visibilidade,  controle de visibilidade de publicações e bloqueio de usuários. 

### 4.5. Requisito de Confiabilidade Cinco
<p align="justify">O sistema deve apresentar a menor quantidade possível de falhas, mas não garante que a plataforma seja livre de imprecisões, falhas, erros ou interrupções.

## 5. Desempenho
<p align="justify">Em termos de eficiência, o sistema deve funcionar o mais veloz possível para que o usuário possa desfrutar da melhor maneira seu uso. 

### 5.1. Requisito de Desempenho Um
<p align="justify">Deve ser realizado um balanceamento de carga, feito por meio da utilização de 3(três) centrais de dados, bem como de vários servidores.

### 5.2. Requisito de Desempenho Dois
<p align="justify">O sistema deve reduzir o uso de dados por meio da criação de um modo offline baseado no uso da memória cache do dispositivo.

### 5.3. Requisito de Desempenho Três
<p align="justify">O sistema deve carregar de maneira rápida, para isso, sendo usado novamente a memória cache do dispositivo.

### 5.4. Requisito de Desempenho Quatro
<p align="justify">O design do sistema deve ser melhorado por meio da aplicação de um design minimalista, ou seja, sem muitas informações desnecessária ao usuário.

### 5.5. Requisito de Desempenho Cinco
<p align="justify">O sistema deve reduzir o uso da memória. Uma maneira de realizar isso é diminuindo o número de comentários de cada publicação no feed.

## 6. Suportabilidade
<p align="justify">O usuário conseguirá utilizar o aplicativo em várias plataformas, como dispositivos móveis IOS, Android, Windows phone e plataformas computacionais, na versão Web. A suportabilidade é de extrema importância para facilitar e aumentar o uso da aplicação.

### 6.1. Requisito de Suportabilidade Um
<p align="justify">A linguagem de programação deve ser multiplataforma, a qual pode ser utilizada em qualquer sistema operacional.

## 7. Requisitos de Sistema de Ajuda e de Documentação de Usuário On-line
<p align="justify">A aplicação possui uma Central de Ajuda ao usuário disponível em <a href="https://help.instagram.com/">https://help.instagram.com/</a>

## 8. Interfaces
### 8.1. Interfaces de Usuário
<p align="justify">Terá uma interface gráfica de fácil entendimento que interage com o usuário. Essa interface utilizará ícones intuitivos que facilitam o entendimento de seus significados além de fluxos fáceis de aprender e memorizar.

### 8.2. Interfaces de Hardware
- <p align="justify">O Hardware têm que garantir que a comunicação entre cliente e servidor será eficiente para que a aplicação funcione corretamente, garantindo o acesso à Internet.
- Smartphones.
- Tablets.
- Computadores Notebooks.
- Computadores Desktop.

### 8.3. Interfaces de Software
- Android 2.2 ou superior
- IOS 9.0 ou superior
- Windows Phone
- Navegadores Web

## 9. Resultados

<p align="justify">Com a elaboração do documento de especificação suplementar, pudemos especificar alguns requisitos não funcionais do sistema e, assim, fazer com que os mesmos fossem registrados formalmente. Além disso, é importante ressaltar que foi necessário o retorno à fase de elicitação para elicitar requisitos que ainda não tinham sido identificados, eles estão apresentados a seguir:</p>

Requisito|Tipo
-|-
Confiabilidade|Não Funcional
Desempenho|Não Funcional
Suportabilidade|Não Funcional
Requisitos de Sistema de Ajuda e de Documentação de Usuário On-line|Não Funcional
Interface|Não Funcional

## 10. Conclusão

<p align="justify">A especificação suplementar é uma forma de modelar requisitos não funcionais de um software. Neste caso, conseguimos analisar e especificar requisitos não funcionais identificados no sistema estudado, o que nos deu uma visão maior da necessidade e importância dos mesmos</p>



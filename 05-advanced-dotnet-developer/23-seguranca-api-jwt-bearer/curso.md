# Conceitos de Segurança

## Apresentação do Módulo

- Neste módulo vamos entender os principais conceitos de _autenticação e autorização_
- O que são tokens, como eles são gerados, como inspecionamos eles e quais padrões, como _JWT_ temos disponiveis
- Ao término deste módulo, você tera uma _visão completa_ de como funciona a autenticação em APIs e poderá utilizar estes conceitos para implementar estes _princípios em qualquer tecnologia_

## O que é autenticação

### O que é autenticação

- Autenticação é o processo que _diz quem você é_
- Por exemplo, em um processo de autenticação interno ou externo, eu estou garantindo que sou o _André Baltieri_, através do E-mail _xyz@balta.io_
- Este processo pode ser feito de _diferentes maneiras_
  - via _usuário e senha_
  - via _E-mail e senha_
  - ou mesmo via _redes sociais_
- De qualquer foirma, não importa como _o processo é o mesmo_

### Mas como garantir que eu sou eu?

- O primeiro passo que precisamos é garantir que uma pessoa está ligada a um _E-mail, telefone_ ou um _nome de usuário_
- Este processo é relativamente simples
- No caso da garantia de um E-mail ser de quem ele realmente disse que é, basta no processo de registro do usuário, enviar um E-mail com um código a ele.

### Autenticação Externa

- Neste modelo, você _delega a responsabilidade_ para outro servidor, o que pode ser uma boa
- Já que o processo de verificação de conta do _Google_ ou _Microsoft_ por exemplo são bem mais _complexos_ e _completos_ do que possivelmente o seu será
- Neste formato, o que fazemos é no login, gerar um token de ativação e redirecionar o usuário para uma plataforma externa.
- Após autenticado, o usuário retorna para nossa plataforma com um token e assim damos andamento na requisição
- Em suma, qualquer pessoa pode fornecer este serviço, basta realizar a implementação do _OIDC_ (_Open Id Connect_), um protocolo aberto de autenticação
- Exeistem servidores _OIDCs_ prontos como o _Identity Server_ ou o _Keycloak_, ambos fornecem uma ótima implementação e são completos em recursos
- Resumindo, se o alta.io tivesse uma implementação do _OIDC_, você poderia adicionar um botão _Login com balta_ em seu site.
- Como o custo e risco de manter um _OIDC_ próprio são altos, a recomendação é sempre começar do mais básico, implementando autenticação _oAuth_ com _JWT_

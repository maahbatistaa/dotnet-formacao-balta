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

## O que é autorização

### O que é autorização?

- Se autenticação diz _quem você é_, _autorização diz o que você pode fazer_
- São os famosos _Roles_ ou Perfis, e que no ASP.NET se estendem para políticas (_Policies_) e afirmações (_Claims_)
- Enquanto a autenticação segue em diversas vezes uma _padronização_
- _A autorização não tem necessariamente uma regra_
- Eu mesmo já fiz semanas onde ao invés de _Roles_ utilizávamos _Tags_
- _De qualquer forma, a ideia aqui é, sabendo que o "xyz@balta.io" é o "André Baltieri", o que ele pode fazer dentro deste sistema_
- Note que estamos falando _DESTE_ sistema, pois a autorização varia muito, inclusive entre módulos, páginas e ate mesmo botões
- Podem haver páginas no sistema que eu posso ver, mas não posso editar e a autorização precisa tratar tudo isto.
- Na maioria dos casos também, a autorização é _CUMULATIVA_ ou seja, eu posso ter vários perfis como "admin", "employee", "sales" e cada um deles ter funções distintas que são acumuladas

## Autenticação e Autorização em APIs

### Autenticação e Autorização em APIs

- Como você ja deve imaginar, tudo começa na API, visto que a segurança no lado do cliente é sempre fraca, todo o processo deve rodar no servidor.
- Armazenar um usuário e seus perfis é uma tarefa relativamente simples, incluindo ler esta dados e enviar para tela, o problema está no armazenamento destes dados do outro lado.
- Deixa eu te explicar melhor, em APIs _nós nunca ficamos autenticados ou autorizados_, a cada requisição este processo é feito
- _Isto se repete para toda requisição_
- Existe um motivo para isto, e até um tempo atras, utilizávamos _sessão_ para manter eses dados em memória, e o usuário permanecer conectado.
- Com a distribuição das aplicações em diferentes servidores, manter o usuário conectado _não é algo viável_, pois os _servidores não compartilham memória_
- Estão imagina que você acessou o site do balta.io agora e fez o login, o servidor armazenou seus dados de login em _memória_ e você está agora visualizando uma aula com _10 minutos de duração_
- Após terminar de ver a aula, você clica no botão concluir, porém, o servidor que você se autenticou previamente está _ocupado_.
- _Neste momento entra em ação o Load Balancer ou balanceador de carga_
- Ele rapidamente identifica que existe outro servidor do balta.io e que está _livre_, desocupado, então manda sua requisição para lá.
- Como os servidores _não compartilham memória_, logo, você não está autenticado neste servidor e sua requisição falha com o erro 401.
- Mudando o cenário para autenticação que temos hoje, onde _a cada requisição você precisa se autenticar_, este erro deixa de acontecer.
- Neste modelo, geramos um Token de acesso, baseado em uma _chave privada que só o servidor tem_ (Ela tem que ser comum entre os servidores) e então a cada requisição, o Frontend envia este token.
- Com o Token em mão, como temos a chave privada, conseguimos _desencriptar_ ele e obter os valores do usuário (E quaisquer outros valores que ele tenha)
- Você pode também armazenar os Tokens para uma maior validação, mais isto implica em pelo menos _uma requisição no banco de dados_ a cada requisição autenticada que sua API recebe

## Onde armazenar o Token

### Onde armazenar o Token?

- Não faz sentido!! Foi a primeira coisa que pensei quando vi que os tokens devem ser armazenados pelo Frontend e enviados a cada requisição
- mas deixa eu te explicar melhor este processo
- Se precisamos enviar o token a cada requisição, já que não ficamos autenticados na API, precisamos armazená-los em algum lugar
- _MAS ONDE?_

### Session Storage

```javascript
sessionStorage.setItem("chave", "valor"); // Salva um valor
sessionStorage.getItem("chave"); // Lê um valor salvo
sessionStorage.removeItem("chave"); // Remove um item
sessionStorage.clear(); // Limpa todos os dados
```

### Local Storage

```javascript
localStorage.setItem("chave", "valor"); // Salva um valor
localStorage.getItem("chave"); // Lê um valor salvo
localStorage.removeItem("chave"); // Remove um item
localStorage.clear(); // Limpa todos os dados
```

### Cookies

- Os Cookies são _automaticamente anexados_ nos cabeçalhos das requisições e alguns modelos de autenticação como as do ASP.NET MVC e ASP.NET Razor Pages _trabalham com Cookies_
- É importante lembrar que ambos modelos citados acima _são diferentes_ do que estamos implementando aqui, por isso _Cookies_ fazem sentido para o cenário
- De qualquer forma, tratar quando e como querer compartilhar o _Token_ de autenticação pelo _Local Storage_ é a _melhor opção_ para nosso cenário.

### Domínios e Sub Domínios

- É importante lembrar também que o armazenamento local (_Session e Local_) são baseados nos domínios e/ou sub domínios*, o que significa que informações persistidas nas sessões do site *balta.io* por exemplo, não serão visíveis nas sessões dentro do site *microsoft.com\*
- Desta forma, _não temos como compartilhar informações_ entre storages de diferentes domínios ou sub domínios.
- No caso dos _Cookies_, existem políticas que permitem estas trocas de informações, recursos como _Same site_ e troca de origem, desde que atribuidos de forma correta e consciente, tornam o Cookie uma ótima opção para _Single Sing On_ por exemplo.

### Banco de Dados

- Sim, existe um banco de dados que roda dentro do Browser, chamado _IndexDb_ e usando o _Blazor WASM_ conseguimos até rodar o _SQLite_ no Browser.
- De qualquer forma, as restrições são as mesmas do _Local Storage_, eles duram até serem removidos mas com a vantagem de armazenar mais informações (Tamanho em disco).
- Como no nosso caso, precisamos apenas de uma chave e valor e o _Local Storage_ nos oferece até _200MB_ (Isto varia de acordo com o Browser), podemos novamente ficar com o _Local Storage que é mais fácil, leve e simples_.

## O que é JWT?

### O que é JWT?

- Então você está me dizendo que eu vou armazenar um Token em um local onde o usuário (ou outra pessoa) _pode ir lá e visualizar?_
- Isto mesmo, os Token são como _chaves de acesso_, como informações e uma duração, ou seja, se alguém obter seu Token, ele pode "_impersonar_" ou fingir que é você.
- Por isso a _segurança física_ é a primeira e mais importante etapa que temos.
- Se alguém tem acesso ao seu Browser, fisicamente (ou remotamente) ele pode ver seu _Token_
- Na verdade, este seria o _menor dos seus problemas_, já que os dados de navegação são armazenados localmente, ou seja, todas as suas sessões estão em um arquivo.
- Basta copiar este arquivo da sua máquina para a minha e pronto, _estarei logado com todas as suas sessões_
- _Por este motivo frequentemente somos recomendados a não clicar em links suspeitos, visto que uma simples cópia expõe todas as suas informações_.
- Mas voltando aos Tokens, embora você possa armazenar uma chave/valor no LocalStorage, é legal _encriptar_ essas informações, correto?
- Desta forma, se alguém roubar seu Token, não verá nada além de uma _Hash_.
- Como este processo é algo _comum entre as aplicações e APIs_ criou-se um padrão chamado _JWT_ (pronuncia-se JÓT), que é asigla para Json Web Token
- Ao desencriptar esse Token, temos como resultado os seguintes JSON:

```json
{
  "alg": "HS256",
  "typ": "JWT"
},
{
  "sub": "1234567890",
  "name": "John Doe",
  "iat": 1516239022
}
```

- Se você notar, o Token contém "." para segmentar suas regioes e o mesmo é dividido em três partes principais.
- A primeira parte, é chamado de Header ou cabeçalho, que define o algoritmo utilizado na encriptação e o tipo do Token, no nosso caso, JWT.
- Quando _desencriptamos_ ela, temos o seguinte JSON como resultado:

```json
{
  "alg": "HS256",
  "typ": "JWT"
}
```

- Podemos _mudar estes valores_, incluindo o algoritmo e assim teremos valores diferentes. No caso, mudando de _HS256_ para _HS384_, teremos o seguinte Hash e Header

```json
//eyJhbGciOiJIUzM4NCIsInR5cCI6IkpXVCJ9
{
  "alg": "HS384",
  "typ": "JWT"
}
```

- _O mais comum e recomendado até o momento da escrita deste artigo é o HS256, ele balanceia performance e segurança. Quanto mais alta a encriptação, mais reprocessamento ela requer._
- O segundo item, é o _Payload_ ou carga, que são informações que podemos incluir no Token com algumas ressalvas.

```json
{
  "sub": "1234567890",
  "name": "John Doe",
  "admin": true,
  "iat": 1516239022
}
```

- Assim como nos _Headers_ o _Payload_ também varia de acordo com a quantidde de informações que colocamos nele. Ao incluirmos a informação "premium"temos um outro valor sendo gerado.

```json
{
  "sub": "1234567890",
  "name": "John Doe",
  "admin": true,
  "premium": true,
  "iat": 1516239022
}
```

- Por fim, temos a parte que representa a _assinatura_ do Token, que só existe no lado do servidor.
  Em resumo o que temos é uma encriptaçã0 _SHA256_ de três itens convertidos para _Base64_, um codigo simples assim:

```json
HMACSHA256(
  base64UrlEncode(header) + "." +
  base64UrlEncode(payload),
  "MINHA CHAVE SECRETA"
)
```

- _Então quer dizer que, além de salvar o Token eu ainda posso visualizar ele? Sim, tem sites como o jwt.io que te permitem visualizar tudo que um token contem._

## Entendendo Payload e assinatura do Token

### Payloads e Assinaturas

- Muita calma nessa hora! _É possível sim mudar um Token_, mas para isto é necessário uma _chave privada_, que somente o servidor deve conter.
- _Se o token for gerado com qualquer outra chave, diferente da qual foi gerada, o mesmo é invalido. Isto é o que torna os Tokens seguros em relações as mudanças_
- Então não importa se o Token foi alterado no cliente ou mesmo no _meio do caminho_, se ele não for re-gerado com a _chave privada_ (Que só o servidor deve conhecer) ele será inválido

> Man in the Middle
>
> Existe um ataque comum chamado "Homem no meio" que basicamente intercepta a comunicação entre o cliente e o servidor e rouba informações ou modifica elas

### Não armazene valores sensíveis no Payload

- Outro ponto importantíssimo é sobre o _uso do Payload_. Embora você possa adicionar qualquer informação que deseja nele, _não é recomendado trafegar informações sensíveis ali._
- Cartão de crédito, telefone, endereço ou qualquer informação que comprometa os dados do seu usuário, _devem ser mantidos apenas no servidor_
- Em suma, tendo o E-mail ou ID do usuário no Payload já basta. Com essas informações você pode _consultar o que quiser sobre ele_

### Tempo de vida do JWT

- Uma recomendação e padrão dos JWTs é contar no Payload a informação "_iat_" que significa "_Issued At_" ou "_Gerado em_", que nada mais é do que um timestamp da data/hora que o Token foi gerado.
- Desta forma, podemos criar uma validação para o Token, dizendo que o mesmo _só pode existir por X tempo_. Assim, se um Token for roubado, ele só vai ser _útil durante X dias ou horas_, passando isto ele se torna inválido.

```json
{
  "sub": "1234567890",
  "name": "John Doe",
  "iat": 1516239022
}
```

- _Dependendo do sistema este tempo de expiração pode variar, mas em geral, ele não deve ser tão curto a ponto de incomodar o usuário, que precisará se autenticar o tempo todo, nem tão longo que alguém possa roubar e usar por meses_

## Refresh Token

### Refresh Token

- Caso opte pelo uso de um tempo reduzido no tempo de vida dos Tokens, uma ótima alternativa é o uso dos _Refresh Tokens_
- Sempre que gerar um Token para o usuário, gere uma _chave aleatória junto_, encriptada e dado o Token anteriror e mais esta nova chave, _um novo Token pode ser gerado_
- No caso, é interessante gerar este novo Token em um _intervalo menor que a expiração do Token principal_, desta forma, o usuário sempre mantém a sessão ativa.
- Em adicional, você pode optar por _não gerar um novo Token_ caso o _anterior já tenha expirado_, isto varia bastante incluindo a base em relação tempo de vida do Token.
- Em resumo, supondo que meu Token expira em 2 horas, como eu sei o quanto ele dura e quando foi emitido _posso me prontificar e já gerar um novo Token_ (Refresh) desde que a chave do Refresh Token tenha sido enviada junto.
- Caso meu Token _já tenha expirado_, mas há menos de 2 horas, podemos manter o processo acima e também gerar o Token (Refresh)
- Caso meu Token tenha _expirado há mais de 2 horas_, ai não tem jeito, o usuário precisa se autenticar novamente

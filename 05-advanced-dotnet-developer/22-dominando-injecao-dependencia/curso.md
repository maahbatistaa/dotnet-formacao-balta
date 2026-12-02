## O que é injeção de dependência

### Dependency Injection

- _Não é um padrão_ (Design Pattern)
- Técnica que _implementa_ o _IoC_
  - Inversion of Control (Inversão de Controle)
  - DIP
- Ajuda no baixo acoplamento
- Provê uma melhor divisão de responsabilidades
- O que preciso para trabalhar?
  - Quem vai me prover? Não importa

## Baixo acoplamento

### Baixo acoplamento

- Imagina um sistema _grande_
- Cada pedacinho tem que _ focar em uma coisa_
  - _Não dá_ para abraçar o mundo
- Tem que funcionar de forma _independente_
  - Fácil de _entender_
  - Fácil de dar _manutenção_
  - Se precisar _jogar fora e criar outro_ é fácil

## Mau exemplo

### Bad, bad, bad

- Vamos tomar como base um pedido
- Recebe os parametros
- Processa o pedido

## Entendendo o problema

### O problema

- _Dificil_ de ler
- _Dificil_ de mudar
- Código _não é reusável_
- _Alto acoplamento_
- _Testes_? Pra quê?

## Resolvendo o problema com OOP

### Como resolvemos isto?

- _Orientação a Objetos_
  - _Abstração, encapsulamento_
    - _Simples_ e direto
  - Pedaçoes _pequenos_
  - _Reusáveis_
  - _Testáveis_
  - _Legiveis_
  - _Facil_ manutenção

## Cobre o pé, descobre a cabeça

### Cobre o pé... descobre a cabeça

- Está _bem melhor_, mas...
- A _dependencia_ ainda existe
  - Só mudou de lugar
- Depende da _implementação_
  - Depende da _abstração_

## Inversão de controle

### Inversion of Control

- _Inversão de Controle_
- _Externaliza_ as responsabilidades
  - _Delega_
- _Cria uma dependencia_ externa
  - O controller não é mais _responsavel_ pelo cálculo do frete, agora ele _depende de um serviço_

## Abstração e implementação

### Cobre o pé... descobre a cabeça

- Implementação
  - _Concreto_
  - _Materialização_
  - É o _"Como"_
- Abstração
  - _Contrato_
  - Só as _definições_
  - É o _"O que"_
- Implementação
  - _Não varia_
  - _É uma visão, uma versão_
  - _Mais acoplado_
- Abstração
  - _Tem várias implementações_
  - _Menos acoplado_

## Por que abstrair?

### Mas por que abstrair?

- _Facilita_ as mudanças
  - Imagina um cenário crítico como a troca de um banco de dados
- _Testes de Unidade_
  - Não podem depender de banco, rede ou qualquer outra coisa externa
- Se você depende da abstração, a _implementação não importa_

## Princípio da Inversão de Dependência

### Dependency Inversion Principle

- Princípio da _inversão de dependência_
- Depender de _abstrações_ e não de _implementações_

## Service Locator

### Service Locator e DI no ASP.NET

- SL diz _como resolver_ as dependências criadas
  - Funciona como um dê-para
- Já temos um ponto no _ASP.NET_
  - Podemos utilizar outros

## AddTransient, AddScoped, AddSingleton

### AddTransient

- Sempre cria uma _nova instância_ do objeto
- Ideal para cenários onde queremos sempre _um novo objeto_

### AddScoped

- Cria _um objeto_ por transação
- Se você chamar 2 ou mais serviços que dependem do _mesmo objeto_, a mesma instância será utilizada
- Ideal para cenários onde queremos _apenas um objeto_ por requisição (Banco)

### Singleton

- Padrão que visa garantir _apenas um instância_ de um objeto para _aplicação toda_
- Um bom exemplo são as _configurações_
  - Uma vez carregadas, _ficam até a aplicação reiniciar_

### AddSingleton

- Cria _um objeto_ quando a aplicação inicia
- _Mantém este objeto_ na memória até a aplicação para ou reiniciar
- Sempre devolve a _mesma instância_ deste objeto, com os mesmo valores
- _CUIDADO_

## AddDbContext

### AddDbContext

- Item _especial_ do tipo _Scoped_
- Utilizado exclusivamente com _Entity Framework_
- Garante que a conexão só dura _até o fim da requisição_

## Extension Methods

### Extension Methods

- Permitem _adicionar comportamentos_ as classes built-in do .NET
- Como por exemplo o _WebApplicationBuilder.cs_
  - Mesmo se a classe for selada

## Registrando mais de uma implementação

### Um pouco mais

- Se podemos ter mais de uma implementacao por interface
- O que acontece quando registramos mais de um serviço?

### Sempre o último

- Neste caso, como _não especificamos_ a implementação, sempre será retornado a _última registrada_

### Em resumo

- Os serviços _estão sendo registrados_
- Porém o comportamento quando resolvemos um serviço é de _obter apenas o último_

## Service Descriptor

### Service Descriptor

- Descreve _como resolver_ uma dependência
- Determina o _tipo_ e _tempo de vida_ dela
- AddTransient, AddScoped e AddSingleton são "wrapers" deste item

## TryAdd e TryAddEnumerable

### TryAdd

- Inverte o comportamento
- Não dá erro, mas não duplica
- Compara apenas a abstração
  - Não registra duas implementações para uma mesma abstração (interface)
- Só vai registrar o _primeiro_ item
- como já existe uma implementação registrada para a interface _IService_, vai _ignorar as próximas tentativas_ de registro

### TryAddEnumerable

- TryAddEnumerable
- Permite registrar ambos (1 e 2)
- Porém não permite duplicar (2 e 2 por exemplo)
- Único (Interface e implementação)

## Formas de resolver dependências

### Resolvendo dependências

- Construtor
- Na assinatura do método
- No program
- No HttpContext

### No constructor

- Private readonly?
  - Qual a diferença de const?

### FromServices

- Obtém direto dos serviços
- No .NET 7 não precisa mais especificar _[FromServices]_

### Via HttpContext

- Podemos "recuperar" os serviços registrados utilizando o _HttpContext_

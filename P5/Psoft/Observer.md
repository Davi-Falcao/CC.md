---

tipo: anotacao

periodo: 5

disciplina: Psoft

trilhas:

- Engenharia de Software

---
## Propósito:

O **Observer** é um padrão de projeto comportamental que permite que você defina um mecanismo de assinatura para notificar múltiplos objetos sobre quaisquer eventos que aconteçam com o objeto que eles estão observando.

## Problema:

Imagine que você tem dois tipos de objetos: um `Customer` (Cliente) e uma `Store` (Loja). O cliente está muito interessado em uma marca particular de produto (por exemplo, um novo modelo de smartphone) que logo estará disponível na loja.

O cliente poderia visitar a loja todos os dias e checar a disponibilidade do produto. Mas enquanto o produto ainda está a caminho, a maioria dessas visitas seriam em vão (*polling*).

Por outro lado, a loja poderia enviar toneladas de e-mails (que podem ser considerados spam) para todos os clientes cada vez que um novo produto fica disponível. Isso salvaria alguns clientes de viagens intermináveis à loja, mas ao mesmo tempo chatearia outros clientes que não estão interessados nos novos produtos.

Parece que temos um conflito: ou o cliente perde tempo verificando a disponibilidade do produto, ou a loja gasta recursos notificando os clientes errados.

## Solução:

O objeto que tem algum estado interessante é frequentemente chamado de *sujeito* (subject), mas já que ele também vai notificar outros objetos sobre as mudanças em seu estado, vamos chamá-lo de **publicador** (*publisher*). Todos os outros objetos que querem rastrear mudanças no estado do publicador são chamados de **assinantes** (*subscribers*).

O padrão Observer sugere que você adicione um mecanismo de assinatura para a classe publicadora para que objetos individuais possam assinar ou cancelar a assinatura de uma corrente de eventos vinda daquele publicador. Esse mecanismo consiste em:

1. Um campo array/lista para armazenar uma lista de referências aos objetos assinantes.
2. Vários métodos públicos que permitem adicionar e remover assinantes daquela lista.

Agora, sempre que um evento importante acontece com o publicador, ele passa por seus assinantes e chama um método de notificação específico em seus objetos. É crucial que todos os assinantes implementem a mesma interface e que o publicador se comunique com eles apenas através dessa interface, reduzindo o [[Acoplamento|acoplamento]] entre quem emite eventos e quem reage a eles (como uma evolução estruturada de [[Callback|callbacks]]).

Um exemplo clássico é um editor de texto (`Editor`) que delega o controle de eventos a um `EventManager` (com `subscribe`, `unsubscribe` e `notify`). Ouvintes concretos como `LoggingListener` e `EmailAlertsListener` implementam a interface `EventListener` e reagem automaticamente quando arquivos são abertos ou salvos.

Para interpretar as setas, interfaces e agregações do diagrama, veja [[Interfaces e classes abstratas]] e [[Relações entre classes]].

## Analogia com o mundo real:

Se você assinar um jornal ou revista, não precisa mais ir até a banca verificar se a próxima edição já está disponível. Em vez disso, a publicadora envia novas edições diretamente para a sua caixa de correio logo após a publicação ou até mesmo antes.

A publicadora mantém uma lista de assinantes e sabe em quais revistas eles estão interessados. Os assinantes podem sair da lista a qualquer momento em que desejarem parar de receber novas edições.

## Estrutura:

```mermaid
classDiagram
	class Client
	class Publisher {
		-subscribers: Subscriber[]
		-mainState
		+subscribe(s: Subscriber)
		+unsubscribe(s: Subscriber)
		+notifySubscribers()
		+mainBusinessLogic()
	}
	class Subscriber {
		<<interface>>
		+update(context)
	}
	class ConcreteSubscribers {
		+update(context)
	}

	Client --> Publisher
	Client ..> ConcreteSubscribers
	Publisher o--> Subscriber : notifica
	Subscriber <|.. ConcreteSubscribers

	note for Publisher "for (s in subscribers)\n    s.update(this)"
	note for Client "s = new ConcreteSubscriber()\npublisher.subscribe(s)"
```

1. A **Publicadora** (*Publisher*) envia eventos de interesse para outros objetos. Esses eventos ocorrem quando a publicadora muda seu estado ou executa algum comportamento. As publicadoras contêm uma infraestrutura de inscrição que permite que novos assinantes se juntem e assinantes atuais saiam da lista.
2. Quando um novo evento acontece, a publicadora percorre a lista de assinantes e chama o método de notificação declarado na interface do assinante em cada objeto assinante.
3. A interface do **Assinante** (*Subscriber*) declara a interface de notificação. Na maioria dos casos, ela consiste em um único método `update`. O método pode ter vários parâmetros que permitem à publicadora passar alguns detalhes do evento junto com a atualização.
4. **Assinantes Concretos** executam algumas ações em resposta às notificações enviadas pela publicadora. Todas essas classes devem implementar a mesma interface para que a publicadora não fique acoplada a classes concretas.
5. Normalmente, os assinantes precisam de alguma informação contextual para lidar com a atualização corretamente. Por essa razão, as publicadoras frequentemente passam alguns dados de contexto como argumentos do método de notificação (ou passam a si mesmas, permitindo que o assinante busque os dados necessários diretamente).
6. O **Cliente** cria objetos publicadores e assinantes separadamente e então registra os assinantes para as atualizações da publicadora.

## Aplicabilidade

Utilize o padrão Observer quando mudanças no estado de um objeto podem precisar mudar outros objetos, e o conjunto atual de objetos é desconhecido de antemão ou muda dinamicamente.

Você pode enfrentar esse problema frequentemente ao trabalhar com classes da interface gráfica do usuário. Por exemplo, você criou uma classe botão personalizada e quer deixar os clientes engancharem algum código personalizado aos seus botões para que ele dispare sempre que o usuário pressionar um botão. O padrão Observer permite que qualquer objeto que implemente a interface de assinante assine notificações de evento nos objetos publicadores.

Utilize o padrão quando alguns objetos em sua aplicação devem observar outros, mas apenas por um tempo limitado ou em casos específicos.

A lista de inscrições é dinâmica, então assinantes podem entrar ou sair da lista sempre que precisarem.

## Como implementar

1. Olhe para sua lógica de negócio e tente dividi-la em duas partes: a funcionalidade central, independente de outro código, atuará como *publicadora*; o resto se transformará em um conjunto de classes *assinantes*.
2. Declare a interface do assinante. No mínimo, ela deve declarar um único método `update`.
3. Declare a interface da publicadora e descreva um par de métodos para adicionar e remover um objeto assinante da lista. Lembre-se de que as publicadoras devem trabalhar com assinantes apenas através da interface do assinante.
4. Decida onde colocar a lista de inscrições real e a implementação dos métodos de inscrição. Geralmente, esse código tem a mesma aparência para todos os tipos de publicadoras, então o lugar óbvio para colocá-lo é em uma classe abstrata derivada diretamente da interface da publicadora (ou em uma classe auxiliar dedicada, como `EventManager`).
5. Crie classes publicadoras concretas. Cada vez que algo importante acontece dentro de uma publicadora, ela deve notificar todos os seus assinantes.
6. Implemente os métodos de notificação de atualização nas classes assinantes concretas. A maioria dos assinantes precisará de alguns dados de contexto sobre o evento, que podem ser passados como um argumento do método de notificação.
7. O cliente deve criar todos os assinantes necessários e registrá-los nas publicadoras apropriadas.

| Prós                                                                                                      | Contras                                                     |
| --------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------- |
| _Princípio aberto/fechado_. Você pode introduzir novas classes assinantes sem ter que mudar o código da publicadora (e vice-versa se houver uma interface publicadora). | Assinantes são notificados em ordem aleatória.              |
| Você pode estabelecer relações entre objetos durante a execução.                                          |                                                             |

> [!cite] Fonte:
> https://refactoring.guru/pt-br/design-patterns/observer

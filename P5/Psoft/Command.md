---

tipo: anotacao

periodo: 5

disciplina: Psoft

trilhas:

- Engenharia de Software

---
## Propósito:

O **Command** é um padrão de projeto comportamental que transforma um pedido em um objeto independente que contém toda a informação sobre o pedido. Essa transformação permite que você parametrize métodos com diferentes pedidos, atrase ou coloque a execução do pedido em uma fila, e suporte operações que não podem ser feitas (ou que podem ser desfeitas).

## Problema:

Imagine que você está trabalhando em uma nova aplicação de editor de texto. Sua tarefa atual é criar uma barra de ferramentas com vários botões para diversas operações do editor. Você criou uma classe `Button` muito limpa que pode ser usada para botões na barra de ferramentas, bem como para botões genéricos em várias caixas de diálogo.

Embora todos esses botões pareçam semelhantes, todos eles devem fazer coisas diferentes. Onde você colocaria o código para os vários manipuladores de clique desses botões? A solução mais simples é criar toneladas de subclasses para cada lugar onde o botão é usado. Essas subclasses conteriam o código que teria de ser executado em um clique de botão.

```mermaid
classDiagram
	class Button
	class SaveButton
	class CopyButton
	class CutButton
	class PasteButton
	class PrintButton

	Button <|-- SaveButton
	Button <|-- CopyButton
	Button <|-- CutButton
	Button <|-- PasteButton
	Button <|-- PrintButton
```

Logo você percebe que essa abordagem é profundamente falha:

- Você tem um **número enorme de subclasses**, e isso seria aceitável se você não arriscasse quebrar o código nessas subclasses cada vez que modifica a classe base `Button`.
- O código da interface gráfica (GUI) tornou-se dependente do código volátil da lógica de negócio, gerando forte [[Acoplamento|acoplamento]].
- Algumas operações, como copiar e colar texto, precisam ser chamadas de vários lugares (botão na barra de ferramentas, menu de contexto ou atalho `Ctrl+C`). Sem desacoplar a solicitação, você acaba tendo que duplicar o código em várias classes ou fazer os menus dependerem dos botões.

## Solução:

Um bom projeto de software geralmente se baseia no princípio da **separação de interesses**, que resulta na divisão de uma aplicação em camadas (como uma camada para a interface gráfica do usuário e outra para a lógica de negócio). A camada GUI é responsável por renderizar a tela e capturar entradas, mas quando precisa fazer algo importante (como calcular um imposto ou editar texto), ela delega o trabalho para a camada de lógica de negócio.

O padrão Command sugere que objetos GUI não devem enviar esses pedidos diretamente. Em vez disso, você deve extrair todos os detalhes do pedido — o objeto que está sendo chamado, o nome do método e a lista de argumentos — para dentro de uma **classe comando separada** com um único método que aciona esse pedido.

Os objetos de comando servem como elos entre vários objetos GUI e objetos da lógica de negócio, funcionando como uma alternativa orientada a objetos aos [[Callback|callbacks]]. O objeto GUI não precisa saber qual objeto da lógica de negócio receberá o pedido e como ele será processado; ele apenas aciona o comando, que cuida de todos os detalhes.

Em um editor de texto, por exemplo, a classe `Editor` possui métodos como `getSelection()`, `deleteSelection()` e `replaceSelection(text)`. Os comandos concretos (`CopyCommand`, `CutCommand`, `PasteCommand`, `UndoCommand`) encapsulam cada ação, enquanto a classe `Application` configura os botões e atalhos e mantém o histórico de execuções (`CommandHistory`) para suportar desfazer (*undo*).

Para interpretar as setas, interfaces e relacionamentos do diagrama, veja [[Interfaces e classes abstratas]] e [[Relações entre classes]].

## Analogia com o mundo real:

Depois de uma longa caminhada pela cidade, você entra em um bom restaurante e senta-se a uma mesa junto à janela. Um garçom simpático vem até você e rapidamente anota o seu pedido em um pedaço de papel. O garçom vai para a cozinha e cola o pedido na parede. Depois de um tempo, o pedido vai para o chefe de cozinha, que o lê e prepara a refeição. O cozinheiro coloca a refeição em uma bandeja junto com o pedido. O garçom descobre a bandeja, verifica o pedido para certificar-se de que tudo está como você queria, e traz tudo para a sua mesa.

O **pedido no papel** serve como um comando: ele permanece em uma fila até que o chefe esteja pronto para atendê-lo, e contém todas as informações relevantes necessárias para preparar a refeição. Isso permite que o chefe comece a cozinhar imediatamente em vez de correr até a mesa para perguntar os detalhes do pedido diretamente a você.

## Estrutura:

```mermaid
classDiagram
	class Client
	class Invoker {
		-command: Command
		+setCommand(command)
		+executeCommand()
	}
	class Command {
		<<interface>>
		+execute()
	}
	class ConcreteCommand1 {
		-receiver: Receiver
		-params
		+ConcreteCommand1(receiver, params)
		+execute()
	}
	class ConcreteCommand2 {
		+execute()
	}
	class Receiver {
		+operation(a, b, c)
	}

	Client --> Invoker
	Client --> Receiver
	Client ..> ConcreteCommand1
	Invoker o--> Command : aciona
	Command <|.. ConcreteCommand1
	Command <|.. ConcreteCommand2
	ConcreteCommand1 --> Receiver : delega

	note for Invoker "command.execute()"
	note for ConcreteCommand1 "receiver.operation(params)"
	note for Client "copy = new ConcreteCommand1(receiver, params)\ninvoker.setCommand(copy)"
```

1. A classe **Remetente** (ou *Invoker*) é responsável por iniciar os pedidos. Essa classe deve ter um campo para armazenar uma referência a um objeto comando. O remetente aciona esse comando em vez de enviar o pedido diretamente ao destinatário. Observe que o remetente não é responsável por criar o objeto comando; geralmente ele recebe um comando pré-criado do cliente através do construtor.
2. A interface **Command** geralmente declara apenas um único método para executar o comando (`execute()`).
3. **Comandos Concretos** implementam vários tipos de pedidos. Um comando concreto não deve realizar o trabalho por conta própria, mas passar a chamada para um dos objetos da lógica de negócio. Contudo, para simplificar o código, essas classes podem ser fundidas. Os parâmetros necessários para executar um método em um objeto destinatário podem ser declarados como campos no comando concreto, que pode ser tornado imutável permitindo sua inicialização apenas pelo construtor.
4. A classe **Destinatária** (ou *Receiver*) contém alguma lógica de negócio. Quase qualquer objeto pode atuar como um destinatário. A maioria dos comandos apenas lida com os detalhes de como um pedido é passado para o destinatário, enquanto o destinatário em si faz o trabalho real.
5. O **Cliente** cria e configura objetos comando concretos. O cliente deve passar todos os parâmetros do pedido, incluindo uma instância do destinatário, para o construtor do comando. Depois disso, o comando resultante pode ser associado com um ou múltiplos remetentes.

## Aplicabilidade

Utilize o padrão Command quando você quer parametrizar objetos com operações.

O padrão Command pode transformar uma chamada de método específica em um objeto independente. Essa mudança abre várias possibilidades de uso interessantes: você pode passar comandos como argumentos de métodos, armazená-los dentro de outros objetos, trocar comandos ligados durante o tempo de execução, etc.

Utilize o padrão Command quando você quer colocar operações em fila, agendar sua execução, ou executá-las remotamente.

Como qualquer outro objeto, um comando pode ser serializado, o que significa convertê-lo em uma string que pode ser facilmente escrita em um arquivo ou banco de dados. Mais tarde, a string pode ser restaurada como o objeto comando inicial. Assim, você pode atrasar e agendar a execução do comando. Mas há mais: da mesma forma, você pode colocar em fila, fazer registro de log, ou enviar comandos pela rede.

Utilize o padrão Command quando você quer implementar operações reversíveis.

Embora existam muitas maneiras de implementar desfazer/refazer (*undo/redo*), o padrão Command é talvez a mais popular de todas. Para poder reverter operações, você precisa implementar o histórico das operações executadas: uma pilha contendo todos os objetos comando executados junto com backups relacionados do estado da aplicação. Esse método tem duas desvantagens: não é tão fácil salvar o estado de uma aplicação porque parte dele pode ser privada (o que pode ser mitigado com o padrão *Memento*), e os backups podem consumir bastante memória. Às vezes existe uma alternativa: em vez de restaurar o estado antigo, o comando executa a operação inversa (embora também possa ser difícil ou impossível implementá-la).

## Como implementar

1. Declare a interface comando com um único método de execução (`execute()`).
2. Comece extraindo pedidos para dentro de classes comando concretas que implementam a interface comando. Cada classe deve ter um conjunto de campos para armazenar os argumentos do pedido junto com uma referência ao objeto destinatário real. Todos esses valores devem ser inicializados através do construtor do comando.
3. Identifique classes que irão atuar como *remetentes*. Adicione os campos para armazenar comandos nessas classes. Os remetentes devem comunicar-se com seus comandos apenas através da interface comando. Normalmente os remetentes não criam objetos comando por conta própria, mas os obtêm do código cliente.
4. Mude os remetentes para que eles executem o comando em vez de enviar um pedido diretamente ao destinatário.
5. O cliente deve inicializar objetos na seguinte ordem: criar os destinatários, criar os comandos (associando-os aos destinatários se necessário) e criar os remetentes (associando-os aos comandos específicos).

| Prós                                                                                                                                                              | Contras                                                                                                                            |
| ----------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------- |
| _Princípio de responsabilidade única_. Você pode desacoplar classes que invocam operações de classes que fazem essas operações.                                   | O código pode ficar mais complicado, já que você está introduzindo uma nova camada entre remetentes e destinatários.               |
| _Princípio aberto/fechado_. Você pode introduzir novos comandos na aplicação sem quebrar o código cliente existente.                                              |                                                                                                                                    |
| Você pode implementar desfazer/refazer (*undo/redo*).                                                                                                             |                                                                                                                                    |
| Você pode implementar a execução adiada de operações.                                                                                                             |                                                                                                                                    |
| Você pode montar um conjunto de comandos simples em um comando complexo.                                                                                          |                                                                                                                                    |

> [!cite] Fonte:
> https://refactoring.guru/pt-br/design-patterns/command

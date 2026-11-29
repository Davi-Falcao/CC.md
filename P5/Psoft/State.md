---

tipo: anotacao

periodo: 5

disciplina: Psoft

trilhas:

- Engenharia de Software

---
## Propósito:

O **State** é um padrão de projeto comportamental que permite que um objeto altere seu comportamento quando seu estado interno muda. Parece como se o objeto mudasse de classe.

## Problema:

O padrão State está intimamente relacionado ao conceito de [[Máquina de estados finitos|Máquina de Estado Finito]]. A ideia principal é que, em qualquer dado momento, há um número *finito* de *estados* que um programa pode estar. Dentro de qualquer estado único, o programa se comporta de forma diferente, e o programa pode ser trocado de um estado para outro instantaneamente.

Imagine uma classe `Document` (Documento). Um documento pode estar em um dos três estados: `Draft` (Rascunho), `Moderation` (Moderação) e `Published` (Publicado). O método `publish` do documento funciona de forma um pouco diferente em cada estado:

- Em `Draft`, ele move o documento para moderação.
- Em `Moderation`, ele torna o documento público, mas apenas se o usuário atual for um administrador.
- Em `Published`, ele não faz nada.

Máquinas de estado geralmente são implementadas com muitos operadores condicionais (`if` ou `switch`) que selecionam o comportamento apropriado dependendo do estado atual do objeto.

A maior fraqueza de uma máquina de estado baseada em condicionais se revela uma vez que começamos a adicionar mais e mais estados e comportamentos dependentes de estado à classe `Document`. A maioria dos métodos vai conter condicionais monstruosos que escolhem o comportamento apropriado de um método de acordo com o estado atual. Código como esse é muito difícil de manter, porque qualquer mudança na lógica de transição pode exigir a mudança de condicionais de estado em todos os métodos — transformando o código em uma [[Classe monolítica|classe monolítica]].

## Solução:

O padrão State sugere que você crie novas classes para todos os estados possíveis de um objeto e extraia todos os comportamentos específicos de estado para dentro dessas classes.

Ao invés de implementar todos os comportamentos por conta própria, o objeto original, chamado **contexto**, armazena uma referência para um dos objetos de estado que representa seu estado atual, e delega todo o trabalho relacionado ao estado para aquele objeto.

Por exemplo, em um reprodutor de áudio (`AudioPlayer`), os botões se comportam de modo diferente conforme o estado atual (`LockedState`, `ReadyState`, `PlayingState`): em `ReadyState`, apertar *play* inicia a reprodução e muda o estado do player para `PlayingState`; em `LockedState`, os botões são ignorados.

Para fazer a transição do contexto para outro estado, substitua o objeto de estado ativo por outro objeto que represente o novo estado. Isso só é possível se todas as classes de estado seguirem a mesma interface e o contexto trabalhar com esses objetos através dessa interface.

Para interpretar as interfaces, herança e relacionamentos do diagrama, veja [[Interfaces e classes abstratas]] e [[Relações entre classes]].

## Analogia com o mundo real:

Os botões e interruptores em seu smartphone se comportam de forma diferente dependendo do estado atual do dispositivo:

- Quando o telefone está **desbloqueado**, apertar botões leva à execução de várias funções.
- Quando o telefone está **bloqueado**, apertar qualquer botão leva à tela de desbloqueio.
- Quando a **bateria está fraca**, apertar qualquer botão mostra a tela de carregamento.

## Estrutura:

```mermaid
classDiagram
	class Client
	class Context {
		-state: State
		+Context(initialState)
		+changeState(state)
		+doThis()
		+doThat()
	}
	class State {
		<<interface>>
		+doThis()
		+doThat()
	}
	class ConcreteStates {
		-context: Context
		+setContext(context)
		+doThis()
		+doThat()
	}

	Client ..> Context
	Client ..> ConcreteStates
	Context o--> State : delega
	State <|.. ConcreteStates
	ConcreteStates --> Context : referencia

	note for Context "state.doThis()"
	note for ConcreteStates "state = new OtherState()\ncontext.changeState(state)"
```

1. **Contexto** armazena uma referência para um dos objetos de estado concreto e delega a ele todo o trabalho específico de estado. O contexto se comunica com o objeto de estado através da interface de estado. O contexto expõe um setter para passar a ele um novo objeto de estado.
2. A interface **State** declara os métodos específicos de estado. Esses métodos devem fazer sentido para todos os estados concretos, porque você não quer que alguns dos seus estados tenham métodos inúteis que nunca serão chamados.
3. **Estados Concretos** fornecem suas próprias implementações para os métodos específicos de estado. Para evitar duplicação de código semelhante em vários estados, você pode fornecer classes abstratas intermediárias que encapsulam alguns comportamentos comuns. Os objetos de estado podem armazenar uma referência inversa para o objeto de contexto: através dessa referência, o estado pode buscar qualquer informação necessária do objeto de contexto, bem como iniciar transições de estado.
4. Tanto o contexto quanto os estados concretos podem definir o próximo estado do contexto e realizar a troca real de estado substituindo o objeto de estado ligado ao contexto.

> [!note] Diferença para o Strategy
> A estrutura do State pode parecer muito parecida com a do [[Strategy]], mas há uma diferença essencial: no **State**, os estados particulares podem ter consciência uns dos outros e iniciar transições de um estado para outro, enquanto as **estratégias** quase nunca sabem umas das outras.

## Aplicabilidade

Utilize o padrão State quando você tem um objeto que se comporta de maneira diferente dependendo do seu estado atual, o número de estados é enorme, e o código específico de estado muda com frequência.

O padrão sugere que você extraia todo o código específico de estado para dentro de um conjunto de classes distintas. Como resultado, você pode adicionar novos estados ou alterar os existentes independentemente uns dos outros, reduzindo o custo de manutenção.

Utilize o padrão quando você tem uma classe populada com condicionais gigantes que alteram como a classe se comporta de acordo com os valores atuais dos campos da classe.

O padrão State permite extrair ramos desses condicionais para métodos de classes de estado correspondentes. Ao fazer isso, você também pode limpar campos temporários e métodos auxiliares envolvidos no código específico de estado de fora da sua classe principal.

Utilize o padrão State quando você tem muito código duplicado em estados e transições semelhantes de uma máquina de estado baseada em condições.

O padrão State permite compor hierarquias de classes de estado e reduzir a duplicação extraindo código comum para dentro de classes base abstratas.

## Como implementar

1. Decida qual classe vai atuar como o contexto. Pode ser uma classe existente que já possui o código dependente de estado, ou uma nova classe se o código de estado estiver distribuído por várias classes.
2. Declare a interface de estado. Embora ela possa espelhar todos os métodos declarados no contexto, foque apenas naqueles que podem conter comportamento específico de estado.
3. Para cada estado real, crie uma classe que deriva da interface de estado. Depois passe pelos métodos do contexto e extraia todo o código relacionado àquele estado para dentro da sua classe recém-criada. Ao mover o código para a classe de estado, você pode descobrir que ele depende de membros privados do contexto; torne esses membros públicos ou extraia o comportamento para a classe de estado usando uma referência inversa ao contexto.
4. Na classe de contexto, adicione um campo de referência do tipo da interface de estado e um setter público que permita substituir o valor desse campo.
5. Passe pelos métodos do contexto novamente e substitua condicionais vazios de estado por chamadas aos métodos correspondentes do objeto de estado.
6. Para trocar o estado do contexto, crie uma instância de uma das classes de estado e passe-a para o contexto. Você pode fazer isso dentro do próprio contexto, nos vários estados, ou no cliente. Onde quer que isso seja feito, a classe se torna dependente da classe de estado concreto que ela instancia.

| Prós                                                                                                                                    | Contras                                                                                                                                          |
| --------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| _Princípio de responsabilidade única_. Organiza o código relacionado a estados particulares em classes separadas.                         | Aplicar o padrão pode ser um exagero se uma máquina de estado só tem alguns estados ou raramente muda.                                           |
| _Princípio aberto/fechado_. Introduz novos estados sem mudar classes de estado existentes ou o contexto.                                 |                                                                                                                                                  |
| Simplifica o código do contexto ao eliminar condicionais de máquinas de estado pesados.                                                 |                                                                                                                                                  |

> [!cite] Fonte:
> https://refactoring.guru/pt-br/design-patterns/state

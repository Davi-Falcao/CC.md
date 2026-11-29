---

tipo: anotacao

periodo: 5

disciplina: Psoft

trilhas:

- Engenharia de Software

---
## Propósito:

O **Composite** é um padrão de projeto estrutural que permite que você componha objetos em [[Estrutura em árvore|estruturas de árvores]] e então trabalhe com essas estruturas como se elas fossem objetos individuais.

## Problema:

Usar o padrão Composite faz sentido apenas quando o modelo central da sua aplicação pode ser representado como uma árvore.

Por exemplo, imagine que você tem dois tipos de objetos: `Product` (Produtos) e `Box` (Caixas). Uma `Box` pode conter diversos `Product` bem como várias `Box` menores. Essas `Box` menores também podem conter alguns `Product` ou até mesmo `Box` ainda menores, e assim por diante.

Digamos que você decida criar um sistema de pedidos (`Order`) que usa essas classes. Os pedidos podem conter produtos simples sem qualquer embalagem, bem como caixas cheias de produtos... e outras caixas. Como você determinaria o preço total de um pedido desses?

Você poderia tentar a abordagem direta: desembrulhar todas as caixas, passar por todos os produtos e então calcular o total. Isso seria viável no mundo real; mas em um programa, não é tão simples quanto rodar um laço. Você teria que saber as classes de `Product` e `Box` que está percorrendo, o nível de aninhamento das caixas e outros detalhes desagradáveis de antemão. Tudo isso torna a abordagem direta muito difícil ou até impossível.

## Solução:

O padrão Composite sugere que você trabalhe com `Product` e `Box` através de uma interface comum que declara um método para calcular o preço total.

Como funcionaria esse método? Para um produto, ele simplesmente retornaria o preço do produto. Para uma caixa, ele percorreria cada item que a caixa contém, perguntaria seu preço e então retornaria o total dessa caixa. Se um desses itens fosse uma caixa menor, essa caixa também começaria a percorrer seu conteúdo, e assim por diante, até que os preços de todos os componentes internos fossem calculados. Uma caixa poderia até adicionar algum custo extra ao preço final, como o custo de embalagem.

O maior benefício dessa abordagem é que você não precisa se importar com as classes concretas dos objetos que compõem a árvore. Você não precisa saber se um objeto é um produto simples ou uma caixa sofisticada. Você pode tratá-los todos da mesma maneira através da interface comum. Quando você chama um método, os próprios objetos passam o pedido para baixo na árvore.

Em um editor gráfico (`ImageEditor`), o mesmo princípio aparece com formas geométricas: `Dot` (Ponto) e `Circle` (Círculo) são folhas que implementam a interface `Graphic`, enquanto `CompoundGraphic` agrupa outros objetos `Graphic` (folhas ou outros compostos) e repassa operações como `move(x, y)` e `draw()` recursivamente.

Para entender os símbolos de interface, herança e agregação no diagrama, veja [[Interfaces e classes abstratas]] e [[Relações entre classes]].

## Analogia com o mundo real:

Os exércitos da maioria dos países são estruturados como hierarquias. Um exército consiste em várias divisões; uma divisão é um conjunto de brigadas; e uma brigada consiste em pelotões, que podem ser divididos em esquadrões. Por fim, um esquadrão é um pequeno grupo de soldados reais. As ordens são dadas no topo da hierarquia e passadas para baixo em cada nível até que cada soldado saiba o que tem que fazer.

## Estrutura:

```mermaid
classDiagram
	class Client
	class Component {
		<<interface>>
		+execute()
	}
	class Leaf {
		+execute()
	}
	class Composite {
		-children: Component[]
		+add(c: Component)
		+remove(c: Component)
		+getChildren(): Component[]
		+execute()
	}

	Client --> Component
	Component <|.. Leaf
	Component <|.. Composite
	Composite o--> Component : contém

	note for Leaf "Faz algum trabalho"
	note for Composite "Delega todo o trabalho aos filhos\nfor (c in children) c.execute()"
```

1. A interface **Componente** (`Component`) descreve operações que são comuns tanto para elementos simples como para elementos complexos da árvore.
2. A **Folha** (`Leaf`) é um elemento básico de uma árvore que não tem sub-elementos. Geralmente, os componentes folha acabam fazendo a maior parte do trabalho real, já que não têm ninguém para quem delegar o trabalho.
3. O **Contêiner** (ou *Composite*) é um elemento que tem sub-elementos: folhas ou outros contêineres. Um contêiner não conhece as classes concretas de seus filhos. Ele trabalha com todos os sub-elementos apenas através da interface componente. Ao receber um pedido, o contêiner delega o trabalho para seus sub-elementos, processa os resultados intermediários e retorna o resultado final para o cliente.
4. O **Cliente** trabalha com todos os elementos através da interface componente. Como resultado, o cliente pode trabalhar da mesma forma tanto com elementos simples como com elementos complexos da árvore.

## Aplicabilidade

Utilize o padrão Composite quando você tem que implementar uma estrutura de objetos semelhante a uma árvore.

O padrão Composite fornece dois tipos de elementos básicos que compartilham uma interface comum: folhas simples e contêineres complexos. Um contêiner pode ser composto tanto por folhas como por outros contêineres. Isso permite que você construa uma estrutura de objetos recursiva e aninhada que se parece com uma árvore.

Utilize o padrão quando você quer que o código cliente trate tanto os objetos simples como os compostos de forma uniforme.

Todos os elementos definidos pelo padrão Composite compartilham uma interface comum. Usando essa interface, o cliente não precisa se preocupar com a classe concreta dos objetos com os quais trabalha.

## Como implementar

1. Certifique-se de que o modelo central da sua aplicação possa ser representado como uma estrutura em árvore. Tente dividi-lo em elementos simples e contêineres. Lembre-se de que os contêineres devem poder conter tanto elementos simples quanto outros contêineres.
2. Declare a interface componente com uma lista de métodos que fazem sentido tanto para componentes simples quanto para complexos.
3. Crie uma classe folha para representar elementos simples. Um programa pode ter várias classes folha diferentes.
4. Crie uma classe contêiner para representar elementos complexos. Nessa classe, forneça um campo de array ou lista para armazenar referências aos sub-elementos. O array deve poder armazenar tanto folhas quanto contêineres, então certifique-se de declará-lo com o tipo da interface componente. Ao implementar os métodos da interface componente, lembre-se de que um contêiner deve delegar a maior parte do trabalho para os sub-elementos.
5. Por fim, defina os métodos para adicionar e remover elementos filhos no contêiner. Lembre-se de que essas operações podem ser declaradas na interface componente: isso violaria o *Princípio de segregação de interface* porque os métodos ficariam vazios na classe folha, mas permitiria ao cliente tratar todos os elementos igualmente, mesmo ao compor a árvore.

| Prós                                                                                                               | Contras                                                                                                                                                                          |
| ------------------------------------------------------------------------------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Você pode trabalhar com estruturas de árvore complexas mais facilmente: use o polimorfismo e a recursão a seu favor. | Pode ser difícil fornecer uma interface comum para classes cuja funcionalidade difere muito. Em certos cenários, você precisaria generalizar demais a interface componente. |
| _Princípio aberto/fechado_. Você pode introduzir novos tipos de elementos na aplicação sem quebrar o código existente. |                                                                                                                                                                                  |

> [!cite] Fonte:
> https://refactoring.guru/pt-br/design-patterns/composite

---

tipo: anotacao

periodo: 5

disciplina: Psoft

trilhas:

- Engenharia de Software

---
## Propósito:

O **Singleton** é um padrão de projeto criacional que permite a você garantir que uma classe tenha apenas uma instância, enquanto provê um ponto de acesso global para essa instância.

## Problema:

O padrão Singleton resolve dois problemas de uma só vez, violando o **Princípio de responsabilidade única**:

1. **Garantir que uma classe tenha apenas uma única instância.** Por que alguém iria querer controlar quantas instâncias uma classe tem? A razão mais comum para isso é controlar o acesso a algum recurso compartilhado — por exemplo, uma base de dados ou um arquivo.

   Funciona assim: imagine que você criou um objeto, mas depois de um tempo você decide criar um novo. Ao invés de receber um objeto fresco, você receberá aquele que já foi criado. Observe que esse comportamento é impossível de implementar com um construtor normal, já que uma chamada de construtor **sempre** deve retornar um novo objeto por definição.

2. **Fornecer um ponto de acesso global para aquela instância.** Lembra-se daquelas variáveis globais que você (tudo bem, digamos que eu) usava para armazenar alguns objetos essenciais? Embora elas sejam muito úteis, elas também são muito inseguras, já que qualquer código pode potencialmente sobrescrever o conteúdo dessas variáveis e quebrar a aplicação.

   Da mesma forma que uma variável global, o padrão Singleton permite que você acesse algum objeto de qualquer lugar no programa. Contudo, ele também protege aquela instância de ser sobrescrita por outro código.

Há outro lado desse problema: você não quer que o código que resolve o problema #1 fique espalhado por todo o programa. É muito melhor tê-lo dentro de uma única classe, especialmente se o resto do código já depende dela.

Hoje em dia, o padrão Singleton tornou-se tão popular que as pessoas podem chamar algo de *singleton* mesmo se ele resolve apenas um dos problemas listados. Por conta dessas limitações em arquitetura e testes, ele é frequentemente criticado como um [[Antipadrão|antipadrão]].

## Solução:

Todas as implementações do Singleton têm esses dois passos em comum:

- **Tornar o construtor padrão privado**, para evitar que outros objetos usem o operador `new` com a classe Singleton.
- **Criar um método estático de criação** que age como um construtor. Sob os panos, esse método chama o construtor privado para criar um objeto e o salva em um campo estático. Todas as chamadas seguintes para esse método retornam o objeto em cache.

Se o seu código tem acesso à classe Singleton, então ele será capaz de chamar o método estático do Singleton. Então sempre que aquele método é chamado, o mesmo objeto é sempre retornado.

## Analogia com o mundo real:

O governo é um excelente exemplo de um padrão Singleton. Um país pode ter apenas um governo oficial. Independentemente das identidades pessoais dos indivíduos que formam governos, o título, “O Governo de X”, é um ponto de acesso global que identifica o grupo de pessoas no comando.

## Estrutura:

```mermaid
classDiagram
	class Singleton {
		-instance: Singleton$
		-Singleton()
		+getInstance()$ Singleton
		+businessLogic()
	}
	class Client

	Client --> Singleton : getInstance()

	note for Singleton "if (instance == null) {\n    instance = new Singleton()\n}\nreturn instance"
```

1. A classe **Singleton** declara o método estático `getInstance` que retorna a mesma instância de sua própria classe.
2. O construtor do **Singleton** deve ser escondido do código **cliente**. Chamar o método `getInstance` deve ser a única maneira de obter o objeto Singleton.

## Aplicabilidade

Utilize o padrão Singleton quando uma classe em seu programa deve ter apenas uma instância disponível para todos os seus clientes; por exemplo, um único objeto de base de dados compartilhado por diferentes partes do programa.

O padrão Singleton desabilita todos os outros meios de criar objetos de uma classe exceto o método especial de criação. Esse método cria um novo objeto ou retorna um existente se ele já foi criado.

Utilize o padrão Singleton quando você precisa de um controle mais estrito sobre as variáveis globais.

Ao contrário das variáveis globais, o padrão Singleton garante que há apenas uma instância de uma classe. Nada, exceto a própria classe singleton, pode substituir a instância armazenada em cache. Observe que você sempre pode ajustar essa limitação e permitir a criação de qualquer número de instâncias singleton. O único trecho de código que precisa ser alterado é o corpo do método `getInstance`.

## Como implementar

1. Adicione um campo estático privado na classe para o armazenamento da instância singleton.
2. Declare um método de criação estático público para obter a instância singleton.
3. Implemente a "[[Inicialização tardia|inicialização preguiçosa (lazy initialization)]]" dentro do método estático. Ele deve criar um novo objeto na sua primeira chamada e colocá-lo no campo estático. O método deve sempre retornar aquela instância em todas as chamadas subsequentes.
4. Torne o construtor da classe privado. O método estático da classe ainda será capaz de chamar o construtor, mas não os outros objetos.
5. Vá até o código cliente e substitua todas as chamadas diretas ao construtor do singleton por chamadas ao seu método estático de criação.

| Prós                                                                                                                               | Contras                                                                                                                                                                                 |
| ---------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Você pode ter certeza que uma classe só terá uma única instância.                                                                  | Viola o _Princípio de responsabilidade única_. O padrão resolve dois problemas de uma só vez.                                                                                           |
| Você ganha um ponto de acesso global para aquela instância.                                                                        | O padrão Singleton pode mascarar um design ruim, por exemplo, quando os componentes do programa sabem muito sobre cada um.                                                              |
| O objeto singleton é inicializado somente quando for pedido pela primeira vez ([[Inicialização tardia\|inicialização tardia]]).    | O padrão requer tratamento especial em um ambiente multithread para que múltiplas *threads* não possam criar um objeto singleton várias vezes.                                           |
|                                                                                                                                    | Pode ser difícil fazer testes unitários do código cliente do Singleton, porque muitos frameworks de teste dependem de herança ao produzir objetos *mock* (e métodos estáticos não podem ser sobrescritos na maioria das linguagens). |

> [!cite] Fonte:
> https://refactoring.guru/pt-br/design-patterns/singleton

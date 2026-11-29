---

tipo: anotacao

periodo: 5

disciplina: Psoft

trilhas:

- Engenharia de Software

---
## O que é:

Uma **estrutura em árvore** organiza objetos em uma hierarquia de **partes simples** (folhas) e **contêineres** (nós compostos) que podem agrupar tanto folhas quanto outros contêineres em vários níveis de profundidade.

## Problema:

Imagine um sistema de pedidos com `Produto` e `Caixa`, onde uma `Caixa` pode guardar produtos e caixas menores. Se o código cliente precisar calcular o preço total verificando manualmente o tipo concreto de cada item e abrindo caixa por caixa com condicionais e laços específicos, a lógica fica rígida e fortemente acoplada às classes concretas.

## Relação com os padrões:

O padrão [[Composite]] modela essa hierarquia fazendo com que folhas e contêineres implementem a mesma [[Interfaces e classes abstratas|interface]] componente. Assim, o cliente chama o mesmo método (como `executar()` ou `getPreco()`) em qualquer nó da árvore, e o contêiner delega a operação recursivamente aos seus filhos.

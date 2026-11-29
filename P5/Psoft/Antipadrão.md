---

tipo: anotacao

periodo: 5

disciplina: Psoft

trilhas:

- Engenharia de Software

---
## O que é:

Um **antipadrão** (*anti-pattern*) é uma solução recorrente que à primeira vista parece prática ou elegante, mas que na prática gera mais problemas de manutenção, acoplamento ou testabilidade do que resolve.

## Por que o Singleton costuma ser visto assim:

Embora o [[Singleton]] seja um padrão clássico do catálogo GoF, muitos desenvolvedores o classificam como antipadrão pelos efeitos colaterais que ele introduz:

- **Violação do Princípio da Responsabilidade Única:** a classe passa a controlar sua própria criação única além de cumprir sua regra de negócio.
- **Estado global disfarçado:** qualquer trecho do código pode acessar e alterar a instância globalmente, criando dependências ocultas que não aparecem nos parâmetros de métodos ou construtores.
- **Dificuldade em testes unitários:** como o ponto de acesso costuma ser um método estático e o construtor é privado, substituir o objeto por um *mock* ou isolar testes fica difícil (estado de um teste pode vazar para o próximo).
- **Complexidade em concorrência:** em ambientes com múltiplas *threads*, garantir que apenas uma instância seja criada exige sincronização cuidadosa.

## Quando evitar:

Prefira passar dependências explicitamente (por construtor ou método) em vez de buscá-las por um ponto de acesso global estático, reservando o [[Singleton]] apenas para casos em que uma única instância compartilhada é estritamente necessária.

---

tipo: anotacao

periodo: 5

disciplina: Psoft

trilhas:

- Engenharia de Software

---
## O que é:

**Inicialização tardia** (*lazy initialization*) é a técnica de adiar a criação de um objeto — ou o cálculo de um recurso custoso — até o exato momento em que ele é solicitado pela primeira vez.

## Como funciona:

Em vez de instanciar o objeto na inicialização do programa ou no carregamento da classe, o código guarda uma referência inicialmente vazia (`null`). Quando o objeto é pedido:

1. Verifica se a instância já existe.
2. Se não existir, cria e armazena a instância em cache.
3. Retorna a instância armazenada.

## Relação com padrões e cuidados:

No [[Singleton]], o método estático `getInstance()` usa inicialização tardia para garantir que a instância única só seja alocada se o programa realmente precisar dela.

> [!warning] Atenção em ambientes multithread
> Se duas *threads* verificarem ao mesmo tempo que a instância ainda não existe, ambas podem criar objetos diferentes e quebrar a garantia de instância única. Nesses cenários, é necessário sincronizar a criação ou usar inicialização antecipada (*eager initialization*) segura por *thread*.

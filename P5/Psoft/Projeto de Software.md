---

tipo: anotacao

periodo: 5

disciplina: Psoft

trilhas:

- Engenharia de Software

---
# Padrões de Projeto

> [!abstract] Sobre esta pasta
> Índice das notas desta pasta sobre padrões de projeto. Os links levam apenas aos arquivos que já existem.

## O que são padrões de projeto?

Padrões de projeto são soluções recorrentes para problemas comuns no desenho de software. Eles descrevem uma forma de organizar responsabilidades e relações entre objetos, não um código pronto para copiar. Servem também como vocabulário compartilhado para discutir escolhas de design. Use um padrão quando ele resolver um problema real: a simplicidade da solução importa mais do que aplicar um padrão por obrigação.

Os padrões podem ser agrupados pelo tipo de problema que ajudam a resolver. 
## Notas desta pasta

| Nota          | Categoria      | Pergunta central                                                               |
| ------------- | -------------- | ------------------------------------------------------------------------------ |
| [[Bridge]]    | Estrutural     | Como variar uma abstração e sua implementação independentemente?               |
| [[Strategy]]  | Comportamental | Como trocar algoritmos sem alterar o objeto que os utiliza?                    |
| [[Singleton]] | Criacional     | Como garantir uma única instância com acesso global?                           |
| [[Command]]   | Comportamental | Como encapsular pedidos como objetos para parametrizar, enfileirar e desfazer? |
| [[State]]     | Comportamental | Como alterar o comportamento de um objeto quando seu estado interno muda?      |
| [[Composite]] | Estrutural     | Como compor objetos em árvore e tratá-los de forma uniforme?                   |
| [[Observer]]  | Comportamental | Como notificar múltiplos objetos quando ocorre uma mudança de estado?          |

## Conceitos relacionados

| Nota                          | Pergunta central                                                      |
| ----------------------------- | --------------------------------------------------------------------- |
| [[Código monolítico]]         | Por que mudanças em uma parte do código afetam tantas outras?         |
| [[Classe monolítica]]         | Quando uma classe concentra responsabilidades demais?                 |
| [[Acoplamento]]               | Por que dependências fortes entre classes dificultam mudanças?        |
| [[Antipadrão]]                | Quando uma solução comum gera mais problemas do que resolve?          |
| [[Inicialização tardia]]      | Como adiar a criação de um objeto até o primeiro uso?                 |
| [[Callback]]                  | Como passar ações para serem executadas em resposta a eventos?        |
| [[Máquina de estados finitos]] | Como modelar comportamentos que dependem de estados e transições?    |
| [[Estrutura em árvore]]       | Como organizar partes simples e compostas em hierarquias recursivas?  |

## Fundamentos de UML

| Nota | Pergunta central |
| --- | --- |
| [[Relações entre classes]] | O que significam as linhas, setas e losangos de um diagrama de classes? |
| [[Interfaces e classes abstratas]] | Como identificar contratos, bases abstratas, herança e implementação? |

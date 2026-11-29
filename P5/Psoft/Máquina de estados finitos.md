---

tipo: anotacao

periodo: 5

disciplina: Psoft

trilhas:

- Engenharia de Software

---
## O que é:

Uma **máquina de estados finitos** é um modelo de comportamento em que um objeto ou sistema pode estar em apenas **um** de um número finito de estados em qualquer instante, mudando de comportamento e realizando **transições** entre estados conforme eventos ou condições acontecem.

## Exemplo:

Considere um documento em um fluxo de publicação com três estados possíveis:

```mermaid
stateDiagram-v2
    [*] --> Rascunho
    Rascunho --> Moderacao : publicar()
    Moderacao --> Publicado : aprovar()
    Moderacao --> Rascunho : rejeitar()
    Publicado --> [*]
```

O mesmo método `publicar()` faz coisas diferentes dependendo do estado atual: em `Rascunho` ele envia para moderação; em `Moderacao` só publica se o usuário for administrador; em `Publicado` não faz nada.

## Problema com condicionais e solução:

Implementar máquinas de estados com grandes blocos `if` ou `switch` dentro de uma única classe torna o código inchado, repetitivo e difícil de estender quando surgem novos estados ou regras de transição (levando a uma [[Classe monolítica|classe monolítica]]). O padrão [[State]] resolve isso extraindo cada estado para uma classe separada que implementa uma [[Interfaces e classes abstratas|interface]] comum.

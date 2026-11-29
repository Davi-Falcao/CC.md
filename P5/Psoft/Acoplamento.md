---

tipo: anotacao

periodo: 5

disciplina: Psoft

trilhas:

- Engenharia de Software

---
## O que é:

**Acoplamento** é o grau de dependência entre duas classes ou módulos. Quando o acoplamento é alto, uma classe conhece detalhes internos ou implementações concretas de outra; qualquer mudança em uma tende a quebrar ou exigir alterações na outra.

## Problema:

Imagine uma classe de interface gráfica (como um botão) que chama diretamente métodos de uma classe de regra de negócio ou de acesso a banco de dados. Se a regra de negócio mudar de assinatura, de parâmetros ou precisar ser acionada também por um atalho de teclado, a interface precisa ser alterada junto. Em sistemas maiores, esse efeito cascata leva a um [[Código monolítico|código monolítico]].

## Como reduzir:

Dependa de contratos em vez de implementações concretas, usando [[Interfaces e classes abstratas|interfaces]] e [[Relações entre classes|delegação]]:

- No [[Command]], o remetente (`Invoker`) conhece apenas a interface do comando, sem depender do destinatário (`Receiver`) que executa a ação.
- No [[Observer]], o publicador (`Publisher`) notifica assinantes através de uma interface comum (`Subscriber`), sem saber quais classes concretas estão ouvindo.
- No [[Bridge]], a abstração delega detalhes de plataforma para uma interface de implementação.

Quanto menor o acoplamento entre camadas independentes, mais fácil é testar, reutilizar e estender cada parte isoladamente.

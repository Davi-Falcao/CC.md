---

tipo: anotacao

periodo: 5

disciplina: Psoft

trilhas:

- Engenharia de Software

---
## O que é:

Um **callback** é uma função ou trecho de código passado como argumento para outro componente, para que seja executado depois — normalmente em resposta a um evento (como o clique em um botão) ou ao término de uma operação.

## Limitações em orientação a objetos:

Em interfaces gráficas ou fluxos de eventos, callbacks simples funcionam bem para ações pontuais, mas começam a ficar difíceis de organizar quando é preciso:

- Guardar parâmetros e contexto da ação em um objeto próprio.
- Enfileirar solicitações, agendá-las ou executá-las mais tarde.
- Manter um histórico para desfazer (*undo*) ou refazer (*redo*) operações.
- Reaproveitar exatamente a mesma ação em botões, menus e atalhos diferentes.

## Relação com os padrões:

- O [[Command]] funciona como uma alternativa orientada a objetos aos callbacks: em vez de passar apenas uma função solta, você encapsula toda a solicitação em um objeto com um método `execute()`.
- O [[Observer]] estende a ideia de reação a eventos para múltiplos interessados, permitindo que vários assinantes se inscrevam e recebam notificações quando o estado de um objeto muda.

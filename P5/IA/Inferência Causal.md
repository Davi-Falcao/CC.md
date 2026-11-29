---
tipo: anotacao
periodo: 5
disciplina: IA
trilhas: []
---

# Inferência Causal

## Introdução

A **inferência causal** estuda como identificar e quantificar relações de **causa e efeito** a partir de dados observacionais ou experimentais. Enquanto a estatística tradicional e o aprendizado de máquina clássico focam em **associação** (correlação e predição), a inferência causal busca responder o que acontece quando **interagimos** com o sistema (*"correlação não implica causalidade"*).

## A Escada da Causalidade (Judea Pearl)

| Nível | Nome | Pergunta típica | Expressão matemática |
| --- | --- | --- | --- |
| **1. Associação** | *Ver* | Qual a probabilidade de $Y$ dado que observei $X$? | $P(Y \mid X = x)$ |
| **2. Intervenção** | *Fazer* | O que acontece com $Y$ se eu **forçar** $X = x$? | $P(Y \mid do(X = x))$ |
| **3. Contrafactual** | *Imaginar* | O que teria acontecido com $Y$ se $X$ tivesse sido $x'$, dado que observei $X = x$ e $Y = y$? | $P(Y_{x'} \mid X = x, Y = y)$ |

## Framework dos Resultados Potenciais (Rubin)

Considere um tratamento binário $T_i \in \{0, 1\}$ para cada indivíduo $i$:

- **$Y_i(1)$:** resultado potencial caso o indivíduo receba o tratamento ($T_i = 1$).
- **$Y_i(0)$:** resultado potencial caso o indivíduo não receba o tratamento ($T_i = 0$).

- **Efeito Causal Individual (ITE):**
  $$\tau_i = Y_i(1) - Y_i(0)$$

- **Problema Fundamental da Inferência Causal:** Nunca observamos $Y_i(1)$ e $Y_i(0)$ ao mesmo tempo para o mesmo indivíduo. O resultado observado $Y_i$ é dado por:
  $$Y_i = T_i \cdot Y_i(1) + (1 - T_i) \cdot Y_i(0)$$

- **Efeito Médio do Tratamento (ATE):**
  $$\text{ATE} = \mathbb{E}[Y(1) - Y(0)] = \mathbb{E}[Y(1)] - \mathbb{E}[Y(0)]$$

- **Efeito Médio do Tratamento nos Tratados (ATT):**
  $$\text{ATT} = \mathbb{E}[Y(1) - Y(0) \mid T = 1]$$

- **Por que associação $\neq$ causalidade (Viés de Seleção):**
  Ao comparar diretamente tratados e não tratados nos dados observados, obtemos:
  $$\mathbb{E}[Y \mid T = 1] - \mathbb{E}[Y \mid T = 0] = \underbrace{\mathbb{E}[Y(1) - Y(0) \mid T = 1]}_{\text{ATT}} + \underbrace{\big(\mathbb{E}[Y(0) \mid T = 1] - \mathbb{E}[Y(0) \mid T = 0]\big)}_{\text{Viés de seleção}}$$
  - Em **experimentos randomizados (RCTs)**, o tratamento $T$ é independente dos resultados potenciais: $(Y(1), Y(0)) \perp T$. Isso zera o viés de seleção e garante $\text{ATE} = \mathbb{E}[Y \mid T = 1] - \mathbb{E}[Y \mid T = 0]$.

## Modelos Causais Estruturais (SCM) e DAGs

Um **Modelo Causal Estrutural (SCM)** representa o mecanismo gerador dos dados como uma tupla $M = \langle U, V, F, P(U) \rangle$, onde $U$ são variáveis exógenas (ruído/fatores externos), $V$ são variáveis endógenas observadas e $F$ é o conjunto de equações estruturais:
$$V_i = f_i(\text{Pa}_i, U_i)$$
em que $\text{Pa}_i \subseteq V$ são os **pais causais** de $V_i$ em um **Grafo Acíclico Direcionado (DAG)**.

- **Fatoração Markoviana:**
  $$P(V_1, V_2, \dots, V_n) = \prod_{i=1}^{n} P(V_i \mid \text{Pa}_i)$$

- **Operador $do(\cdot)$ (Intervenção):**
  Ao aplicar uma intervenção $do(X = x)$, substituímos a equação estrutural de $X$ pela constante $x$ (removendo todas as arestas que entram em $X$ no DAG). Em geral:
  $$P(Y \mid do(X = x)) \neq P(Y \mid X = x)$$

## Estruturas Básicas em DAGs

As relações entre três variáveis seguem três blocos fundamentais:

- **Cadeia (Mediador):** $X \rightarrow M \rightarrow Y$
  - O fluxo causal passa por $M$. Condicionar em $M$ bloqueia a dependência entre $X$ e $Y$ ($X \perp Y \mid M$).

- **Garfo (Confundidor / *Confounder*):** $X \leftarrow Z \rightarrow Y$
  - $Z$ é uma causa comum que gera associação espúria entre $X$ e $Y$. Condicionar em $Z$ bloqueia o caminho de porta dos fundos ($X \perp Y \mid Z$).

- **Colisor (*Collider*):** $X \rightarrow C \leftarrow Y$
  - O caminho está naturalmente bloqueado ($X \perp Y$). Condicionar em $C$ (ou em um descendente de $C$) **abre** o caminho e induz dependência espúria (*viés de colisor*).

```mermaid
flowchart LR
    subgraph Cadeia
        X1[X] --> M1[M] --> Y1[Y]
    end
    subgraph Garfo
        Z2[Z] --> X2[X]
        Z2 --> Y2[Y]
    end
    subgraph Colisor
        X3[X] --> C3[C]
        Y3[Y] --> C3
    end
```

## Identificação Causal: Back-Door e Front-Door

Para estimar o efeito causal $P(y \mid do(x))$ usando apenas dados observacionais, precisamos eliminar a influência de caminhos espúrios (*back-door*).

### Critério de Back-Door (Porta dos Fundos)

- **Definição de Back-Door:** Um conjunto $Z$ de variáveis satisfaz o critério *back-door* relativo a pares ordenados de variáveis $(X, Y)$ em um DAG $G$ se:
  1. nenhum nó em $Z$ é descendente de $X$; e
  2. $Z$ bloqueia todo caminho entre $X$ e $Y$ que contém uma seta chegando em $X$.

- **Teorema de Ajuste de Back-Door:** Se um conjunto $Z$ de variáveis satisfaz o critério de *back-door* relativo a $(X, Y)$, então o efeito causal de $X$ em $Y$ é identificável e é dado por:
  $$P(y \mid do(x)) = \sum_{z \in Z} P(y \mid x, z) \cdot P(z)$$

### Critério de Front-Door (Porta da Frente)

Quando existe um confundidor não observado $U$ entre $X$ e $Y$ (onde o critério *back-door* falha por não ser possível condicionar em $U$), ainda é possível identificar o efeito causal por meio de uma variável mediadora $Z$.

Um conjunto $Z$ de variáveis satisfaz o **critério de front-door** relativo ao par ordenado de variáveis $(X, Y)$ se:

1. $Z$ intercepta todos os caminhos diretos de $X$ a $Y$;
2. Não há caminhos *back-door* desbloqueados de $X$ para $Z$; e
3. Todos os caminhos *back-door* de $Z$ para $Y$ são bloqueados por $X$.

- **Teorema de Ajuste de Front-Door:** Se $Z$ satisfaz o critério de front-door relativo a $(X, Y)$ e $P(x, z) > 0$, então o efeito causal de $X$ para $Y$ é identificável e é dado por:
  $$P(y \mid do(x)) = \sum_{z \in Z} P(z \mid x) \sum_{x'} P(y \mid x', z) \cdot P(x')$$

- **Exemplo clássico (Fumar e Câncer de Pulmão):**
  - $U$: Genótipo (variável exógena não observada — impede o ajuste *back-door*);
  - $X$: Fumar;
  - $Z$: Alcatrão nos pulmões (atende ao critério *front-door* para $(X, Y)$);
  - $Y$: Câncer de pulmão.

```mermaid
flowchart LR
    U((U: Genótipo)) -.-> X[X: Fumar]
    U -.-> Y[Y: Câncer de pulmão]
    X --> Z[Z: Alcatrão]
    Z --> Y
```

> [!cite] Fontes:
> **Slides de Inferência Causal com Do-Calculus** (`Introdução_a_Inferência_Causal_com_Do_Calculus.pdf`, Prof. Eanes Torres Pereira — UFCG/CEEI-UASC).

---
tipo: anotacao
periodo: 5
disciplina: IA
trilhas: []
---

# Lógica Fuzzy

## Introdução

A **lógica fuzzy** (ou *lógica difusa* / *nebulosa*), proposta por Lotfi Zadeh em 1965, é uma extensão da lógica clássica que permite representar incertezas e conceitos vagos (como *"quente"*, *"alto"* ou *"rápido"*). Em vez de um elemento ser estritamente verdadeiro ($1$) ou falso ($0$), ele pode assumir qualquer **grau de pertinência** no intervalo contínuo $[0, 1]$.

## Lógica Clássica vs. Lógica Fuzzy

- **Conjunto Clássico (Crisp):** Um elemento pertence ou não ao conjunto, segundo a função característica $\chi_A$:
  $$\chi_A(x) = \begin{cases} 1, & \text{se } x \in A \\ 0, & \text{se } x \notin A \end{cases}$$
  - *Exemplo:* Se "quente" for $T \ge 30^\circ\text{C}$, então $29{,}9^\circ\text{C}$ tem valor $0$ e $30{,}0^\circ\text{C}$ tem valor $1$.

- **Conjunto Fuzzy:** Um conjunto fuzzy $A$ em um universo de discurso $X$ é definido por uma **função de pertinência** $\mu_A$:
  $$\mu_A : X \rightarrow [0, 1]$$
  $$A = \{ (x, \mu_A(x)) \mid x \in X \}$$
  - *Exemplo:* A $27^\circ\text{C}$, a temperatura pode pertencer parcialmente a dois conjuntos ao mesmo tempo, com $\mu_{\text{morno}}(27) = 0{,}6$ e $\mu_{\text{quente}}(27) = 0{,}4$.

## Funções de Pertinência

As curvas mais usadas para mapear valores numéricos para $[0, 1]$ são:

- **Triangular** — definida pelos parâmetros $(a, b, c)$ com $a < b < c$:
  $$\mu(x) = \begin{cases} 0, & x \le a \\ \dfrac{x - a}{b - a}, & a < x \le b \\ \dfrac{c - x}{c - b}, & b < x < c \\ 0, & x \ge c \end{cases}$$

- **Trapezoidal** — definida por $(a, b, c, d)$ com $a < b \le c < d$:
  $$\mu(x) = \begin{cases} 0, & x \le a \\ \dfrac{x - a}{b - a}, & a < x < b \\ 1, & b \le x \le c \\ \dfrac{d - x}{d - c}, & c < x < d \\ 0, & x \ge d \end{cases}$$

- **Gaussiana** — definida pelo centro $c$ e desvio/largura $\sigma > 0$:
  $$\mu(x) = \exp\left(-\frac{(x - c)^2}{2\sigma^2}\right)$$

## Operadores Lógicos Fuzzy

Os operadores booleanos tradicionais são generalizados para o intervalo $[0, 1]$ (operadores padrão de Zadeh):

- **Interseção ($\text{AND}$ / E):**
  $$\mu_{A \cap B}(x) = \min\big(\mu_A(x),\, \mu_B(x)\big)$$
  - *Alternativa comum (produto algébrico):*
    $$\mu_{A \cap B}(x) = \mu_A(x) \cdot \mu_B(x)$$

- **União ($\text{OR}$ / OU):**
  $$\mu_{A \cup B}(x) = \max\big(\mu_A(x),\, \mu_B(x)\big)$$
  - *Alternativa comum (soma probabilística):*
    $$\mu_{A \cup B}(x) = \mu_A(x) + \mu_B(x) - \mu_A(x)\cdot\mu_B(x)$$

- **Complemento ($\text{NOT}$ / NÃO):**
  $$\mu_{\bar{A}}(x) = 1 - \mu_A(x)$$

## Sistema de Inferência Fuzzy (Mamdani)

Um controlador fuzzy transforma entradas numéricas em uma saída numérica em quatro etapas:

1. **Fuzzificação:** Calcula-se o grau de pertinência $\mu(x)$ de cada entrada numérica nos conjuntos fuzzy definidos pelas **variáveis linguísticas** (ex.: `Frio`, `Morno`, `Quente`).
2. **Avaliação das Regras (SE–ENTÃO):**
   - Exemplo de regra $k$: `SE temperatura É quente E umidade É alta ENTÃO ventilador É rápido`.
   - A força de disparo $w_k$ da regra é obtida pelo operador $\text{AND}$:
     $$w_k = \min\big(\mu_{\text{quente}}(T),\, \mu_{\text{alta}}(U)\big)$$
   - A saída fuzzy da regra é limitada (implicação de Mamdani):
     $$\mu_{\text{saída}, k}(y) = \min\big(w_k,\, \mu_{\text{rápido}}(y)\big)$$
3. **Agregação:** Combina-se a saída de todas as $m$ regras ativas usando o operador $\text{OR}$ ($\max$):
   $$\mu_{\text{agregada}}(y) = \max_{k=1,\dots,m} \mu_{\text{saída}, k}(y)$$
4. **Defuzzificação:** Converte-se o conjunto fuzzy agregado em um único valor numérico $y^*$ para atuar no sistema. O método mais utilizado é o **Centroide (Centro de Gravidade)**:
   - **Caso contínuo:**
     $$y^* = \frac{\int y \cdot \mu_{\text{agregada}}(y)\,dy}{\int \mu_{\text{agregada}}(y)\,dy}$$
   - **Caso discreto:**
     $$y^* = \frac{\sum_{i=1}^{n} y_i \cdot \mu_{\text{agregada}}(y_i)}{\sum_{i=1}^{n} \mu_{\text{agregada}}(y_i)}$$

## Lógica Fuzzy vs. Probabilidade

| Aspecto | Probabilidade | Lógica Fuzzy |
| --- | --- | --- |
| **O que mede** | Incerteza sobre a ocorrência de um evento (aleatoriedade) | Grau de pertinência ou verdade parcial (imprecisão conceitual) |
| **Exemplo** | $P(\text{chover}) = 0{,}5$: há $50\%$ de chance de chuva | $\mu_{\text{cheio}}(\text{copo}) = 0{,}5$: o copo está pela metade de forma determinística |
| **Intervalo** | $[0, 1]$ | $[0, 1]$ |


## Exemplo Resolvido (Lista de Exercícios — Q1)

> [!question] Enunciado
> **Q1)** Uma empresa quer usar lógica fuzzy para classificar a temperatura de uma sala em três categorias:
> - **"Frio"**;
> - **"Agradável"**;
> - **"Quente"**.
>
> Considere que:
> - Para a temperatura em graus Celsius ($T$):
>   - O conjunto fuzzy "Frio" tem pertinência $1$ em $T = 10^\circ\text{C}$ e pertinência $0$ em $T = 20^\circ\text{C}$, variando de forma linear entre $10^\circ\text{C}$ e $20^\circ\text{C}$.
>   - O conjunto fuzzy "Quente" tem pertinência $0$ em $T = 20^\circ\text{C}$ e pertinência $1$ em $T = 30^\circ\text{C}$, também variando de forma linear entre $20^\circ\text{C}$ e $30^\circ\text{C}$.
>   - O conjunto fuzzy "Agradável" é definido de forma que sua pertinência é $0$ em $10^\circ\text{C}$ e $30^\circ\text{C}$, e $1$ em $20^\circ\text{C}$, com variação linear entre esses pontos (um triângulo com pico em $20^\circ\text{C}$).
> 1. Calcule o grau de pertinência da temperatura $T = 15^\circ\text{C}$ para os conjuntos "Frio", "Agradável" e "Quente".
> 2. Qual categoria tem maior grau de pertinência em $T = 15^\circ\text{C}$?

- **Definição das funções de pertinência:**
  - **Frio** (rampa decrescente entre $10^\circ\text{C}$ e $20^\circ\text{C}$):
    $$\mu_{\text{Frio}}(T) = \begin{cases} 1, & T \le 10 \\ \dfrac{20 - T}{20 - 10}, & 10 < T < 20 \\ 0, & T \ge 20 \end{cases}$$
  - **Agradável** (triangular com parâmetros $(10, 20, 30)$):
    $$\mu_{\text{Agradável}}(T) = \begin{cases} 0, & T \le 10 \\ \dfrac{T - 10}{20 - 10}, & 10 < T \le 20 \\ \dfrac{30 - T}{30 - 20}, & 20 < T < 30 \\ 0, & T \ge 30 \end{cases}$$
  - **Quente** (rampa crescente entre $20^\circ\text{C}$ e $30^\circ\text{C}$):
    $$\mu_{\text{Quente}}(T) = \begin{cases} 0, & T \le 20 \\ \dfrac{T - 20}{30 - 20}, & 20 < T < 30 \\ 1, & T \ge 30 \end{cases}$$

### 1. Grau de pertinência para $T = 15^\circ\text{C}$

- **Frio** ($10 < 15 < 20$):
  $$\mu_{\text{Frio}}(15) = \frac{20 - 15}{20 - 10} = \frac{5}{10} = 0{,}5$$
- **Agradável** ($10 < 15 \le 20$):
  $$\mu_{\text{Agradável}}(15) = \frac{15 - 10}{20 - 10} = \frac{5}{10} = 0{,}5$$
- **Quente** ($15 \le 20$):
  $$\mu_{\text{Quente}}(15) = 0$$

### 2. Categoria com maior grau de pertinência em $T = 15^\circ\text{C}$

Há um **empate** entre **"Frio"** e **"Agradável"**, ambas com grau de pertinência igual a $0{,}5$ (enquanto **"Quente"** tem $0$). Logo, as duas categorias dividem o maior grau de pertinência nessa temperatura.

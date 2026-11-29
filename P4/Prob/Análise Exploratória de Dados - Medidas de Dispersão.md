---
tipo: anotacao
periodo: 4
disciplina: Prob
trilhas:
---
## Medidas de Variabilidade (ou de Dispersão):

### Introdução:

Resumir um conjunto de dados por apenas uma [[Análise Exploratória de Dados - Medidas de Posição|medida de tendência central]] esconde toda a informação sobre o quão espalhados (**dispersos**) estão os valores em torno desse centro.

- **Exemplo motivador:** considere as notas de quatro grupos de alunos:
	- Grupo A ($X$): $3, 4, 5, 6, 7$
	- Grupo B ($Y$): $3, 3, 4, 6, 9$
	- Grupo C ($Z$): $5, 5, 5, 5, 5$
	- Grupo D ($W$): $3, 5, 5, 7$
	- Todos têm exatamente a **mesma média** ($\bar{x} = \bar{y} = \bar{z} = \bar{w} = 5$), mas comportamentos muito diferentes: o Grupo C não tem nenhuma variação, enquanto o Grupo B tem valores bem mais espalhados que o Grupo A.

Para medir essa variabilidade, partimos do **desvio em torno da média**: $(x_i - \bar{x})$.

- **Por que não somamos simplesmente os desvios?** Para o Grupo A ($\bar{x} = 5$), os desvios são $-2, -1, 0, 1, 2$, cuja soma é $0$. Na verdade, para **qualquer** conjunto de dados, a soma dos desvios em torno da média é sempre zero:
	$$\sum_{i=1}^{n} (x_i - \bar{x}) = 0.$$
- **Solução:** elevamos cada desvio ao quadrado, $(x_i - \bar{x})^2$, eliminando o cancelamento entre desvios positivos e negativos. A partir disso, definimos a **variância**.

### Variância ($\operatorname{var}$):

Considere um conjunto de observações de uma variável $X$, dado pelos $k$ valores $x_1, x_2, \ldots, x_k$ com respectivas frequências absolutas $n_1, n_2, \ldots, n_k$ (em que $n = \sum_{i=1}^{k} n_i$). Definimos a **variância** de $X$, denotada por $\operatorname{var}(X)$, como:

$$\operatorname{var}(X) = \frac{1}{n}\sum_{i=1}^{k} n_i (x_i - \bar{x})^2.$$

De forma equivalente, usando as frequências relativas $f_i = \frac{n_i}{n}$:

$$\operatorname{var}(X) = \sum_{i=1}^{k} f_i (x_i - \bar{x})^2.$$

- **Caso de dados individuais (não tabelados):** quando temos $n$ observações $x_1, \ldots, x_n$ listadas uma a uma (cada uma com peso $1$), a fórmula fica $\operatorname{var}(X) = \frac{1}{n}\sum_{i=1}^{n} (x_i - \bar{x})^2$.
- **Observações:**
	- Como cada termo $(x_i - \bar{x})^2 \geq 0$, temos sempre $\operatorname{var}(X) \geq 0$. Quando todas as observações são iguais (como no Grupo C), $\operatorname{var}(Z) = 0$.
	- Note o paralelo com a variância teórica de uma distribuição discreta em [[Teoria das Probabilidades - Esperança e Variância]]: aqui ponderamos pelos pesos observados $f_i$, enquanto lá ponderamos pelas probabilidades $p(x_i)$.

#### Fórmula alternativa para o cálculo da variância:

Pode-se mostrar algebricamente que:

$$\sum_{i=1}^{k} n_i (x_i - \bar{x})^2 = \sum_{i=1}^{k} n_i x_i^2 - n\bar{x}^2.$$

Dividindo por $n$, obtemos uma fórmula computacionalmente mais prática (evita subtrair a média de cada valor antes de elevar ao quadrado):

$$\operatorname{var}(X) = \left[\frac{1}{n}\sum_{i=1}^{k} n_i x_i^2\right] - \bar{x}^2 = \sum_{i=1}^{k} f_i x_i^2 - \bar{x}^2.$$

### Desvio Padrão ($\operatorname{dp}$):

Como os desvios são elevados ao quadrado na variância, a **unidade de medida também fica ao quadrado** (por exemplo, se $X$ está em $\text{cm}$, $\operatorname{var}(X)$ fica em $\text{cm}^2$), o que dificulta a interpretação direta.

Para retornar à unidade original dos dados, definimos o **desvio padrão** como a raiz quadrada positiva da variância:

$$\operatorname{dp}(X) = \sqrt{\operatorname{var}(X)}.$$

### Exemplos de Variância e Desvio Padrão:

- **Exemplo 1:** Calcular a variância e o desvio padrão dos Grupos A e B da introdução:
	- **(a) Grupo A ($X$):** $3, 4, 5, 6, 7$ ($\bar{x} = 5$, $n = 5$):
		- Os desvios em relação à média são $-2, -1, 0, 1, 2$.
		- $\operatorname{var}(X) = \frac{(-2)^2 + (-1)^2 + 0^2 + 1^2 + 2^2}{5} = \frac{10}{5} = 2 \text{ (pontos)}^2$.
		- $\operatorname{dp}(X) = \sqrt{2} \simeq 1{,}4 \text{ pontos}$.
	- **(b) Grupo B ($Y$):** $3, 3, 4, 6, 9$ ($\bar{y} = 5$, $n = 5$):
		- Os desvios em relação à média são $-2, -2, -1, 1, 4$.
		- $\operatorname{var}(Y) = \frac{2\cdot(-2)^2 + (-1)^2 + 1^2 + 4^2}{5} = \frac{26}{5} = 5{,}2 \text{ (pontos)}^2$.
		- $\operatorname{dp}(Y) = \sqrt{5{,}2} \simeq 2{,}3 \text{ pontos}$.
		- **Conclusão:** embora ambos tenham média $5$, o Grupo B é mais disperso que o Grupo A.

- **Exemplo 2 (tabela de frequências sem classes):** Calcular a variância e o desvio padrão para $X$: número de semestres cursados para concluir a graduação ($n = 50$, com $\bar{x} = 11{,}48$ já obtido em [[Análise Exploratória de Dados - Medidas de Posição]]):

| Nº de semestres ($x_i$) | $n_i$ | $f_i$ | $f_i \cdot 100\%$ | $(x_i - \bar{x})$ |
| :---: | :---: | :---: | :---: | :---: |
| $8$ | $3$ | $0{,}06$ | $6\%$ | $-3{,}48$ |
| $9$ | $7$ | $0{,}14$ | $14\%$ | $-2{,}48$ |
| $10$ | $9$ | $0{,}18$ | $18\%$ | $-1{,}48$ |
| $11$ | $8$ | $0{,}16$ | $16\%$ | $-0{,}48$ |
| $12$ | $7$ | $0{,}14$ | $14\%$ | $0{,}52$ |
| $13$ | $6$ | $0{,}12$ | $12\%$ | $1{,}52$ |
| $14$ | $5$ | $0{,}10$ | $10\%$ | $2{,}52$ |
| $15$ | $3$ | $0{,}06$ | $6\%$ | $3{,}52$ |
| $16$ | $2$ | $0{,}04$ | $4\%$ | $4{,}52$ |
| **Total** | **$50$** | **$1{,}00$** | **$100\%$** | **—** |

	- **Pela definição:**
		$$\operatorname{var}(X) = \frac{3(-3{,}48)^2 + 7(-2{,}48)^2 + \cdots + 2(4{,}52)^2}{50} = \frac{226{,}48}{50} = 4{,}5296 \text{ semestres}^2.$$
		$$\operatorname{dp}(X) = \sqrt{4{,}5296} \simeq 2{,}13 \text{ semestres}.$$
	- **Pela fórmula alternativa:**
		$$\operatorname{var}(X) = \frac{3\cdot 8^2 + 7\cdot 9^2 + \cdots + 2\cdot 16^2}{50} - (11{,}48)^2 = \frac{6816}{50} - 131{,}7904 = 136{,}32 - 131{,}7904 = 4{,}5296 \text{ semestres}^2.$$

### Cálculo Aproximado da Variância (Dados Agrupados em Classes):

De modo análogo ao cálculo da média para dados agrupados ([[Análise Exploratória de Dados - Medidas de Posição#Cálculo aproximado da média (dados agrupados em classes):|média aproximada]]), quando os valores estão agrupados em $k$ classes, substituímos $x_i$ pelo **ponto médio** da $i$-ésima classe, $s_i = \frac{l_i + L_i}{2}$:

$$\operatorname{var}(X) \simeq \frac{1}{n}\sum_{i=1}^{k} n_i (s_i - \bar{x})^2, \qquad \text{em que } n = \sum_{i=1}^{k} n_i.$$

- **Exemplo 3:** Calcular de forma aproximada a variância e o desvio padrão dos salários $S$ dos $36$ empregados da Companhia MB (Tabela 2.1), sabendo que a média aproximada é $\bar{s} \simeq 11{,}22$ s.m.:

| Salários (em s.m.) | $n_i$ | $f_i$ | $f_i \cdot 100\%$ | Ponto médio ($s_i$) | $(s_i - \bar{s})$ |
| :---: | :---: | :---: | :---: | :---: | :---: |
| $4{,}00 \vdash 8{,}00$ | $10$ | $0{,}28$ | $28\%$ | $6{,}00$ | $-5{,}22$ |
| $8{,}00 \vdash 12{,}00$ | $12$ | $0{,}33$ | $33\%$ | $10{,}00$ | $-1{,}22$ |
| $12{,}00 \vdash 16{,}00$ | $8$ | $0{,}22$ | $22\%$ | $14{,}00$ | $2{,}78$ |
| $16{,}00 \vdash 20{,}00$ | $5$ | $0{,}14$ | $14\%$ | $18{,}00$ | $6{,}78$ |
| $20{,}00 \vdash 24{,}00$ | $1$ | $0{,}03$ | $3\%$ | $22{,}00$ | $10{,}78$ |
| **Total** | **$36$** | **$1{,}00$** | **$100\%$** | **—** | **—** |

	- **Solução:**
		$$\operatorname{var}(S) \simeq \frac{1}{36}\left[10(-5{,}22)^2 + 12(-1{,}22)^2 + 8(2{,}78)^2 + 5(6{,}78)^2 + 1(10{,}78)^2\right] \simeq 19{,}40 \text{ (s.m.)}^2.$$
		$$\operatorname{dp}(S) \simeq \sqrt{19{,}40} \simeq 4{,}40 \text{ s.m.}$$

### Coeficiente de Variação ($\operatorname{cv}$):

O **coeficiente de variação**, denotado por $\operatorname{cv}(X)$, é uma **medida relativa de variabilidade** (adimensional, expressa em porcentagem), obtida pela razão entre o desvio padrão e a média aritmética:

$$\operatorname{cv}(X) = \frac{\operatorname{dp}(X)}{\bar{x}} \times 100\%.$$

- **Por que usar o coeficiente de variação?** Ele indica qual é o tamanho do desvio padrão em relação à própria média. Por não depender de unidade de medida, é ideal para **comparar a variabilidade entre conjuntos com unidades distintas** (como peso em $\text{kg}$ e altura em $\text{m}$) ou com ordens de grandeza muito diferentes.

- **Exemplo 4:** Comparar a variabilidade relativa das variáveis Altura ($X$) e Peso ($Y$) de um grupo de pessoas:

| Variável | Média | Desvio Padrão |
| --- | :---: | :---: |
| $X$: Altura ($\text{m}$) | $1{,}70 \text{ m}$ | $0{,}15 \text{ m}$ |
| $Y$: Peso ($\text{kg}$) | $80 \text{ kg}$ | $1 \text{ kg}$ |

	- **Solução:**
		$$\operatorname{cv}(X) = \frac{0{,}15}{1{,}70} \times 100\% \simeq 8{,}82\%, \qquad \operatorname{cv}(Y) = \frac{1}{80} \times 100\% = 1{,}25\%.$$
	- **Conclusão:** o conjunto das alturas possui maior variabilidade relativa que o dos pesos, isto é, a distribuição das alturas é menos homogênea em torno de $1{,}70\text{ m}$ do que a dos pesos em torno de $80\text{ kg}$.

>[!cite] Fontes:
> **Slides da Professora Grayci Mary — Medidas de Variabilidade (ou de Dispersão)** (`Medidas_Dispersao_PUBLICAR.pdf`) e **Bussab & Morettin — Estatística Básica** (Seção 3.8 e Tabela 2.1).

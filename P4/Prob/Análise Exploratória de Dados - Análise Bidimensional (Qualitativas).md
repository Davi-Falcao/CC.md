---
tipo: anotacao
periodo: 4
disciplina: Prob
trilhas:
---
## Análise Bidimensional para Variáveis Qualitativas:

### Introdução:

Até agora, analisamos cada variável isoladamente (análise unidimensional). Muitas vezes, porém, queremos estudar **duas variáveis simultaneamente** para verificar se existe alguma **relação ou associação** entre elas.

Ao lidar com duas variáveis, podemos encontrar três situações distintas:

- **(i) Ambas as variáveis são qualitativas:** usamos tabelas de dupla entrada (contingência), gráficos comparativos e coeficientes de associação.
- **(ii) Ambas as variáveis são quantitativas:** usamos gráfico de dispersão, gráficos de quantis e o coeficiente de correlação linear (veja [[Análise Exploratória de Dados - Análise Bidimensional (Quantitativas)]]).
- **(iii) Uma variável qualitativa e outra quantitativa:** categorizamos a variável quantitativa de acordo com os atributos da qualitativa, comparando suas medidas resumo e gráficos (como o *box plot*).

### Tabelas de Dupla Entrada (Distribuição Conjunta):

A distribuição conjunta de duas variáveis qualitativas é representada por uma **tabela de dupla entrada**, em que cada célula (casela) registra a frequência observada das realizações simultâneas das duas variáveis.

- **Distribuições marginais:** a linha dos totais e a coluna dos totais fornecem, respectivamente, a distribuição unidimensional de cada variável separadamente.

- **Exemplo 1:** Analisar conjuntamente as variáveis $Y$: grau de instrução e $V$: região de procedência dos $36$ empregados da Companhia MB (Tabela 2.1 do livro-texto).

| $V \backslash Y$ | Fundamental | Médio | Superior | **Total** |
| --- | :---: | :---: | :---: | :---: |
| **Capital** | $4$ | $5$ | $2$ | **$11$** |
| **Interior** | $3$ | $7$ | $2$ | **$12$** |
| **Outra** | $5$ | $6$ | $2$ | **$13$** |
| **Total** | **$12$** | **$18$** | **$6$** | **$36$** |

#### Três formas de calcular proporções na tabela:

Diferente do caso unidimensional, em uma tabela bidimensional podemos calcular a proporção (frequência relativa ou porcentagem) de cada casela de **três maneiras**, dependendo da pergunta do estudo:

1. **Em relação ao total geral ($n = 36$):** mostra o peso de cada combinação no conjunto completo dos dados (a soma de toda a tabela dá $100\%$).

| $V \backslash Y$ | Fundamental | Médio | Superior | **Total** |
| --- | :---: | :---: | :---: | :---: |
| **Capital** | $4/36 \simeq 11\%$ | $5/36 \simeq 14\%$ | $2/36 \simeq 6\%$ | **$11/36 \simeq 31\%$** |
| **Interior** | $3/36 \simeq 8\%$ | $7/36 \simeq 19\%$ | $2/36 \simeq 6\%$ | **$12/36 \simeq 33\%$** |
| **Outra** | $5/36 \simeq 14\%$ | $6/36 \simeq 17\%$ | $2/36 \simeq 5\%$ | **$13/36 \simeq 36\%$** |
| **Total** | **$12/36 \simeq 33\%$** | **$18/36 \simeq 50\%$** | **$6/36 \simeq 17\%$** | **$36/36 = 100\%$** |

2. **Em relação ao total de cada linha ($n_{i\cdot}$):** permite comparar a distribuição de $Y$ (escolaridade) **dentro de cada categoria de $V$** (região). Cada linha soma $100\%$.

| $V \backslash Y$ | Fundamental | Médio | Superior | **Total** |
| --- | :---: | :---: | :---: | :---: |
| **Capital** | $4/11 \simeq 36\%$ | $5/11 \simeq 46\%$ | $2/11 \simeq 18\%$ | **$11/11 = 100\%$** |
| **Interior** | $3/12 = 25\%$ | $7/12 \simeq 58\%$ | $2/12 \simeq 17\%$ | **$12/12 = 100\%$** |
| **Outra** | $5/13 \simeq 39\%$ | $6/13 \simeq 46\%$ | $2/13 \simeq 15\%$ | **$13/13 = 100\%$** |
| **Total** | **$12/36 \simeq 33\%$** | **$18/36 = 50\%$** | **$6/36 \simeq 17\%$** | **$36/36 = 100\%$** |

3. **Em relação ao total de cada coluna ($n_{\cdot j}$):** permite comparar a distribuição de $V$ (região) **dentro de cada categoria de $Y$** (escolaridade). Cada coluna soma $100\%$.

| $V \backslash Y$ | Fundamental | Médio | Superior | **Total** |
| --- | :---: | :---: | :---: | :---: |
| **Capital** | $4/12 \simeq 33\%$ | $5/18 \simeq 28\%$ | $2/6 \simeq 33\%$ | **$11/36 \simeq 31\%$** |
| **Interior** | $3/12 = 25\%$ | $7/18 \simeq 39\%$ | $2/6 \simeq 33\%$ | **$12/36 \simeq 33\%$** |
| **Outra** | $5/12 \simeq 42\%$ | $6/18 \simeq 33\%$ | $2/6 \simeq 34\%$ | **$13/36 \simeq 36\%$** |
| **Total** | **$12/12 = 100\%$** | **$18/18 = 100\%$** | **$6/6 = 100\%$** | **$36/36 = 100\%$** |

- **Representação gráfica:** podemos visualizar a comparação entre colunas (ou linhas) usando **gráficos de barras empilhadas a $100\%$** — uma barra para cada categoria (e uma para o Total), dividida proporcionalmente nas faixas da outra variável. Se as proporções forem parecidas entre as barras e o Total, isso sugere pouca ou nenhuma associação.

### Medidas de Associação entre Variáveis Qualitativas:

Para quantificar o grau de associação (ou dependência) entre duas variáveis qualitativas por meio de um único número, usamos os **coeficientes de associação**.

Considere $X$ classificada em $r$ categorias ($A_1, \ldots, A_r$) e $Y$ classificada em $s$ categorias ($B_1, \ldots, B_s$):

- $n_{ij}$: frequência **observada** na linha $i$ e coluna $j$.
- $n_{i\cdot}$: total marginal da linha $i$.
- $n_{\cdot j}$: total marginal da coluna $j$.
- $n = n_{\cdot\cdot}$: total geral de observações.

#### 1. Frequência Esperada ($n_{ij}^*$):

É o valor que esperaríamos observar na casela $(i,j)$ caso **não houvesse associação** entre $X$ e $Y$ (isto é, se as proporções de cada categoria se mantivessem iguais às marginais):

$$n_{ij}^* = \frac{n_{i\cdot} \cdot n_{\cdot j}}{n}.$$

#### 2. Qui-quadrado de Pearson ($\chi^2$):

Mede o afastamento total entre as frequências observadas ($n_{ij}$) e as frequências esperadas sob ausência de associação ($n_{ij}^*$):

$$\chi^2 = \sum_{i=1}^{r} \sum_{j=1}^{s} \frac{(n_{ij} - n_{ij}^*)^2}{n_{ij}^*}.$$

- **Intuição:** se $n_{ij} = n_{ij}^*$ em todas as caselas, temos $\chi^2 = 0$ (nenhuma associação). Quanto mais os valores observados se afastam dos esperados, maior é $\chi^2$.

#### 3. Coeficiente de Contingência de Pearson ($C$):

$$C = \sqrt{\frac{\chi^2}{\chi^2 + n}}.$$

- **Limitação:** o valor máximo de $C$ depende de $r$ e $s$, o que dificulta comparar tabelas com dimensões diferentes ou saber diretamente o quão próximo de "associação máxima" o valor está.

#### 4. Coeficiente $T$ (modificação do coeficiente de contingência):

Para evitar a limitação de $C$, definimos o coeficiente $T$, que varia sempre entre $0$ e $1$:

$$T = \sqrt{\frac{\chi^2}{n \sqrt{(r-1)(s-1)}}}, \qquad 0 \leq T \leq 1.$$

- **Interpretação da intensidade da associação pelo coeficiente $T$:**

| Coeficiente $T$ | Interpretação |
| :---: | --- |
| $T = 0$ | Ausência de associação |
| $0 < T < 0{,}3$ | Associação fraca |
| $0{,}3 \leq T \leq 0{,}7$ | Associação moderada |
| $0{,}7 < T < 1$ | Associação forte |
| $T = 1$ | Associação perfeita |

### Exemplo Resolvido:

- **Exemplo 2:** Verificar se existe associação entre $Y$: grau de instrução e $V$: região de procedência (Tabela 1 do Exemplo 1, $n = 36$, $r = 3$, $s = 3$).
	- **Passo 1 — Calcular as frequências esperadas ($n_{ij}^* = \frac{n_{i\cdot}\cdot n_{\cdot j}}{36}$):**
		- Capital ($n_{1\cdot} = 11$): $n_{11}^* = \frac{11\cdot 12}{36} \simeq 3{,}6667$, $\quad n_{12}^* = \frac{11\cdot 18}{36} = 5{,}5$, $\quad n_{13}^* = \frac{11\cdot 6}{36} \simeq 1{,}8333$.
		- Interior ($n_{2\cdot} = 12$): $n_{21}^* = \frac{12\cdot 12}{36} = 4{,}0$, $\quad n_{22}^* = \frac{12\cdot 18}{36} = 6{,}0$, $\quad n_{23}^* = \frac{12\cdot 6}{36} = 2{,}0$.
		- Outra ($n_{3\cdot} = 13$): $n_{31}^* = \frac{13\cdot 12}{36} \simeq 4{,}3333$, $\quad n_{32}^* = \frac{13\cdot 18}{36} = 6{,}5$, $\quad n_{33}^* = \frac{13\cdot 6}{36} \simeq 2{,}1667$.
	- **Passo 2 — Calcular o qui-quadrado ($\chi^2$):**
		$$\begin{aligned}
		\chi^2 &= \frac{(4 - 3{,}6667)^2}{3{,}6667} + \frac{(5 - 5{,}5)^2}{5{,}5} + \frac{(2 - 1{,}8333)^2}{1{,}8333} \\
		&\quad + \frac{(3 - 4)^2}{4} + \frac{(7 - 6)^2}{6} + \frac{(2 - 2)^2}{2} \\
		&\quad + \frac{(5 - 4{,}3333)^2}{4{,}3333} + \frac{(6 - 6{,}5)^2}{6{,}5} + \frac{(2 - 2{,}1667)^2}{2{,}1667} \simeq 0{,}6614.
		\end{aligned}$$
	- **Passo 3 — Calcular $C$ e $T$:**
		$$C = \sqrt{\frac{0{,}6614}{0{,}6614 + 36}} \simeq 0{,}1343,$$
		$$T = \sqrt{\frac{0{,}6614}{36 \sqrt{(3-1)(3-1)}}} = \sqrt{\frac{0{,}6614}{72}} \simeq 0{,}0958.$$
	- **Conclusão:** como $0 < T \simeq 0{,}096 < 0{,}3$, há apenas uma **associação fraca** (praticamente desprezível) entre grau de instrução e região de procedência nessa amostra.

## Exercícios:

- **Exercício:**
	- Verificar se existe associação entre as variáveis $X$: sexo e $Y$: carreira escolhida por $200$ alunos de Física e Ciências Sociais.

| $Y \backslash X$ | Masculino | Feminino | **Total** |
| --- | :---: | :---: | :---: |
| **Física** | $100\; (71\%)$ | $20\; (33\%)$ | **$120\; (60\%)$** |
| **Ciências Sociais** | $40\; (29\%)$ | $40\; (67\%)$ | **$80\; (40\%)$** |
| **Total** | **$140\; (100\%)$** | **$60\; (100\%)$** | **$200\; (100\%)$** |

- **Resolução:**
	- Temos $r = 2$, $s = 2$ e $n = 200$.
	- **Passo 1 — Calcular as frequências esperadas ($n_{ij}^* = \frac{n_{i\cdot} \cdot n_{\cdot j}}{200}$):**
		- $n_{11}^* = \frac{120 \cdot 140}{200} = 84$, $\quad n_{12}^* = \frac{120 \cdot 60}{200} = 36$.
		- $n_{21}^* = \frac{80 \cdot 140}{200} = 56$, $\quad n_{22}^* = \frac{80 \cdot 60}{200} = 24$.
	- **Passo 2 — Calcular $\chi^2$:**
		$$\chi^2 = \frac{(100-84)^2}{84} + \frac{(20-36)^2}{36} + \frac{(40-56)^2}{56} + \frac{(40-24)^2}{24}$$
		$$\chi^2 = \frac{256}{84} + \frac{256}{36} + \frac{256}{56} + \frac{256}{24} \simeq 3{,}0476 + 7{,}1111 + 4{,}5714 + 10{,}6667 \simeq 25{,}397.$$
	- **Passo 3 — Calcular $C$ e $T$:**
		$$C = \sqrt{\frac{25{,}397}{25{,}397 + 200}} \simeq 0{,}336,$$
		$$T = \sqrt{\frac{25{,}397}{200 \sqrt{(2-1)(2-1)}}} = \sqrt{\frac{25{,}397}{200}} \simeq 0{,}356.$$
	- **Conclusão:** como $0{,}3 \leq T \simeq 0{,}356 \leq 0{,}7$, existe uma **associação moderada** entre sexo e escolha de carreira (homens optam proporcionalmente mais por Física, e mulheres por Ciências Sociais).

>[!cite] Fontes:
> **Slides da Professora Grayci Mary — Análise Bidimensional para Variáveis Qualitativas** (`Bidimensional_Qualitativa_APRESENTAR_1.pdf`) e **Bussab & Morettin — Estatística Básica** (Capítulo 4 e Tabela 2.1).

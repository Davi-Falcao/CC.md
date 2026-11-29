---
tipo: anotacao
periodo: 4
disciplina: Prob
trilhas:
---
## Análise Bidimensional para Variáveis Quantitativas:

### Gráfico de Dispersão:

Para investigar se existe associação (relação) entre duas variáveis quantitativas $X$ e $Y$, observamos $n$ pares de valores $(x_i, y_i)$, com $i = 1, 2, \ldots, n$, e construímos um **gráfico de dispersão**.

- **Procedimento:** cada par $(x_i, y_i)$ é plotado como um ponto em um plano cartesiano (eixo horizontal $X$, eixo vertical $Y$), formando uma **nuvem de pontos** que revela visualmente se há tendência crescente, decrescente ou ausência de padrão.

#### Exemplos de comportamento visual:

- **Exemplo 1 (Associação direta / positiva):** anos de serviço ($X$) e número de clientes ($Y$) de $10$ agentes de uma companhia de seguros:

| Agente | A | B | C | D | E | F | G | H | I | J |
| --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Anos de serviço ($X$)** | $2$ | $3$ | $4$ | $5$ | $4$ | $6$ | $7$ | $8$ | $8$ | $10$ |
| **Nº de clientes ($Y$)** | $48$ | $50$ | $56$ | $52$ | $43$ | $60$ | $62$ | $58$ | $64$ | $72$ |

	- No gráfico de dispersão, a nuvem de pontos sobe da esquerda para a direita: à medida que $X$ aumenta, $Y$ tende a aumentar.

- **Exemplo 2 (Associação inversa / negativa):** renda bruta mensal em salários mínimos ($X$) e porcentagem da renda gasta com assistência médica ($Y$) em $10$ famílias:

| Família | A | B | C | D | E | F | G | H | I | J |
| --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Renda ($X$)** | $12$ | $16$ | $18$ | $20$ | $28$ | $30$ | $40$ | $48$ | $50$ | $54$ |
| **% Assistência Médica ($Y$)** | $7{,}2$ | $7{,}4$ | $7{,}0$ | $6{,}5$ | $6{,}6$ | $6{,}7$ | $6{,}0$ | $5{,}6$ | $6{,}0$ | $5{,}5$ |

	- No gráfico de dispersão, a nuvem desce: aumentando a renda bruta, diminui o percentual gasto em assistência médica.

- **Exemplo 3 (Aparente ausência de associação):** nota em um teste de língua estrangeira ($X$, máx. $100$) e tempo em minutos para aprender a operar uma máquina ($Y$) para $8$ indivíduos:

| Indivíduo | A | B | C | D | E | F | G | H |
| --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Nota no teste ($X$)** | $45$ | $52$ | $61$ | $70$ | $74$ | $76$ | $80$ | $90$ |
| **Tempo ($Y$)** | $343$ | $368$ | $355$ | $334$ | $337$ | $381$ | $345$ | $375$ |

	- Os pontos aparecem espalhados sem tendência clara de subida ou descida: conhecer $X$ não ajuda a prever $Y$.

### Coeficiente de Correlação Linear ($\operatorname{corr}(X,Y)$):

O gráfico de dispersão dá uma ideia visual, mas precisamos **quantificar** a associação por meio de uma medida numérica. O **coeficiente de correlação linear** avalia o grau de associação linear entre $X$ e $Y$ (o quanto a nuvem de pontos se aproxima de uma reta) e varia sempre no intervalo $[-1, 1]$.

#### Definição (via variáveis padronizadas):

Sejam $(x_i, y_i)$, $i = 1, \ldots, n$, os pares observados. Definimos o coeficiente de correlação entre $X$ e $Y$ por:

$$\operatorname{corr}(X, Y) = \frac{1}{n}\sum_{i=1}^{n} \left(\frac{x_i - \bar{x}}{\operatorname{dp}(X)}\right)\cdot\left(\frac{y_i - \bar{y}}{\operatorname{dp}(Y)}\right) = \frac{1}{n}\sum_{i=1}^{n} z_{x_i} \cdot z_{y_i},$$

em que $z_{x_i} = \frac{x_i - \bar{x}}{\operatorname{dp}(X)}$ e $z_{y_i} = \frac{y_i - \bar{y}}{\operatorname{dp}(Y)}$ são os valores padronizados (em desvios padrão em relação à média).

- **Intuição:** dividir por $\operatorname{dp}(X)$ e $\operatorname{dp}(Y)$ elimina as unidades de medida (mudança de escala), deixando a correlação adimensional. Quando valores acima da média de $X$ ocorrem junto com valores acima da média de $Y$, $z_{x_i}\cdot z_{y_i} > 0$; quando um fica acima e o outro abaixo, $z_{x_i}\cdot z_{y_i} < 0$.

#### Fórmula alternativa (operacional):

Para evitar calcular desvios padrão e padronizar cada ponto manualmente, usamos a forma algébrica equivalente:

$$\operatorname{corr}(X, Y) = \frac{\displaystyle\sum_{i=1}^{n} x_i y_i - n\bar{x}\bar{y}}{\sqrt{\left(\displaystyle\sum_{i=1}^{n} x_i^2 - n\bar{x}^2\right)\left(\displaystyle\sum_{i=1}^{n} y_i^2 - n\bar{y}^2\right)}}.$$

#### Interpretação do coeficiente de correlação:

1. **Quanto ao sinal (sentido da associação linear):**

| Coeficiente | Interpretação |
| :---: | --- |
| $\operatorname{corr}(X, Y) > 0$ | **Associação direta (positiva):** $X$ e $Y$ variam no mesmo sentido (quando $X$ cresce, $Y$ tende a crescer). |
| $\operatorname{corr}(X, Y) < 0$ | **Associação inversa (negativa):** $X$ e $Y$ variam em sentidos opostos (quando $X$ cresce, $Y$ tende a decrescer). |

2. **Quanto à intensidade ($|\operatorname{corr}(X, Y)|$):**

| Módulo do coeficiente | Interpretação |
| :---: | --- |
| $\operatorname{corr}(X, Y) = 0$ | Ausência de correlação linear |
| $0 < |\operatorname{corr}(X, Y)| < 0{,}3$ | Correlação linear fraca |
| $0{,}3 \leq |\operatorname{corr}(X, Y)| \leq 0{,}7$ | Correlação linear moderada |
| $0{,}7 < |\operatorname{corr}(X, Y)| < 1$ | Correlação linear forte |
| $|\operatorname{corr}(X, Y)| = 1$ | Correlação linear perfeita |

- **Atenção:** o coeficiente mede especificamente **relação linear**. Um valor próximo de $0$ indica ausência de associação *linear*, mas não garante independência se houver alguma relação curva (não linear).

### Continuação do Exemplo 1 (cálculo pelos dois métodos):

Para os $n = 10$ agentes de seguros, temos $\bar{x} = \frac{57}{10} = 5{,}7$ anos, $\operatorname{dp}(X) \simeq 2{,}41$, $\bar{y} = \frac{565}{10} = 56{,}5$ clientes e $\operatorname{dp}(Y) \simeq 8{,}11$.

- **Método 1 (via definição com valores padronizados $z_{x_i}$ e $z_{y_i}$):**
	- Somando os produtos $z_{x_i} \cdot z_{y_i}$ dos $10$ agentes, obtemos $\sum_{i=1}^{10} z_{x_i} z_{y_i} = 8{,}769$.
	- Portanto:
		$$\operatorname{corr}(X, Y) = \frac{1}{10}(8{,}769) = 0{,}877.$$

- **Método 2 (via fórmula alternativa):**

| Agente | $x_i$ | $y_i$ | $x_i \cdot y_i$ | $x_i^2$ | $y_i^2$ |
| :---: | :---: | :---: | :---: | :---: | :---: |
| A | $2$ | $48$ | $96$ | $4$ | $2304$ |
| B | $3$ | $50$ | $150$ | $9$ | $2500$ |
| C | $4$ | $56$ | $224$ | $16$ | $3136$ |
| D | $5$ | $52$ | $260$ | $25$ | $2704$ |
| E | $4$ | $43$ | $172$ | $16$ | $1849$ |
| F | $6$ | $60$ | $360$ | $36$ | $3600$ |
| G | $7$ | $62$ | $434$ | $49$ | $3844$ |
| H | $8$ | $58$ | $464$ | $64$ | $3364$ |
| I | $8$ | $64$ | $512$ | $64$ | $4096$ |
| J | $10$ | $72$ | $720$ | $100$ | $5184$ |
| **Total** | **$57$** | **$565$** | **$3392$** | **$383$** | **$32581$** |

$$\operatorname{corr}(X, Y) = \frac{3392 - 10\cdot 5{,}7\cdot 56{,}5}{\sqrt{[383 - 10\cdot(5{,}7)^2]\cdot[32581 - 10\cdot(56{,}5)^2]}} = \frac{3392 - 3220{,}5}{\sqrt{58{,}1 \cdot 658{,}5}} = \frac{171{,}5}{\sqrt{38258{,}85}} \simeq 0{,}877.$$

- **Interpretação:** $\operatorname{corr}(X, Y) = 0{,}877 > 0$ e $0{,}7 < 0{,}877 < 1$, indicando **correlação linear positiva (direta) e forte** entre o tempo de serviço e o número de clientes.

## Exercícios:

- **Exercício 1:**
	- Calcule o coeficiente de correlação entre as variáveis e interprete o resultado:
		- (a) $X$ = renda bruta mensal (em s.m.) e $Y$ = porcentagem gasta com assistência médica (dados do Exemplo 2).
		- (b) $X$ = resultado obtido no teste e $Y$ = tempo para aprender a operar a máquina (dados do Exemplo 3).
	- **Resolução:**
		- **(a)** Com $n = 10$:
			$$\sum x_i = 316 \implies \bar{x} = 31{,}60, \qquad \sum y_i = 64{,}5 \implies \bar{y} = 6{,}45,$$
			$$\sum x_i y_i = 1952{,}40, \qquad \sum x_i^2 = 12128, \qquad \sum y_i^2 = 419{,}91.$$
			$$\operatorname{corr}(X, Y) = \frac{1952{,}40 - 10\cdot 31{,}60\cdot 6{,}45}{\sqrt{(12128 - 10\cdot 31{,}60^2)(419{,}91 - 10\cdot 6{,}45^2)}} = \frac{-85{,}80}{\sqrt{2142{,}40 \cdot 3{,}885}} \simeq -0{,}941.$$
			- **Interpretação:** correlação linear **inversa (negativa) e forte** ($0{,}7 < |-0{,}941| < 1$); quanto maior a renda, menor a fração comprometida com assistência médica.
		- **(b)** Com $n = 8$:
			$$\sum x_i = 548 \implies \bar{x} = 68{,}50, \qquad \sum y_i = 2838 \implies \bar{y} = 354{,}75,$$
			$$\sum x_i y_i = 194850, \qquad \sum x_i^2 = 39102, \qquad \sum y_i^2 = 1009034.$$
			$$\operatorname{corr}(X, Y) = \frac{194850 - 8\cdot 68{,}50\cdot 354{,}75}{\sqrt{(39102 - 8\cdot 68{,}50^2)(1009034 - 8\cdot 354{,}75^2)}} = \frac{447}{\sqrt{1564 \cdot 2253{,}5}} \simeq 0{,}238.$$
			- **Interpretação:** correlação linear **positiva e fraca** ($0 < 0{,}238 < 0{,}3$); praticamente não há relação linear útil entre a nota no teste de idiomas e o tempo de aprendizagem da máquina.

- **Exercício 2:**
	- Um experimento investiga a relação entre a susceptibilidade a danos em pêssegos ($Y$, em $\text{mm}$) e a altura da queda ($X$, em $\text{mm}$) para $n = 20$ observações:

| Nº | Dano $Y$ ($\text{mm}$) | Altura $X$ ($\text{mm}$) | Nº | Dano $Y$ ($\text{mm}$) | Altura $X$ ($\text{mm}$) |
| :---: | :---: | :---: | :---: | :---: | :---: |
| $1$ | $3{,}62$ | $302{,}7$ | $11$ | $8{,}04$ | $562{,}2$ |
| $2$ | $7{,}27$ | $366{,}7$ | $12$ | $3{,}46$ | $248{,}2$ |
| $3$ | $2{,}66$ | $336{,}8$ | $13$ | $8{,}50$ | $558{,}6$ |
| $4$ | $1{,}53$ | $304{,}5$ | $14$ | $9{,}34$ | $415{,}0$ |
| $5$ | $4{,}91$ | $346{,}8$ | $15$ | $5{,}55$ | $349{,}5$ |
| $6$ | $10{,}36$ | $600{,}0$ | $16$ | $8{,}11$ | $462{,}8$ |
| $7$ | $5{,}26$ | $369{,}0$ | $17$ | $7{,}32$ | $333{,}1$ |
| $8$ | $6{,}09$ | $418{,}0$ | $18$ | $12{,}58$ | $502{,}1$ |
| $9$ | $6{,}57$ | $269{,}0$ | $19$ | $0{,}15$ | $311{,}4$ |
| $10$ | $4{,}24$ | $323{,}0$ | $20$ | $5{,}23$ | $351{,}4$ |

	- Com base nesses dados, calcule o coeficiente de correlação $\operatorname{corr}(Y, X)$.
	- **Resolução:**
		- Calculamos os somatórios necessários ($n = 20$):
			$$\sum_{i=1}^{20} x_i = 7730{,}80 \implies \bar{x} = 386{,}54 \text{ mm},$$
			$$\sum_{i=1}^{20} y_i = 120{,}79 \implies \bar{y} = 6{,}0395 \text{ mm},$$
			$$\sum_{i=1}^{20} x_i y_i = 51000{,}989, \qquad \sum_{i=1}^{20} x_i^2 = 3181872{,}98, \qquad \sum_{i=1}^{20} y_i^2 = 904{,}5973.$$
		- Aplicando a fórmula alternativa:
			$$\operatorname{corr}(Y, X) = \frac{51000{,}989 - 20\cdot 386{,}54 \cdot 6{,}0395}{\sqrt{(3181872{,}98 - 20\cdot 386{,}54^2)(904{,}5973 - 20\cdot 6{,}0395^2)}}$$
			$$\operatorname{corr}(Y, X) = \frac{4310{,}8224}{\sqrt{193609{,}548 \cdot 175{,}0861}} \simeq 0{,}740.$$
		- **Interpretação:** $\operatorname{corr}(Y, X) \simeq 0{,}740$ indica uma **correlação linear positiva (direta) e forte** ($0{,}7 < 0{,}740 < 1$) — quanto maior a altura da queda, maior tende a ser o dano no pêssego.

>[!cite] Fontes:
> **Slides da Professora Grayci Mary — Análise Bidimensional para Variáveis Quantitativas** (`Bidimensional_Quantitativa_PUBLICAR_2.pdf`) e **Bussab & Morettin — Estatística Básica** (Capítulo 4).

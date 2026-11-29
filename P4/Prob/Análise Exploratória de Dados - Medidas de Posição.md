---
tipo: anotacao
periodo: 4
disciplina: Prob
trilhas:
---
## Medidas de Tendência Central (ou de Posição):

### Introdução:

As [[Análise Exploratória de Dados - Tabelas e Gráficos#Tabela de Distribuição de Frequências:|tabelas de frequências]] resumem muito bem os dados em comparação à lista bruta, mas muitas vezes queremos reduzir ainda mais o conjunto de dados a **um ou poucos valores representativos** da série inteira.

Para isso, usamos as **medidas de tendência central (ou de posição)**: **moda**, **média** e **mediana**.

### Moda ($\operatorname{mo}$):

A **moda**, denotada por $\operatorname{mo}$, é definida como a **realização mais frequente** do conjunto de valores observados.

- **Observação:** como depende apenas da contagem de ocorrências, a moda pode ser calculada tanto para variáveis **quantitativas** quanto para variáveis **qualitativas**.

- **Exemplo 1 (dados individuais e em tabela sem classes):** Considere $X$: número de semestres cursados para concluir o curso de graduação ($n = 50$ estudantes):
	$$8,\; 8,\; 8,\; 9,\; 9,\; 9,\; 9,\; 9,\; 9,\; 9,\; 10,\; 10,\; 10,\; 10,\; 10,\; 10,\; 10,\; 10,\; 10,\; 11,\; \ldots,\; 16,\; 16.$$
	- Organizando na tabela de frequências, identificamos imediatamente o maior $n_i$:

| Nº de semestres ($x_i$) | $n_i$ | $f_i$ | $f_i \cdot 100\%$ |
| :---: | :---: | :---: | :---: |
| $8$ | $3$ | $0{,}06$ | $6\%$ |
| $9$ | $7$ | $0{,}14$ | $14\%$ |
| **$10$** | **$9$** | **$0{,}18$** | **$18\%$** |
| $11$ | $8$ | $0{,}16$ | $16\%$ |
| $12$ | $7$ | $0{,}14$ | $14\%$ |
| $13$ | $6$ | $0{,}12$ | $12\%$ |
| $14$ | $5$ | $0{,}10$ | $10\%$ |
| $15$ | $3$ | $0{,}06$ | $6\%$ |
| $16$ | $2$ | $0{,}04$ | $4\%$ |
| **Total** | **$50$** | **$1{,}00$** | **$100\%$** |

	- A observação mais frequente é $x_i = 10$ ($n_i = 9$), portanto $\operatorname{mo}(X) = 10$ semestres.

- **Exemplo 2 (dados agrupados em classes):** Considere a distribuição dos salários $S$ dos $36$ empregados da Companhia MB (Tabela 2.1 do livro-texto):

| Salários (em s.m.) | $n_i$ | $f_i$ | $f_i \cdot 100\%$ | Ponto médio ($s_i$) |
| :---: | :---: | :---: | :---: | :---: |
| $4{,}00 \vdash 8{,}00$ | $10$ | $0{,}28$ | $28\%$ | $6{,}00$ |
| **$8{,}00 \vdash 12{,}00$** | **$12$** | **$0{,}33$** | **$33\%$** | **$10{,}00$** |
| $12{,}00 \vdash 16{,}00$ | $8$ | $0{,}22$ | $22\%$ | $14{,}00$ |
| $16{,}00 \vdash 20{,}00$ | $5$ | $0{,}14$ | $14\%$ | $18{,}00$ |
| $20{,}00 \vdash 24{,}00$ | $1$ | $0{,}03$ | $3\%$ | $22{,}00$ |
| **Total** | **$36$** | **$1{,}00$** | **$100\%$** | **—** |

	- Nesse caso, identificamos a **classe modal** (a classe com maior frequência, $8{,}00 \vdash 12{,}00$, com $n_2 = 12$) e usamos seu **ponto médio** $s_i = \frac{l_i + L_i}{2}$ como representante:
		$$\operatorname{mo}(S) \simeq s_2 = \frac{8{,}00 + 12{,}00}{2} = 10{,}00 \text{ salários mínimos.}$$

- **Exemplo 3 (variável qualitativa):** Na pesquisa de marcas de refrigerante ($T$, com $n = 44$), temos Coca-Cola Light ($8$), Coca-Cola ($19$), Sprite ($4$) e Pepsi ($13$). Como a categoria mais frequente é Coca-Cola ($n_i = 19$), temos $\operatorname{mo}(T) = \text{Coca-Cola}$.

### Média Aritmética ($\bar{x}$):

#### Dados não agrupados:

Sejam $x_1, x_2, \ldots, x_n$ os $n$ valores (distintos ou não) da variável $X$. Definimos a **média aritmética** (ou simplesmente média) de $X$, denotada por $\bar{x}$, como:

$$\bar{x} = \frac{x_1 + x_2 + \cdots + x_n}{n} = \frac{1}{n}\sum_{i=1}^{n} x_i.$$

- **Exemplo 4:** Para os $50$ valores de número de semestres do Exemplo 1:
	$$\bar{x} = \frac{1}{50}\sum_{i=1}^{50} x_i = \frac{8+8+8+9+\cdots+16+16}{50} = \frac{574}{50} = 11{,}48 \text{ semestres.}$$

#### Dados em tabela de frequências (sem classes):

Quando os dados já estão resumidos pelos $k$ valores distintos $x_1, x_2, \ldots, x_k$ com respectivas frequências absolutas $n_1, n_2, \ldots, n_k$ (sendo $n = \sum_{i=1}^{k} n_i$), calculamos a média ponderando cada valor pela sua frequência:

$$\bar{x} = \frac{n_1 x_1 + n_2 x_2 + \cdots + n_k x_k}{n} = \frac{1}{n}\sum_{i=1}^{k} n_i x_i.$$

De forma equivalente, usando a frequência relativa $f_i = \frac{n_i}{n}$:

$$\bar{x} = f_1 x_1 + f_2 x_2 + \cdots + f_k x_k = \sum_{i=1}^{k} f_i x_i.$$

- **Observação:** note a semelhança com o cálculo da esperança de uma variável aleatória discreta em [[Teoria das Probabilidades - Esperança e Variância]]: na média amostral $\bar{x}$, ponderamos pelos pesos observados $f_i$; na esperança $E(X)$, ponderamos pelas probabilidades teóricas $p(x_i)$.
- **Exemplo 5:** Usando a tabela do Exemplo 1:
	$$\bar{x} = \frac{3\cdot 8 + 7\cdot 9 + 9\cdot 10 + 8\cdot 11 + 7\cdot 12 + 6\cdot 13 + 5\cdot 14 + 3\cdot 15 + 2\cdot 16}{50} = \frac{574}{50} = 11{,}48.$$

#### Cálculo aproximado da média (dados agrupados em classes):

Quando os valores foram agrupados em $k$ classes ([[Análise Exploratória de Dados - Agrupamento de Dados e Histograma]]) e não temos acesso aos dados originais, aproximamos a média substituindo $x_i$ pelo **ponto médio** da $i$-ésima classe, $s_i = \frac{l_i + L_i}{2}$:

$$\bar{x} \simeq \frac{1}{n}\sum_{i=1}^{k} n_i s_i = \sum_{i=1}^{k} f_i s_i, \qquad \text{em que } n = \sum_{i=1}^{k} n_i.$$

- **Exemplo 6:** Considere a variável $S$: salário dos $36$ empregados da Companhia MB (Tabela 2.1).
	- **(a) Valor exato com os dados originais:**
		$$4{,}00 \quad 4{,}56 \quad 5{,}25 \quad 5{,}73 \quad 6{,}26 \quad 6{,}66 \quad 6{,}86 \quad 7{,}39 \quad 7{,}44 \quad 7{,}59 \quad 8{,}12 \quad 8{,}46$$
		$$8{,}74 \quad 8{,}95 \quad 9{,}13 \quad 9{,}35 \quad 9{,}77 \quad 9{,}80 \quad 10{,}53 \quad 10{,}76 \quad 11{,}06 \quad 11{,}59 \quad 12{,}00 \quad 12{,}79$$
		$$13{,}23 \quad 13{,}60 \quad 13{,}85 \quad 14{,}69 \quad 14{,}71 \quad 15{,}99 \quad 16{,}22 \quad 16{,}61 \quad 17{,}26 \quad 18{,}75 \quad 19{,}40 \quad 23{,}30$$
		$$\bar{s} = \frac{4{,}00 + 4{,}56 + \cdots + 23{,}30}{36} = \frac{400{,}4}{36} = 11{,}12 \text{ s.m.}$$
	- **(b) Valor aproximado pelos dados agrupados (tabela do Exemplo 2):**
		$$\bar{s} \simeq \frac{10\cdot 6{,}00 + 12\cdot 10{,}00 + 8\cdot 14{,}00 + 5\cdot 18{,}00 + 1\cdot 22{,}00}{36} = \frac{404}{36} = 11{,}22 \text{ s.m.}$$
	- **(c) Comparação:** o valor aproximado ($\bar{s} \simeq 11{,}22$ s.m.) ficou bem próximo do valor exato ($\bar{s} = 11{,}12$ s.m.), mostrando que substituir os dados de cada classe pelo ponto médio $s_i$ gera uma boa aproximação.

### Mediana ($\operatorname{md}$):

A **mediana**, denotada por $\operatorname{md}$, é a realização que ocupa a **posição central** da série de observações ordenadas em ordem crescente ([[Análise Exploratória de Dados - Agrupamento de Dados e Histograma#Dados com Poucas Repetições e Rol:|rol]]).

De forma equivalente, a mediana é uma medida que concentra **$50\%$ das observações abaixo dela e $50\%$ acima dela**.

#### Dados não agrupados:

Ordenando as $n$ observações da menor para a maior, obtemos as estatísticas de ordem:

$$x_{(1)} \leq x_{(2)} \leq \cdots \leq x_{(n)},$$

em que $x_{(1)}$ é o menor valor, $x_{(2)}$ o segundo menor, e assim por diante até $x_{(n)}$. A mediana é definida por:

$$\operatorname{md}(X) = \begin{cases} x_{\left(\frac{n+1}{2}\right)}, & \text{se } n \text{ é ímpar;} \\[8pt] \dfrac{x_{\left(\frac{n}{2}\right)} + x_{\left(\frac{n}{2} + 1\right)}}{2}, & \text{se } n \text{ é par.} \end{cases}$$

- **Observação:** quando $n$ é ímpar, existe uma única posição central ($\frac{n+1}{2}$). Quando $n$ é par, há duas posições centrais ($\frac{n}{2}$ e $\frac{n}{2}+1$), e a mediana é a média aritmética dos valores nessas duas posições.

- **Exemplo 7:** Encontrar a mediana dos conjuntos:
	- **(a)** $\{5,\; 15,\; 2,\; 11,\; 7\}$:
		- Rol: $2,\; 5,\; 7,\; 11,\; 15$.
		- Tamanho: $n = 5$ (ímpar).
		- Posição central: $\frac{n+1}{2} = \frac{5+1}{2} = 3ª$ posição.
		- Logo, $\operatorname{md} = x_{(3)} = 7$.
	- **(b)** $\{20,\; 5,\; 15,\; 2,\; 11,\; 7\}$:
		- Rol: $2,\; 5,\; 7,\; 11,\; 15,\; 20$.
		- Tamanho: $n = 6$ (par).
		- Posições centrais: $\frac{n}{2} = \frac{6}{2} = 3ª$ posição e $\frac{n}{2} + 1 = 4ª$ posição.
		- Logo, $\operatorname{md} = \frac{x_{(3)} + x_{(4)}}{2} = \frac{7 + 11}{2} = 9$.

- **Exemplo 8 (mediana em tabela sem classes usando $N_i$):** Para a tabela de número de semestres ($n = 50$, par) do Exemplo 1, acrescentamos a frequência absoluta acumulada $N_i$:
	- As linhas iniciais acumulam $N_1 = 3$ (até $8$), $N_2 = 10$ (até $9$), $N_3 = 19$ (até $10$) e $N_4 = 27$ (até $11$).
	- Como $n = 50$ é par, precisamos das posições $25ª$ e $26ª$. Ambas estão contidas no intervalo acumulado entre a $20ª$ e a $27ª$ observação, onde $x_i = 11$.
	- Assim:
		$$\operatorname{md}(X) = \frac{x_{(25)} + x_{(26)}}{2} = \frac{11 + 11}{2} = 11 \text{ semestres.}$$

- **Exemplo 9 (salários originais da Companhia MB):** Como $n = 36$ é par, as posições centrais são $18ª$ e $19ª$ ($x_{(18)} = 9{,}80$ e $x_{(19)} = 10{,}53$):
	$$\operatorname{md}(S) = \frac{x_{(18)} + x_{(19)}}{2} = \frac{9{,}80 + 10{,}53}{2} = \frac{20{,}33}{2} \simeq 10{,}16 \text{ s.m.}$$
	- **Interpretação:** $50\%$ dos funcionários recebem menos do que $10{,}16$ salários mínimos, e os outros $50\%$ recebem mais do que $10{,}16$ salários mínimos.

#### Comparação: Média vs. Mediana (Robustez):

No Exemplo 8, obtivemos $\operatorname{mo}(X) = 10$, $\bar{x} = 11{,}48$ e $\operatorname{md}(X) = 11$ — valores bem próximos, de modo que qualquer um deles resume bem a tendência central da série.

- **Atenção:** a **média aritmética** é muito usada, mas é sensível a **valores discrepantes (atípicos)**, que podem puxá-la para cima ou para baixo e gerar distorções na interpretação.
- Nessas situações, a **mediana** é mais adequada por ser uma medida **resistente (robusta)**, ou seja, pouco afetada por valores extremos isolados.

#### Cálculo aproximado da mediana (dados agrupados em classes):

Quando os dados estão agrupados em classes e não temos os valores individuais, usamos a ideia de que a mediana acumula **$50\%$ das observações abaixo dela**.

No [[Análise Exploratória de Dados - Agrupamento de Dados e Histograma#Histograma:|histograma]], as áreas dos retângulos são proporcionais às frequências das classes. Assim:

1. Identificamos a **classe mediana** (a primeira classe cuja porcentagem acumulada atinge ou ultrapassa $50\%$).
2. Supomos distribuição uniforme dentro dessa classe e aplicamos uma **regra de três simples** entre a largura da classe ($\Delta_i = L_i - l_i$) e a porcentagem da classe ($p_i = 100 f_i$), descobrindo quanto avançar a partir do limite inferior $l_i$ para completar os $50\%$ acumulados:
	$$\frac{\operatorname{md} - l_i}{50\% - P_{\text{ant}}} = \frac{L_i - l_i}{p_i} \implies \operatorname{md} \simeq l_i + (50\% - P_{\text{ant}}) \cdot \frac{L_i - l_i}{p_i},$$
	em que $P_{\text{ant}}$ é a porcentagem acumulada até a classe anterior à classe mediana.

- **Exemplo 10:** Calcular um valor aproximado da mediana para os salários agrupados da Companhia MB (tabela do Exemplo 2) e comparar com o valor exato ($10{,}16$ s.m.).
	- **Passo 1 — Localizar a classe mediana:**
		- A 1ª classe ($4{,}00 \vdash 8{,}00$) acumula $28\%$ ($< 50\%$).
		- A 2ª classe ($8{,}00 \vdash 12{,}00$) tem $33\%$, levando o acumulado para $28\% + 33\% = 61\%$ ($> 50\%$).
		- Portanto, a mediana está na classe **$8{,}00 \vdash 12{,}00$**.
	- **Passo 2 — Aplicar a regra de três:**
		- Para chegar a $50\%$ a partir dos $28\%$ da primeira classe, precisamos capturar $50\% - 28\% = 22\%$ dentro da segunda classe (cuja área total é $33\%$ e largura é $12{,}00 - 8{,}00 = 4{,}00$):
			$$\frac{\operatorname{md} - 8{,}00}{22} = \frac{12{,}00 - 8{,}00}{33} \implies \operatorname{md} = 8{,}00 + 22 \cdot \frac{4{,}00}{33} \simeq 10{,}67 \text{ s.m.}$$
	- **Conclusão:** obtemos $\operatorname{md}(S) \simeq 10{,}67$ salários mínimos, um valor próximo ao valor exato ($10{,}16$ s.m.) encontrado no Exemplo 9.

>[!cite] Fontes:
> **Slides da Professora Grayci Mary — Medidas de Tendência Central (ou de Posição)** (`Medidas_Posicao_-_PUBLICAR.pdf`) e **Bussab & Morettin — Estatística Básica** (Tabela 2.1).

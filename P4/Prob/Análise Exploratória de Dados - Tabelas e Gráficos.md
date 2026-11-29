---
tipo: anotacao
periodo: 4
disciplina: Prob
trilhas:
---
## Tabelas de Frequências e Gráficos:

### Introdução:

A **Análise Exploratória de Dados** reúne técnicas para organizar, resumir e visualizar conjuntos de dados brutos, transformando números ou categorias isoladas em **informações** interpretáveis.

- **Exemplo motivador:** ao observar uma lista com $15$ idades ($12, 14, 18, 14, 12, 18, 18, 20, 18, 17, 19, 20, 20, 14, 19$), os dados soltos dizem pouco à primeira vista. Ao resumi-los, passamos a enxergar informações diretas:
	- Média: $16{,}87$ anos.
	- Valor que mais se repete (moda): $18$ anos.
	- Maior valor: $20$ anos.
	- Menor valor: $12$ anos.

Veja também [[Análise Exploratória de Dados - Medidas de Posição]] para o cálculo formal de moda, média e mediana.

### Tabela de Distribuição de Frequências:

Uma **tabela de distribuição de frequências** organiza o conjunto de dados listando todos os valores (ou categorias) **distintos** assumidos pela variável e registrando quantas vezes cada um ocorre.

Todo quadro estatístico deve apresentar **Título** (indicando a variável e o contexto) e **Fonte** (indicando a origem dos dados).

| Coluna | Símbolo | Definição | Soma / Total |
| --- | :---: | --- | :---: |
| **Variável** | $x_i$ | Valores ou categorias distintos assumidos pela variável em estudo. | — |
| **Frequência Absoluta** | $n_i$ | Quantidade de vezes que o valor (ou categoria) $i$ aparece nas observações. | $n = \sum_{i=1}^k n_i$ |
| **Frequência Relativa** | $f_i$ | Proporção de ocorrências do valor $i$ em relação ao total de observações: $f_i = \frac{n_i}{n}$. | $1$ |
| **Porcentagem** | $f_i \cdot 100\%$ | Frequência relativa expressa em termos percentuais ($100f_i$). | $100\%$ |
| **Frequência Acumulada** *(opcional)* | $N_i$ ou $F_i$ | Soma das frequências até a linha $i$: absoluta acumulada ($N_i = \sum_{j=1}^i n_j$) ou relativa/percentual acumulada ($F_i = \sum_{j=1}^i f_j$). | — |

- **Observações:**
	- $n$ representa o **tamanho total da amostra** (número total de observações), e $k$ representa o número de valores ou categorias distintos.
	- A coluna de **Frequência Acumulada** é opcional e **não faz muito sentido para variáveis qualitativas nominais**, pois não existe uma ordem natural entre as categorias para ir acumulando de cima para baixo.
	- Para variáveis quantitativas com muitas observações distintas (poucas repetições), agrupamos os valores em intervalos de classe; veja [[Análise Exploratória de Dados - Agrupamento de Dados e Histograma]].

### Exemplos de Tabelas de Frequências:

- **Exemplo 1:** Construir uma tabela de frequências para organizar as idades (em anos) de $15$ pessoas:
	$$12,\; 14,\; 18,\; 14,\; 12,\; 18,\; 18,\; 20,\; 18,\; 17,\; 19,\; 20,\; 20,\; 14,\; 19.$$
	- **Solução:**
		- Listamos os valores distintos em ordem crescente ($12, 14, 17, 18, 19, 20$), contamos quantas vezes cada um aparece ($n_i$), dividimos por $n = 15$ para obter $f_i$, multiplicamos por $100\%$ e acumulamos $N_i$ e $F_i \cdot 100\%$:

| Idade (em anos) | Freq. Absoluta ($n_i$) | Freq. Relativa ($f_i = n_i/n$) | Porcentagem ($f_i \cdot 100\%$) | Freq. Abs. Acumulada ($N_i$) | Freq. Rel. Acumulada ($F_i \cdot 100\%$) |
| :---: | :---: | :---: | :---: | :---: | :---: |
| $12$ | $2$ | $2/15 \simeq 0{,}1333$ | $13{,}33\%$ | $2$ | $13{,}33\%$ |
| $14$ | $3$ | $3/15 = 0{,}2000$ | $20{,}00\%$ | $(2+3)=5$ | $(13{,}33\%+20{,}00\%)=33{,}33\%$ |
| $17$ | $1$ | $1/15 \simeq 0{,}0667$ | $6{,}67\%$ | $(5+1)=6$ | $(33{,}33\%+6{,}67\%)=40{,}00\%$ |
| $18$ | $4$ | $4/15 \simeq 0{,}2667$ | $26{,}67\%$ | $(6+4)=10$ | $(40{,}00\%+26{,}67\%)=66{,}67\%$ |
| $19$ | $2$ | $2/15 \simeq 0{,}1333$ | $13{,}33\%$ | $(10+2)=12$ | $(66{,}67\%+13{,}33\%)=80{,}00\%$ |
| $20$ | $3$ | $3/15 = 0{,}2000$ | $20{,}00\%$ | $(12+3)=15$ | $(80{,}00\%+20{,}00\%)=100{,}00\%$ |
| **Total** | **$n = 15$** | **$1$** | **$100\%$** | **—** | **—** |

- **Exemplo 2:** Construir uma tabela de frequências para a variável **Região de Procedência** dos $36$ empregados da Companhia MB (Tabela 2.1 do livro-texto).
	- **Solução:**
		- Contando quantos empregados vêm de cada região, temos $11$ da capital, $12$ do interior e $13$ de outra região:

| Região de Procedência | Freq. Absoluta ($n_i$) | Freq. Relativa ($f_i$) | Porcentagem ($f_i \cdot 100\%$) |
| :---: | :---: | :---: | :---: |
| Capital | $11$ | $0{,}3056$ | $30{,}56\%$ |
| Interior | $12$ | $0{,}3333$ | $33{,}33\%$ |
| Outra | $13$ | $0{,}3611$ | $36{,}11\%$ |
| **Total** | **$n = 36$** | **$1$** | **$100\%$** |

- **Observação:** como "Região de Procedência" é uma variável qualitativa nominal, não incluímos a coluna de frequência acumulada.

### Gráficos:

Os gráficos complementam as tabelas, permitindo visualizar rapidamente a distribuição dos valores ou categorias. A escolha do tipo de gráfico depende da [[Análise Exploratória de Dados - Introdução e Conceitos Iniciais#Variável e Classificação de Variáveis:|natureza da variável]].

#### Gráfico de Colunas:

- **Quando usar:** mais adequado para **variáveis quantitativas discretas**, mas também pode ser usado para **variáveis qualitativas**, desde que os nomes das categorias sejam curtos.
- **Procedimento de construção:** cada valor (ou categoria) observado é representado por um retângulo de **mesma base** e **altura proporcional** à sua frequência ($n_i$, $f_i$ ou porcentagem).
- **Atenção:** no gráfico de colunas, as barras ficam **separadas** entre si (diferente do [[Análise Exploratória de Dados - Agrupamento de Dados e Histograma#Histograma:|histograma]], onde os retângulos ficam colados para representar intervalos contínuos).
- **Exemplo 3:** Representar por meio de gráfico os dados de **Idade** do Exemplo 1.
	- **Construção:** no eixo horizontal colocamos as idades ($12$ a $20$ anos, mantendo o espaçamento numérico; as idades $13$, $15$ e $16$ têm altura $0$) e no eixo vertical a frequência absoluta $n_i$ (de $0$ a $5$). As colunas terão bases iguais e alturas $2, 3, 1, 4, 2, 3$ para as idades $12, 14, 17, 18, 19, 20$, respectivamente.

#### Gráfico de Pizza (ou Setores):

- **Quando usar:** mais adequado para **variáveis qualitativas nominais**, mas também pode ser usado para **variáveis quantitativas discretas**, desde que não assumam uma quantidade muito grande de valores.
- **Procedimento de construção:** um círculo (de raio arbitrário) representa o total dos dados ($100\%$, correspondente a $360^\circ$) e é dividido em **fatias (setores)** proporcionais às frequências de cada categoria.
- **Cálculo do ângulo de cada fatia ($\alpha_i$):**
	$$\alpha_i = f_i \cdot 360^\circ = \frac{n_i}{n} \cdot 360^\circ.$$
	- **Intuição:** se uma categoria representa $f_i$ do total das observações, ela deve ocupar exatamente a mesma fração $f_i$ da circunferência completa de $360^\circ$.
- **Exemplo 5:** Construir um gráfico de pizza para a variável **Região de Procedência** do Exemplo 2.
	- **Solução:** calculamos o ângulo de cada setor multiplicando a frequência relativa $f_i$ por $360^\circ$:

| Região de Procedência | Freq. Absoluta ($n_i$) | Freq. Relativa ($f_i$) | Porcentagem ($f_i \cdot 100\%$) | Ângulo ($\alpha_i = f_i \cdot 360^\circ$) |
| :---: | :---: | :---: | :---: | :---: |
| Capital | $11$ | $0{,}3056$ | $30{,}56\%$ | $0{,}3056 \cdot 360^\circ \simeq 110^\circ$ |
| Interior | $12$ | $0{,}3333$ | $33{,}33\%$ | $0{,}3333 \cdot 360^\circ \simeq 120^\circ$ |
| Outra | $13$ | $0{,}3611$ | $36{,}11\%$ | $0{,}3611 \cdot 360^\circ \simeq 130^\circ$ |
| **Total** | **$n = 36$** | **$1$** | **$100\%$** | **$360^\circ$** |

## Exercícios:

- **Exercício 1:**
	- Considere os $44$ registros de compras de refrigerantes em um certo supermercado:
		- Coca-Cola, Coca-Cola Light, Coca-Cola Light, Coca-Cola
		- Coca-Cola Light, Pepsi, Coca-Cola, Coca-Cola Light
		- Pepsi, Pepsi, Coca-Cola, Coca-Cola
		- Coca-Cola Light, Coca-Cola, Sprite, Sprite
		- Coca-Cola, Sprite, Coca-Cola, Pepsi
		- Coca-Cola, Coca-Cola, Pepsi, Coca-Cola
		- Coca-Cola Light, Pepsi, Coca-Cola, Coca-Cola
		- Pepsi, Coca-Cola, Coca-Cola Light, Pepsi
		- Pepsi, Pepsi, Coca-Cola, Pepsi
		- Coca-Cola, Coca-Cola, Pepsi, Coca-Cola
		- Sprite, Pepsi, Coca-Cola Light, Coca-Cola
	- Organize esses dados em uma tabela de frequências e faça uma representação gráfica dos mesmos.
	- **Resolução:**
		- Trata-se de uma variável **qualitativa nominal** (marca de refrigerante). Contando as ocorrências nos $44$ registros ($n = 44$), obtemos a tabela de frequências abaixo. Como a variável é qualitativa nominal, podemos representá-la por um **gráfico de pizza** (calculando $\alpha_i = f_i \cdot 360^\circ$) ou por um **gráfico de colunas** (com $4$ barras separadas de alturas $19, 13, 8$ e $4$).

| Tipo de refrigerante | Freq. Absoluta ($n_i$) | Freq. Relativa ($f_i$) | Porcentagem ($f_i \cdot 100\%$) | Ângulo no gráfico de pizza ($\alpha_i$) |
| --- | :---: | :---: | :---: | :---: |
| Coca-Cola | $19$ | $0{,}4318$ | $43{,}18\%$ | $155{,}45^\circ$ |
| Pepsi | $13$ | $0{,}2955$ | $29{,}55\%$ | $106{,}36^\circ$ |
| Coca-Cola Light | $8$ | $0{,}1818$ | $18{,}18\%$ | $65{,}45^\circ$ |
| Sprite | $4$ | $0{,}0909$ | $9{,}09\%$ | $32{,}73^\circ$ |
| **Total** | **$n = 44$** | **$1{,}0000$** | **$100{,}00\%$** | **$360^\circ$** |

- **Exercício 2:**
	- Utilizando os dados dos $36$ empregados da Companhia MB (Tabela 2.1 do livro-texto), construa uma tabela de frequências e um gráfico para organizar as variáveis:
		- (a) Estado civil;
		- (b) Grau de instrução;
		- (c) Nº de filhos dos empregados casados.
	- **Resolução:**

#### (a) Estado civil

Variável qualitativa nominal ($n = 36$). Contando os registros na Tabela 2.1, há $20$ empregados casados e $16$ solteiros. Um gráfico adequado é o **gráfico de pizza** (ou gráfico de colunas):

| Estado civil | $n_i$ | $f_i$ | $f_i \cdot 100\%$ | Ângulo ($\alpha_i$) |
| --- | :---: | :---: | :---: | :---: |
| Casado | $20$ | $0{,}5556$ | $55{,}56\%$ | $200^\circ$ |
| Solteiro | $16$ | $0{,}4444$ | $44{,}44\%$ | $160^\circ$ |
| **Total** | **$36$** | **$1{,}0000$** | **$100{,}00\%$** | **$360^\circ$** |

#### (b) Grau de instrução

Variável qualitativa ordinal ($n = 36$). Como existe ordem natural entre os níveis de escolaridade, mantemos as categorias ordenadas e podemos incluir a frequência acumulada. Para a visualização, um **gráfico de colunas** (mantendo a ordem da escolaridade no eixo horizontal) ou um **gráfico de pizza** funciona bem:

| Grau de instrução | $n_i$ | $f_i$ | $f_i \cdot 100\%$ | $N_i$ | $F_i \cdot 100\%$ | Ângulo ($\alpha_i$) |
| --- | :---: | :---: | :---: | :---: | :---: | :---: |
| Ensino Fundamental | $12$ | $0{,}3333$ | $33{,}33\%$ | $12$ | $33{,}33\%$ | $120^\circ$ |
| Ensino Médio | $18$ | $0{,}5000$ | $50{,}00\%$ | $30$ | $83{,}33\%$ | $180^\circ$ |
| Superior | $6$ | $0{,}1667$ | $16{,}67\%$ | $36$ | $100{,}00\%$ | $60^\circ$ |
| **Total** | **$36$** | **$1{,}0000$** | **$100{,}00\%$** | **—** | **—** | **$360^\circ$** |

#### (c) Nº de filhos dos empregados casados

Variável quantitativa discreta ($n = 20$). Consideramos apenas os $20$ empregados casados da tabela (os $16$ solteiros não possuem registro numérico nessa coluna). O gráfico mais adequado é o **gráfico de colunas** com os valores $0, 1, 2, 3, 4, 5$ no eixo horizontal (altura $0$ em $4$) e alturas $4, 5, 7, 3, 0, 1$:

| Nº de filhos | $n_i$ | $f_i$ | $f_i \cdot 100\%$ | $N_i$ | $F_i \cdot 100\%$ |
| :---: | :---: | :---: | :---: | :---: | :---: |
| $0$ | $4$ | $0{,}20$ | $20\%$ | $4$ | $20\%$ |
| $1$ | $5$ | $0{,}25$ | $25\%$ | $9$ | $45\%$ |
| $2$ | $7$ | $0{,}35$ | $35\%$ | $16$ | $80\%$ |
| $3$ | $3$ | $0{,}15$ | $15\%$ | $19$ | $95\%$ |
| $5$ | $1$ | $0{,}05$ | $5\%$ | $20$ | $100\%$ |
| **Total** | **$20$** | **$1{,}00$** | **$100\%$** | **—** | **—** |

>[!cite] Fontes:
> **Slides da Professora Grayci Mary — Tabelas de Frequências e Gráficos** (`Tabelas_e_graficos_2.pdf`) e **Bussab & Morettin — Estatística Básica** (Tabela 2.1).

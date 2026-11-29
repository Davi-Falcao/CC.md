---
tipo: anotacao
periodo: 4
disciplina: Prob
trilhas:
---
## Agrupamento de Dados e Histograma:

### Dados com Poucas Repetições e Rol:

Quando uma variável quantitativa assume muitos valores distintos com poucas repetições (como ocorre com variáveis contínuas ou notas decimais), construir uma [[Análise Exploratória de Dados - Tabelas e Gráficos#Tabela de Distribuição de Frequências:|tabela de frequências]] listando cada valor individualmente gera uma tabela muito longa e pouco informativa.

Antes de organizar ou agrupar esses dados, costumamos colocá-los em **rol**:

- **Rol:** é o conjunto de dados ordenado de forma **crescente** ou **decrescente**.

- **Exemplo 1 (sem agrupamento):** Considere as notas na 1ª avaliação de $20$ alunos de uma turma:
	$$7{,}5 \quad 8{,}0 \quad 9{,}0 \quad 7{,}3 \quad 6{,}0 \quad 5{,}8 \quad 10{,}0 \quad 3{,}5 \quad 4{,}0 \quad 6{,}0$$
	$$7{,}5 \quad 7{,}0 \quad 8{,}5 \quad 6{,}8 \quad 9{,}5 \quad 9{,}8 \quad 10{,}0 \quad 4{,}8 \quad 5{,}5 \quad 7{,}0$$
	- **Rol das notas:**
		$$3{,}5 \quad 4{,}0 \quad 4{,}8 \quad 5{,}5 \quad 5{,}8 \quad 6{,}0 \quad 6{,}0 \quad 6{,}8 \quad 7{,}0 \quad 7{,}0$$
		$$7{,}3 \quad 7{,}5 \quad 7{,}5 \quad 8{,}0 \quad 8{,}5 \quad 9{,}0 \quad 9{,}5 \quad 9{,}8 \quad 10{,}0 \quad 10{,}0$$
	- Se montarmos uma tabela sem agrupar, teremos $16$ linhas para $20$ alunos (quase todas com $n_i = 1$, $f_i = 0{,}05$ e $5\%$, exceto $6{,}0$, $7{,}0$, $7{,}5$ e $10{,}0$ com $n_i = 2$). Isso resume muito pouco o comportamento da turma.

### Agrupamento de Dados em Classes:

Para resumir melhor conjuntos com muitas variações numéricas, dividimos o intervalo dos dados em **$k$ faixas (classes)**. O procedimento padrão segue $6$ passos:

- **1º Passo — Rol (opcional):** ordenar os dados facilita identificar o mínimo, o máximo e contar quantas observações caem em cada classe.
- **2º Passo — Número de classes ($k$):**
	$$\begin{cases} n \leq 25 \implies k = 5 \\ n > 25 \implies k = \sqrt{n} \end{cases}$$
	- Quando $\sqrt{n}$ não resulta em um número inteiro, arredondamos para um valor inteiro conveniente.
- **3º Passo — Amplitude Total ($A_{\text{Tot}}$):** distância entre o maior e o menor valor observado:
	$$A_{\text{Tot}} = x_{\max} - x_{\min}.$$
- **4º Passo — Amplitude de Classe ($\Delta$):** largura de cada intervalo quando usamos classes iguais:
	$$\Delta = \frac{A_{\text{Tot}}}{k}.$$
- **5º Passo — Delimitar as classes:**
	- Partimos do menor valor ($x_{\min}$) e somamos $\Delta$ sucessivamente para obter o limite inferior ($l_i$) e o limite superior ($L_i$) de cada classe.
	- **Notação dos intervalos:**
		$$[l_i, L_i) \iff l_i \vdash L_i.$$
	- A barra vertical ($\mid$) encostada em $l_i$ indica **limite incluído** ($x \geq l_i$), e o traço ($-$) sem barra em $L_i$ indica **limite excluído** ($x < L_i$).
	- **Importante:** na **última classe**, fechamos também o extremo superior ($[l_k, L_k] \iff l_k \mid-\mid L_k$) para garantir que o valor máximo $x_{\max}$ seja contabilizado (ou estendemos ligeiramente o último limite superior).
- **6º Passo — Construir a tabela de frequências:** contamos quantas observações pertencem a cada intervalo ($n_i$) e calculamos $f_i$, porcentagem e, se desejado, $N_i$ ou $F_i$.

- **Exemplo 1 (agrupado):** Aplicando os $6$ passos às $20$ notas do Exemplo 1:
	- **1º Passo:** rol já construído acima ($x_{\min} = 3{,}5$ e $x_{\max} = 10{,}0$).
	- **2º Passo:** como $n = 20 \leq 25$, temos $k = 5$ classes.
	- **3º Passo:** $A_{\text{Tot}} = 10{,}0 - 3{,}5 = 6{,}5$.
	- **4º Passo:** $\Delta = \frac{6{,}5}{5} = 1{,}3$.
	- **5º Passo:** somando $1{,}3$ a partir de $3{,}5$, obtemos os pontos $3{,}5 \to 4{,}8 \to 6{,}1 \to 7{,}4 \to 8{,}7 \to 10{,}0$:
		- $[3{,}5;\; 4{,}8) \iff 3{,}5 \vdash 4{,}8$
		- $[4{,}8;\; 6{,}1) \iff 4{,}8 \vdash 6{,}1$
		- $[6{,}1;\; 7{,}4) \iff 6{,}1 \vdash 7{,}4$
		- $[7{,}4;\; 8{,}7) \iff 7{,}4 \vdash 8{,}7$
		- $[8{,}7;\; 10{,}0] \iff 8{,}7 \mid-\mid 10{,}0$ *(inclui o $10{,}0$)*
	- **6º Passo — Tabela de frequências:**

| Notas | Freq. Absoluta ($n_i$) | Freq. Relativa ($f_i$) | Porcentagem ($f_i \cdot 100\%$) | Freq. Abs. Acumulada ($N_i$) |
| :---: | :---: | :---: | :---: | :---: |
| $3{,}5 \vdash 4{,}8$ | $2$ | $0{,}10$ | $10\%$ | $2$ |
| $4{,}8 \vdash 6{,}1$ | $5$ | $0{,}25$ | $25\%$ | $7$ |
| $6{,}1 \vdash 7{,}4$ | $4$ | $0{,}20$ | $20\%$ | $11$ |
| $7{,}4 \vdash 8{,}7$ | $4$ | $0{,}20$ | $20\%$ | $15$ |
| $8{,}7 \mid-\mid 10{,}0$ | $5$ | $0{,}25$ | $25\%$ | $20$ |
| **Total** | **$n = 20$** | **$1$** | **$100\%$** | **—** |

### Histograma:

O **histograma** é o gráfico adequado para representar dados agrupados em classes.

- **Procedimento de construção:** é uma adaptação do [[Análise Exploratória de Dados - Tabelas e Gráficos#Gráfico de Colunas:|gráfico de colunas]], em que:
	- As **bases** dos retângulos correspondem exatamente aos intervalos de classe (ficando **coladas** umas às outras, pois o eixo horizontal representa uma escala contínua).
	- As **alturas** são proporcionais às frequências absolutas ($n_i$), às frequências relativas ($f_i$) ou às **densidades de frequências** ($n_i / \Delta_i$ ou $f_i / \Delta_i$) de cada classe.

- **Exemplo 2:** Construir um histograma para a tabela de notas agrupadas do Exemplo 1.
	- Como todas as classes possuem a mesma amplitude $\Delta = 1{,}3$, o histograma terá $5$ retângulos contíguos sobre os intervalos $[3{,}5; 4{,}8)$, $[4{,}8; 6{,}1)$, $[6{,}1; 7{,}4)$, $[7{,}4; 8{,}7)$ e $[8{,}7; 10{,}0]$.
	- Usando a densidade de frequência relativa $f_i / \Delta$ no eixo vertical, as alturas serão:
		- $3{,}5 \vdash 4{,}8$: $0{,}10 / 1{,}3 \simeq 0{,}0769$ *(área $= 10\%$)*
		- $4{,}8 \vdash 6{,}1$: $0{,}25 / 1{,}3 \simeq 0{,}1923$ *(área $= 25\%$)*
		- $6{,}1 \vdash 7{,}4$: $0{,}20 / 1{,}3 \simeq 0{,}1538$ *(área $= 20\%$)*
		- $7{,}4 \vdash 8{,}7$: $0{,}20 / 1{,}3 \simeq 0{,}1538$ *(área $= 20\%$)*
		- $8{,}7 \mid-\mid 10{,}0$: $0{,}25 / 1{,}3 \simeq 0{,}1923$ *(área $= 25\%$)*

### Agrupamento em Classes Desiguais e Densidade de Frequência:

Na construção do histograma, se as classes **não** tiverem a mesma amplitude ($\Delta_i$ varia de uma classe para outra), usar diretamente $n_i$ ou $f_i$ como altura distorce o gráfico, porque barras mais largas passam a ter área artificialmente grande.

Para que a **área de cada retângulo** continue sendo proporcional à frequência da classe, substituímos as frequências pelas **densidades de frequência**, calculadas para cada classe $i$ por:

$$\text{Densidade relativa} = \frac{f_i}{\Delta_i} \qquad \text{ou} \qquad \text{Densidade absoluta} = \frac{n_i}{\Delta_i},$$

em que $\Delta_i = L_i - l_i$ é a amplitude da $i$-ésima classe.

- **Intuição:** a área de um retângulo é $\text{base} \times \text{altura}$. Como a base mede $\Delta_i$ e a altura mede $f_i / \Delta_i$, temos:
	$$\text{Área}_i = \Delta_i \cdot \frac{f_i}{\Delta_i} = f_i.$$
	- Assim, a soma das áreas de todos os retângulos vale $\sum f_i = 1$ (ou $100\%$). Se usarmos $n_i / \Delta_i$, a área de cada barra será $n_i$, e a área total será $n$.
	- Essa propriedade da área será usada diretamente no cálculo aproximado da mediana em [[Análise Exploratória de Dados - Medidas de Posição]].

- **Exemplo 3 (Problema 10 da Seção 2.6 do livro-texto):**
	- Considere a distribuição de $250$ empresas classificadas segundo o número de empregados. Como as classes têm amplitudes desiguais, preenchemos a amplitude ($\Delta_i$) e as densidades ($n_i / \Delta_i$ e $f_i / \Delta_i$) para construir o histograma:

| Número de empregados | Freqüência ($n_i$) | Amplitude ($\Delta_i$) | Densidade ($n_i / \Delta_i$) | Proporção ($f_i$) | Densidade ($f_i / \Delta_i$) |
| :---: | :---: | :---: | :---: | :---: | :---: |
| $0 \vdash 10$ | $5$ | $10$ | $0{,}5000$ | $0{,}02$ | $0{,}00200$ |
| $10 \vdash 20$ | $20$ | $10$ | $2{,}0000$ | $0{,}08$ | $0{,}00800$ |
| $20 \vdash 30$ | $35$ | $10$ | $3{,}5000$ | $0{,}14$ | $0{,}01400$ |
| $30 \vdash 40$ | $40$ | $10$ | $4{,}0000$ | $0{,}16$ | $0{,}01600$ |
| $40 \vdash 60$ | $50$ | $20$ | $2{,}5000$ | $0{,}20$ | $0{,}01000$ |
| $60 \vdash 80$ | $30$ | $20$ | $1{,}5000$ | $0{,}12$ | $0{,}00600$ |
| $80 \vdash 100$ | $20$ | $20$ | $1{,}0000$ | $0{,}08$ | $0{,}00400$ |
| $100 \vdash 140$ | $20$ | $40$ | $0{,}5000$ | $0{,}08$ | $0{,}00200$ |
| $140 \vdash 180$ | $15$ | $40$ | $0{,}3750$ | $0{,}06$ | $0{,}00150$ |
| $180 \vdash 260$ | $15$ | $80$ | $0{,}1875$ | $0{,}06$ | $0{,}00075$ |
| **Total** | **$250$** | **—** | **—** | **$1{,}00$** | **—** |

- **Observação:** no histograma resultante, a classe $30 \vdash 40$ apresenta a **maior altura (densidade $0{,}01600$)** porque concentra $16\%$ das empresas em uma faixa estreita ($\Delta_4 = 10$), enquanto a classe $40 \vdash 60$ possui a **maior área ($20\%$)**, porém com altura menor ($0{,}01000$) por ser duas vezes mais larga ($\Delta_5 = 20$).

## Exercícios:

- **Exercício:**
	- Construa uma tabela de frequências e um gráfico adequado para resumir os dados referentes a cada uma das seguintes variáveis da Tabela 2.1 do livro-texto ($36$ empregados da Companhia MB):
		- (a) Salário;
		- (b) Idade.
	- **Resolução:**

#### (a) Salário (em salários mínimos)

Temos $n = 36$ observações, com $x_{\min} = 4{,}00$ e $x_{\max} = 23{,}30$.

- **Passo a passo pela regra:**
	- Como $n = 36 > 25$, $k = \sqrt{36} = 6$ classes.
	- $A_{\text{Tot}} = 23{,}30 - 4{,}00 = 19{,}30$.
	- $\Delta = \frac{19{,}30}{6} \simeq 3{,}22$.
- **Ajuste prático dos limites:** na prática (e conforme adotado pelo livro-texto e nos exemplos de [[Análise Exploratória de Dados - Medidas de Posição]]), arredondamos para limites inteiros mais simples usando **$k = 5$ classes de amplitude $\Delta = 4{,}00$**, cobrindo de $4{,}00$ até $24{,}00$:

| Salários (em s.m.) | $n_i$ | $f_i$ | $f_i \cdot 100\%$ | $N_i$ | Densidade ($f_i / \Delta_i$) |
| :---: | :---: | :---: | :---: | :---: | :---: |
| $4{,}00 \vdash 8{,}00$ | $10$ | $0{,}2778$ | $27{,}78\%$ | $10$ | $0{,}0694$ |
| $8{,}00 \vdash 12{,}00$ | $12$ | $0{,}3333$ | $33{,}33\%$ | $22$ | $0{,}0833$ |
| $12{,}00 \vdash 16{,}00$ | $8$ | $0{,}2222$ | $22{,}22\%$ | $30$ | $0{,}0556$ |
| $16{,}00 \vdash 20{,}00$ | $5$ | $0{,}1389$ | $13{,}89\%$ | $35$ | $0{,}0347$ |
| $20{,}00 \vdash 24{,}00$ | $1$ | $0{,}0278$ | $2{,}78\%$ | $36$ | $0{,}0069$ |
| **Total** | **$36$** | **$1{,}0000$** | **$100{,}00\%$** | **—** | **—** |

- **Gráfico adequado:** **histograma** com $5$ retângulos contíguos de base $\Delta = 4{,}00$ e alturas dadas pela frequência ou pela densidade ($f_i / \Delta_i$).

#### (b) Idade (em anos completos)

Considerando a coluna de anos completos dos $36$ empregados na Tabela 2.1, temos $x_{\min} = 20$ e $x_{\max} = 48$.

- **Determinação das classes:**
	- Como $n = 36 > 25$, $k = \sqrt{36} = 6$ classes.
	- $A_{\text{Tot}} = 48 - 20 = 28$ anos.
	- $\Delta = \frac{28}{6} \simeq 4{,}67 \approx 5$ anos.
- Arredondando a amplitude para $\Delta = 5$ anos, obtemos $6$ classes de $20$ a $50$ anos:

| Idade (anos) | $n_i$ | $f_i$ | $f_i \cdot 100\%$ | $N_i$ | Densidade ($f_i / \Delta_i$) |
| :---: | :---: | :---: | :---: | :---: | :---: |
| $20 \vdash 25$ | $2$ | $0{,}0556$ | $5{,}56\%$ | $2$ | $0{,}0111$ |
| $25 \vdash 30$ | $6$ | $0{,}1667$ | $16{,}67\%$ | $8$ | $0{,}0333$ |
| $30 \vdash 35$ | $10$ | $0{,}2778$ | $27{,}78\%$ | $18$ | $0{,}0556$ |
| $35 \vdash 40$ | $8$ | $0{,}2222$ | $22{,}22\%$ | $26$ | $0{,}0444$ |
| $40 \vdash 45$ | $8$ | $0{,}2222$ | $22{,}22\%$ | $34$ | $0{,}0444$ |
| $45 \mid-\mid 50$ | $2$ | $0{,}0556$ | $5{,}56\%$ | $36$ | $0{,}0111$ |
| **Total** | **$36$** | **$1{,}0000$** | **$100{,}00\%$** | **—** | **—** |

- **Gráfico adequado:** **histograma** com $6$ barras contíguas de amplitude $\Delta = 5$, com pico na faixa $30 \vdash 35$ anos ($n_3 = 10$, equivalente a $27{,}78\%$).

>[!cite] Fontes:
> **Slides da Professora Grayci Mary — Agrupamento de Dados e Histograma** (`Agrupamento_de_dados_4.pdf`) e **Bussab & Morettin — Estatística Básica** (Seção 2.6, Problema 10 e Tabela 2.1).

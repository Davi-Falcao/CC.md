---
tipo: anotacao
periodo: 4
disciplina: Prob
trilhas:
---
## Introdução e Conceitos Iniciais:

### O que é Estatística:

A **Estatística** é a ciência que se preocupa com a **coleta, organização, descrição, análise e interpretação dos dados**, a fim de extrair informações a respeito de uma população e auxiliar na **tomada de decisões** frente à incerteza.

- **Ideia-chave:** dados brutos isolados não geram conhecimento por si sós; aplicamos técnicas estatísticas sobre um conjunto de dados coletados para transformá-los em **informações** úteis e modelos que estudam fenômenos aleatórios.
- **Aplicações comuns:** demografia (censos, taxas de natalidade e mortalidade), marketing, economia e finanças, setor público, saúde pública e medicina, controle de qualidade e pesquisa científica.

### Subdivisões da Ciência Estatística:

- **Estatística Descritiva:** preocupa-se com a **coleta, organização e descrição** dos dados experimentais (por meio de tabelas, gráficos e medidas resumo). É o foco principal deste primeiro estágio; veja [[Análise Exploratória de Dados - Tabelas e Gráficos]].
- **Estatística Inferencial:** realiza a **análise e interpretação** de dados a partir da observação de uma amostra, com o objetivo de **generalizar e prever** resultados para a população, utilizando para isso a [[Probabilidade#Segundo estágio - Teoria das probabilidades|Teoria das Probabilidades]].

### População, Amostra, Censo e Amostragem:

- **População:** conjunto de **todos** os elementos (pessoas, objetos, empresas etc.) que possuem pelo menos uma característica em comum relacionada ao problema estudado.
- **Amostra:** apenas uma **parte** da população, isto é, qualquer subconjunto não vazio da população.
- **Censo:** levantamento de dados referente a **todos** os elementos de uma população.
- **Amostragem:** levantamento de dados referente aos elementos de uma **amostra**.

- **Relação entre os conceitos:** observamos uma **amostra** (por meio de amostragem), aplicamos a **Estatística Descritiva** para organizá-la e descrevê-la, e utilizamos a **Estatística Inferencial** para generalizar as conclusões obtidas na amostra para a **população** inteira.

- **Exemplos:**
	- *Torta:* o interesse é avaliar o sabor da torta; a **população** é a torta inteira; a **amostra** é apenas uma fatia da torta.
	- *Pesquisa de mercado:* uma fábrica de produtos desportivos quer estimar a percentagem de potenciais compradores de uma nova linha de roupas. A **população** é o conjunto de *todas* as pessoas praticantes de exercícios físicos, e a **amostra** é o conjunto de *alguns* praticantes entrevistados.

### Variável e Classificação de Variáveis:

Uma **variável** é uma característica associada a cada elemento da população ou da amostra que pode apresentar diferentes valores ou categorias em medições sucessivas. Em geral, é denotada por letras maiúsculas ($X, Y, V, \ldots$).

- **Por que classificar antes de analisar?** Identificar o tipo de variável determina **quais técnicas estatísticas, gráficos e medidas resumo** podem ou não ser aplicados ao conjunto de dados (por exemplo, não faz sentido calcular média de cor dos olhos, nem frequência acumulada para categorias sem ordem).

#### 1. Variáveis Qualitativas:

Seus valores expressam **qualidade, atributo ou categoria** (não são números obtidos por contagem ou medição).

- **Qualitativa Nominal:** categorias que se apresentam apenas sob o aspecto qualitativo, **sem ordenação natural**.
	- *Exemplos:* cor dos olhos (azul, verde, castanho), região de procedência (capital, interior, outra), estado civil (solteiro, casado).
- **Qualitativa Ordinal:** categorias que possuem uma **ordenação natural** entre si.
	- *Exemplos:* classe social (baixa, média, alta), grau de instrução (ensino fundamental, ensino médio, superior).

#### 2. Variáveis Quantitativas:

Seus valores são **numéricos**, obtidos por contagem ou mensuração.

- **Quantitativa Discreta:** variável numérica obtida por um procedimento de **contagem** (em geral assume valores inteiros).
	- *Exemplos:* número de acessos às redes sociais por dia ($0, 1, 2, \ldots$), número de filhos, número de semestres cursados.
- **Quantitativa Contínua:** variável numérica obtida por um procedimento de **mensuração**, podendo assumir qualquer valor em um **intervalo dos números reais**.
	- *Exemplos:* tempo de vida de um equipamento eletrônico ($[0, \infty)$), salário, altura, peso.
- **Observação:** essa distinção acompanha a mesma ideia de espaços discretos e contínuos vista em [[Classificação dos Espaços Amostrais]].

## Exercícios:

- **Exercício:**
	- Classifique cada uma das variáveis apresentadas na Tabela 2.1 do livro-texto ($36$ empregados da seção de orçamentos da Companhia MB: Nº, Estado civil, Grau de instrução, Nº de filhos, Salário, Idade em anos e meses, Região de procedência).
	- **Resolução:**
		- **Nº (número de ordem do empregado):** funciona apenas como **identificador** de cada funcionário na tabela (não é uma característica de interesse para análise estatística; caso tratado como atributo, é apenas um rótulo nominal).
		- **Estado civil** *(solteiro, casado)*: **qualitativa nominal** — representa categorias sem relação de ordem.
		- **Grau de instrução** *(ensino fundamental, ensino médio, superior)*: **qualitativa ordinal** — representa categorias com ordenação natural crescente de escolaridade.
		- **Nº de filhos** *($0, 1, 2, 3, 5$)*: **quantitativa discreta** — valor numérico obtido por contagem.
		- **Salário ($\times$ sal. mín.)** *($4{,}00;\; 4{,}56;\; \ldots;\; 23{,}30$)*: **quantitativa contínua** — valor numérico obtido por mensuração em uma escala contínua.
		- **Idade** *(medida em anos e meses)*: **quantitativa contínua** — o tempo vivido é uma grandeza mensurável em um intervalo real (embora, quando registrada apenas em anos inteiros, possa ser resumida de forma discreta ou agrupada em classes).
		- **Região de procedência** *(capital, interior, outra)*: **qualitativa nominal** — representa categorias geográficas sem ordenação natural.

>[!cite] Fontes:
> **Slides da Professora Grayci Mary — Introdução e Conceitos Iniciais** (`Introducao_e_conceitos_iniciais.pptx.pdf`) e **Bussab & Morettin — Estatística Básica** (Tabela 2.1).

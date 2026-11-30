# Análise de Renda - PNAD 2015

Análise descritiva da renda das pessoas responsáveis por domicílio no Brasil, com dados da Pesquisa Nacional por Amostra de Domicílios (PNAD) 2015 do IBGE.

## Dados

- Fonte: IBGE, PNAD 2015 (base adaptada e disponibilizada pela Alura no curso Estatística com Python)
- 76.840 registros e 7 variáveis: UF, Sexo, Idade, Cor, Anos de Estudo, Renda e Altura (dado sintético)
- Cada registro representa a pessoa de referência (responsável) de um domicílio

## O que foi feito

- Conversão de variáveis codificadas em categóricas (Sexo, Cor e Anos de Estudo)
- Tabelas de frequência absoluta e relativa e tabelas cruzadas
- Medidas de tendência central (média, mediana e moda)
- Medidas separatrizes (quartis, percentis e regra de Sturges)
- Medidas de dispersão (desvio médio absoluto, variância e desvio padrão)
- Histogramas, histograma acumulado e boxplots

## Principais resultados

- A renda é fortemente assimétrica à direita, por isso a mediana foi usada como principal medida de comparação.
- 29% dos responsáveis por domicílio ganhavam até um salário mínimo (R$ 788) em 2015.
- A renda mediana sobe de R$ 600 entre pessoas sem instrução para R$ 3.500 entre quem tem 15 anos ou mais de estudo, quase 6 vezes mais.
- Os homens responsáveis têm renda maior que as mulheres em quase todos os recortes. No Sudeste, a mediana é de R$ 1.513 para homens e R$ 1.000 para mulheres.
- O Distrito Federal tem a maior renda média do país (R$ 4.241,95) e, no Centro-Oeste, também a maior dispersão de renda.
- Os 20% mais novos entre os responsáveis têm até 33 anos.

## Tecnologias

- Python
- pandas
- NumPy
- Matplotlib
- Seaborn
- Google Colab

## Como executar

Abra o notebook no Google Colab ou no Jupyter. Os dados são carregados diretamente por URL, sem necessidade de download.

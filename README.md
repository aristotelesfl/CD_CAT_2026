# Acidentes de trabalho no Ceará — CAT 2026

Pesquisa de Ciência de Dados sobre os registros de Comunicação de Acidente de Trabalho (CAT) cuja **UF do acidente está informada como Ceará**, com data do acidente entre 1º de janeiro e 30 de junho de 2026. O objetivo é descrever o perfil dos registros, as atividades econômicas, os tipos de acidente, as partes do corpo atingidas e sua distribuição no tempo.

A análise considera a UF do acidente, independentemente da localização do empregador. O município disponível na base é o do empregador; por isso, ele não permite identificar quais acidentes ocorreram em Fortaleza. A divergência observada entre os campos de UF do acidente e do empregador precisa ser investigada e considerada na interpretação dos resultados.

## Perguntas de pesquisa

| Nº | Pergunta | Atributos e análise proposta |
| --- | --- | --- |
| 1 | Qual é o perfil dos trabalhadores acidentados? | **Sexo e idade:** apresentar distribuição por sexo e faixas etárias; calcular idade na data do acidente e informar dados ausentes ou inválidos. |
| 2 | Quais atividades econômicas apresentam mais acidentes registrados? | **CNAE do empregador:** apresentar contagens e proporções por atividade, recuperando as descrições completas pelo código e informando os registros sem classificação. |
| 3 | Quais são os principais tipos de acidentes? | **Tipo do acidente:** comparar frequências e proporções das categorias registradas. |
| 4 | Quais partes do corpo são mais atingidas nos acidentes de trabalho? | **Parte do corpo atingida:** comparar as categorias registradas, incluindo categorias desconhecidas ou múltiplas quando presentes. |
| 5 | Existe diferença entre a data do acidente e a emissão da CAT? | **Datas do acidente e de emissão:** calcular o intervalo em dias, apresentar sua distribuição e mediana, e investigar datas inválidas ou intervalos negativos. |
| 6 | Como os registros variaram ao longo do primeiro semestre de 2026? | **Data do acidente:** apresentar contagens mensais de janeiro a junho e discutir possíveis efeitos de atrasos de registro e cobertura. |
| 7 | Quais setores econômicos e tipos de acidente concentram os registros com óbito? | Cruzar a indicação de óbito com a seção da CNAE do empregador e o tipo de acidente. Apresentar as contagens e as proporções entre as CATs. |

Os resultados da análise exploratória incluem tabelas e gráficos com as contagens e os denominadores utilizados.

## Dados

- [`datasets/CAT_2026/`](datasets/CAT_2026/): seis arquivos CSV mensais, de janeiro a junho de 2026. O período da pesquisa é definido pela **data do acidente**, não pelo nome do arquivo; registros podem aparecer em arquivos de outros meses ou ter emissão posterior a junho.
- [`datasets/cnae20.csv`](datasets/cnae20.csv), [`datasets/CBOs/`](datasets/CBOs/) e [`datasets/CIDs/`](datasets/CIDs/): tabelas de referência para recuperar descrições de classificações truncadas nas CATs.
- [`datasets/agente_causador_acidente_trabalho.csv`](datasets/agente_causador_acidente_trabalho.csv): referência para descrições de agente causador; a correspondência textual deve ser verificada quando houver ambiguidade.
- [`context/`](context/): enunciados das atividades da disciplina.

Os CSVs de CAT usam ponto e vírgula e são compatíveis com leitura `latin-1`; o arquivo de agente causador é UTF-8 e usa vírgula. As demais tabelas de referência inspecionadas são compatíveis com `latin-1` e usam ponto e vírgula. Confirmar a codificação de origem e preservar códigos como texto, inclusive zeros à esquerda.

## Abordagem

1. Ler os seis arquivos, preservar sua origem e aplicar o recorte de UF do acidente Ceará e data do acidente no primeiro semestre.
2. Examinar cabeçalhos repetidos, consistência das datas, valores ausentes e não classificados e possíveis repetições entre arquivos. Comparar resultados antes e depois de qualquer tratamento de linhas idênticas e documentar as decisões.
3. Associar códigos aos dicionários para recuperar rótulos completos, preservando as descrições originais e verificando cobertura, ambiguidades e quantidade de linhas antes e depois das junções.
4. Responder às perguntas com tabelas, gráficos e interpretações fundamentadas, identificando limitações e questões em aberto.
5. Preparar as entradas para estimar se a CAT indica óbito. A atividade 02 usa tipo de acidente, agente causador, parte do corpo atingida, natureza da lesão e sexo. Faz uma única divisão aleatória 80/20 da base deduplicada do semestre, estratificada por indicação de óbito. O treino tem 5.760 CATs (22 óbitos) e o teste tem 1.441 (5 óbitos).
6. Comparar modelos e representações em cinco partições de validação cruzada estratificada dentro do conjunto de treino. Reservar o conjunto de teste para a avaliação final.

## Notebooks e organização

- **01 — Análise exploratória.** Examina a cobertura dos arquivos, o efeito das repetições e o perfil das CATs, incluindo os registros com óbito. [Notebook 01](01_analise_exploratoria.ipynb) · [Relatório exploratório](relatorio_analise_exploratoria.md)
- **02 — Pré-processamento e redução de dimensionalidade.** Compara formas de reduzir os 228 indicadores one-hot e gera os CSVs categóricos de treino e teste. [Notebook 02](02_pre_processamento.ipynb) · [Relatório de pré-processamento](relatorio_pre_processamento_reducao.md) · [CSV de treino](datasets/processados/treino.csv) · [CSV de teste](datasets/processados/teste.csv)
- **03 — Modelos supervisionados.** Compara KNN, árvore de decisão, Random Forest e MLP e avalia o modelo selecionado no conjunto de teste. [Notebook 03](03_modelos_supervisionados.ipynb) · [Relatório dos modelos](relatorio_modelos_supervisionados.md)

Execute os notebooks na raiz do projeto, na ordem 01, 02 e 03. As dependências estão em [`requirements.txt`](requirements.txt). Os guias em [atividades/](atividades/) registram o planejamento anterior para classificação da parte do corpo atingida.

## Limites de interpretação

Uma linha é um registro disponível na base e não necessariamente uma pessoa ou acidente único. Sem identificador único, linhas iguais não comprovam o mesmo acidente, nem linhas diferentes comprovam acidentes distintos. Contagens de CATs não representam taxas de risco ou incidência sem denominadores adequados, e podem ser afetadas por cobertura, subnotificação, atrasos e atualizações. A confiabilidade do recorte geográfico também depende de esclarecer a discrepância observada entre os campos de UF. Associações observadas não demonstram causalidade.

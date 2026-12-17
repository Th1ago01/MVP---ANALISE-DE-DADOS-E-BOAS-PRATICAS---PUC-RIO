# ADCC: Análise Histórica de Finalizações no Submission Grappling

MVP da Sprint de Análise de Dados e Boas Práticas, da Pós-Graduação em Ciência de Dados da PUC-Rio.

**Autor:** Thiago Fragoso Gomes da Silva
**Versão:** V1.0 (10/12/2026)
**Notebook no Google Colab:** https://colab.research.google.com/drive/1XoU-rJiByK4Fc7inW_9Bso6ET29DP7N-?usp=sharing

---

## Sumário

1. [Contexto e objetivo](#1-contexto-e-objetivo)
2. [Perguntas de pesquisa](#2-perguntas-de-pesquisa)
3. [Dados](#3-dados)
4. [Estrutura do repositório](#4-estrutura-do-repositório)
5. [Como executar](#5-como-executar)
6. [Metodologia](#6-metodologia)
7. [Principais resultados](#7-principais-resultados)
8. [Limitações](#8-limitações)
9. [Próximos passos](#9-próximos-passos)
10. [Referências](#10-referências)

---

## 1. Contexto e objetivo

O ADCC (Abu Dhabi Combat Club Submission Wrestling World Championship) é a principal competição de submission grappling do mundo e acontece a cada dois anos. Este projeto faz uma análise exploratória e descritiva do histórico de lutas da competição para identificar padrões nas finalizações: quais técnicas mais decidem lutas, quais atletas mais venceram com cada técnica e se a categoria de peso está associada às finalizações que ocorrem.

- **Unidade de observação:** uma luta (cada linha do dataset).
- **Natureza da análise:** descritiva. O projeto não constrói modelo preditivo.

## 2. Perguntas de pesquisa

| Código | Pergunta |
|---|---|
| H1 | Quais são as finalizações que mais aconteceram no histórico agregado de 1998 a 2022? |
| H2 | Quem mais venceu com cada finalização? |
| H3 | As categorias de peso parecem ter alguma relação com as finalizações que mais ocorrem? |

## 3. Dados

| Item | Descrição |
|---|---|
| Fonte | [ADCC Historical Dataset (Kaggle)](https://www.kaggle.com/datasets/bjagrelli/adcc-historical-dataset) |
| Origem primária | Coleta automatizada (web scraping) do site [BJJHeroes](https://www.bjjheroes.com) |
| Licença | CC0: Public Domain |
| Período | 14 edições, de 1998 a 2022 (as edições de 2024 e 2026 não estão incluídas) |
| Dimensões | 1.028 lutas e 14 colunas |
| Formato | CSV com separador `;`; valores ausentes registrados como `N/A` |

### Variáveis

| Variável | Descrição | Tipo |
|---|---|---|
| `match_id` | Identificador da luta | Identificador |
| `winner_id` / `loser_id` | Identificador do atleta vencedor / perdedor (`-1` indica atleta sem ID) | Identificador |
| `winner_name` / `loser_name` | Nome do atleta vencedor / perdedor | Texto |
| `win_type` | Tipo de vitória: `SUBMISSION`, `POINTS`, `DECISION`, `INJURY`, `DESQUALIFICATION` | Categórica |
| `submission` | Técnica de finalização (vazia quando a luta não termina em finalização) | Categórica |
| `winner_points` / `loser_points` | Pontos do vencedor / perdedor (`-1` indica não registrado) | Numérica |
| `adv_pen` | Indicador de penalidade (`PEN`) | Categórica |
| `weight_class` | Categoria de peso: `60KG`, `+60KG`, `66KG`, `77KG`, `88KG`, `99KG`, `+99KG`, `ABS` | Categórica |
| `sex` | Gênero dos atletas: `M` ou `F` | Categórica |
| `stage` | Fase do torneio | Categórica |
| `year` | Ano da edição | Numérica |

O dicionário completo, com observações sobre ausências e inconsistências, está na seção 2.2 do notebook.

## 4. Estrutura do repositório

```
.
├── README.md                    Documentação do projeto
├── adcc_historical_data.csv     Dataset original, sem alterações
└── MVP_ANÁLISE_DE_DADOS_E_BOAS_PRÁTICAS.ipynb Notebook com a análise completa
```

## 5. Como executar

### Google Colab (recomendado)

1. Abra o [notebook no Colab](https://colab.research.google.com/drive/1XoU-rJiByK4Fc7inW_9Bso6ET29DP7N-).
2. Execute `Ambiente de execução > Executar tudo`.

Os dados são carregados diretamente deste repositório, pela URL:

```
https://raw.githubusercontent.com/Th1ago01/MVP---ANALISE-DE-DADOS-E-BOAS-PRATICAS---PUC-RIO/refs/heads/main/adcc_historical_data.csv
```

Não é preciso fazer upload nem ter conta no Kaggle.

### Execução local

Requisitos: Python 3 e acesso à internet para carregar o CSV.

```bash
git clone https://github.com/Th1ago01/MVP---ANALISE-DE-DADOS-E-BOAS-PRATICAS---PUC-RIO.git
cd MVP---ANALISE-DE-DADOS-E-BOAS-PRATICAS---PUC-RIO
pip install pandas numpy matplotlib seaborn jupyter
jupyter notebook FINAL.ipynb
```

O notebook não gera arquivos de saída. Todas as visões dos dados são recriadas a partir do CSV original a cada execução.

## 6. Metodologia

### 6.1 Análise exploratória

- Verificação de tipos, dimensões, ausências, duplicidades e inconsistências.
- Normalização de nomes de atletas (acentos, caixa e espaços) para detectar grafias diferentes da mesma pessoa. Uma inconsistência foi encontrada e corrigida.
- Tabelas de frequência absoluta, relativa e acumulada para finalização, atleta e categoria de peso.
- Três visualizações principais: frequência de finalizações (barras), líder de cada finalização (barras horizontais) e distribuição percentual das finalizações por categoria de peso (heatmap).

### 6.2 Decisões de pré-processamento

| Decisão | Problema identificado | Alternativas comparadas | Escolha |
|---|---|---|---|
| D1. Chave do atleta | O ID `-1` reúne 48 vitórias de 28 atletas diferentes; 10 IDs estão associados a vários nomes | (A) ID como chave; (B) nome como chave; (C) substituir `-1` por ausente | B: nome como chave, IDs mantidos |
| D2. Recorte da base | 628 das 1.028 lutas não terminam em finalização | (A) manter todas as lutas; (B) apenas finalizações com técnica registrada | B: 400 lutas, com denominador explícito |
| D3. Variações de heel hook | Três rótulos separados para a mesma família de técnica | (A) rótulos originais; (B) agrupamento em nova coluna | B: coluna `finalizacao_grupo`, com a original preservada |

Cada decisão foi implementada com comparação entre alternativas e verificação antes e depois.

### 6.3 Visões dos dados

```
df              1.028 x 14   Dados de origem, sem alterações
df_padronizado  1.028 x 14   Grafia de nome corrigida
df_sub            400 x 15   Recorte da D2 com a coluna criada na D3
```

### 6.4 Prevenção de vazamento

Não se aplica. A análise é descritiva e nenhum parâmetro é aprendido dos dados, então não há divisão entre treino e teste. Se o projeto evoluir para um modelo preditivo, a divisão deverá respeitar a ordem temporal das edições e o agrupamento por atleta.

## 7. Principais resultados

Base: 400 lutas decididas por finalização com técnica registrada, com as variações de heel hook agrupadas.

### H1: finalizações mais frequentes

| Posição | Finalização | Ocorrências | Percentual |
|---|---|---|---|
| 1 | RNC (mata-leão) | 99 | 24,8% |
| 2 | Armbar | 68 | 17,0% |
| 3 | Heel hook (agrupado) | 52 | 13,0% |
| 4 | Guillotine | 34 | 8,5% |
| 5 | Triangle | 24 | 6,0% |

As cinco técnicas somam 69,2% das finalizações. Sem o agrupamento da D3, o heel hook cai para o 4º lugar (32 ocorrências).

### H2: líderes por finalização

- Dean Lister (heel hook) e Marcelo Garcia (RNC) têm o maior total com uma única técnica: 9 vitórias cada.
- Marcelo Garcia também lidera na Guillotine (7) e no North south choke (2).
- No Armbar há empate entre Alexandre Ribeiro e Fabricio Werdum (5 cada).

### H3: categoria de peso e finalizações

- A taxa de lutas decididas por finalização é parecida entre as categorias (de 35,8% a 42,9%).
- O que muda é a técnica. O heel hook cresce de 4,4% no 66KG para 26,3% no absoluto (ABS), onde passa à frente do RNC (21,1%).
- O RNC lidera no 66KG, 77KG, 88KG e 99KG, e o Armbar lidera no +99KG (30,6%).

## 8. Limitações

- **Período:** as edições de 2024 e 2026 não estão no dataset.
- **Análise descritiva:** as associações encontradas não indicam causa e não foram validadas por teste estatístico.
- **Amostras pequenas:** as categorias femininas têm apenas 8 finalizações cada, e várias técnicas são lideradas com 2 vitórias.
- **Rótulos genéricos:** registros como "Choke", "Submission" e "Verbal tap" não indicam a técnica aplicada.
- **Identificação de atletas:** o uso do nome como chave pode separar grafias não detectadas e somar homônimos.
- **Exposição:** os atletas têm números de lutas diferentes, então liderar uma técnica não significa ser o melhor nela.
- **Variáveis ausentes:** o dataset não traz duração da luta, posição em que a finalização ocorreu nem atributos dos atletas.

## 9. Próximos passos

1. Analisar a participação de cada finalização por edição para separar o efeito do tempo do efeito do peso.
2. Aplicar um teste de associação entre categoria de peso e finalização agrupada.
3. Incorporar as edições de 2024 e 2026.
4. Incluir variáveis como a duração da luta.

## 10. Referências

- Jagrelli, B. *ADCC Historical Dataset*. Kaggle. https://www.kaggle.com/datasets/bjagrelli/adcc-historical-dataset
- BJJHeroes. https://www.bjjheroes.com
- Bibliotecas: [pandas](https://pandas.pydata.org), [NumPy](https://numpy.org), [Matplotlib](https://matplotlib.org), [seaborn](https://seaborn.pydata.org)

# Análise de Padrões Temporais no Bitcoin: Análise sazonal e Volatilidade Mensal

> A motivação do mercado para as quedas de agosto

## TL;DR — resumo em 3 linhas

**Pergunta:** agosto é realmente um mês fraco para o Bitcoin, e por quê?
**Resposta curta:** sim, agosto fecha em queda na maioria dos anos, mas a queda típica é pequena e a explicação não é só "pressão vendedora". O padrão mais consistente é baixa liquidez no verão do hemisfério norte, que deixa o livro de ofertas frágil.
**Número principal:** no CoinMarketCap, agosto fechou em queda em **9 de 11 anos (2014–2024)**; no Investing.com, em **8 de 11**. A mediana de agosto é de cerca de **-8,7%** nas duas fontes — bem mais negativa que a média, porque o agosto de 2017 (+64,2%) puxa a média para cima.

> Este README foi revisado em dez/2026 para alinhar período, fonte e números. Os números abaixo foram recalculados a partir dos arquivos em `raw/`. Onde as fontes divergem, as duas são mostradas — não foi escolhido só o número mais favorável à tese.

## 📌 Visão geral

Este repositório apresenta uma análise do Bitcoin para testar uma afirmação comum no mercado: a de que agosto tende a ser um mês de queda e que não é algo a temer.

Foram usados dados históricos de preço e volume, dados on-chain e notícias históricas, para triangular os fatos e não depender de uma única fonte.

**Período canônico desta análise: janeiro de 2014 a dezembro de 2024 — 11 anos completos, 132 observações mensais.**

2010 a 2013 foram excluídos da tabela principal porque o Bitcoin tinha preço muito baixo, liquidez muito menor e variações extremas (por exemplo, agosto de 2011: -38,58% no Investing.com), o que distorce médias. 2025 e 2026 foram excluídos por estarem fora do período original da análise; 2026, em especial, está incompleto.

## 📊 Resultado principal — retorno mensal por mês (2014–2024)

Fonte principal: Investing.com, arquivo `raw/dados historicos bitcoin.csv` (retorno mensal `Var%`).

| Mês | n | Média | Mediana | Quedas | Altas |
|---|---:|---:|---:|---:|---:|
| Janeiro | 11 | 0,57% | 0,22% | 5 | 6 |
| Fevereiro | 11 | 10,35% | 12,18% | 2 | 9 |
| Março | 11 | -1,41% | -3,90% | 6 | 5 |
| Abril | 11 | 8,74% | 2,73% | 4 | 7 |
| Maio | 11 | 11,97% | 9,57% | 5 | 6 |
| Junho | 11 | 1,84% | 1,15% | 5 | 6 |
| Julho | 11 | 7,44% | 7,42% | 4 | 7 |
| **Agosto** | **11** | **-1,14%** | **-8,74%** | **8** | **3** |
| Setembro | 11 | -4,01% | -5,67% | 7 | 4 |
| Outubro | 11 | 18,29% | 14,89% | 2 | 9 |
| Novembro | 11 | 9,46% | 8,84% | 4 | 7 |
| Dezembro | 11 | 8,05% | -2,95% | 6 | 5 |

Como ler: agosto é o mês com mais recorrência de fechamento negativo no Investing.com, mas setembro tem a pior média (-4,01%). A média de agosto (-1,14%) esconde o padrão: a mediana é -8,74%, porque um único agosto muito positivo, 2017 (+64,23%), puxa a média para cima.

### Confirmação na segunda fonte

No CoinMarketCap, arquivo `raw/Bitcoin_01_01_2009-01_01_2025_historical_data_coinmarketcap.csv`, para o mesmo período 2014–2024:

- Agosto: **9 quedas e 2 altas em 11 anos**, média de -1,91%, mediana de -8,75%.
- Setembro: 7 quedas e 4 altas, média de -3,36%, mediana de -3,09%.
- Março: 6 quedas e 5 altas, média de -0,98%.

Ou seja: a contagem de "9 quedas em 11 agostos" do README original vem do CoinMarketCap, não do Investing.com. O padrão — agosto fraco na maioria dos anos, com mediana bem negativa — se mantém nas duas fontes. A média exata muda conforme a fonte, e por isso ela não deve ser citada sozinha.

> Correção em relação à versão anterior: as médias de março (10,15%) e dezembro (7,91%) citadas antes misturavam outro período (2010–2025) com o período 2014–2024. Na tabela canônica acima, março tem média de -1,41% e dezembro de 8,05%.

## 💡 Principais descobertas

1. **Agosto fecha em queda na maioria dos anos, mas a queda típica não é grande.** Mediana de cerca de -8,7% nas duas fontes, média próxima de zero por causa do outlier de 2017. Em anos sem bear market, agosto costuma ser uma correção, não o início de uma queda longa.
2. **Setembro é o pior mês em retorno médio** (-4,01% no Investing.com, -3,36% no CoinMarketCap), não agosto.
3. **O volume de agosto é baixo, mas a afirmação depende da fonte.** No CoinMarketCap (2014–2024), o volume médio de agosto é o 3º menor do ano, atrás apenas de julho e junho. A coluna `Vol.` do Investing.com não é comparável entre anos para esse ranking, por isso ela não foi usada para essa conclusão nesta versão.
4. **Há rotação interna entre carteiras em agosto, não um despejo generalizado.** Ver seção on-chain abaixo. Em 2024, por exemplo, as megabaleias recuaram -25.574 BTC e os tubarões avançaram +75.440 BTC no período analisado — o saldo institucional ficou positivo.
5. **O fator principal não é só pressão vendedora.** A leitura mais consistente com os dados é: baixa liquidez no verão do hemisfério norte deixa o livro de ofertas frágil, e notícias e eventos pontuais provocam quedas maiores do que provocariam num mês líquido.

## As constantes quedas em agosto e o evento "Sell in may and go away"

"Sell in may and go away" é a ideia de que investidores vendem entre maio e setembro e migram para renda fixa, deixando o mercado com menos liquidez. Isso torna os ativos mais voláteis e mais sensíveis a notícias.

A análise testa essa hipótese, não a assume como verdade. O que os dados sustentam é a parte da liquidez: agosto tem volume baixo e mediana negativa. O que os dados **não** comprovam é que o evento seja o causador isolado, nem que seja o fator principal em todos os anos. Eventos pontuais pesaram mais em vários agostos — por exemplo, o ataque à Bitfinex em 2016, o colapso da LUNA em 2022 e a alta de juros nos EUA em 2023–2024. Ver a linha do tempo em `docs/analise_de_padroes_temporais.md`.

## ⚙️ Metodologia

**Fontes:**

- [Yahoo Finance — BTC-USD](https://finance.yahoo.com/quote/BTC-USD/history/)
- [Investing.com — dados históricos do Bitcoin](https://www.investing.com/crypto/bitcoin/historical-data)
- [CoinMarketCap — dados históricos do Bitcoin](https://coinmarketcap.com/currencies/bitcoin/historical-data/)
- [CoinGecko — dados históricos do Bitcoin](https://www.coingecko.com/en/coins/bitcoin/historical_data)
- [BitInfoCharts — distribuição de Bitcoin por faixa de carteira](https://bitinfocharts.com/bitcoin-distribution-history.html), via Internet Archive para dados anteriores a 2022

**Tratamento:**

- Truncamento temporal para o período canônico 2014–2024, com 11 observações por mês.
- Limpeza de valores em formato brasileiro (ponto como separador de milhar, vírgula como decimal, `%` em `Var%`) e conversão para numérico.
- Exclusão de 2026 por ano incompleto.
- Cruzamento entre fontes para mitigar inconsistências. Quando as fontes divergem, as duas são reportadas.

**Dados on-chain — como foi calculado o Delta:**

O Delta é a variação líquida do saldo de cada faixa de carteira entre o início e o fim do período de agosto. Os valores foram extraídos **manualmente** do BitInfoCharts, com apoio do Internet Archive para anos anteriores a 2022, e estão disponíveis apenas para agosto de 2023, 2024 e 2025 — não para os 11 anos. Eles não foram gerados por código neste repositório.

Exemplo — agosto de 2024 (04/08/2024 a 05/09/2024):

- Carteiras de 1.000 a 10.000 BTC (megabaleias): de 4.785.754 para 4.760.180 BTC, -25.574 BTC.
- Carteiras de 100 a 1.000 BTC (tubarões): de 3.936.981 para 4.012.421 BTC, +75.440 BTC.

No mesmo período, o varejo ("sardinhas") avançou apenas +3.496 BTC — um acréscimo marginal, incapaz, sozinho, de ditar o movimento do preço.

**O que não foi testado:** não há teste de significância estatística nesta versão (por exemplo, p-valor para a diferença de agosto em relação aos outros meses), e correlação não é causalidade. Com apenas 11 observações por mês, qualquer conclusão é um padrão descritivo, não uma previsão.

## 🚀 Como rodar

Requisitos: Python 3.12.7.

```bash
git clone https://github.com/VictorMellivor/Analise-de-padroes-temporais-Bitcoin.git
cd Analise-de-padroes-temporais-Bitcoin

python -m venv .venv
# Windows: .venv\Scripts\activate
# macOS / Linux:
source .venv/bin/activate

pip install -r requirements.txt
jupyter notebook
```

Ordem sugerida:

1. `notebooks/limpeza_e_preparo.ipynb` — limpeza do dataset do Investing.com.
2. `notebooks/limpeza_e_preparo_dataset_2.ipynb` — limpeza dos datasets Yahoo, CoinMarketCap e CoinGecko.
3. `notebooks/analise_completa.ipynb` — narrativa e conclusões da análise.
4. `docs/analise_de_padroes_temporais.md` — versão em texto da análise completa.

> Atenção: `requirements.txt` inclui `scipy` porque `limpeza_e_preparo.ipynb` importa `gmean`, e `odfpy` porque um dos arquivos é `.ods`. Veja "Limitações conhecidas" abaixo antes de rodar os notebooks do início ao fim.

## 📂 Estrutura do repositório

```text
.
├── README.md
├── requirements.txt
├── raw/                  # datasets crus, como baixados das fontes
├── processed/            # datasets tratados exportados pelos notebooks
├── notebooks/
│   ├── limpeza_e_preparo.ipynb
│   ├── limpeza_e_preparo_dataset_2.ipynb
│   ├── analise_completa.ipynb
│   └── teses_e_rascunho.ipynb
└── docs/
    ├── analise_de_padroes_temporais.md
    ├── images/
    └── dashboard/        # .pbix, PDF e vídeo do dashboard em Power BI
```

## Dashboard

O dashboard foi criado em Power BI. O arquivo `.pbix` e o PDF estão em `docs/dashboard/`.

## Tecnologias usadas

- Python + Pandas: exploração, limpeza, transformação e análise dos dados.
- Jupyter Notebook: desenvolvimento iterativo e validação das hipóteses.
- SciPy: média geométrica (ver limitação abaixo).
- Plotly Express: visualizações exploratórias durante a investigação.
- Power BI: construção do dashboard para apresentação dos resultados.

## ⚠️ Limitações conhecidas / próximos passos

Itens identificados na revisão de dez/2026, ainda não corrigidos no código:

1. `notebooks/analise_completa.ipynb` hoje é só narrativa, com 1 célula de markdown e 1 célula de código vazia. Os gráficos e tabelas dele não são gerados por código nesse arquivo.
2. `notebooks/limpeza_e_preparo.ipynb` não roda do início ao fim sem ajustes: a célula 40 tem texto em célula de código, e as células 41–43 usam variáveis que não existem nesse notebook.
3. `notebooks/limpeza_e_preparo_dataset_2.ipynb` lê de `../dataset/`, mas os arquivos estão em `raw/`, e uma célula salva em caminho absoluto local.
4. A limpeza de `Mínima` e `Vol.` no Investing.com está incompleta, e a média geométrica (`gmean`) não é válida com retornos negativos.
5. O vídeo do dashboard tem cerca de 32 MB dentro do repositório. O ideal é movê-lo para uma release ou link externo.

## Aviso

Esta análise é um projeto de estudo e portfólio. Não é recomendação de investimento.

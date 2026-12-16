# MVP: Análise de Dados e Boas Práticas

**Vantagem do mandante e estatísticas de jogo no Campeonato Brasileiro Série A (2003–2025)**

Análise exploratória e pré-processamento de dados das partidas da Série A, para investigar duas hipóteses:

- **H1:** a taxa de vitórias do mandante diminuiu ao longo das temporadas e foi menor em 2020, temporada disputada sem público?
- **H2:** nas partidas com estatísticas registradas, o time que finaliza mais e tem mais posse de bola vence com mais frequência?

## Conteúdo do repositório

| Arquivo | Descrição |
|---|---|
| `MVP_Brasileirao.ipynb` | Notebook com código, resultados, interpretações, decisões e conclusões |
| `data/campeonato-brasileiro-full.csv` | Partidas (uma linha por jogo) |
| `data/campeonato-brasileiro-estatisticas-full.csv` | Estatísticas de jogo (uma linha por clube e partida) |
| `data/Legenda.txt` | Descrição das colunas fornecida pelo autor do dataset |

## Como executar

1. Abra o notebook no Google Colab: https://colab.research.google.com/github/guilipke-beep/MVP-Brasileirao/blob/main/MVP_Brasileirao.ipynb
2. Execute **Ambiente de execução → Executar tudo**.

Os dados são lidos diretamente deste repositório pela URL *raw* do GitHub, sem necessidade de upload ou credenciais. Se a pasta `data/` existir localmente, ela é usada no lugar da URL.

**Dependências:** Python 3 com pandas, numpy, matplotlib, seaborn e scikit-learn (já disponíveis no Colab). As versões usadas são exibidas no início do notebook.

## Fonte dos dados

*Campeonato Brasileiro de Futebol*, por Adão Duque, no Kaggle (versão 18):
https://www.kaggle.com/datasets/adaoduque/campeonato-brasileiro-de-futebol

Licença GPL 2, que permite redistribuição com atribuição ao autor.

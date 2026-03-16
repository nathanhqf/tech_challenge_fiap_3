# Tech Challenge - Fase 3 - Machine Learning Engineering

## Previsao de Atrasos de Voos nos EUA

Projeto da Pos Tech FIAP - Fase 3, utilizando o dataset **Flight Delays and Cancellations** para desenvolver analises e modelos preditivos/exploratorios com tecnicas de ML supervisionado e nao supervisionado.

---

## Estrutura do Projeto

```
ML_Challenge/
├── data/                  # Dados brutos (flights.csv, airlines.csv, airports.csv)
├── notebooks/             # Jupyter Notebooks com analises
│   └── tech_challenge.ipynb   # Notebook principal
├── src/                   # Scripts auxiliares (se necessario)
├── models/                # Modelos treinados salvos (.pkl)
├── outputs/               # Graficos e resultados exportados
├── requirements.txt       # Dependencias Python
└── README.md              # Este arquivo
```

---

## Pre-requisitos

- **Python 3.10+** instalado
- **pip** (gerenciador de pacotes Python)
- Conta no Kaggle (para download do dataset)

---

## Passo a Passo para Execucao

### 1. Clonar o repositorio

```bash
git clone <URL_DO_REPOSITORIO>
cd ML_Challenge
```

### 2. Criar ambiente virtual (recomendado)

```bash
# Criar ambiente virtual
python -m venv venv

# Ativar (Windows)
venv\Scripts\activate

# Ativar (Linux/Mac)
source venv/bin/activate
```

### 3. Instalar dependencias

```bash
pip install -r requirements.txt
```

### 4. Baixar o dataset

**Opcao A - Via Kaggle CLI:**

```bash
# Configurar credenciais do Kaggle (colocar kaggle.json em ~/.kaggle/)
# Baixar em: https://www.kaggle.com/settings -> API -> Create New Token

kaggle datasets download -d usdot/flight-delays -p data/ --unzip
```

**Opcao B - Download manual:**

1. Acesse: https://www.kaggle.com/datasets/usdot/flight-delays
2. Clique em "Download" (precisa de conta Kaggle)
3. Extraia os arquivos na pasta `data/`
4. Verifique que os seguintes arquivos estao na pasta `data/`:
   - `flights.csv` (~580MB, arquivo principal)
   - `airlines.csv` (nomes das companhias aereas)
   - `airports.csv` (informacoes dos aeroportos)

### 5. Executar o Notebook

```bash
jupyter notebook notebooks/tech_challenge.ipynb
```

Ou, se preferir o JupyterLab:

```bash
pip install jupyterlab
jupyter lab notebooks/tech_challenge.ipynb
```

**Alternativa - Google Colab:**

1. Faca upload do notebook `notebooks/tech_challenge.ipynb` para o Google Colab
2. Faca upload dos CSVs para o Colab ou monte o Google Drive
3. Ajuste os caminhos dos arquivos no notebook conforme necessario

---

## Descricao do Pipeline

O notebook executa as seguintes etapas:

### Etapa 1 - Carregamento e Exploracao dos Dados (EDA)
- Carregamento dos CSVs
- Estatisticas descritivas (shape, dtypes, describe, info)
- Analise de valores ausentes com heatmap
- Distribuicao de atrasos (histogramas, boxplots)
- Atrasos por companhia aerea, aeroporto, dia da semana, mes
- Matriz de correlacao

### Etapa 2 - Pre-processamento
- Tratamento de valores ausentes (remocao de cancelados, imputacao)
- Criacao de variavel-alvo binaria (`IS_DELAYED`: atraso > 15 min)
- Feature engineering (periodo do dia, estacao do ano)
- Encoding de variaveis categoricas
- Split treino/teste (80/20)
- Normalizacao de features numericas

### Etapa 3 - Modelagem Supervisionada (Classificacao)
- **Modelo 1:** Random Forest Classifier
- **Modelo 2:** Gradient Boosting (ou Logistic Regression)
- Metricas: Accuracy, Precision, Recall, F1-Score, AUC-ROC
- Comparacao entre modelos
- Matriz de confusao
- Feature importance

### Etapa 4 - Modelagem Nao Supervisionada
- Clusterizacao de aeroportos com K-Means
- Metodo do cotovelo para escolha de K
- Visualizacao com PCA (reducao para 2D)
- Interpretacao dos clusters

### Etapa 5 - Conclusoes
- Resumo dos resultados
- Limitacoes dos modelos
- Propostas de melhorias e proximos passos

---

## Dicionario de Dados (flights.csv)

| Coluna | Descricao | Tipo |
|--------|-----------|------|
| YEAR | Ano do voo | Inteiro |
| MONTH | Mes do voo (1-12) | Inteiro |
| DAY | Dia do mes (1-31) | Inteiro |
| DAY_OF_WEEK | Dia da semana (1=Seg, 7=Dom) | Inteiro |
| AIRLINE | Codigo da companhia aerea | Categorica |
| FLIGHT_NUMBER | Numero do voo | Inteiro |
| TAIL_NUMBER | Registro da aeronave | Texto |
| ORIGIN_AIRPORT | Aeroporto de origem (IATA) | Categorica |
| DESTINATION_AIRPORT | Aeroporto de destino (IATA) | Categorica |
| SCHEDULED_DEPARTURE | Horario programado de partida (HHMM) | Inteiro |
| DEPARTURE_TIME | Horario real de partida (HHMM) | Inteiro |
| DEPARTURE_DELAY | Atraso na partida (minutos) | Numerico |
| TAXI_OUT | Tempo taxiando ate decolagem (min) | Numerico |
| WHEELS_OFF | Horario de decolagem (HHMM) | Inteiro |
| SCHEDULED_TIME | Tempo programado de voo (min) | Numerico |
| ELAPSED_TIME | Tempo real de voo (min) | Numerico |
| AIR_TIME | Tempo no ar (min) | Numerico |
| DISTANCE | Distancia origem-destino (milhas) | Numerico |
| WHEELS_ON | Horario de pouso (HHMM) | Inteiro |
| TAXI_IN | Tempo taxiando ate o portao (min) | Numerico |
| SCHEDULED_ARRIVAL | Horario programado de chegada (HHMM) | Inteiro |
| ARRIVAL_TIME | Horario real de chegada (HHMM) | Inteiro |
| ARRIVAL_DELAY | Atraso na chegada (minutos) | Numerico |
| DIVERTED | Voo desviado (1=sim, 0=nao) | Binaria |
| CANCELLED | Voo cancelado (1=sim, 0=nao) | Binaria |
| CANCELLATION_REASON | Motivo cancelamento (A/B/C/D) | Categorica |
| AIR_SYSTEM_DELAY | Atraso por trafego aereo | Numerico |
| SECURITY_DELAY | Atraso por seguranca | Numerico |
| AIRLINE_DELAY | Atraso pela companhia | Numerico |
| LATE_AIRCRAFT_DELAY | Atraso por aeronave atrasada | Numerico |
| WEATHER_DELAY | Atraso meteorologico | Numerico |

---

## Entregaveis

- [x] Repositorio GitHub com codigo completo
- [ ] Video de apresentacao (5-10 minutos)

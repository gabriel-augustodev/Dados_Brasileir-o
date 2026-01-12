# 📊 Análise do Campeonato Brasileiro Série A (2003–2024)

## 📌 Visão Geral
Este projeto realiza uma **análise completa de dados do Campeonato Brasileiro Série A** no período de **2003 a 2024**, utilizando técnicas de **Análise Exploratória de Dados (EDA)**, **análise estatística**, **modelagem preditiva** e **Business Intelligence (Power BI)**.

O objetivo é extrair **insights relevantes sobre desempenho dos clubes**, padrões de **rebaixamento**, **regularidade ao longo do tempo** e apresentar os resultados de forma clara e visual.

---

## 🗂️ Fonte dos Dados
- **Brazilian Football Dataset [2003–2024]**
- Dados oficiais da **Confederação Brasileira de Futebol (CBF)**
- Uso exclusivamente educacional

### Arquivos utilizados:
- `brasileirao.csv` → Dados por temporada e clube
- `teams.csv` → Dimensão dos clubes

---

## 🧱 Estrutura do Dataset

### `brasileirao.csv`
| Coluna | Descrição |
|------|---------|
| season | Ano da temporada |
| place | Colocação final do clube |
| team | Nome do clube |
| points | Pontos totais |
| played | Jogos disputados |
| won | Vitórias |
| draw | Empates |
| loss | Derrotas |
| goals | Gols marcados |
| goals_taken | Gols sofridos |
| goals_diff | Saldo de gols |

### `teams.csv`
Arquivo auxiliar utilizado para **modelagem dimensional**, filtros e segmentações no dashboard.

---

## 🛠️ Tecnologias Utilizadas
- **Python** (Pandas, Matplotlib, Seaborn, Scikit-learn)
- **Power BI** (DAX, Modelagem Estrela, Dashboard)
- **Jupyter Notebook / Google Colab**
- **Git & GitHub**

---

## 🔍 Etapas do Projeto

### ✅ Etapa 1 — Análise Exploratória de Dados (EDA)
- Evolução de pontos ao longo das temporadas
- Distribuição de gols marcados e sofridos
- Análise de desempenho médio dos clubes
- Comparação entre campeões e rebaixados

---

### ✅ Etapa 2 — Análise Histórica e Ranking
- Ranking histórico de clubes por pontos
- Clubes com mais títulos desde 2003
- Clubes mais consistentes (média de posição)

---

### ✅ Etapa 3 — Análise de Rebaixamento (Revisada)
- Identificação dos clubes rebaixados por temporada
- Análise dos **padrões reais** de queda
- Relação entre:
  - Pontos
  - Vitórias
  - Saldo de gols
- Definição de um **limiar médio de segurança (~42–45 pontos)**

> Nesta etapa, não foi feita previsão por ano isoladamente, mas sim a identificação de **padrões estatísticos recorrentes** associados ao rebaixamento.

---

### ✅ Etapa 4 — Modelagem Preditiva
- Criação de variável alvo: `rebaixado`
- Features utilizadas:
  - Pontos
  - Vitórias
  - Empates
  - Derrotas
  - Saldo de gols
- Modelos testados:
  - Regressão Logística
  - Random Forest
- Avaliação com métricas de classificação

⚠️ Observação: O modelo tem caráter **educacional**, respeitando o contexto histórico dos dados.

---

### ✅ Etapa 5 — Dashboard Interativo (Power BI)

#### 📊 Páginas do Dashboard:
1. **Visão Geral do Campeonato**
2. **Ranking Histórico de Clubes**
3. **Análise de Rebaixamentos**
4. **Regularidade e Dinastias**
5. **Comparação Direta entre Clubes**

#### Recursos:
- KPIs dinâmicos
- Filtros por temporada e clube
- Modelagem em estrela
- Medidas DAX personalizadas

---

## 📈 Principais Insights
- Regularidade ao longo dos anos é mais importante que picos isolados
- Pontuação abaixo de ~42 pontos está fortemente associada ao rebaixamento
- Clubes dominantes mantêm baixo desvio padrão de posição
- Saldo de gols é um forte indicador de desempenho

---

## 📂 Estrutura do Repositório
```
├── data/
│   ├── brasileirao.csv
│   └── teams.csv
├── notebooks/
│   ├── eda.ipynb
│   ├── rebaixamento.ipynb
│   └── modelagem.ipynb
├── dashboard/
│   └── brasileirao_dashboard.pbix
└── README.md
```

---

## 🎯 Objetivo do Projeto
Este projeto foi desenvolvido com foco em **portfólio profissional**, demonstrando competências em:
- Análise de dados
- Storytelling com dados
- BI e dashboards
- Pensamento analítico
- Modelagem preditiva

---

## 👤 Autor
**Gabriel Augusto**  
Bacharel em Sistemas de Informação  
Pós-graduação em Segurança da Informação  

---

## ⚠️ Aviso Legal
Todos os dados pertencem à **CBF** e são utilizados exclusivamente para fins educacionais.


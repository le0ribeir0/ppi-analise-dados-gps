# Uso comparativo entre os algoritmos de Biclustering e K-Means para análise de dados de GPS em deslocamento de trânsito

Projeto desenvolvido no âmbito da **PPI (2026.2) no IFMT**, focado na coleta, pré-processamento, análise exploratória e comparação de abordagens de agrupamento (**K-Means e Biclustering, ambos planejados com 3 níveis**) aplicadas a trajetos registrados por GPS no deslocamento até o campus.

---

## Sobre o Projeto

Dados de GPS capturados em diferentes dias e horários durante o deslocamento em direção ao IFMT permitem analisar o comportamento dos trajetos sob variadas condições de rota, horário e tráfego.

* **Estrutura dos dados:** trajetos organizados como linhas e variáveis/métricas observadas como colunas.
* **Métricas principais:**
  * Velocidade média ($\text{km/h}$)
  * Tempo de deslocamento / duração ($\text{min}$)
  * Distância percorrida ($\text{km}$)
* **Interpretação de fluxo:** como os registros partem de um GPS em deslocamentos ao IFMT, a classificação não identifica diretamente congestionamentos formais da via, mas permite fazer **inferência indireta da fluidez do fluxo veicular** (por exemplo, baixa velocidade média em relação ao tempo/distância pode indicar paradas prolongadas ou lentidão no percurso).

---

## Estrutura do Repositório

```text
├── script/
│   └── analise_gps_biclustering_kmeans.ipynb   # Notebook principal (Google Colab)
├── data/                                       # Arquivos .gpx (dados sensíveis! não versionar, LGPD)
├── outputs/
│   └── AED_GPS_Leonardo/                       # Gráficos gerados na análise exploratória
├── relatorio/                                  # Arquivos do relatório final em artigo científico
└── README.md
```

---

## Equipe (PPI — 2026.2)

Leonardo — Coleta GPX, AED, processamento, estruturação

Kayllane — Coleta GPX, estruturação

Larissa — Coleta GPX, estruturação

Esther — 
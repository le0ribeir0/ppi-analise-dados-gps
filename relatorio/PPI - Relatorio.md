# **Uso comparativo entre os algoritmos de Biclustering e K-Means para análise de dados de GPS**

Esther Dantas<sup>1</sup>, Kayllane Costa Melo<sup>1</sup>, Larissa Carvalho<sup>1</sup>, Leonardo Ribeiro<sup>1</sup>

<sup>1</sup> Curso tecnólogo em Ciência de Dados e Inteligência Artificial, Instituto Federal de Mato Grosso - IFMT, Várzea Grande, Mato Grosso, Brasil.

**Palavras-chave:** Trajetórias de GPS; Mobilidade Urbana; *K-Means*; *Biclustering*.

# **RESUMO**

A aplicação de técnicas de biclustering e do algoritmo K-Means viabiliza a avaliação e a comparação de dados de posicionamento global (GPS) obtidos em trajetos sob múltiplas condições operacionais. No presente trabalho, realizou-se o registro diário, ao longo de 28 dias de deslocamentos urbanos rumo a um campus universitário. As variáveis contemplaram distintos pontos de origem, com ausência de rotas pré-determinadas, horários de partida aleatórias, velocidades médias e durações de percurso. Para o processamento, os registros foram organizados em uma matriz de dados cujas linhas correspondem aos trajetos e as colunas representam os atributos extraídos: distância (km), tempo de percurso (min) e velocidade média (km/h). Para validação quantitativa dos agrupamentos, avaliou-se o desempenho dos modelos por meio do Coeficiente de Silhueta (S) e do Índice de Calinski-Harabasz (CH), mensurando a dispersão intra-cluster (**${W}_{k}$**) e inter-cluster (**${B}_{k}$**). Em todas as métricas avaliadas, o algoritmo K-Means apresentou desempenho superior ao Biclustering, obtendo menor variância interna (**${W}_{k}$**) e maior separação entre centróides (**${B}_{k}$**), o que refletiu em índices de Silhueta e Calinski-Harabasz mais elevados devido à otimização geométrica global. Por outro lado, a segmentação em três grupos revelou padrões comportamentais distintos; trajetos de alta fluidez, percursos de longa distância e gargalos urbanos de baixa velocidade, demonstrando que o biclustering oferece uma análise complementar valiosa ao mapear a estrutura matricial dos atributos.

# **INTRODUÇÃO**

<p>A rápida expansão dos centros urbanos e a complexidade da infraestrutura viária tornaram a mobilidade urbana sustentável um dos maiores desafios das cidades contemporâneas (Neves et al., 2022). Nesse cenário, a disseminação de dispositivos de navegação por satélite e receptores de Sistema de Posicionamento Global (GPS) viabilizou a captura contínua de trajetórias espaço-temporais de deslocamento.</p>
<p>A mineração de dados de trajetórias emergiu como um campo de pesquisa interdisciplinar que transforma registros brutos de localização em conhecimento acionável para o planejamento viário, monitoramento de tráfego e gestão do transporte urbano (Zheng, 2015). No contexto do deslocamento viário, a análise de trajetórias de GPS permite mapear rotas reais, identificar horários críticos de adensamento viário e quantificar oscilações de velocidade em diferentes condições operacionais, superando as limitações de pesquisas estáticas por questionário.</p>
<p>Para interpretar grandes volumes de dados de mobilidade sem rótulos prévios (<i>ground truth</i>), utilizam-se tradicionalmente algoritmos de aprendizado não supervisionado (<i>clustering</i>), viabilizando a identificação autônoma de padrões de deslocamento e estruturas de tráfego (Kan et al., 2024). O algoritmo K-Means é a técnica particional mais difundida, fundamentando-se na minimização da soma dos quadrados dos erros internos para agrupar as trajetórias com base na proximidade geométrica global entre os pontos no espaço euclidiano.</p>  
<p>No entanto, em cenários de mobilidade urbana caracterizados por rotas não pré-determinadas, variações aleatórias nos horários de partida e oscilações de velocidade decorrentes de retenções no trânsito, a avaliação de atributos por uma métrica global homogênea pode ocultar padrões locais relevantes (Sun et al., 2019). As trajetórias podem apresentar comportamentos semelhantes apenas em subconjuntos específicos de atributos espaço-temporais ou operacionais (Bosi et al., 2026).</p>
<p>Para contornar essa restrição, o Biclustering ou Coclusterização propõe a segmentação simultânea das linhas (trajetos) e colunas (atributos) de uma matriz de dados. Técnicas espectrais de coclusterização constroem grafos bipartidos e utilizam a decomposição em valores singulares para projetar os dados em subespaços de menor dimensão, identificando submatrizes e blocos diagonais homogêneos (Fraiman & Li, 2020). Essa abordagem bi-dimensional permite mapear como os subconjuntos específicos de percursos se correlacionam com conjuntos específicos de atributos físicos e operacionais (como distância, duração e velocidade média).</p>
<p>O objetivo geral deste trabalho é avaliar e comparar o desempenho dos algoritmos K-Means (agrupamento tradicional global) e Coclusterização Espectral (biclustering subespacial) na identificação de perfis de deslocamento urbano no período vespertino-noturno, direcionados a um destino em comum (<i>campus</i> universitário).</p>

# **MATERIAIS E MÉTODOS**

## *2.1 Coleta de dados de GPS*

<p>Ao longo de 28 dias de monitoramento, os deslocamentos urbanos em direção ao campus do Instituto Federal de Mato Grosso (IFMT) \- Várzea Grande foram registrados sob múltiplas condições operacionais de tráfego no período vespertino-noturno. As rotas realizadas no trajeto foram escolhidas dinamicamente pelos condutores em função das condições de trânsito, as partidas ocorreram em horários não fixados em diferentes pontos de origem da cidade.</p>
<p>Para registro dos deslocamentos utilizou-se rastreador de GPS instalado no aparelho celular, configurado para registro a cada 5 segundos (latitude, longitude, carimbos de data/hora).</p>

## *2.2 Pré-processamento e estruturação dos dados*

<p>Os dados brutos foram extraídos do aparelho celular e submetidos a uma etapa de filtragem e higienização para remoção de eventuais ruídos de sinal (pontos com saltos discrepantes decorrentes de perda de conexão de satélite).</p>
Após tratamento dos trajetos, foram extraídos três atributos operacionais e físicos fundamentais:

1. Distância total (d): extensão do percurso realizado, expresso em quilômetros (km)  
2. Tempo de percurso/duração (t): tempo total despendido no deslocamento, expresso em minutos (min)  
3. Velocidade média (v): razão entre distância total e a duração do percurso, expressa em quilômetros por hora (km/h)

Para viabilizar o processamento pelos algoritmos de aprendizado não supervisionado, os registros foram organizados em uma matriz de dados $X\ \in \ {R}^{40x3}$

$$\mathbf{X} = \begin{bmatrix} 
x_{1,1} & x_{1,2} & x_{1,3} \\ 
x_{2,1} & x_{2,2} & x_{2,3} \\ 
\vdots & \vdots & \vdots \\ 
x_{40,1} & x_{40,2} & x_{40,3} 
\end{bmatrix}$$

<p>Onde cada linha $i\in \ \{1,\ 2,\ ...,\ 40\}$ representa um trajeto individual e cada coluna $j\in \ \{1,\ 2,\ 3\}$ representa um dos atributos operacionais extraídos (velocidade média, tempo e distância). Antes do agrupamento, os atributos foram normalizados (média zero e desvio padrão unitário) para assegurar que variáveis em escalas numéricas distintas e evitar distorções nos cálculos matemáticos.</p>
	
## *2.3 Algoritmo de agrupamento (Clustering e Biclustering)*

<p>Para identificar os perfis de deslocamento e comparar o comportamento das técnicas de agrupamento, aplicou-se dois algoritmos distintos segmentando a base em 3 grupos principais:</p>

1) K-Means

O *K-Means* é um algoritmo particional que agrupa os trajetos (linhas da matriz) minimizando a soma dos quadrados dos erros internos (Within-Cluster Sum of Squares \- WCSS). O algoritmo avalia a proximidade geométrica global entre os pontos e os centroides ${c}_{k}$ no espaço euclidiano tridimensional.  

$$\min \sum_{k=1}^{K} \sum_{i \in \mathcal{C}_k} \| \mathbf{x}_i - \mathbf{c}_k \|_2^2$$

2) Biclustering por coclusterização espectral (*Spectra Coclustering*)

Para análise multidirecional, utilizou-se o algoritmo de coclusterização espectral. A coclusterização espectral assume que a matriz de dados possui uma estrutura de bloco-diagonal aproximada e realiza a partição simultânea das linhas (trajetos) e das colunas (atributos de distância, tempo e velocidade). O algoritmo opera construindo um grafo bipartido entre linhas e colunas, aplicando a decomposição de valores singulares sobre a matriz de afinidade Laplaciana normalizada para projetar os dados em um subespaço de menor dimensão, seguido por um agrupamento particional para definir blocos.

## *2.4 Avaliação de desempenho dos modelos (Model Performance)*

Por se tratar de um estudo de aprendizado não supervisionado aplicado a dados de trajetos de GPS sem rotulagem prévia (*ground truth*), a validação e a comparação do desempenho entre o K-Means e a Coclusterização Espectral foram conduzidas quantitativamente. Para isso, empregaram-se métricas baseadas nos conceitos de coesão interna, separação geométrica e dispersão matricial.

1) Dispersão Intra-cluster (**${W}_{k}$**) e Inter-cluster (${B}_{k}$)

A estrutura das partições geradas por ambos os modelos foi mensurada a partir de dois componentes fundamentais de variância.

**Dispersão Intra cluster (${W}_{k}$ \- coesão interna):** mensura a variância e a compactação dentro dos grupos calculados a soma das distâncias quadráticas de cada trajeto ($x_i$) até o centroide ($c_i$) do seu respectivo cluster: 

$W_k = \sum_{k=1}^{K} \sum_{i \in \mathcal{C}_k} \|\mathbf{x}_i - \mathbf{c}_k\|_2^2$

Valores menores de **${W}_{k}$** indicam grupos mais coesos e homogêneos, refletindo trajetos com características físicas e operacionais muito próximas entre si. 

**Dispersão Inter-cluster (${B}_{k}$ \- separação externa):** mensura a distância entre o centroide de cada cluster ($c_k$) e o centroide global de toda a amostra, ponderada pelo número de trajetos ($n_k$) alocados no grupo.

$B_k = \sum_{k=1}^{K} n_k \|\mathbf{c}_k - \bar{\mathbf{x}}\|_2^2$

Valores menores de **${B}_{k}$** indicam grupos bem delimitados e com maior afastamento geométrico no espaço de atributos.

2) Índice de Calinski-Harabasz (CH)

O índice de Calinski-Harabasz, também conhecido como *Variance Ratio Criterion*, avalia a qualidade global da partição por meio da razão entre a separação inter-cluster (**${B}_{k}$**) e a coesão intra-cluster (**${W}_{k}$**), ponderada pelo número total de trajetos (n \= 40\) e pelo número  de clusters (k \= 3). 

$CH\ =\ \frac{\frac{Bk}{(k-1)}}{\frac{Wk}{(n-k)}}$

A métrica busca maximizar a distância entre os centros dos grupos (**${B}_{k}$**) ao mesmo tempo em que minimiza a variância interna de cada grupo (**${W}_{k}$**). Consequentemente, pontuações de $CH$ mais elevadas sinalizam uma partição de maior qualidade estrutural e melhor definição de fronteiras. 

3) Coeficiente de Silhueta (S)

O coeficiente de silhueta avalia o grau de adequação de cada trajeto individual ao seu próprio cluster quando comparado ao cluster vizinho mais próximo. Para cada trajeto **$i$**, calcula-se o índice individual **${s}_{i}$**:

$$s_i = \frac{b_i - a_i}{\max(a_i, b_i)}$$

Em que:

* **${a}_{i}$** representa a distância média do trajeto **$i$** a todos os demais trajetos do seu próprio grupo (coesão interna);  
* **${b}_{i}$** representa a menor distância média do trajeto **$i$** aos trajetos pertencentes ao cluster vizinho mais próximo (separação externa) a todos os demais trajetos do seu próprio grupo (coesão interna);

O coeficiente de silhueta global do modelo (**$S$**) corresponde à média aritmética dos valores de ${s}_{i}$ para todos os $n\ =\ 40$ trajetos. A pontuação varia na escala de \-1 a \+1:

* Valores próximos a \+1: indicam que o trajeto está bem ajustado ao seu grupo e distante dos grupos concorrentes;  
* Valores próximos a 0 (zero): sinalizam que o trajeto encontra-se na fronteira de decisão entre dois clusters;  
* Valores negativos: indicam probabilidade de má alocação do trajeto no grupo;

# **RESULTADO E DISCUSSÕES** 

## *3.1 Visão geral dos resultados*

<p>A análise dos deslocamentos urbanos em direção ao campus do IFMT - Várzea Grande, no período vespertino-noturno, particionadas em k = 3 clusters, permitiu contrastar o comportamento de uma abordagem particional euclidiana (K-Means) e de uma formulação espectral matricial (Coclusteriação Espectral) sob condições operacionais não controladas de tráfego, com partidas assíncronas e escolha dinâmica de rotas.</p>
<p>Na validação interna não supervisionada, o K-Means superou a Coclusterização Espectral em todas as métricas globais de qualidade geométrica avaliadas. A Tabela 1 sintetiza os indicadores comparativos de desempenho extraídos da matriz normalizada de atributos operacionais (distância em quilômetros, duração em minutos e velocidade média em km/h).</p>

**Tabela 1\.** Critérios comparativos de desempenho entre o K-Means e o Biclustering.

| Métrica / Critério Comparativo | K-Mans | Coclusterização Espectral (Biclustering) |
| ----- | :---: | :---: |
| Coeficiente de Silhueta | 0,53 | 0,17 |
| Dispersão intra-cluster (${W}_{k}$) | 32,81 | 74,39 |
| Dispersão inter-cluster (${B}_{k}$) | 87,19 | 45,64 |
| Índice Calinski-Harabasz | 49,16 | 11,35 |

O K-Means obteve uma variância interna substancialmente menor ($W_k$ = 32,81 vs. 74,39) e um afastamento entre centróides muito superior ($B_k$ = 87,19 vs. 45,64). Consequentemente, o índice de Calinski-Harabasz do K-Means foi mais de quatro vezes superior ao da Coclusterização Espectral (49,16 vs. 11,35), refletindo-se também em um Coeficiente de Silhueta mais elevado (0,53 vs. 0,17).

## *3.1 Caracterização dos grupos por Biclustering (Coclusterização Espectral)*

A aplicação da coclusterização espectral à matriz, distância ($km$), duração ($min$) e velocidade média ($km/h$) — segmentou os deslocamentos em três grupos distintos, com distribuição equilibrada entre dois clusters: Cluster 0 (52,5%, equivalente a 21 trajetos), Cluster 1 (42,5%, 17 trajetos) e Cluster 2 (5,0%, 2 trajetos).

A análise das médias por grupo e da dispersão da velocidade evidencia perfis operacionais bem diferenciados. O cluster 0 caracterizou-se por possuir a maior velocidade média, aproximadamente 46,4 km/h; menor duração 18,7 minutos; e distância de 11,2 km, evidenciando percursos mais diretos ou com menor retenção viária no período vespertino-noturno. O cluster 1 reuniu os trajetos com duração média de 35,2 minutos; velocidade 41,8 km/h; e maior trajeto 17,3 km; o que reflete origens mais distantes e maior exposição acumulada ao tráfego. O cluster 2 apresenta menor distância média 9,12 km; maior duração, cerca de 37,1 minutos e velocidade intermediária 42,0 km/h, indicando percursos mais diretos com maior retenção e gargalos viários no período vespertino-noturno (Figura 1).

**Figura 1.** Relação entre distância e tempo por Biclustering

<p align="center">
  <img src="../outputs/AED_GPS_FULL/biclustering_distxtemp.png" width="60%" alt="Gráfico de Bicluster distancia x tempo">
</p>

O contraste mais relevante produzido pelo biclustering reside na diferenciação entre os clusters 0 e 2: para extensões médias semelhantes (Figura 2). A redução da velocidade média amplia substancialmente o tempo de deslocamento ao campus. Esse comportamento corrobora a literatura de mineração de trajetórias e mobilidade urbana baseada em biclustering ao demonstrar que a análise matricial e subespacial auxilia na identificação de regimes de perda de fluidez que não se traduzem em grandes variações de distância percorrida (Neves et al., 2022; Zheng, 2015). Assim, mesmo que as métricas globais euclidianas favoreçam o K-means, a Coclusterização Espectral agrega valor analítico ao explicar a relação de fluidez, duração e extensão dos trajetos em ambientes urbanos dinâmicos.

**Figura 2.** Perfil médio das variáveis em cada cluster Biclustering

<p align="center">
  <img src="../outputs/AED_GPS_FULL/biclustering.png" width="60%" alt="Gráfico de Biclustering">
</p>

## *3.2 Caracterização dos grupos obtidos por K-Means*

Quando a mesma base normalizada foi particionada em três grupos pelo K-Means, a distribuição das trajetórias concentrou-se majoritariamente no Cluster 0 (62,5%, ou 25 trajetos), seguido pelo Cluster 1 (20,0%, 8 trajetos) e pelo Cluster 2 (17,5%, 7 trajetos).

A inspeção conjunta dos perfis médios e da distribuição de velocidade média evidencia três regimes de deslocamento distintos: O cluster 0 corresponde ao perfil mais frequente, que reúne um subconjunto de trajetos rápidos (50,2 km/h) e de distância intermediária (16,3 km) e duração intermediária (23,5 minutos), refletindo condições de menor resistência ao fluxo viário no período analisado. O cluster 1 agrupa os percursos mais longos e demorados, com distância média de 22,9 km, duração elevada (48,4 minutos) e velocidade intermediária (43,1 Km/h), o que indica origens especialmente mais distantes cuja penalização temporal deriva primordialmente da extensão do trajeto. Já o cluster 2, corresponde a trajetos de menor distância (cerca de 10,0 km), duração reduzida (20,5 minutos) e velocidade média em torno de 43,0 km/h, sugerindo percursos mais próximos ao destino e submetidos a interrupções de fluxo, como semáforos e convergências viárias.

Os resultados do K-Means sugere que a avaliação holística de cada trajetória como um ponto no espaço $\mathbb{R}^3$ padronizado é eficaz para isolar tanto os deslocamentos mais rápidos quanto os percursos de maior extensão espacial. Entretanto, a concentração de mais da metade da amostra no cluster 0 indica que a trajetórias com perfis de velocidade maiores e distâncias intermediárias podem ser agregadas sob um mesmo centróide em razão da proximidade euclidiana global, podendo obscurecer nuances operacionais entre trechos mais curtos e congestionados e trechos ligeiramente mais longos com fluxo mais uniforme (Figura 3).

**Figura 3.** Relação entre velocidade e distância agrupadas por K-Means

<p align="center">
  <img src="../outputs/AED_GPS_FULL/cluster_distxvel.png" width="60%" alt="Gráfico de K-Means distancia x velocidade">
</p>

## *3.3 Geometria global versus estrutura matricial e padrões locais*

<p>A superioridade numérica do K-Means nas métricas geométricas globais (S, CH, $W_k$ e $B_k$) é coerente com o próprio funcionamento matemático de cada abordagem. Como o K-Means minimiza diretamente a soma das distâncias euclidianas quadráticas das observações (linhas matriciais) até os centróides no espaço tridimensional normalizado, ele tende a produzir grupos compactos e bem separados segundo métricas de distância geométrica global. Em contrapartida, a coclusterização espectral opera sobre um grafo bipartido que relaciona linhas (trajetos) e colunas (atributos) via decomposição em valores singulares e projeção em subespaço Laplaciano, buscando estruturas de blocos que articulam amostras e variáveis simultaneamente. O que pode resultar em pontuações menores em métricas estritamente euclidianas sobre as linhas. Esse contraste dialoga diretamente com a literatura de co-clustering e biclustering. Desde o trabalho seminal de Dhillon (2001) sobre particionamento espectral em grafos bipartidos, a projeção espectral conjunta de dois modos (linhas e colunas) tem sido utilizada para revelar associações mútuas entre instâncias e atributos que análises unidimensionais ou marginais tendem a diluir. De forma semelhante, o levantamento abrangente de Castanho et al. (2024) destaca que métodos de biclustering capturam padrões locais e estruturas de coerência em submatrizes que não se reduzem a uma única partição global homogênea, exigindo estratégias de avaliação alinhadas ao tipo de padrão buscado e às características dos dados. </p>
<p>Os resultados também reforçam achados de estudos comparativos e aplicados recentes. Assim como Padillha & Capello (2017) observaram em sua avaliação sistemática de algoritmos de biclustering que nenhum método é universalmente dominante em todos os cenários. Variando conforme o padrão subjacente, o ruído e a estrutura dos dados, o presente estudo mostra que a escolha entre K-Means e coclusterização espectral depende do objetivo analítico: se o foco é a compactação geométrica global dos trajetos, o K-Means se destaca; por sua vez, se o interesse recai sobre a leitura equilibrada de perfis operacionais (como distinguir trajetos de mesma distância que divergem em velocidade média, caso dos Clusters 0 e 2 no biclustering), a abordagem matricial oferece uma perspectiva complementar. Xu et al. (2024), demonstraram ao analisar dados de processo (log data) que o biclustering evidencia perfis comportamentais específicos de subconjuntos de variáveis de forma complementar ao k-means, a combinação de variáveis de tempo, distância e velocidade neste experimento permitiu identificar tanto trajetos rápidos quanto percursos de extensão equivalente porém mais lentos. Além disso, a ideia presente em abordagens de coexpressão diferencial via biclustering, segundo a qual relações entre variáveis podem se alterar de modo relevante conforme o contexto ou condição operacional, mesmo sem mudanças drásticas isoladas, ajuda a interpretar porque trajetos com distâncias semelhantes podem apresentar comportamentos distintos de velocidade e duração sob diferentes condições de tráfego vespertino-noturno. 
<p>Por fim, ao integrar a coleta de 28 dias de dados de GPS, a normalização da matriz $\mathbf{X} \\in \\mathbb{R}^{40\\times 3}$ a implementação computacional dos algoritmos, as visualizações gráficas e a validação matemática não supervisionada, o trabalho demonstra que a análise comparativa entre agrupamento particional global e coclusterização espectral enriquece o diagnóstico da mobilidade urbana, apontando como extensões naturais a ampliação do tamanho amostral, a inclusão de variáveis temporais explícitas (como horário de partida e dia da semana) e a testagem de outras formulações de biclustering em trabalhos futuros.</p>

# **CONCLUSÃO**

A estruturação dos trajetos diários registrados em condições operacionais reais de tráfego em período vespertino-noturno em uma matriz de atributos permitiu analisar tanto a geometria espacial dos percursos, quanto a eficácia matemática dos modelos.  
Sob a perspectiva da validação quantitativa sem rotulagem prévia, a avaliação de desempenho indicou a superioridade numérica do algoritmo K-Means em todas as métricas de qualidade geométrica global. O K-Means obteve menor variância intra-cluster ($W_k$), maior afastamento inter-cluster ($B_k$) e, consequentemente, pontuações mais elevadas nos índices de Calinski-Harabasz e no Coeficiente de Silhueta. Esse resultado, justifica-se pelo fato de a função objetivo do K-Means otimizar diretamente a minimização da soma dos quadrados das distâncias euclidianas no espaço multidimensional de linhas, ao passo que a Coclusterização Espectral projeta a afinidade matricial em um subespaço Laplaciano para agrupar linhas e colunas simultaneamente.   
Apesar do desempenho geométrico inferior nas métricas globais euclidianas, a abordagem por *biclustering* demonstrou elevado valor prático e analítico ao explicitar a estrutura bidirecional entre trajetos e atributos operacionais, segmentando a amostra em três perfis comportamentais claros.

# **REFERÊNCIAS BIBLIOGRÁFICAS** 

Bosi, M., Romanillos, G., & García Palomares, J. C. (2026). Pedestrian mobility and innovative data sources: A literature review focused on app-based GPS data. *Travel Behaviour and Society*, *45*, 101338\. https\://doi.org/10.1016/j.tbs.2026.101338  
Castanho, E. N., Aidos, H., & Madeira, S. C. (2024). Biclustering data analysis: A comprehensive survey. *Briefings in Bioinformatics*, *25*(4). https\://doi.org/10.1093/bib/bbae342  
Dhillon, I. S. (2001). Co-clustering documents and words using bipartite spectral graph partitioning. *Proceedings of the Seventh ACM SIGKDD International Conference on Knowledge Discovery and Data Mining*, 269–274. https\://doi.org/10.1145/502512.502550  
Fraiman, N., & Li, Z. (2020). *Biclustering with alternating k-means*. arXiv. https\://arxiv.org/abs/2009.04550  
Kan, Z., Liu, D., Yang, X., & Lee, J. (2024). Measuring exposure and contribution of different types of activity travels to traffic congestion using GPS trajectory data. *Journal of Transport Geography*, *117*, 103896\. https\://doi.org/10.1016/j.jtrangeo.2024.103896  
Neves, F., Finamore, A. C., Madeira, S. C., & Henriques, R. (2022). Mining actionable patterns of road mobility from heterogeneous traffic data using biclustering. *IEEE Transactions on Intelligent Transportation Systems*, *23*(7), 6430–6445. https\://doi.org/10.1109/tits.2021.3057240  
Padilha, V. A., & Campello, R. J. G. B. (2017). A systematic comparative evaluation of biclustering techniques. *BMC Bioinformatics*, *18*(1). https\://doi.org/10.1186/s12859-017-1487-1  
Sun, S., Chen, J., & Sun, J. (2019). Traffic congestion prediction based on GPS trajectory data. *International Journal of Distributed Sensor Networks*, *15*(5), 155014771984744\. https\://doi.org/10.1177/1550147719847440  
Xu, X., Zhang, S., Guo, J., & Xin, T. (2024). Biclustering of log data: Insights from a computer-based complex problem solving assessment. *Journal of Intelligence*, *12*(1), 10\. https\://doi.org/10.3390/jintelligence12010010  
Zheng, Y. (2015). Trajectory data mining. *ACM Transactions on Intelligent Systems and Technology*, *6*(3), 1–41. https\://doi.org/10.1145/2743025

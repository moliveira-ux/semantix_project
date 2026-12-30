# Guia de estudo e auditoria — Semantix
**Marcelo Ferreira de Oliveira · EBAC Ciência de Dados · 2026**  
Projeto: Penguin Population Segmentation — Machine Learning for Environmental Monitoring

## 1. Escopo e rastreabilidade

Consolidação do Módulo 30 (K-means, Palmer Penguins) para a entrega Semantix, sem refazer outros módulos ou apresentar um trabalho anterior inexistente da parceria. Problema operacional: obter agrupamentos morfológicos úteis para exploração de populações em programas de monitoramento ambiental. Não é um classificador supervisionado de espécies.

Dataset público: Horst, Hill e Gorman (2020), [Palmer Penguins](https://allisonhorst.github.io/palmerpenguins/), [DOI 10.5281/zenodo.3960218](https://doi.org/10.5281/zenodo.3960218), CC0. Fonte das observações: Kristen Gorman e Palmer Station LTER. CSV local original recuperado do Módulo 30, tamanho 15.203 bytes, SHA-256 `1867a776a83379df4219f227bb1effb967da12adb13732127c8c8d120434c29b`. Hash idêntico ao registrado no Study. A licença dos dados não substitui a atribuição.

### Registro das células e artefatos

| ID permanente | Etapa | Evidência |
|---|---|---|
| SEM-CELL-001 | Introduction | Escopo |
| SEM-CELL-002 | Environment validation | Python 3.14.6, arm64, ambiente .venv: PASS |
| SEM-CELL-003 | Business understanding | Pergunta e aplicação |
| SEM-CELL-004 | Data collection | Fonte, licença e dicionário |
| SEM-CELL-005 | Loading and integrity | SEM-TAB-001–002; 344 × 8; SHA-256 |
| SEM-CELL-006 | Data quality | SEM-TAB-003–004; SEM-FIG-001 |
| SEM-CELL-007 | Cleaning | SEM-TAB-005; 333 × 7 |
| SEM-CELL-008 | EDA | SEM-TAB-006–007; SEM-FIG-002–003 |
| SEM-CELL-009 | Outliers/correlation | SEM-TAB-008; SEM-FIG-004–005 |
| SEM-CELL-010 | Standardization | SEM-TAB-009; validação 333 × 4 |
| SEM-CELL-011 | Cluster selection | SEM-TAB-010; SEM-FIG-006 |
| SEM-CELL-012 | K-means training | SEM-TAB-011; 7 iterações |
| SEM-CELL-013 | Evaluation/profiling | SEM-TAB-012–014; SEM-FIG-007 |
| SEM-CELL-014 | PCA | SEM-TAB-015; SEM-FIG-008 |
| SEM-CELL-015 | Conclusions | Resultados e limitações |

Os notebooks EN e PT-BR preservam os 15 IDs e a sequência. As explicações extensas permanecem no Study e neste guia; a versão profissional traduz títulos, saídas e gráficos, preservando os nomes técnicos das colunas e variáveis de código para reprodutibilidade.

## 2. Qualidade e tratamento dos dados

344 registros × 8 colunas = 2.752 células. Ausentes: 19 células (0,69%); 11 em sex (3,20%) e dois em cada uma das quatro medidas (0,58%). Apenas dois registros tinham medidas de modelagem incompletas; as quatro medidas faltavam nas mesmas duas observações. Sem duplicidades, infinitos ou variáveis constantes. Após exclusão completa e retirada de year: 333 × 7, retenção 96,80%; perda 3,20%. Nenhum valor ausente ou infinito restante.

**SEM-DEC-001:** preservar dropna() do Módulo 30. A alternativa de remover apenas linhas sem medidas reteria 342 registros (+9). A exclusão de sex ausente, embora sex não seja preditor, é uma limitação da reprodução histórica; não alegamos ausência de viés de seleção. Dados brutos preservados e dados tratados exportados separadamente.

## 3. Interpretação das métricas e resultados

### 3.1 Valores ausentes, duplicatas e retenção

$$M_j=\frac{m_j}{n}\times100,\quad D=\frac{d}{n}\times100$$

| Símbolo | Significado |
|---|---|
| $M_j$ | Taxa de valores ausentes da variável j |
| $m_j$ | Quantidade de ausentes da variável j |
| $n$ | Número de observações |
| $d$ | Registros duplicados além da primeira ocorrência |
| $D$ | Taxa de duplicidade |

Exemplo: sex: 11/344 × 100 = 3,20%; duplicidade: 0%. Ausência não exige descarte automaticamente; avaliam-se relevância e mecanismo de ausência.

$$R=\frac{n_c}{n_o}\times100,\quad P=\frac{n_o-n_c}{n_o}\times100$$

R = retenção, P = remoção, n_o = registros originais, n_c = registros tratados. R = 333/344 × 100 = 96,80%; P = 11/344 × 100 = 3,20%.

### 3.2 Estatística descritiva

$$\bar{x}=\frac1n\sum_{i=1}^{n}x_i,\quad s=\sqrt{\frac{\sum_{i=1}^{n}(x_i-\bar{x})^2}{n-1}}$$

| Símbolo | Significado |
|---|---|
| $\bar{x}$ | Média aritmética |
| $x_i$ | Valor da i-ésima observação |
| $n$ | Número de observações |
| $\sum$ | Somatório |
| $s$ | Desvio padrão amostral (ddof=1) |

A média descreve tendência central; o desvio padrão mede dispersão e tem a mesma unidade da variável. Ambos são sensíveis a valores extremos. Mediana = Q2; Q1 = percentil 25; Q3 = percentil 75. A função describe() também mostra count, mínimo e máximo.

| Variável | Média | Desvio padrão amostral | Mínimo | Máximo |
|---|---:|---:|---:|---:|
| Comprimento do bico (mm) | 43,99 | 5,47 | 32,1 | 59,6 |
| Profundidade do bico (mm) | 17,16 | 1,97 | 13,1 | 21,5 |
| Nadadeira (mm) | 200,97 | 14,02 | 172 | 231 |
| Massa (g) | 4.207,06 | 805,22 | 2.700 | 6.300 |

Espécies na base tratada: Adelie 146 (43,84%), Gentoo 119 (35,74%), Chinstrap 68 (20,42%). Os histogramas sugerem subgrupos, sobretudo no comprimento da nadadeira; não constituem prova de multimodalidade. A distribuição desigual não exige balanceamento supervisionado.

### 3.3 IQR e boxplot

$$IQR=Q_3-Q_1,\quad L=Q_1-1.5IQR,\quad U=Q_3+1.5IQR$$

Q1/Q3 = quartis, IQR = amplitude interquartil, L/U = limites inferior/superior; 1,5 é o multiplicador convencional de Tukey. Sinaliza valores estritamente fora dos limites, não erros automáticos. Os bigodes do boxplot vão até os extremos observados dentro dos limites.

Exemplo para massa: Q1=3.550 g, Q3=4.775 g, IQR=1.225 g, L=1.712,50 g, U=6.612,50 g. Nenhum dos quatro atributos apresentou outliers pelo IQR combinado. Isso não descarta outliers por espécie ou outros métodos.

### 3.4 Correlação de Pearson

$$r_{xy}=\frac{\sum_{i=1}^{n}(x_i-\bar{x})(y_i-\bar{y})}{\sqrt{\sum_{i=1}^{n}(x_i-\bar{x})^2\sum_{i=1}^{n}(y_i-\bar{y})^2}}$$

x_i e y_i = observações pareadas; médias das variáveis = x̄ e ȳ; n = quantidade de pares. r ∈ [-1,1]: +1 relação linear positiva perfeita, -1 negativa perfeita, 0 ausência de relação linear (não significa independência). Correlação não implica causalidade.

Nadadeira e massa: r=0,87; comprimento do bico e nadadeira: 0,65; profundidade do bico e nadadeira: -0,58. **SEM-DEC-002:** manter quatro medidas originais por comparabilidade. Correlação alta pode dar peso redundante a dimensões relacionadas em modelos de distância.

### 3.5 Padronização (Z-score)

$$z_{ij}=\frac{x_{ij}-\mu_j}{\sigma_j},\quad\mu_j=\frac1n\sum_i x_{ij},\quad\sigma_j=\sqrt{\frac1n\sum_i(x_{ij}-\mu_j)^2}$$

| Símbolo | Significado |
|---|---|
| $x_{ij}$ | Observação i na variável j |
| $z_{ij}$ | Valor padronizado |
| $\mu_j$ | Média da variável j |
| $\sigma_j$ | Desvio padrão populacional (ddof=0) |
| $n$ | Número de observações |

StandardScaler centra cada variável em zero e a escala para variância unitária. As quatro variáveis passaram na validação (média ≈ 0; desvio padrão 1). Isso evita que a magnitude em gramas domine distâncias, mas não elimina correlação nem torna distribuições idênticas. Na EDA usou-se ddof=1; no StandardScaler, ddof=0.

### 3.6 K-means, distância e Elbow

$$d(\mathbf z_i,\boldsymbol\mu_c)=\sqrt{\sum_{j=1}^{p}(z_{ij}-\mu_{cj})^2}$$

z_i = vetor padronizado, μ_c = centroide do cluster c, p = número de atributos, j = índice. Atribui-se a observação ao centroide mais próximo; centroides são atualizados pelas médias dos grupos.

$$J(k)=\sum_{i=1}^{n}\|\mathbf z_i-\boldsymbol\mu_{c_i}\|^2$$

J(k) = WCSS/inércia, k = quantidade de clusters, n = quantidade de observações, c_i = cluster de i. Menor inércia significa maior compactação na mesma configuração; ela tende a cair com k maior, portanto não se escolhe k exclusivamente pelo menor valor. Elbow procura retorno decrescente, não é regra inequívoca.

### 3.7 Silhouette Score

$$s_i=\frac{b_i-a_i}{\max(a_i,b_i)},\quad S=\frac1n\sum_i s_i$$

a_i = distância média ao próprio grupo; b_i = menor distância média a outro grupo; s_i = silhueta individual; S = média. Exige pelo menos dois grupos (k=1 → indefinido). Para clusters unitários, a implementação atribui 0 à observação.

| Referência interpretativa | Significado |
|---|---|
| Próximo de +1 | Boa coesão e separação |
| Próximo de 0 | Regiões próximas/sobrepostas |
| Negativo | Possível atribuição inadequada |

| k | WCSS | Silhueta |
|---:|---:|---:|
| 1 | 1332,0000 | — |
| 2 | 552,6710 | 0,5308 |
| 3 | 370,7661 | 0,4462 |
| 4 | 293,9048 | 0,3982 |
| 5 | 228,5728 | 0,3736 |
| 6 | 200,5881 | 0,3651 |
| 7 | 183,1564 | 0,3320 |
| 8 | 166,6691 | 0,2978 |

**SEM-DEC-003:** k=3 preservado por comparabilidade com o Módulo 30 e granularidade. k=2 teve a maior silhueta entre as configurações testadas; não ocultar esse resultado. A escolha histórica de três grupos é uma informação a priori e não equivale a descoberta completamente cega. Modelo: random_state=42 (semente), n_init=10 (dez inicializações), sete iterações para k=3 na execução Study. Comparação interna em amostra; não é avaliação de generalização.

### 3.8 ARI e NMI

$$ARI=\frac{RI-E[RI]}{1-E[RI]}$$

RI = Rand Index (concordância de pares); E[RI] = concordância esperada ao acaso sob o modelo de referência. ARI=1 indica concordância perfeita, ≈0 concordância similar ao acaso e valores negativos abaixo do acaso. Resultado: 0,7994, indicando correspondência forte, mas não 79,94% de acurácia.

$$NMI=\frac{2I(C;S)}{H(C)+H(S)}$$

C = partição dos clusters; S = rótulos conhecidos; I = informação mútua; H = entropia. Normalização aritmética; 0 representa ausência de informação compartilhada, 1 correspondência perfeita de partições (até renomeação). NMI=0,7899; não ajustada para acaso.

| Cluster | Adelie | Chinstrap | Gentoo | Total | Predominância |
|---|---:|---:|---:|---:|---|
| 0 | 124 | 5 | 0 | 129 | 96,1% Adelie |
| 1 | 0 | 0 | 119 | 119 | 100% Gentoo |
| 2 | 22 | 63 | 0 | 85 | 74,1% Chinstrap |

Gentoo separada na amostra: maior massa média (5.092,44 g) e nadadeira média (217,24 mm). Sobreposição parcial Adelie/Chinstrap. IDs dos clusters são arbitrários. Percentuais são composição interna, não precisão supervisionada, nem validação em indivíduos inéditos.

### 3.9 PCA e variância explicada

$$\mathbf t_i=W_2^T(\mathbf z_i-\bar{\mathbf z}),\quad EVR_j=\frac{\lambda_j}{\sum_{l=1}^{p}\lambda_l}$$

t_i = projeção; W_2 = matriz das duas direções principais; T = transposição; z_i = vetor padronizado; z̄ = média; λ_j = autovalor da componente; p = número de variáveis originais. PC1 68,63%, PC2 19,45%, acumulada 88,09% (diferença por arredondamento dos valores individuais). Restam 11,91% da variância. Componentes são ortogonais e representam combinações lineares; o sinal pode inverter sem mudar a interpretação da separação. PCA foi usado apenas para visualização, não para ajuste do K-means.

## 4. Engenharia, validação e aprendizado prático

- Ambiente Study: Python 3.14.6, macOS arm64, .venv ativo, Pip 26.1.2, kernel registrado ebac-semantix-project. Aviso de atualização do Pip não exigiu reinstalação. O notebook vazio criado com touch (0 bytes) não era JSON Jupyter; foi corrigido com nbformat, metadados do kernel e recarregamento do VS Code.
- O VS Code criou/mostrou um ambiente adicional .venv-1; validou-se o original por sys.executable e sys.prefix. Ambos são excluídos do Git. O comando ipykernel reportou 9.19.1 enquanto a consulta direta aos metadados no notebook reportou 7.4.0; registrou-se a versão do notebook e não se alterou a instalação.
- O conflito de gravação do VS Code foi resolvido com backup anterior e opção Overwrite após verificar as células existentes.
- O arquivo original foi verificado por hash; 344 × 8, estrutura correta, 333 × 7 tratados e matriz 333 × 4 finita, padronizada. Não removemos outliers automaticamente.
- Os rótulos de espécie foram excluídos da matriz; as métricas de concordância são externas apenas no sentido de usar rótulos conhecidos após o ajuste. Não houve divisão treino/teste ou validação cruzada porque o escopo é exploratório. Não afirmamos generalização ou ausência absoluta de vazamento em uma tarefa futura de classificação.
- Verificação complementar das duas versões profissionais: mesmo CSV (hash idêntico), mesma matriz de correspondência, inércia 370,7661435, silhueta 0,4461925, ARI 0,7994210, NMI 0,7899318, PCA 88,0868224%. Reexecução em Python 3.12.16 com bibliotecas registradas em requirements.txt; dados e métodos preservados, apesar das diferenças de versão do ambiente Study. Registro em reproduction_results.json.
- O Study original contém identificadores de estação/paths locais nas saídas. Mantenha-o privadamente; os notebooks públicos apresentam apenas versões das bibliotecas e caminhos relativos, sem publicar o identificador da estação.

## 5. Conclusão e comunicação

O resultado apoia segmentação exploratória de características físicas. Não é validação externa de um classificador; k=2 obteve a melhor silhueta e k=3 é histórico. As oito figuras numeradas incluem qualidade, distribuições, boxplots, correlação, seleção k, correspondência e PCA. Foram exportadas a 300 DPI nas versões EN e PT-BR. Para a EBAC, selecione as evidências mais informativas e acrescente capturas reais do GitHub após publicação, respeitando o limite de dez imagens.

# Segmentação de populações de pinguins
### Machine Learning para monitoramento ambiental · EBAC / Semantix
**Marcelo Ferreira de Oliveira — Ciência de Dados, 2026**

Consolidação do trabalho de K-means do Módulo 30 para a entrega final do Projeto de Parceria. A questão operacional é identificar perfis morfológicos que auxiliem a exploração de dados em programas de monitoramento ambiental, sem utilizar rótulos de espécies na modelagem.

[Notebook PT-BR](notebooks/semantix_project_PTBR.ipynb) · [English notebook](notebooks/semantix_project_EN.ipynb) · [Guia de estudo e auditoria](docs/semantix_project_audit_guide.md) · [Resultados de reprodução](docs/reproduction_results.json)

## Coleta de dados

Palmer Penguins é uma base pública de medidas biológicas, disponibilizada por Kristen Gorman e pelo programa Palmer Station LTER, na Antártida. A versão analisada possui 344 registros, 8 campos e três espécies (Adelie, Chinstrap e Gentoo). Licença dos dados: CC0.

- Fonte: [Palmer Penguins](https://allisonhorst.github.io/palmerpenguins/) — Horst, Hill e Gorman (2020), [DOI 10.5281/zenodo.3960218](https://doi.org/10.5281/zenodo.3960218).
- Arquivo original: [penguins.csv](data/raw/penguins.csv), preservado sem alterações. SHA-256: `1867a776a83379df4219f227bb1effb967da12adb13732127c8c8d120434c29b`.
- Tratamento: 19 células ausentes; nenhuma duplicidade ou infinito; exclusão de 11 registros incompletos e da coluna year, conforme o procedimento histórico. Base tratada: 333 × 7, retenção de 96,80%. Apenas dois registros estavam incompletos nas quatro variáveis de modelagem: a alternativa reteria 342.
- EDA: nenhuma variável apresentou outliers pelos limites IQR na amostra combinada; massa corporal e comprimento da nadadeira tiveram correlação de Pearson de 0,87.

![Valores ausentes por variável](images/PTBR/SEM-FIG-001_missing_values.png)

## Modelagem

Foram utilizadas quatro medidas (comprimento/profundidade do bico, comprimento da nadadeira e massa corporal), padronizadas pelo StandardScaler. O K-means foi avaliado para k de 1 a 8 (silhueta para k ≥ 2), com random_state=42 e n_init=10. O melhor valor de silhueta foi 0,5308 para k=2; mantivemos k=3 (0,4462) por comparabilidade histórica e maior granularidade, não por otimização da silhueta.

As espécies não participam do ajuste, nem do cálculo da silhueta. Seus rótulos são usados apenas na descrição e comparação posterior. O PCA (dois componentes) é utilizado para visualização; o modelo é treinado nas quatro variáveis padronizadas.

![Seleção de clusters](images/PTBR/SEM-FIG-006_cluster_selection.png)

| Indicador | Resultado |
|---|---:|
| Observações utilizadas | 333 |
| Número de clusters | 3 |
| Inércia (WCSS) | 370,7661 |
| Silhueta | 0,4462 |
| ARI | 0,7994 |
| NMI | 0,7899 |
| Variância explicada PCA | 88,09% |

![Correspondência entre clusters e espécies](images/PTBR/SEM-FIG-007_cluster_species.png)

## Conclusões

O cluster 0 concentrou Adelie (124 de 129; 96,1%); o cluster 1 reuniu os 119 Gentoo (100% na amostra); o cluster 2 concentrou Chinstrap (63 de 85; 74,1%). A segmentação pode auxiliar a exploração de perfis morfológicos, especialmente a separação dos Gentoo. Adelie e Chinstrap apresentam sobreposição.

![Projeção PCA: clusters e espécies](images/PTBR/SEM-FIG-008_pca_clusters.png)

Limitações: exclusão completa dos registros, variáveis correlacionadas, k histórico sem otimização da silhueta e avaliação na amostra de ajuste. ARI e NMI medem concordância/informação compartilhada, não acurácia supervisionada. O PCA preserva 88,09% da variância; as duas dimensões não contêm toda a informação original. Os resultados não demonstram generalização nem substituem especialistas.

## Reprodutibilidade

A partir da raiz do repositório, em Python 3.12 (ambiente de verificação):

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m pip install jupyterlab ipykernel
python -m jupyter lab
```

Abra o notebook PT-BR ou EN, selecione o ambiente e execute todas as células na ordem. O CSV original acompanha o projeto; a base tratada e as imagens são exportadas automaticamente. No macOS/VS Code, também é possível utilizar o ambiente já configurado, sem reinstalar as dependências. O Study original foi executado em Python 3.14.6; as versões profissionais foram verificadas em Python 3.12.16 com as versões de `requirements.txt`. Métricas, matriz de correspondência e SHA-256 coincidiram. A estrutura dos notebooks é Jupyter (15 células com IDs permanentes).

```text
data/raw/              CSV original
data/processed/        CSV tratado
notebooks/             EN e PT-BR
docs/                  Guia e registro de reprodução
images/EN/             8 figuras em inglês
images/PTBR/           8 figuras em português
requirements.txt      Dependências analíticas verificadas
```

Dados: CC0; atribuição conforme fonte acima. As figuras foram geradas neste projeto. O Study local não precisa ser publicado (contém saídas do ambiente pessoal).

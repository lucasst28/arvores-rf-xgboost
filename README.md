# Mini-projeto 02: classificação com métodos tradicionais II

Árvore de decisão, floresta aleatória e XGBoost nas mesmas bases e divisões do [mini-projeto 01](https://github.com/lucasst28/miniprojeto01-svm-lr-knn):

- **CDC Diabetes Health Indicators** (OpenML 46841): 253 680 pessoas, 21 atributos, alvo binário (13,9% com diabetes).
- **Mice Protein Expression** (Kaggle): 1 080 medições de 77 proteínas em 72 camundongos, 8 classes.

Disciplina de Aprendizado de Máquina, PPGCO/UFU.

## Conteúdo

| Arquivo | O que tem |
|---|---|
| `mice.ipynb` | Mice Protein (divisão por animal): árvore (regras, curva de profundidade, instabilidade), floresta (curva do número de árvores), XGBoost, bootstrap por animal e tempo de treino |
| `cdc.ipynb` | CDC (modelos balanceados): árvore, floresta, XGBoost, comparação com a regressão logística do 01, bootstrap, McNemar e tempo de treino |
| `relatorio/relatorio.pdf` | Relatório (fonte em `relatorio/relatorio.tex`, figuras em `relatorio/figuras/`) |

## Como rodar

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
jupyter notebook
```

- **CDC:** baixado automaticamente do OpenML na primeira execução (fica salvo em `dados/`).
- **Mice Protein:** baixe `Data_Cortex_Nuclear.csv` do Kaggle (base *Mice Protein Expression*) e coloque em `dados/Data_Cortex_Nuclear.csv`.
- **macOS:** o XGBoost precisa do OpenMP (`brew install libomp`).

Todos os sorteios usam `random_state=42`, então os números saem iguais aos do relatório. O `mice.ipynb` leva cerca de 2 minutos; o `cdc.ipynb`, cerca de 15 (a maior parte na busca de hiperparâmetros da floresta).

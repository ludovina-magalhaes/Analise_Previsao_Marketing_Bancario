# Análise e Previsão de Marketing Bancário

Um banco português ligou aos clientes para vender depósitos a prazo. Quis perceber quem aderiu e até que ponto dava para prever essa adesão.

Trabalhei com uma amostra de 4521 registos e 17 variáveis sobre o perfil e a situação financeira de cada cliente, os contactos feitos e o resultado.

## O que descobri

- Só 521 dos 4521 registos aderiram (11,5%).
- O passado pesa muito: 64,3% de quem tinha aderido numa campanha anterior voltou a aderir. Mas são apenas 129 registos.
- Reformados (23,5%) e estudantes (22,6%) ficam bem acima da média.
- No teste do qui-quadrado, o crédito em incumprimento (`default`) foi a única variável testada sem associação com a adesão.

## O que está no repositório

| Ficheiro | O que encontras |
| --- | --- |
| [`Análise_preditiva_marketing_bancário.ipynb`](Análise_preditiva_marketing_bancário.ipynb) | Análise principal: limpeza, análise exploratória, probabilidades condicionadas, intervalos de confiança, qui-quadrado e regressão logística |
| [`docs/01_estatistica_descritiva.ipynb`](docs/01_estatistica_descritiva.ipynb) | Apoio teórico: tipos de variáveis, medidas descritivas, forma da distribuição e análise bivariada |
| [`docs/02_probabilidades.ipynb`](docs/02_probabilidades.ipynb) | Apoio teórico: análise combinatória, probabilidade, teorema de Bayes e distribuições discretas |
| `data/bank.csv` | Dados usados nos três notebooks |
| `requirements.txt` | Bibliotecas necessárias |

Começa pela análise principal. Em `docs` juntei dois notebooks que explicam os conceitos com exemplos de banca, uns com os dados do projeto e outros com cenários inventados para aprender.

## Modelo

Usei uma regressão logística, com 70% dos dados para treino e 30% para teste. Deixei de fora a `duration`, porque só se sabe quanto dura uma chamada depois de ela acabar. Como limiar de decisão usei a taxa de adesão do treino (0,117).

| Métrica no teste | Valor |
| --- | --- |
| Adesões encontradas | 80 de 152 (52,6%) |
| Precisão | 19,8% |
| Especificidade | 73,1% |
| Balanced accuracy | 62,9% |
| Accuracy | 70,8% |

O modelo apanha cerca de metade das adesões. Em contrapartida, de cada 5 clientes que assinala, só 1 adere.

## Limitações

- Os dados são históricos. Mostram que certas variáveis andam associadas à adesão, sem provar que a causam.
- O modelo usa informação da própria campanha (`contact`, `day`, `month` e `campaign`), por isso serve para olhar para trás. Antes de a campanha começar, parte destes dados ainda não existe.
- Avaliei o modelo numa única divisão entre treino e teste.

## Como executar

```bash
pip install -r requirements.txt
jupyter lab
```

Se usares o Google Colab, cria uma pasta `data` e carrega para lá o `bank.csv` antes de correr o notebook.

## Ferramentas

Python, pandas, NumPy, Matplotlib, seaborn, SciPy, statsmodels e scikit-learn.

## Dados

Moro, S., Rita, P. e Cortez, P. (2014). [Bank Marketing](https://doi.org/10.24432/C5K306), UCI Machine Learning Repository. Licença CC BY 4.0.

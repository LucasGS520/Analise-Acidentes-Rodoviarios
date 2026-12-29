# Análise de acidentes em rodovias federais

Estudo de análise de dados sobre os acidentes registrados pela Polícia Rodoviária Federal (PRF) em 2025 e 2026.

**Pergunta de partida:** o que a base de acidentes da PRF contém, quão confiável é e que perguntas ela permite responder?

## Principal resultado

Entre as pessoas envolvidas em acidentes nas rodovias federais, **quem está de moto morre cerca de 2 vezes mais que quem está de carro**, e sai morto ou gravemente ferido cerca de 3 vezes mais. Nenhum dos fatores que a base permite testar explica essa diferença.

![Percentual de mortos e de mortos ou feridos graves, carro e moto](saidas/carros_motos/carros-x-motos-1-gravidade.png)

Os números medem a gravidade do acidente registrado, não a chance de se acidentar (a base não tem frota nem tráfego). [Resumo completo e limites](saidas/carros_motos/carros-x-motos.md).

## Roteiro

| Notebook | O que faz |
|---|---|
| [01-exploracao](notebooks/01-exploracao.ipynb) | Entende a base bruta: o que há nela e quão confiável é |
| [02-wrangling](notebooks/02-wrangling.ipynb) | Trata os dados e gera a base de trabalho |
| [03-panorama](notebooks/03-panorama.ipynb) | Passa por tempo, lugar, causa, via e pessoas para levantar [perguntas candidatas](saidas/perguntas_analise_exploratoria/perguntas-candidatas.md) |
| [04-carros-x-motos](notebooks/04-carros-x-motos.ipynb) | Aprofunda a diferença de gravidade entre carros e motos |

## Dados

Os arquivos brutos da PRF estão em `dados/originais/`. A base tratada **não** está no repositório por causa do tamanho e é gerada pelo notebook 02. Veja [o que é cada arquivo](dados/README.md).

## Como reproduzir

Requer Python 3.11 ou mais recente.

```bash
python -m venv .venv
.venv\Scripts\activate          # Linux/macOS: source .venv/bin/activate
pip install -r requirements.txt jupyterlab
jupyter lab
```

Rode o `02-wrangling.ipynb` primeiro: os notebooks 03 e 04 dependem dos CSVs que ele gera.

## Estrutura

```
dados/        brutos, dicionários e (gerada localmente) a base tratada
notebooks/    as análises, em ordem
saidas/       resumos e gráficos
```

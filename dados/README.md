# Dados

Acidentes em rodovias **federais** registrados pela Polícia Rodoviária Federal (PRF), base BAT (Boletim de Acidente de Trânsito), publicada nos [Dados Abertos da PRF](https://www.gov.br/prf/pt-br/acesso-a-informacao/dados-abertos/dados-abertos-da-prf).

Período: 01/01/2025 a 30/11/2026. Como 2026 não tem dezembro, as comparações entre os anos usam janeiro a novembro.

## O que está no repositório e o que não está

| Caminho | Conteúdo | No GitHub? |
|---|---|---|
| `originais/*.zip` | Arquivos brutos, como foram baixados (um CSV por zip) | Sim |
| `originais/_fontes.csv` | Nome original, ID de download, tamanho e hash SHA-256 de cada zip | Sim |
| `dicionarios/*.pdf` | Dicionários de dados oficiais da PRF | Sim |
| `*.csv` | Base **tratada**, usada nas análises (cerca de 620 MB) | **Não**, é gerada localmente |

Os CSVs tratados ficam de fora porque são grandes (dois passam do limite de 100 MB por arquivo do GitHub) e podem ser recriados a partir dos zips.

## Os arquivos tratados

Há três recortes dos mesmos acidentes, um por ano:

| Arquivo | Uma linha é | Linhas | Colunas | Tamanho |
|---|---|---|---|---|
| `2025_ocorrencia.csv` | um acidente | 72.529 | 36 | 22 MB |
| `2026_ocorrencia.csv` | um acidente | 67.389 | 36 | 21 MB |
| `2025_pessoa.csv` | uma pessoa envolvida (ou um veículo sem pessoa) | 194.629 | 40 | 74 MB |
| `2026_pessoa.csv` | uma pessoa envolvida (ou um veículo sem pessoa) | 181.979 | 40 | 69 MB |
| `2025_pessoa_todas_causas.csv` | uma pessoa repetida para cada causa e tipo do acidente | 584.010 | 42 | 223 MB |
| `2026_pessoa_todas_causas.csv` | uma pessoa repetida para cada causa e tipo do acidente | 556.719 | 42 | 213 MB |

Cuidados ao usar:

- Em `pessoa`, linhas com `sem_pessoa` verdadeiro são veículos sem ninguém: exclua-as para contar pessoas.
- Em `pessoa_todas_causas`, **não some mortos ou feridos direto**, porque as pessoas se repetem.

## Como gerar os CSVs

Execute o notebook [02-wrangling.ipynb](../notebooks/02-wrangling.ipynb) do início ao fim. Ele confere o hash dos zips, aplica o tratamento (descrito no próprio notebook) e grava os seis arquivos nesta pasta. As instruções de ambiente estão no [README principal](../README.md).

Formato dos arquivos gerados: UTF-8, separador `;`, ponto decimal, datas em `aaaa-mm-dd`.

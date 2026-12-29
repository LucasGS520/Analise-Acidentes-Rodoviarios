# Acidentes em rodovias

Projeto de **análise de dados** em Jupyter.

As regras globais (`~/.claude/`) valem aqui. O método, as regras de notebook e os gráficos vêm do plugin `data`, ligado em `.claude/settings.json`. Este arquivo guarda só o que é deste projeto.

## Objetivo

- **Pergunta de negócio:** o que a base de acidentes da PRF contém, quão confiável é e que perguntas ela permite responder?
- **Quem vai ler:** o dono do projeto (estudo) e avaliadores de portfólio em análise de dados.

## Dados

- Fonte: [Dados Abertos da PRF](https://www.gov.br/prf/pt-br/acesso-a-informacao/dados-abertos/dados-abertos-da-prf), base BAT (acidentes em rodovias **federais**). Baixados em 2026-12-29; `dados/originais/_fontes.csv` guarda o ID e o hash de cada arquivo.
- Dados reais, públicos.
- **Escopo do projeto: apenas 2025 e 2026.** Não use arquivos de outros anos.
- Período: 2025-01-01 a 2026-11-30 (2026 sem dezembro: compare janeiro a novembro nos dois anos).
- Arquivos: originais (bruto) em `dados/originais/<ano>_<recorte>.zip` (um CSV por zip); base **tratada** em `dados/<ano>_<recorte>.csv`, gerada por `notebooks/02-wrangling.ipynb`; dicionários em `dados/dicionarios/`.
  - `ocorrencia`: uma linha por acidente.
  - `pessoa`: várias linhas por acidente.
  - `pessoa_todas_causas`: repete a pessoa por causa e tipo. Não some mortos ou feridos direto nele.
- Leitura do bruto (zip): `latin-1`, `sep=";"`, vírgula decimal.
- Leitura do tratado: UTF-8, `sep=";"`, ponto decimal, `dtype_backend="numpy_nullable"`. Datas em `aaaa-mm-dd`.

## Pastas

| Pasta | Uso |
|---|---|
| `dados/originais/` | Arquivos como foram baixados. Protegida: nunca alterar nem apagar |
| `dados/` | Base de trabalho: CSVs tratados, com o mesmo nome do original (`<ano>_<recorte>.csv`, sem sufixo `_tratado`). Muda só por código reproduzível |
| `notebooks/` | As análises, um notebook por assunto |
| `saidas/` | Resultados para entregar: tabelas e gráficos |
| `estilos/` | Opcional: identidade visual dos gráficos (`design-system.md`) |

Notebooks são numerados: `01-exploracao.ipynb`, `02-assunto.ipynb`. Eles rodam a partir da própria pasta, por isso leem os dados em `../dados/`, gravam dados tratados em `../dados/` e resultados em `../saidas/`.

## Definições de negócio

Registre aqui o significado das colunas e o cálculo das métricas, conforme forem confirmados.

- `ocorrencia`: uma linha é um acidente (`id` único, inclusive entre os anos). O dicionário das 30 colunas está na seção 2 de `notebooks/01-exploracao.ipynb`.
- `causa_acidente` é só a causa principal e `tipo_acidente` só o primeiro tipo da sequência (dicionário da PRF).
- Tratamento (`02-wrangling.ipynb`): "não sei" (`NA`, `Ignorado`, `Não Informado`), `br = 0` (e seu `km`), `pesid = 0`, `idade` 0 ou > 110 e `ano_fabricacao_veiculo` 0 ou 1900 ficam vazios; `id` `8e+05` virou `800000`. Nenhuma linha foi removida.
- Colunas derivadas: `data_hora`, `fim_de_semana` (sábado ou domingo), `coordenada_imprecisa` (sem casa decimal), `acidente_com_morte` (`mortos > 0`, só em `ocorrencia`), `sem_pessoa` (`pesid` vazio) e `faixa_etaria` (as duas últimas nos recortes de pessoa).
- Para contar pessoas em `pessoa`, excluir as linhas `sem_pessoa`.
- Em `ocorrencia`, `pessoas` e `ignorados` (da PRF) contam veículos sem ninguém como gente: cada linha `sem_pessoa` soma 1 em `ignorados`, e o acidente com alguma soma 1 em `pessoas`. Use `pessoas_corrigido` e `ignorados_corrigido`.

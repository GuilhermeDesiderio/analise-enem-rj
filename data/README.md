# Dados

Este projeto utiliza dados públicos do ENEM por escola, disponibilizados pelo Instituto Nacional de Estudos e Pesquisas Educacionais Anísio Teixeira (Inep).

Fonte oficial: [Microdados do Enem por Escola 2005 a 2015](https://www.gov.br/inep/pt-br/acesso-a-informacao/dados-abertos/microdados/enem-por-escola)  
Download oficial: <https://download.inep.gov.br/microdados/enem_por_escola/2005_a_2015/microdados_enem_por_escola.zip>  
Data de acesso: 17 de agosto de 2026.

## Como utilizar

1. Baixe a base original na fonte oficial.
2. Extraia o arquivo CSV.
3. Renomeie o arquivo para `MICRODADOS_ENEM_ESCOLA.csv`.
4. Coloque-o nesta pasta.
5. Execute o notebook `notebooks/analise_enem_rj.ipynb`.

## Variáveis principais

- `NU_ANO`: ano do registro.
- `SG_UF_ESCOLA`: unidade federativa da escola.
- `NO_MUNICIPIO_ESCOLA`: município da escola.
- `CO_ESCOLA_EDUCACENSO`: identificador da escola no Educacenso.
- `TP_DEPENDENCIA_ADM_ESCOLA`: dependência administrativa da escola.
- `TP_LOCALIZACAO_ESCOLA`: localização urbana ou rural da escola.
- `NU_TAXA_PARTICIPACAO`: taxa de participação da escola no ENEM.
- `NU_MEDIA_CN`, `NU_MEDIA_CH`, `NU_MEDIA_LP`, `NU_MEDIA_MT`, `NU_MEDIA_RED`: médias por área.
- `PC_FORMACAO_DOCENTE`: indicador de adequação da formação docente.
- `PORTE_ESCOLA`: faixa de porte da escola.

## Arquivos gerados localmente

O notebook gera `enem_escola_rj.csv` e `enem_escola.db` nesta pasta. Esses arquivos são derivados do CSV original e podem ser recriados a qualquer momento.

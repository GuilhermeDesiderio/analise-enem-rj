# Desempenho escolar no ENEM: uma análise do Rio de Janeiro

Análise exploratória dos microdados do ENEM por escola para investigar diferenças de desempenho associadas ao contexto escolar no estado do Rio de Janeiro.

## Pergunta

Como fatores relacionados ao contexto escolar - rede de ensino, município, localização e taxa de participação - se associam ao desempenho médio no ENEM no estado do Rio de Janeiro entre 2009 e 2015?

## Principais resultados

- No recorte RJ 2009-2015, escolas privadas apresentaram média geral calculada de 577,51 pontos, contra 503,71 pontos nas escolas públicas. A diferença deve ser interpretada junto ao tamanho das amostras: 4.474 registros escola-ano privados e 3.927 públicos.
- A taxa de participação apresentou associação positiva com o desempenho médio: a correlação entre participação e média geral calculada foi de 0,62. Esse resultado não permite afirmar causalidade.
- Entre os tipos de escola, as federais tiveram a maior média no período (630,11 pontos), seguidas por privadas (577,51), municipais (533,60) e estaduais (497,28).

## Dashboard



![Preview do dashboard](outputs/dashboard_preview.png)

O relatório interativo foi desenvolvido no Power BI para permitir a exploração detalhada do desempenho escolar no ENEM para o estado do Rio de Janeiro (2009–2015). 
O arquivo `.pbix` está disponível no repositório na pasta `dashboard/analise_enem.pbix`.

O dashboard está organizado em 3 páginas principais:

* **1. Visão Geral:** Apresenta indicadores globais (Média Geral, total de Escolas, Municípios e Participação Média), além do acompanhamento temporal da evolução das notas e da comparação direta entre redes pública e privada.
* **2. Redes e Disciplinas:** Compara o desempenho detalhado por dependência administrativa (Federal, Estadual, Municipal e Privada) e pelas áreas do conhecimento do ENEM.
* **3. Participação e Território:** Investiga a relação entre a taxa de participação e o desempenho escolar, trazendo o ranking dos municípios do estado do RJ e o recorte por localização (Urbana vs. Rural).

---


## Tecnologias

- Python
- Pandas
- Jupyter Notebook
- Matplotlib
- Seaborn
- SQLite
- Power BI

## Estrutura do projeto

```text
notebooks/   notebook de análise
outputs/     gráficos finais e preview do dashboard
data/        instruções, dicionário e bases locais
dashboard/   arquivo e instruções do Power BI
```

## Como executar

1. Obtenha os dados conforme as instruções em `data/README.md`.
2. Instale as dependências com `pip install -r requirements.txt`.
3. Execute `notebooks/analise_enem_rj.ipynb`.
4. Abra `dashboard/analise_enem.pbix` no Power BI Desktop e atualize a fonte, se necessário.

## Recorte dos dados

A análise principal considera escolas do estado do Rio de Janeiro entre 2009 e 2015. Os anos de 2005 a 2008 não são comparados diretamente porque pertencem a uma configuração anterior do exame.

A métrica `MEDIA_GERAL_CALCULADA` não é uma média oficial da base. Ela foi calculada no notebook como média simples das cinco áreas do ENEM (`NU_MEDIA_CN`, `NU_MEDIA_CH`, `NU_MEDIA_LP`, `NU_MEDIA_MT` e `NU_MEDIA_RED`), mantendo registros com pelo menos quatro áreas válidas.

## Limitações

Os dados são agregados por escola-ano, não por aluno. A associação entre participação e desempenho não permite concluir causalidade. Variáveis com ausência parcial foram analisadas sem imputar notas ausentes como zero. Rankings municipais usam mínimo de 50 registros escola-ano para reduzir distorções por poucos registros.

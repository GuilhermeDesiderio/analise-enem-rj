# ENEM por Escola (RJ, 2005–2015) — README de Insights

## Contexto e objetivo
Este projeto analisa o **ENEM por escola** com foco no **estado do Rio de Janeiro (RJ)**, buscando entender:
- Diferenças de desempenho entre **rede pública x privada** (e tipos de dependência administrativa)
- Variações por **município**, **localização** (urbana/rural) e **porte da escola**
- O papel da **taxa de participação** e da **formação docente** no resultado médio

**Stack:** Python (Pandas) → SQLite → Power BI  
**Arquivos principais:** `enem_escola_rj.csv`, `enem_escola.db`, `dashboard.pbix`, `Untitled.ipynb`

---

## ⚠️ Nota importante sobre comparabilidade (mudança do ENEM)
O período **2005–2008** corresponde ao **ENEM antigo** (escala e composição diferentes), enquanto **2009–2015** já está no formato moderno (escala ~0–1000, 5 áreas).

Por isso, **os insights numéricos abaixo são reportados principalmente para 2009–2015**, onde a métrica `MEDIA_GERAL` é comparável entre anos.

---

## Dataset e cobertura
- `enem_escola_rj.csv`: **13.452 registros** (escola‑ano), **2005–2015** (**11 anos**) e **30 colunas**
- Recorte comparável (2009–2015, `MEDIA_GERAL` disponível): **8.401 registros**

Chaves úteis:
- Escola: `CO_ESCOLA_EDUCACENSO` / `NO_ESCOLA_EDUCACENSO`
- Tempo: `NU_ANO`
- Local: `NO_MUNICIPIO_ESCOLA`, `LOCALIZACAO`
- Segmentação: `GRUPO_ESCOLA` (Pública/Privada), `TIPO_ESCOLA` (Federal/Estadual/Municipal/Privada), `PORTE_ESCOLA`

---

## Insight‑chave
**A taxa de participação é o “divisor de águas” do desempenho: escolas com participação alta têm médias muito maiores — e isso ajuda a explicar parte do gap entre pública e privada.**

No recorte **2009–2015 (RJ)**:
- Correlação entre `NU_TAXA_PARTICIPACAO` e `MEDIA_GERAL`: **0,62**
- Participação média:
  - **Privada:** **81,58%**
  - **Pública:** **53,26%**
- Médias por faixa de participação (todas as escolas):
  - **0–40%:** **498,95**
  - **80–100%:** **590,29**
- Mesmo dentro do grupo **Pública**, participação alta se destaca:
  - **0–40%:** **495,48**
  - **80–100%:** **556,15**

---

## Principais insights (2009–2015)

### 1) Gap público x privado: diferença grande e consistente
- **Média geral (RJ):** **543,01** (mediana: **529,81**)
- **Privada:** média **577,51**
- **Pública:** média **503,71**
- **Diferença média:** **+73,80 pontos** (privada acima da pública)

### 2) Tipo de escola: federais se destacam
Média de `MEDIA_GERAL` por `TIPO_ESCOLA`:
- **Federal:** **630,11**
- **Privada:** **577,51**
- **Municipal:** **533,60**
- **Estadual:** **497,28**

### 3) Quais disciplinas mais “puxam” o gap?
Diferença média **Privada − Pública** (pontos):
- **Matemática (`NU_MEDIA_MT`): +92,01**
- **Redação (`NU_MEDIA_RED`): +85,18**
- **Ciências da Natureza (`NU_MEDIA_CN`): +66,56**
- **Humanas (`NU_MEDIA_CH`): +65,09**
- **Linguagens (`NU_MEDIA_LP`): +59,53**

### 4) Evolução no tempo: pico em 2011 e estabilidade depois
Média de `MEDIA_GERAL` por ano (RJ):
- 2009: **535,74**
- 2010: **546,22**
- 2011: **565,33** (pico)
- 2012: **544,98**
- 2013: **541,22**
- 2014: **537,56**
- 2015: **541,04**

### 5) Municípios: diferenças relevantes dentro do RJ
Ranking por município (apenas municípios com **≥ 50** registros escola‑ano no período 2009–2015):
- **Top 5:** Nova Friburgo (**572,70**), Macaé (**567,25**), Petrópolis (**565,61**), Niterói (**565,25**), Rio de Janeiro (**564,85**)
- **Bottom 5:** Mesquita (**509,08**), São João de Meriti (**508,99**), Duque de Caxias (**508,25**), Queimados (**495,47**), Belford Roxo (**484,43**)

### 6) Urbano x rural: diferença de ~40 pontos
- **Urbana:** **544,04**
- **Rural:** **503,08**

### 7) Porte da escola: escolas menores tendem a maior média
Média de `MEDIA_GERAL` por `PORTE_ESCOLA`:
- **De 1 a 30 alunos:** **553,57**
- **De 31 a 60 alunos:** **550,77**
- **De 61 a 90 alunos:** **543,23**
- **Maior que 90 alunos:** **525,22**

### 8) Formação docente: efeito positivo, mas mais fraco que participação
Quando `PC_FORMACAO_DOCENTE` está disponível (≈ 47% dos registros 2009–2015):
- Correlação com `MEDIA_GERAL`: **0,27**

---

## Dashboard (Power BI)
Arquivo: `dashboard.pbix` (conectado ao `enem_escola.db`)

Sugestão de páginas:
- Visão geral RJ (média, distribuição, tendência anual)
- Comparativos (pública x privada; tipo de escola)
- Mapa/ranking por município (com filtro de ano)
- Participação x desempenho (scatter + faixas)
- Disciplinas (CN/CH/LP/MT/RED) e gaps

---

## Como reproduzir (mínimo)
1) Dependências:
```bash
pip install pandas numpy jupyter matplotlib seaborn
```

2) Execute o notebook `Untitled.ipynb` para:
- carregar `enem_escola_rj.csv`
- limpar conversões numéricas (vírgula decimal)
- (opcional) atualizar o `enem_escola.db`

3) Abra `dashboard.pbix` e atualize a fonte/refresh.

---

## Limitações e cuidados
- **Comparabilidade temporal:** 2005–2008 e 2009–2015 não são diretamente comparáveis (mudança do exame/escala).
- **Agregação:** os dados são por escola (não por aluno), então há risco de **viés de seleção** via participação.
- **Participação é uma variável crítica:** comparar médias sem controlar participação pode distorcer conclusões.
- **Campos com ausência parcial:** `PC_FORMACAO_DOCENTE` não está preenchida em todos os registros.


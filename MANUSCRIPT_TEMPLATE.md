# 📄 MANUSCRIPT_TEMPLATE.md
# Estrutura completa IMRAD para todos os 10 estudos
# Baseado em: STROBE, TRIPOD-AI, PRISMA, padrões Lancet/BMJ

---

## ESTRUTURA COMPLETA DO MANUSCRITO

### TÍTULO
Formato: [Desfecho] + [Exposição/Intervenção] + [População] + [Período] + [Método-chave]

Exemplo A: "Temporal trends of iatrogenic late preterm birth associated with elective cesarean 
section in Brazil, 2012–2023: a population-based joinpoint analysis stratified by health sector, 
race/colour and macroregion"

---

### ABSTRACT (estruturado, máx 300 palavras)

**Background:** [2-3 frases: magnitude do problema + lacuna específica]
**Methods:** [Dados + período + método + variáveis principais]
**Results:** [3-5 achados quantitativos com IC 95%]
**Conclusions:** [Implicação prática + recomendação]
**Keywords:** [5-8 termos MeSH]

---

### 1. INTRODUCTION (4 parágrafos, ~600 palavras)

**§1 — Global burden** (~150 palavras)
- Magnitude global do desfecho (com ref WHO/Lancet/BMJ)
- Tendência temporal global (melhorou? piorou?)
- Por que importa para SDGs/saúde pública

**§2 — Brazilian context** (~150 palavras)  
- Situação específica no Brasil
- Desigualdades conhecidas (racial, regional, socioeconômica)
- Sistema de saúde (SUS vs suplementar) quando relevante

**§3 — Gap statement** (~150 palavras)
- O que estudos anteriores fizeram (tabela de referências)
- O que NÃO foi feito (lacuna específica confirmada)
- Por que essa lacuna importa agora

**§4 — Objectives** (~150 palavras)
- Objetivo primário (1 pergunta clara)
- Objetivos secundários (máx 3)
- Hipótese(s) testável(eis)

---

### 2. METHODS

#### 2.1 Study Design and Setting
```
Design: [epidemiological time-series / population-based cohort / cross-sectional survey 
         / linked cohort / federated learning analysis]
Setting: Brazil / Sub-Saharan Africa (specify countries)
Period: [YYYY–YYYY]
Ethical approval: [Secondary public data — exempted under Resolution 510/2016, Art. 1, III 
                   OR DHS Program approval obtained]
```

#### 2.2 Data Sources
```
| Database | Institution | Period | Access | Variables used |
|---|---|---|---|---|
| SINASC | DATASUS/MS | 2012-2023 | Public | GESTACAO, PARTO, PESO, RACACORMAE, ESCMAE, CONSULTAS, MUNRES |
| SIM | DATASUS/MS | 2018-2023 | Public | CAUSABAS, DTOBITO, NUMERODNV |
| SINAN | DATASUS/MS | 2023-2024 | Public | DT_NOTIFIC, CLASSI_FIN, GESTANTE |
| PNS 2013/2019 | IBGE/Fiocruz | 2013,2019 | Public | M001-M004, C006, C009, VDF004 |
| DHS | ICF/DHS Program | 2019-2023 | Registered | v012, v106, v190, m14, m17 |
```

#### 2.3 Study Population

**Inclusion criteria:**
- [Definir com precisão: nascidos vivos / gestantes / municípios]
- Período de observação completo
- Variáveis-chave presentes (desfecho + exposição principal)

**Exclusion criteria:**
- Missing > 30% em variáveis-chave (com análise de sensibilidade)
- Municípios com < 100 NV/ano (para análises municipais)
- Gestações múltiplas (quando desfecho é peso/IG individual)

**CONSORT/STROBE flowchart:**
```
[Banco original] N = X
    ↓ Exclusão: [critério 1] (n = Y)
    ↓ Exclusão: [critério 2] (n = Z)
[Amostra analítica] N = final
```

#### 2.4 Variables

**Primary outcome:**
```
Definição operacional precisa + codificação no banco
Validade do desfecho (sensibilidade/especificidade quando disponível)
```

**Exposures/Independent variables:**
```
Variável principal: [nome] → codificação → referência
Modificadores de efeito: [lista]
```

**Covariates (confounders ajustados — CRÍTICO):**

*Estudos A, E (SINASC — Cesarianas):*
```
Individuais (nível 1):
  - Idade materna (contínua + categorias: <20, 20-34, ≥35)
  - Paridade (nulípara, 1, 2, ≥3)
  - Escolaridade materna (< 4 anos, 4-7, 8-11, ≥12)
  - Estado civil (com/sem companheiro)
  - Raça/cor (branca, preta, parda, indígena, amarela)
  - IMC pré-gestacional (quando disponível)
  - Número de consultas pré-natal (≤3, 4-6, ≥7)
  
Assistência (nível 2):
  - Setor de saúde (SUS vs suplementar — STCESPARTO)
  - Tipo de hospital (público vs privado)
  - Ano de nascimento (tendência secular)
  
Contextual (nível 3 — análise multinível quando aplicável):
  - IDH municipal (IBGE)
  - Região geográfica (Norte, Nordeste, CO, Sudeste, Sul)
  - Cobertura ESF municipal
  - PIB per capita municipal
```

*Estudos B, D (SINAN+SINASC/SIM — Dengue):*
```
Clínicos-obstétricos:
  - Trimestre gestacional na notificação (1º, 2º, 3º)
  - Paridade
  - Número de consultas pré-natal
  - Idade materna
  - Hospitalização por dengue (binária)
  
Epidemiológicos:
  - Semana epidemiológica
  - Ano epidêmico
  - Região (alta vs baixa endemicidade)
  - Sorotipo circulante (quando disponível no SINAN)
  
Socioeconômicos:
  - Escolaridade materna
  - Raça/cor
```

*Estudo C (PNS — Pré-natal):*
```
Determinantes distais (SEM — 1ª camada):
  - Raça/cor (C006)
  - Macrorregião de residência
  - Situação domicílio (urbano/rural)

Mediadores (2ª camada):
  - Escolaridade (C009)
  - Renda domiciliar per capita (VDF004)
  - Plano de saúde (cobertura)
  - Número de pessoas no domicílio

Determinantes proximais (3ª camada):
  - Paridade (gestações anteriores)
  - Situação conjugal (C008)
  - Trabalho remunerado
  - Acesso a unidade de saúde

Variável resposta:
  - Pré-natal adequado (4 critérios compostos)
  - Instrumento: Índice de Kessner modificado + critérios Rede Cegonha
```

*Estudos F, G (ML — Mortalidade neonatal):*
```
Features do modelo (ordenadas por importância esperada via SHAP):
  - Peso ao nascer (contínua + categórica: EBPN/MBPN/BPN/normal)
  - Apgar 1º e 5º minutos
  - Idade gestacional (semanas)
  - Via de parto (urgência vs eletiva)
  - Número de consultas pré-natal
  - Raça/cor da mãe
  - Escolaridade materna
  - IDH municipal (linkage IBGE)
  - Macrorregião
  - Índice Kotelchuck (adequação pré-natal)
  - Paridade
  - Idade materna
  - Apresentação fetal (quando disponível)
  - Ano (tendência temporal)
```

*Estudos H, I, J (Transfer/Federated — DHS + SINASC):*
```
Features harmonizadas DHS ↔ SINASC:
  - Idade materna (v012 ↔ IDADEMAE)
  - Educação categorizada (v106 ↔ ESCMAE — recodificação validada)
  - Nº consultas pré-natal (m14 ↔ CONSULTAS)
  - Tipo de parto (m17 ↔ PARTO)
  - Paridade (v201 ↔ QTDFILVIVO)
  - Urbano/rural (v025 ↔ MUNRES_categoria)
  - Quintil riqueza / IDH proxy (v190 ↔ IDH municipal)
  - Local do parto (m15 ↔ CODESTAB tipo)
  - IMC/estado nutricional (v437/v438 ↔ quando disponível)
  
Features DHS-específicas (sem equivalente SINASC):
  - Distância ao serviço de saúde (v467)
  - Autonomia para decisões de saúde (v743)
  - Exposição a mídia (v157)
```

#### 2.5 Statistical Analysis

*Template para estudos A, E (Joinpoint + Poisson):*
```
1. Análise descritiva
   - Frequências absolutas e relativas por ano e grupo
   - Testes de tendência linear (p-trend)
   
2. Joinpoint Regression (Tendência temporal)
   - Software: Joinpoint Trend Analysis Software 5.0.2 (NCI)
   - Grid search: 0 a 3 joinpoints
   - Permutation test para identificação de pontos (p < 0.05)
   - Métricas: APC (Annual Percent Change) + IC 95% por segmento
   - AAPC (Average Annual Percent Change) período completo
   - Análise estratificada: região × setor × raça/cor
   
3. Regressão de Poisson (Fatores associados)
   - Variância robusta HC3 (Huber-White sandwich estimator)
   - Medida de efeito: Razão de Prevalência (RP) + IC 95%
   - Modelagem hierárquica em blocos:
     Modelo 1: variáveis individuais
     Modelo 2: + variáveis assistenciais  
     Modelo 3: + variáveis contextuais (modelo completo)
   - Termos de interação: exposição × raça/cor × região
   - Teste de Wald para interações (p < 0.05)
   
4. Decomposição de Oaxaca-Blinder
   - Decompõe diferença SUS vs suplementar em:
     a) Componente explicado (características)
     b) Componente não explicado (coeficientes/discriminação estrutural)
   
5. Análises de sensibilidade
   - Critérios alternativos de definição do desfecho
   - Exclusão de municípios com cobertura SINASC < 90%
   - Análise de dados completos vs imputação múltipla (MICE)
   
6. Software: Python 3.11 (statsmodels, pandas), R 4.3 (joinpoint)
7. Nível de significância: α = 0.05 (two-tailed)
```

*Template para estudos B, D (Linkage + Cox/Firth):*
```
1. Linkage probabilístico SINAN-SINASC
   - Algoritmo: recordlinkage (Python)
   - Bloqueio: ano de nascimento + município
   - Comparadores: nome da mãe (Jaro-Winkler ≥ 0.85) + DtNasc + município
   - Score mínimo para match: 2.5
   - Validação: amostra aleatória (N=500) revisada manualmente
   - Reportar: sensibilidade, especificidade, PPV da estratégia de linkage
   
2. Análise de sobrevivência (Estudo B — mortalidade neonatal)
   - Modelo de Cox com frailty (cluster por município)
   - Hazard Ratio (HR) + IC 95% e p-valor
   - Pressupostos: Schoenfeld residuals para proporcionalidade de hazard
   - Censura ao 28º dia de vida
   
3. Regressão de Firth (Estudo D — mortalidade materna)
   - Indicada para eventos raros (penalized likelihood)
   - Odds Ratio (OR) + IC 95% de perfil de verossimilhança
   - Risco Atribuível Populacional (PAR%) com IC 95% (bootstrap)
   
4. Análise de interação
   - Trimestre gestacional × severidade da dengue
   - RERI (Relative Excess Risk due to Interaction) para escala aditiva
   - AP (Attributable Proportion) e SI (Synergy Index)
```

*Template para estudo C (PNS — SEM):*
```
1. Análise exploratória com pesos amostrais complexos
   - svy commands equivalentes (Python: statsmodels complex survey)
   - Estratificação por macrorregião + tipo de domicílio
   
2. Structural Equation Modeling (SEM)
   - Software: semopy (Python) ou lavaan (R)
   - Estimador: WLSMV (ponderado, mínimos quadrados) para variáveis ordinais
   - Fit indices: CFI > 0.95, RMSEA < 0.06, SRMR < 0.08
   - Decomposição: efeitos diretos, indiretos e totais
   - Bootstrap para IC dos efeitos indiretos (N=5000 resamples)
   - Teste de invariância entre 2013 e 2019 (configural → métrico → escalar)
   
3. Regressão de Poisson para análise bivariada
   - Razão de Prevalência (RP) bruta e ajustada
   - IC 95% com variância robusta
```

*Templates ML (F, G, H, I, J) — ver AGENT_ML_SKILL.md*

#### 2.6 Automated Literature Review (AgentSLR Integration)
```
Para contextualização das lacunas e identificação de estudos similares,
utilizamos o pipeline AgentSLR (Padarha et al., 2026):

Bases consultadas: OpenAlex, PubMed, Europe PMC
Query booleana: [ver code/slr/01_search_retrieval.py]
Triagem abstract: modelo LLM com critérios estruturados
Triagem full-text: critérios mais rígidos (parâmetros quantitativos extraíveis)
Extração de dados: schema-constrained tool-calling
Síntese: iterative self-refinement (K=5)

Resultado: [N artigos identificados] → [N após deduplicação] → 
           [N após triagem abstract] → [N incluídos na síntese]
```

---

### 3. RESULTS (~1200 palavras + tabelas + figuras)

#### 3.1 Study Population (Tabela 1)
```
- N total, período, taxa de cobertura do banco
- Características descritivas por grupo principal
- Comparação das características entre grupos (p-valor)
- Taxa de dados ausentes por variável-chave
```

#### 3.2 Primary Outcome (Tabela 2)
```
- Prevalência/incidência por categoria principal
- Estratificação pelos modificadores de efeito
- Tendência temporal (se aplicável)
```

#### 3.3 Main Analysis (Tabela 3)
```
- Medidas de efeito brutas e ajustadas (RP, HR, OR)
- IC 95% e p-valores
- Modelos hierárquicos (1, 2, 3)
- Termos de interação significativos
```

#### 3.4 Secondary Analyses
```
- Análises de subgrupo pré-especificadas
- Decomposição (quando aplicável)
- Análise de equidade (fairness para ML)
```

#### 3.5 Sensitivity Analyses (Tabela S2, S3)
```
- Definições alternativas do desfecho
- Exclusão de grupos limítrofes
- Comparação dados completos vs imputados
- Resultados devem ser "substantivamente consistentes"
```

---

### 4. DISCUSSION (~1000 palavras)

**§1 — Principal findings** (~200 palavras)
- 3-4 achados principais em linguagem não-técnica
- Magnitude do efeito em contexto clínico/prático
- Resposta direta à pergunta de pesquisa

**§2 — Comparison with literature** (~300 palavras)
- Comparação com estudos identificados pelo AgentSLR
- Explicação de convergências e divergências
- Contribuição incremental deste estudo

**§3 — Biological/Social plausibility** (~150 palavras)
- Mecanismos que explicam os achados
- Evidência biológica, social ou sistêmica de suporte

**§4 — Public health implications** (~150 palavras)
- Implicações para políticas de saúde (SUS, MS, WHO)
- Quais grupos prioritários para intervenção
- Estimativa do impacto potencial se lacuna for abordada

**§5 — Strengths** (~100 palavras)
- Tamanho amostral (representatividade nacional)
- Dados administrativos de alta cobertura
- Inovação metodológica específica do estudo

**§6 — Limitations** (~200 palavras — MÍNIMO 4 limitações específicas)
```
Obrigatórias para cada estudo:

Todos os estudos SINASC/SIM:
✓ Subnotificação histórica (especialmente Norte/Nordeste pré-2015)
✓ Raça/cor autorreferida vs observada (inconsistência entre bancos)
✓ Desenho ecológico/transversal → causalidade não estabelecida
✓ Variáveis clínicas ausentes (IMC, comorbidades, tipo cesariana)

Estudos com linkage:
✓ Sensibilidade/especificidade do linkage < 100%
✓ Artigos não ligados podem ter perfil diferente (viés de linkage)

Estudos ML:
✓ Generalização para contextos não observados no treino
✓ Fairness: performance variável por subgrupo racial
✓ Ausência de variáveis clínicas importantes no SINASC

Estudos DHS:
✓ Gestação em meses (não semanas) → misclassification de prematuridade
✓ Recordatório materno (recall bias para nascimentos ≤5 anos)
✓ Open-access articles only (26% do corpus total — viés de publicação)
```

---

### 5. CONCLUSION (1 parágrafo, ~150 palavras)
- Resumo de 1-2 achados mais importantes
- Implicação prática mais urgente
- Direção para pesquisa futura
- NÃO repetir limitações aqui

---

### DECLARATIONS

```
Data availability: SINASC/SIM/SINAN/PNS — publicly available via DATASUS 
(https://datasus.saude.gov.br). DHS data available upon registration 
(https://dhsprogram.com). Analysis code: https://github.com/Audency/[repo]

Ethical approval: This study used only publicly available secondary data and 
was exempt from ethical review under Brazilian Resolution 510/2016, Article 1, 
Section III. For DHS data, approval obtained from DHS Program [reference].

Conflicts of interest: None declared.

Funding: [se aplicável]

Author contributions: AV: conceptualization, methodology, analysis, writing.
[outros autores]

Acknowledgements: The authors thank the Brazilian Ministry of Health (DATASUS) 
and the DHS Program for making the data publicly available.
```

---

### REFERENCES
- Formato: Vancouver numerado
- Máximo: 40-60 refs dependendo da revista
- Verificar todos os DOIs antes da submissão

---

### SUPPLEMENTARY MATERIAL

**Table S1** — Completeness of key variables by year and region
**Table S2** — Sensitivity analysis: alternative outcome definitions  
**Table S3** — Full model results (all covariates)
**Table S4** — Subgroup analyses (pre-specified)
**Figure S1** — STROBE/CONSORT flowchart
**Figure S2** — Sensitivity analysis plots
**Figure S3** — Missing data pattern (missingness map)
**Figure S4** — Model diagnostics (residuals, calibration)
**Supplementary Methods** — Detailed statistical methods + code snippets

---

## 📋 JOURNAL CASCADE (5+ revistas por estudo)

### Estudos A, E (Epidemiologia clássica — cesarianas)
```
1. Paediatric and Perinatal Epidemiology     IF 4.5   Prazo: 6-8 sem
2. BJOG                                       IF 5.8   Prazo: 8-10 sem
3. Birth                                      IF 3.5   Prazo: 6-8 sem
4. BMC Pregnancy and Childbirth               IF 3.1   Prazo: 4-6 sem
5. Cadernos de Saúde Pública (Qualis A1)      IF 2.8   Prazo: 8-12 sem
6. Epidemiol Serviços de Saúde                IF 1.9   Prazo: 6-8 sem
```

### Estudos B, D (Dengue + gravidez)
```
1. Lancet Regional Health Americas            IF 7.5   Prazo: 8-12 sem
2. Emerging Infectious Diseases               IF 9.0   Prazo: 8-10 sem
3. PLOS Neglected Tropical Diseases           IF 4.5   Prazo: 8-10 sem
4. Transactions Royal Society Trop Med Hyg    IF 3.8   Prazo: 6-8 sem
5. Scientific Reports                         IF 3.8   Prazo: 4-6 sem
6. BMC Infectious Diseases                    IF 3.4   Prazo: 4-6 sem
```

### Estudo C (Pré-natal + desigualdades)
```
1. International Journal for Equity in Health IF 4.5   Prazo: 6-8 sem
2. Reproductive Health                        IF 3.6   Prazo: 6-8 sem
3. Social Science & Medicine                  IF 5.4   Prazo: 8-12 sem
4. Health Policy and Planning                 IF 3.7   Prazo: 8-10 sem
5. Cadernos de Saúde Pública                  IF 2.8   Prazo: 8-12 sem
6. Ciência & Saúde Coletiva                   IF 2.0   Prazo: 6-8 sem
```

### Estudos F, G (Machine Learning Brasil)
```
1. PLOS Medicine                              IF 10.5  Prazo: 12-16 sem
2. Lancet Digital Health                      IF 23.8  Prazo: 8-12 sem  
3. npj Digital Medicine                       IF 12.0  Prazo: 8-12 sem
4. Journal of Biomedical Informatics          IF 5.1   Prazo: 8-10 sem
5. BMC Medical Informatics Decis Mak          IF 3.8   Prazo: 6-8 sem
6. Scientific Reports                         IF 3.8   Prazo: 4-6 sem
```

### Estudo H (Transfer Learning)
```
1. The Lancet Digital Health                  IF 23.8  Prazo: 10-14 sem
2. npj Digital Medicine                       IF 12.0  Prazo: 8-12 sem
3. PLOS Medicine                              IF 10.5  Prazo: 12-16 sem
4. Nature Communications                      IF 16.6  Prazo: 10-14 sem
5. Cell Reports Medicine                      IF 14.3  Prazo: 10-14 sem
6. JAMIA                                      IF 7.3   Prazo: 8-10 sem
```

### Estudos I, J (Federated Learning)
```
1. npj Digital Medicine                       IF 12.0  Prazo: 8-12 sem
2. Cell Reports Medicine                      IF 14.3  Prazo: 10-14 sem
3. The Lancet Digital Health                  IF 23.8  Prazo: 10-14 sem
4. Nature Communications                      IF 16.6  Prazo: 10-14 sem
5. Patterns (Cell Press)                      IF 8.0   Prazo: 8-10 sem
6. JAMIA                                      IF 7.3   Prazo: 8-10 sem
```

---

## 📊 CHECKLIST PRÉ-SUBMISSÃO

### STROBE (estudos observacionais)
- [ ] Flowchart com exclusões
- [ ] Tabela de características dos participantes
- [ ] Todas as medidas de efeito com IC 95%
- [ ] Análise de sensibilidade
- [ ] Dados ausentes reportados

### TRIPOD-AI (estudos ML)
- [ ] Fonte dos dados e período
- [ ] Definição do desfecho
- [ ] Participantes (inclusão/exclusão)
- [ ] Outcome blinding na validação
- [ ] Métricas de performance + calibração
- [ ] SHAP ou equivalente para interpretabilidade
- [ ] Análise de equidade por subgrupo

### PRISMA (revisão via AgentSLR)
- [ ] Flowchart PRISMA 2020
- [ ] Critérios de eligibilidade
- [ ] Fontes de informação
- [ ] Estratégia de busca completa (Suplementar)
- [ ] Risco de viés dos estudos incluídos

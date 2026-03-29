# 🤖 AgentSLR Skill — Automated Literature Review
# Baseado em: Padarha et al. (2026). AgentSLR. arXiv:2603.22327v1

## Pipeline de Revisão Automática (6 etapas)

### Etapa 1 — Article Search & Retrieval
```python
# code/slr/01_search_retrieval.py
"""
Consulta 3 bases bibliográficas:
- OpenAlex: api.openalex.org
- PubMed: eutils.ncbi.nlm.nih.gov
- Europe PMC: europepmc.org/RestfulWebService

Query booleana + deduplicação por DOI/PMID/título
Download PDF via Unpaywall API
"""

SEARCH_QUERY_TEMPLATE = """
({PATHOGEN_OR_TOPIC}) AND (
  (epidemiol* OR transmissi*) OR
  (model* NOT imag*) OR
  (mortality OR "case fatality" OR CFR OR morbidity) OR
  (incidence OR prevalence OR "time trend*") OR
  (risk factor* OR determinant*) OR
  (inequalit* OR disparit* OR equity)
) AND (Brazil OR Brasil OR "Sub-Saharan Africa" OR Africa)
"""

# Deduplicação em 5 níveis
DEDUP_LEVELS = ["DOI", "PMID", "PMCID", "OpenAlex_ID", "title+year"]
```

### Etapa 2 — Title & Abstract Screening
```python
# code/slr/02_abstract_screening.py
"""
Prompt estruturado (ScreenPrompt metodologia):
1. Objetivo do estudo
2. Critérios inclusão/exclusão
3. Chain-of-thought reasoning
4. Abstract do artigo
5. Formato de saída: <decision>INCLUDE/EXCLUDE</decision>

Recall priorizado sobre precisão (falsos negativos irrecuperáveis)
"""

INCLUSION_CRITERIA = [
    "Dados primários de saúde materno-infantil",
    "Brasil ou países africanos",
    "Desfechos: prematuridade, BPN, mortalidade neonatal/materna",
    "Estudo quantitativo com estimativas",
]

EXCLUSION_CRITERIA = [
    "Não inglês ou português",
    "Estudos in vitro apenas",
    "Revisões narrativas sem meta-análise",
    "N < 100 casos",
]
```

### Etapa 3 — PDF-to-Markdown
```python
# code/slr/03_pdf_ocr.py
"""
Conversão PDF → Markdown via OCR
Preserva: equações (LaTeX), tabelas (HTML), hierarquia de documento
API: mistral-ocr-2512 (ou open-weight HuggingFace)
"""
```

### Etapa 4 — Full-text Screening
```python
# code/slr/04_fulltext_screening.py
"""
Critérios mais rígidos que triagem de abstract
Requer: parâmetros quantitativos extraíveis
Exclui: revisões, meta-análises, N < 10 casos
"""
```

### Etapa 5 — Data Extraction (Agentic)
```python
# code/slr/05_data_extraction.py
"""
Multi-stage tool-calling com schema validation:
1. Flagging: identificar se artigo contém dado relevante
2. Count: quantos itens extrair
3. Extraction: extração campo a campo
4. Provenance: mapear extração → trecho do texto

Schema para estudos de saúde materno-infantil Brasil:
"""

EXTRACTION_SCHEMA = {
    "study_design": ["RCT", "cohort", "cross-sectional", "time-series", "ecological"],
    "population": {
        "country": str,
        "region": str,
        "n": int,
        "period": str,
        "race_ethnicity": bool,
    },
    "outcomes": {
        "preterm_birth": {"prevalence": float, "CI_95": list, "definition": str},
        "low_birth_weight": {"prevalence": float, "CI_95": list},
        "neonatal_mortality": {"rate_per_1000": float, "CI_95": list},
        "maternal_mortality": {"ratio_per_100k": float, "CI_95": list},
    },
    "exposures": {
        "cesarean_section": float,
        "prenatal_care": str,
        "dengue": bool,
        "race_color": str,
        "socioeconomic": str,
    },
    "methods": {
        "statistical": str,
        "confounders_adjusted": list,
        "software": str,
        "database": str,
    }
}
```

### Etapa 6 — Report Generation
```python
# code/slr/06_report_generation.py
"""
Síntese automática via LLM:
1. Deterministic: tabelas descritivas, figuras, estatísticas
2. Narrative: síntese LLM com iterative self-refinement (K=5)
3. Rubric-based critique (8 dimensões: fidelidade, completude, etc.)
4. Evidence-grounded revision (claims → citações)

Output: living systematic review em Markdown + PDF
"""

RUBRIC = {
    "data_fidelity": "Claims match extracted data; no invented statistics",
    "figure_presence": "All required figures and tables appear",
    "traceability": "Claims cite Figure X / Table Y / Dataset Statistics",
    "clarity": "Consistent terminology, minimal ambiguity",
    "completeness": "Covers major patterns in data",
    "interpretation_blocks": "AI interpretation in dedicated blockquotes",
    "formatting": "Valid Markdown, sensible figure layout",
    "gap_identification": "Explicitly identifies missing data and limitations",
}
```

## Tempo estimado por estudo
| Etapa | Humano | AgentSLR | Speedup |
|---|---|---|---|
| Busca + deduplicação | 8h | 1.6h | 5x |
| Triagem título/abstract | 114h | 1.6h | 71x |
| PDF → Markdown | 0h | 2.8h | — |
| Triagem texto completo | 73h | 0.6h | 118x |
| Extração de dados | 197h | 13.4h | 15x |
| **Total** | **392h** | **20h** | **~20x** |

## Nota sobre Claude (Importante)
Padarha et al. (2026) reportaram recusas de streaming com Claude Opus 4.5 e Sonnet 4.5
devido a filtros de conteúdo ativados por terminologia epidemiológica. 
**Solução:** Usar Claude Code (modo agent) que tem permissões expandidas para pesquisa legítima,
ou configurar system prompt explicitando contexto de saúde pública.

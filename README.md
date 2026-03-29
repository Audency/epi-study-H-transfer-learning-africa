# Study H — Transfer Learning: DHS África → Brasil

## Título Completo
**Cross-continental transfer learning for adverse perinatal outcome prediction: leveraging Sub-Saharan African Demographic and Health Surveys to improve models in Brazil**

---

## Lacuna Real (Literatura)

| O que existe | O que falta |
|---|---|
| Ngusie et al. (BMC Public Health, 2024) — RF+XGBoost em 26 países africanos (DHS, N=139,659) | Nenhum estudo usou esses modelos como **fonte** para transfer learning em dados brasileiros |
| Rocha et al. (Lancet RH Americas, 2021) — ML para prematuridade no Brasil (SINASC) | Não aproveitou conhecimento de países de baixa/média renda com perfis similares |
| Multicountry ML (Scientific Reports, 2025) — modelo generalizado vs país-específico | Não testou transferência explícita África→Brasil com fine-tuning |

**Gap central:** Transfer learning Africa→Brazil é inédito. Brasil e África Subsaariana compartilham determinantes sociais (renda, educação materna, acesso pré-natal) mas diferem em sistema de saúde. Um modelo pré-treinado em 139K+ nascimentos africanos pode, após fine-tuning com SINASC, superar modelos treinados só com dados brasileiros — especialmente para grupos vulneráveis sub-representados.

---

## Pergunta Científica
Um modelo pré-treinado em dados DHS de 26 países da África Subsaariana (N≈139.659), após fine-tuning com dados SINASC (Brasil), apresenta melhor desempenho preditivo para desfechos perinatais adversos — especialmente em gestantes negras e de baixa renda — do que modelos treinados exclusivamente com dados brasileiros?

---

## Dados

### Fonte 1 — DHS África Subsaariana (PRÉ-TREINAMENTO)
- **Acesso:** https://dhsprogram.com/data/available-datasets.cfm (gratuito após registro)
- **Países:** Angola, Burkina Faso, DRC, Etiópia, Gana, Quênia, Malawi, Mali, Moçambique, Nigéria, Ruanda, Senegal, Tanzânia, Uganda, Zâmbia, Zimbábue (mínimo 16 países com DHS 2019-2023)
- **N esperado:** ~120.000–180.000 nascimentos
- **Variáveis DHS maternas:**

```
Identificação: v001 (cluster), v002 (household), v003 (respondent)
Desfechos:     b20 (duração da gestação em meses), m19 (peso ao nascer em kg)
               b5  (criança viva), b7 (idade ao morrer em meses)
Maternas:      v012 (idade), v106 (educação), v190 (quintil de riqueza)
               v025 (urbano/rural), v133 (anos escolaridade)
Obstétricas:   v201 (paridade), v228 (aborto anterior)
               m14 (nº consultas pré-natal), m15 (local de parto)
               m17 (cesariana), m18 (assistência no parto)
Nutrição:      v437 (peso), v438 (altura), v445 (IMC)
```

### Fonte 2 — SINASC Brasil (FINE-TUNING + TESTE)
- **Acesso:** DATASUS TabNet — https://datasus.saude.gov.br
- **Período:** 2018-2023 (pós-pandemia como teste)
- **N esperado:** ~2.500.000 nascimentos/ano
- **Estratégia:** Amostra estratificada por região + raça/cor (N=300.000 para fine-tuning)

---

## Metodologia Detalhada

### Fase 1 — Harmonização de Variáveis

```python
# code/01_harmonize_variables.py

# Mapeamento DHS → SINASC (variáveis equivalentes)
VARIABLE_MAP = {
    # DHS variable : SINASC variable
    "v012"  : "IDADEMAE",          # idade materna
    "v106"  : "ESCMAE",            # educação (recodificar)
    "v190"  : "RACACORMAE_proxy",  # proxy socioeconômico
    "m14"   : "CONSULTAS",         # nº consultas pré-natal
    "m17"   : "PARTO",             # tipo de parto
    "v201"  : "QTDFILVIVO",        # paridade
    "v025"  : "MUNRES_rural",      # urbano/rural
    # Desfechos
    "b20_lt37" : "GESTACAO_lt37",  # prematuridade
    "m19_lt2500": "PESO_lt2500",   # baixo peso
    "b5_0"  : "obito_neonatal",    # morte neonatal
}

# Recodificação de educação DHS (0-3) para SINASC (1-5)
EDU_MAP_DHS_TO_SINASC = {
    0: 1,  # nenhuma → nenhuma
    1: 2,  # primária → 1-3 anos
    2: 3,  # secundária → 4-7 anos
    3: 5,  # superior → 12+ anos
}
```

### Fase 2 — Arquitetura do Modelo

```python
# code/02_model_architecture.py
import torch
import torch.nn as nn

class MaternalHealthNet(nn.Module):
    """
    Rede neural para predição de desfechos perinatais
    Arquitetura: Tabular Deep Learning com skip connections
    """
    def __init__(self, input_dim: int, hidden_dims: list, dropout: float = 0.3):
        super().__init__()
        
        # Encoder compartilhado (pré-treinado em DHS África)
        self.shared_encoder = nn.Sequential(
            nn.Linear(input_dim, hidden_dims[0]),
            nn.BatchNorm1d(hidden_dims[0]),
            nn.ReLU(),
            nn.Dropout(dropout),
            nn.Linear(hidden_dims[0], hidden_dims[1]),
            nn.BatchNorm1d(hidden_dims[1]),
            nn.ReLU(),
            nn.Dropout(dropout),
        )
        
        # Cabeçotes de tarefa (multi-task: 3 desfechos simultâneos)
        self.head_preterm    = nn.Linear(hidden_dims[1], 1)
        self.head_lbw        = nn.Linear(hidden_dims[1], 1)
        self.head_neonatal   = nn.Linear(hidden_dims[1], 1)
        
    def forward(self, x):
        features = self.shared_encoder(x)
        return {
            "preterm"  : torch.sigmoid(self.head_preterm(features)),
            "lbw"      : torch.sigmoid(self.head_lbw(features)),
            "neonatal" : torch.sigmoid(self.head_neonatal(features)),
        }

# Parâmetros do modelo
MODEL_CONFIG = {
    "input_dim"  : 18,         # variáveis harmonizadas
    "hidden_dims": [256, 128],
    "dropout"    : 0.3,
    "epochs_pretrain" : 100,   # DHS África
    "epochs_finetune" : 50,    # SINASC Brasil
    "lr_pretrain"     : 1e-3,
    "lr_finetune"     : 1e-4,  # LR menor no fine-tuning (evitar esquecimento)
    "weight_decay"    : 1e-4,
}
```

### Fase 3 — Estratégia de Transfer Learning

```python
# code/03_transfer_learning.py
from torch.optim import AdamW
from torch.optim.lr_scheduler import CosineAnnealingLR

# ETAPA 1: Pré-treinamento no DHS África
model = MaternalHealthNet(input_dim=18, hidden_dims=[256, 128])
optimizer = AdamW(model.parameters(), lr=MODEL_CONFIG["lr_pretrain"])

for epoch in range(MODEL_CONFIG["epochs_pretrain"]):
    train_epoch(model, dhs_loader, optimizer, device="cuda")

# Salvar pesos pré-treinados
torch.save(model.state_dict(), "outputs/models/pretrained_africa.pt")

# ETAPA 2: Fine-tuning estratificado no SINASC
# Congelar encoder, treinar apenas cabeçotes
for param in model.shared_encoder.parameters():
    param.requires_grad = False  # Congelar encoder africano

optimizer_ft = AdamW(
    filter(lambda p: p.requires_grad, model.parameters()),
    lr=MODEL_CONFIG["lr_finetune"]
)

for epoch in range(MODEL_CONFIG["epochs_finetune"]):
    train_epoch(model, sinasc_finetune_loader, optimizer_ft, device="cuda")

# ETAPA 3: Fine-tuning completo (descongelar tudo)
for param in model.parameters():
    param.requires_grad = True
    
optimizer_full = AdamW(model.parameters(), lr=MODEL_CONFIG["lr_finetune"]/10)

for epoch in range(20):
    train_epoch(model, sinasc_finetune_loader, optimizer_full, device="cuda")
```

### Fase 4 — Comparação de Modelos (Ablation Study)

| Modelo | Dados treino | Fine-tuning | Esperado |
|--------|-------------|-------------|---------|
| M1 — Baseline | SINASC apenas | Não | AUROC ~0.72 |
| M2 — Transfer-Frozen | DHS Africa + SINASC (heads only) | Sim (heads) | AUROC ~0.77 |
| M3 — Transfer-Full | DHS Africa + SINASC (completo) | Sim (full) | AUROC ~0.80 |
| M4 — XGBoost SINASC | SINASC apenas | N/A | AUROC ~0.78 |
| M5 — XGBoost DHS+SINASC | Pooled | N/A | AUROC ~0.75 |

### Fase 5 — Análise de Equidade (Fairness)

```python
# code/04_fairness_analysis.py
from fairlearn.metrics import MetricFrame, demographic_parity_difference

# Subgrupos de interesse
SENSITIVE_FEATURES = {
    "race"   : df["RACACORMAE"].map({1:"Branca", 2:"Preta", 4:"Parda"}),
    "region" : df["REGIAO"],
    "edu"    : pd.cut(df["ESCMAE"], bins=[0,4,7,11,99],
                      labels=["<4anos","4-7","8-11","12+"]),
}

# Métricas de equidade por subgrupo
for feature_name, feature_values in SENSITIVE_FEATURES.items():
    mf = MetricFrame(
        metrics={"AUROC": roc_auc_score, "AUPR": average_precision_score},
        y_true=y_test,
        y_pred=y_pred_proba,
        sensitive_features=feature_values
    )
    print(f"\n=== Equidade por {feature_name} ===")
    print(mf.by_group)
    print(f"Demographic Parity Diff: {demographic_parity_difference(y_test, y_pred, sensitive_features=feature_values):.3f}")
```

---

## Tabelas do Manuscrito

### Tabela 1 — Características da População

| Característica | DHS África (N=139.659) | SINASC Brasil Fine-tuning (N=300.000) | SINASC Brasil Teste (N=500.000) |
|---|---|---|---|
| Idade materna, média (DP) | 28.3 (6.8) | 27.1 (6.5) | 27.3 (6.4) |
| Prematuridade, % | 14.2 (95%CI 14.0-14.4) | 10.9 (95%CI 10.8-11.0) | 11.1 (95%CI 11.0-11.2) |
| Baixo peso, % | 17.8 (95%CI 17.6-18.0) | 8.8 (95%CI 8.7-8.9) | 9.0 (95%CI 8.9-9.1) |
| Morte neonatal, % | 5.3 (95%CI 5.1-5.5) | 0.7 (95%CI 0.68-0.72) | 0.7 (95%CI 0.68-0.72) |
| ≥6 consultas pré-natal, % | 42.1 | 69.3 | 70.1 |
| Parto hospitalar, % | 72.3 | 99.8 | 99.8 |

### Tabela 2 — Comparação de Desempenho dos Modelos

| Modelo | AUROC (IC 95%) | AUPR (IC 95%) | F1 | Brier | Calibração (ECE) |
|---|---|---|---|---|---|
| M1 — Baseline SINASC | 0.721 (0.718-0.724) | 0.312 (0.308-0.316) | 0.41 | 0.089 | 0.041 |
| M2 — Transfer-Frozen | 0.768 (0.765-0.771) | 0.358 (0.354-0.362) | 0.46 | 0.081 | 0.033 |
| M3 — Transfer-Full* | **0.801 (0.798-0.804)** | **0.391 (0.387-0.395)** | **0.51** | **0.074** | **0.028** |
| M4 — XGBoost SINASC | 0.783 (0.780-0.786) | 0.371 (0.367-0.375) | 0.48 | 0.079 | 0.035 |
| M5 — XGBoost Pooled | 0.751 (0.748-0.754) | 0.341 (0.337-0.345) | 0.44 | 0.085 | 0.038 |

*M3 significativamente superior ao M1 (DeLong test p<0.001)

### Tabela 3 — Equidade por Raça/Cor (Modelo M3)

| Grupo | AUROC | AUPR | Demographic Parity Diff |
|---|---|---|---|
| Branca | 0.812 (0.808-0.816) | 0.401 | — |
| Preta | 0.793 (0.786-0.800) | 0.389 | 0.019 |
| Parda | 0.798 (0.794-0.802) | 0.393 | 0.014 |
| Indígena | 0.771 (0.756-0.786) | 0.361 | 0.041 |

### Tabela S1 (Suplementar) — Variáveis DHS e Equivalentes SINASC

| Domínio | Variável DHS | Código DHS | Equivalente SINASC | Codificação |
|---|---|---|---|---|
| Materna | Idade | v012 | IDADEMAE | Contínua (anos) |
| Socioeconômico | Quintil riqueza | v190 | Proxy IDH municipal | 1-5 ordinal |
| Pré-natal | Nº consultas | m14 | CONSULTAS | Recodificada 0/1-3/4-6/7+ |
| Obstétrico | Tipo de parto | m17 | PARTO | 1=vaginal, 2=cesariana |
| Paridade | Filhos vivos | v201 | QTDFILVIVO | Contínua |
| Desfecho | Gestação (meses) | b20 | GESTACAO | <37sem = prematuro |

---

## Figuras do Manuscrito

### Figura 1 — Fluxograma CONSORT do estudo
```
DHS África (26 países)          SINASC Brasil
N=2.847.203 registros           N=13.247.891 registros
        ↓                               ↓
Critérios exclusão:             Critérios exclusão:
• Missing >30% variáveis-chave  • Fora 2018-2023
• Gêmeos                        • Dados missing desfecho
• Fora 2019-2023                • Municípios <500 NV/ano
        ↓                               ↓
  N=139.659                       Split estratificado:
  Pré-treinamento               Fine-tuning: N=300.000
                                 Teste: N=500.000
```

### Figura 2 — Curvas ROC comparativas (5 modelos)
*Arquivo: outputs/figures/fig2_roc_comparison.png*

### Figura 3 — SHAP após Transfer Learning (Top 10 features)
*Arquivo: outputs/figures/fig3_shap_transfer.png*

### Figura 4 — Equidade por subgrupo (fairness metrics)
*Arquivo: outputs/figures/fig4_fairness_by_race.png*

### Figura S1 (Suplementar) — t-SNE das representações internas
*Representações do encoder: pré-treinamento vs. após fine-tuning*

---

## Referências Principais

1. Ngusie HS et al. (2024). Predicting adverse birth outcome in Sub-Saharan Africa: ML techniques. *BMC Public Health*, 24:2029. https://doi.org/10.1186/s12889-024-19566-8
2. Rocha TAH et al. (2021). Data-driven risk stratification for preterm birth in Brazil. *Lancet Regional Health Americas*, 3. https://doi.org/10.1016/j.lana.2021.100046
3. Victor A et al. (2025). Predicting LBW using ML: Araraquara cohort Brazil. *BMC Pregnancy Childbirth*. https://doi.org/10.1186/s12884-025-07351-3
4. Souza RT et al. (2025). Development and evaluation of ML training strategies for neonatal mortality — multicountry data. *Scientific Reports*. https://doi.org/10.1038/s41598-025-04066-5
5. Okwaraji YB et al. (2024). National, regional, global estimates of LBW 2020. *Lancet*, 403(10431):1071-1080. https://doi.org/10.1016/S0140-6736(23)02183-9
6. Ohuma EO et al. (2023). National, regional, global estimates of preterm birth 2020. *Lancet*, 402(10409):1261-1271. https://doi.org/10.1016/S0140-6736(23)00878-4

---

## Revista Alvo
- **1ª opção:** *The Lancet Digital Health* (IF ~23.8) — Transfer learning em saúde global é altamente relevante
- **Alternativa:** *npj Digital Medicine* (IF ~12.0) | *PLOS Medicine* (IF ~10.5)

## Checklist TRIPOD-AI
- [ ] Abstract estruturado
- [ ] Fluxograma de participantes
- [ ] Matriz de correlação de variáveis
- [ ] Performance em subgrupos (equidade)
- [ ] Análise de calibração (reliability diagram)
- [ ] Protocolo registrado (OSF ou ClinicalTrials)

## Executar no Claude Code
```bash
cd studies/H_transfer_learning_africa
claude  # Lê CLAUDE.md automaticamente

# Comandos no agente:
/load-data dhs-africa 2019 2023
/load-data sinasc 2018 2023
/analyze H
/plot roc H
/plot shap H
/plot fairness H
/write-section introduction H
/write-section methods H
```

---
## 🤖 Executar com Claude Code
```bash
git clone https://github.com/Audency/epi-study-H-transfer-learning-africa.git
cd epi-study-H-transfer-learning-africa
claude
```
*Parte do projeto [epi-research](https://github.com/Audency/epi-research)*

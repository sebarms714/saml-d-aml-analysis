# SAML-D — Análisis Forense AML con SQL
### Detección de Lavado de Dinero mediante SQL, Análisis de Redes y Machine Learning

**Autor:** Sebastián Ramos  
**Especialización:** Data Science · Forensia Financiera · Análisis AML  
**Forma de trabajo:** Consultor freelance independiente  
**GitHub:** https://github.com/sebarms714/saml-d-aml-analysis

---

## Descripción del Proyecto

Este proyecto aplica SQL forense, análisis de redes y machine learning para detectar patrones de lavado de dinero en el dataset SAML-D — uno de los datasets AML más completos disponibles públicamente, con 28 tipologías de lavado documentadas.

La metodología combina análisis exploratorio desde perspectiva forense, construcción de flags de riesgo graduadas y modelado predictivo, logrando una **reducción del 98.8% en fraudes no detectados** respecto al baseline.

---

## Dataset

| Atributo | Valor |
|---|---|
| Fuente | [SAML-D — Kaggle](https://www.kaggle.com/datasets/goyaladi/saml-d) |
| Registros totales | 9.5 millones de transacciones |
| Tipologías AML | 28 (11 normales + 17 sospechosas) |
| Tasa de lavado | 0.1039% |
| Período | Octubre 2022 — Junio 2023 |

---

## Estructura del Proyecto

```
saml-d-aml-analysis/
├── README.md                    # Este archivo (español)
├── README_EN.md                 # Versión en inglés
├── SAML_AML_Forense.ipynb       # Notebook análisis completo
├── SAML-D.csv                   # Dataset (descargar de Kaggle)
├── saml_forense.db              # Base SQLite generada
├── technical_report_SAML.md     # Documentación técnica (español)
├── technical_report_SAML_EN.md  # Documentación técnica (inglés)
├── informe_ejecutivo_SAML.pdf   # Informe ejecutivo (español)
├── executive_report_SAML.pdf    # Informe ejecutivo (inglés)
├── requirements.txt             # Dependencias del proyecto
├── .gitignore                   # Archivos excluidos de git
└── visualizations/
    ├── viz_saml_montos_v2.png
    ├── viz_saml_frecuencia_v2.png
    ├── viz_saml_montos_frecuencia_v2.png
    └── viz_saml_grafo_paises.png
```

---

## Cómo reproducir

### 1. Clonar repositorio
```bash
git clone https://github.com/sebarms714/saml-d-aml-analysis.git
cd saml-d-aml-analysis
```

### 2. Instalar dependencias
```bash
pip install -r requirements.txt
```

### 3. Descargar dataset
- Ir a [Kaggle SAML-D](https://www.kaggle.com/datasets/goyaladi/saml-d)
- Descargar `SAML-D.csv` y colocar en raíz del proyecto
- El notebook cargará automáticamente

### 4. Ejecutar análisis
```bash
jupyter notebook SAML_AML_Forense.ipynb
```

---

## Estrategia de Análisis

**Partición:** Muestra balanceada de 19.746 registros (9.873 sospechosos + 9.873 legítimos) para análisis exploratorio. Modelo final entrenado sobre la muestra completa.

**Metodología:** Hipótesis antes que datos — cada query SQL responde una pregunta forense específica antes de construir features para el modelo.

---

## 14 Hallazgos Forenses

| # | Hallazgo | Evidencia |
|---|---|---|
| H1 | Structuring domina los patrones sospechosos | 1.870 txns (9.47%) |
| H2 | Fraude imita montos legítimos en rango central | Mediana 5.322 vs 6.238 — diferencia <15% |
| H3 | Bimodalidad de montos — dos regímenes | Régimen bajo imita lo normal; régimen alto +8.900% |
| H4 | Ciclo completo de lavado trazado | Cash Deposit → Cross-border → Cash Withdrawal |
| H5 | Bimodalidad de frecuencia | Cuentas mula (1 txn) vs nodos activos (máx 37) |
| H6 | Structuring confirmado visualmente | Mediana 176 USD en cuentas con 21+ transacciones |
| H7 | UK como hub central de la red | 9.253 fraudes como origen (93.7% del total) |
| H8 | Layering geográfico — fricción bancaria como evasión | Morocco, Nigeria, Albania como receptores principales |
| H9 | Conversión de moneda — dos perfiles de operador | 76.99% tasa con conversión vs 41.45% sin |
| H10 | Medianas similares independientemente del método de pago | Rango 140–6.904 USD con conversión |
| H11 | Smurfing confirmado | 473 cuentas fantasma vs 15 nodos acumulación |
| H12 | Rutas: limitación de muestra documentada | Sin conexión directa en muestra balanceada |
| H13 | Pico de fraude a las 07:00 | 60.82% tasa horaria — posible automatización |
| H14 | Miércoles y domingo con mayores montos promedio | 62.094 y 53.639 USD respectivamente |

---

## Flags de Riesgo Construidas

| Flag | Tipo | Descripción |
|---|---|---|
| score_comportamental | Graduado 0–1 | Monto + Frecuencia + Tipología combinados |
| flag_tipo_pago | Binaria | Cash Deposit / Withdrawal / Cross-border |
| flag_conversion | Binaria | Conversión de moneda entre origen y destino |
| flag_geografica | Graduada 0–1 | País origen + destino con bonus por combinación |
| score_total | Graduado 0–1 | Score final ponderado (umbral 0.3 seleccionado) |

---

## Resultados del Modelo

| Modelo | AUC-ROC | Precisión | Recall | F1 | FN | FP |
|---|---|---|---|---|---|---|
| RF Baseline | 0.8650 | 0.7679 | 0.7858 | 0.7768 | 423 | 469 |
| RF + Forenses | 0.9996 | 0.9924 | 0.9944 | 0.9934 | 11 | 15 |
| **XGBoost + Forenses** | **0.9999** | **0.9934** | **0.9975** | **0.9955** | **5** | **13** |

**Modelo seleccionado: XGBoost + Features Forenses**

Mejora sobre baseline:
- FN: 423 → 5 — **reducción del 98.8%**
- FP: 469 → 13 — **reducción del 97.2%**
- Recall: 0.7858 → 0.9975 — **+21.2 puntos porcentuales**

---

## Análisis de Red — Topología de Estrella

18 países como nodos, 34 flujos como aristas. UK opera como hub central con centralidad 2.0 — envía hacia todos los demás nodos. Morocco, Nigeria y Albania como receptores principales con tasa de fraude superior al 86%.

---

## Limitaciones

| Limitación | Impacto |
|---|---|
| Muestra balanceada 50/50 | Tasas horarias y diarias distorsionadas |
| Sin historial completo por cuenta | Rutas de lavado no rastreables completamente |
| Dataset sintético | Patrones más simples que fraude real |
| Ventana temporal limitada | Ciclos de extracción diferida no observables |

---

## Tecnologías

- **Python 3.14** · pandas · numpy · scikit-learn · XGBoost
- **SQLite** · NetworkX · matplotlib · seaborn
- **Anaconda** · VS Code · Jupyter Notebooks

---

## Contacto

**Sebastián Ramos**  
*Data Scientist · Especialización en Forensia Financiera y Detección de Fraude AML*  
📧 ramos.sebastian.ar@gmail.com  
🔗 GitHub: https://github.com/sebarms714  
🔗 LinkedIn: [Tu perfil LinkedIn]

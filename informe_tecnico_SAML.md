# Informe Técnico
## SAML-D — Análisis Forense AML con SQL
### Detección de Lavado de Dinero mediante SQL, Análisis de Redes y Machine Learning

**Autor:** Sebastián Ramos
**Especialización:** Data Science · Forensia Financiera · Análisis AML

---

## 1. Planteamiento del Problema

El lavado de dinero representa uno de los desafíos más complejos para los sistemas de detección automatizada. Con una tasa real del 0.1039%, los patrones fraudulentos están diseñados deliberadamente para imitar el comportamiento legítimo — haciendo que los sistemas de reglas basados en umbrales sean insuficientes por sí solos.

Este análisis demuestra que el enfoque forense — construir features desde el entendimiento del dominio antes de aplicar modelos — supera ampliamente al modelado estadístico sin contexto. La reducción del 98.8% en falsos negativos respecto al baseline confirma que el conocimiento del comportamiento criminal es el diferenciador real.

---

## 2. Dataset

**Fuente:** SAML-D — Synthetic AML Dataset (Oztas et al., IEEE ICEBE 2023)

| Atributo | Valor |
|---|---|
| Registros totales | 9.500.000 |
| Tasa de lavado | 0.1039% |
| Tipologías AML | 28 (11 normales + 17 sospechosas) |
| Período | Octubre 2022 — Junio 2023 |
| Valores nulos | 0 |

### Muestra de Trabajo

Muestra balanceada de **19.746 registros** (9.873 sospechosos + 9.873 legítimos) para análisis exploratorio y construcción de features. La muestra balanceada permite comparar directamente patrones legítimos vs sospechosos sin que el desbalance extreme distorsione el análisis.

**Limitación metodológica:** las tasas porcentuales del análisis temporal están distorsionadas por el balance artificial. En producción los umbrales se calibrarían sobre el dataset completo sin balancear.

---

## 3. Metodología

**Principio rector:** hipótesis antes que datos. Cada query SQL responde una pregunta forense específica. Los features del modelo se derivan de los hallazgos, no de exploración estadística ciega.

**Flujo de trabajo:**
1. Carga por chunks para manejo eficiente de 972MB
2. Creación de base SQLite para queries estructuradas
3. Análisis exploratorio forense con 9 dimensiones
4. Construcción de flags graduadas desde hallazgos
5. Modelado comparativo: baseline vs features forenses

---

## 4. Análisis Exploratorio — 14 Hallazgos

### 4.1 Tipologías de Lavado

| Tipología | Conteo | % del total |
|---|---|---|
| Structuring | 1.870 | 9.47% |
| Cash_Withdrawal | 1.334 | 6.76% |
| Deposit-Send | 945 | 4.79% |
| Smurfing | 932 | 4.72% |
| Layered_Fan_In | 656 | 3.32% |

**H1:** Structuring domina por diseño — cada operación individual es pequeña e inocente. La frecuencia es la firma, no el monto.

### 4.2 Análisis de Montos

| | Legítimo | Sospechoso |
|---|---|---|
| Mínimo | 9.02 | 15.82 |
| Mediana | 6.238 | 5.322 |
| Promedio | 8.514 | 40.587 |
| Máximo | 535.911 | 12.618.498 |

**H2:** Mediana sospechosa (5.322) casi idéntica a legítima (6.238) — diferencia menor al 15%. Promedio sesgado por outliers extremos.

**H3:** Bimodalidad de regímenes — régimen bajo (0–10K) imita lo legítimo; régimen alto (+500K) supera en 8.900% al legítimo.

### 4.3 Tipos de Pago por Régimen

| Tipo | Tasa Bajo (0–25K) | Tasa Alto (+25K) |
|---|---|---|
| Cash Deposit | 86.49% | 100.00% |
| Cash Withdrawal | 81.24% | — |
| Cross-border | 72.87% | 83.67% |
| ACH | 32.75% | 65.48% |

**H4:** Ciclo completo trazado — Cash Deposit (colocación) → Cross-border (layering) → Cash Withdrawal (integración).

### 4.4 Análisis de Frecuencia

- Promedio: 1 transacción por cuenta
- Máximo: 37 transacciones
- Cuenta más activa: mediana 172 USD en 37 txns — structuring deliberado

**H5:** Bimodalidad de frecuencia — cuentas mula de único uso coexisten con nodos de alta actividad.

**H6:** A mayor frecuencia, menor mediana de monto. Segmento 21+ txn: mediana 176 USD. Structuring visualmente confirmado.

### 4.5 Análisis Geográfico

**Países origen por fraudes absolutos:**
- UK: 9.253 (93.7% del total)
- Morocco: 55, Italy: 45, Mexico: 44

**Países destino principales:**
- Morocco: 253 (86.64% tasa interna)
- Nigeria: 251 (86.25%)
- Albania: 235 (88.01%)

**H7:** UK como hub central con centralidad de red 2.0 — topología de estrella confirmada.

**H8:** Morocco, Nigeria y Albania no son paraísos fiscales clásicos sino jurisdicciones con infraestructura bancaria menos optimizada — mayor tiempo de procesamiento como ventaja táctica para el lavado.

### 4.6 Conversión de Moneda

| | Con conversión | Sin conversión |
|---|---|---|
| Tasa de fraude | 76.99% | 41.45% |
| Total txns | 4.750 | 14.996 |
| Monto total fraude | 76.125.652 | 324.596.383 |

**H9:** Dos perfiles de operador — conservador (con conversión, menor volumen, más complejo) y agresivo (sin conversión, mayor volumen, ciclo más corto).

**H10:** Medianas similares en todos los tipos de pago con conversión (140–6.904 USD) — el fraude imita montos normales independientemente del método.

### 4.7 Rutas de Lavado

- Cuentas fantasma de entrada identificadas: 473
- Nodos de acumulación identificados: 15
- Conexión directa entre nodos: 0

**H11:** Más entradas que salidas — firma de smurfing. 473 cuentas fantasma convergiendo hacia 15 nodos acumuladores.

**H12:** Sin conexión directa entre nodos en la muestra balanceada. Limitación documentada — las conexiones entre capas requieren el dataset completo de 9.5M transacciones.

### 4.8 Patrones Temporales

**Horario:**
- Pico de actividad fraudulenta a las 07:00 (60.82%)
- Madrugada 04:00: monto promedio más alto (33.244 USD)
- Volumen bajo entre 20:00 y 06:00 con transacciones de mayor valor

**Día de semana:**
- Miércoles: monto promedio 62.094 USD
- Domingo: monto promedio 53.639 USD
- Sábado: tasa más baja (48.14%) pero montos elevados

**H13/H14:** Patrones temporales con limitación metodológica por muestra balanceada. Hallazgos de horario y día válidos en términos relativos.

---

## 5. Construcción de Flags y Score de Riesgo

### 5.1 Score Comportamental (0 a 1)

Combina monto, frecuencia y tipología de forma acumulativa:

| Condición | Score |
|---|---|
| Solo monto > 25K | 0.10 |
| Solo frecuencia > 7 | 0.50 |
| Solo tipología sospechosa | 0.40 |
| Monto + Frecuencia | 0.60 |
| Frecuencia + Tipología | 0.90 |
| Monto + Tipología | 0.50 |
| Las tres condiciones | 1.00 |

### 5.2 Flag Tipo de Pago (Binaria 0/1)

Cash Deposit, Cash Withdrawal o Cross-border → 1

### 5.3 Flag Conversión (Binaria 0/1)

Payment_currency ≠ Received_currency → 1

### 5.4 Flag Geográfica (Graduada 0 a 1)

Pesos basados en % del total de fraudes por país:

**Destinos principales:**
- Morocco, Nigeria, Albania → 0.85
- Mexico, UAE, Turkey, Pakistan → 0.75
- Austria, Netherlands, India, Italy → 0.60
- Alemania, USA, España, Japón → 0.40

**Bonus:** +0.15 si origen Y destino son de alto riesgo (máximo 1.0)

### 5.5 Score Total Ponderado

| Componente | Peso |
|---|---|
| score_comportamental | 40% |
| flag_tipo_pago | 20% |
| flag_conversion | 15% |
| flag_geografica | 25% |

### 5.6 Distribución por Umbral

| Umbral | Alertas | TP | FP | FN | Precisión | Recall |
|---|---|---|---|---|---|---|
| 0.3 | 11.349 | 9.641 | 1.708 | 232 | 85.0% | 97.7% |
| 0.5 | 7.074 | 6.142 | 932 | 3.731 | 86.8% | 62.2% |
| 0.6 | 4.688 | 4.556 | 132 | 5.317 | 97.2% | 46.1% |
| 0.7 | 3.933 | 3.933 | 0 | 5.940 | 100.0% | 39.8% |

**Umbral seleccionado: 0.3** — criterio de compliance: minimizar FN sobre FP.

---

## 6. Modelado

### 6.1 División Train/Test

| Conjunto | Registros | Fraudes |
|---|---|---|
| Entrenamiento (80%) | 15.796 | 1.580 |
| Test (20%) | 3.950 | 1.975 |

### 6.2 Comparación de Modelos

| Modelo | AUC-ROC | Precisión | Recall | F1 | FN | FP |
|---|---|---|---|---|---|---|
| RF Baseline | 0.8650 | 0.7679 | 0.7858 | 0.7768 | 423 | 469 |
| RF + Forenses | 0.9996 | 0.9924 | 0.9944 | 0.9934 | 11 | 15 |
| **XGBoost + Forenses** | **0.9999** | **0.9934** | **0.9975** | **0.9955** | **5** | **13** |

### 6.3 Modelo Seleccionado: XGBoost + Features Forenses

**Justificación:**
- 98.8% de reducción en FN (423 → 5)
- 97.2% de reducción en FP (469 → 13)
- En compliance bancario el costo de un FN supera el de un FP — prioridad absoluta en minimizar fraudes no detectados
- Los 13 FP representan investigaciones adicionales manejables en producción

---

## 7. Limitaciones

| Limitación | Descripción | Impacto |
|---|---|---|
| Muestra balanceada | 50/50 artificial distorsiona tasas | Umbrales requieren recalibración en producción |
| Sin historial por cuenta | No se pueden rastrear rutas completas | Conexiones entre capas no detectables |
| Dataset sintético | Patrones más simples que fraude real | Modelo puede tener menor rendimiento en producción |
| Ventana temporal | Sin vista de ciclos completos | Extracción diferida no observable |

---

## 8. Trabajo Futuro

- Análisis con dataset completo (9.5M txns) para rastreo de rutas
- Calibración de umbrales sin muestra balanceada
- Análisis de grafos a nivel de cuenta individual
- Validación con datos reales de institución financiera
- Integración con sistema TMS en producción

---

## 9. Tecnologías

- Python 3.14 · pandas · numpy · scikit-learn 1.8.0 · XGBoost 3.0.1
- SQLite · NetworkX 3.6.1 · matplotlib
- Anaconda · VS Code · Jupyter Notebooks

---

**Sebastián Ramos**
*Data Scientist · Especialización en Forensia Financiera y Detección de Fraude*
*Metodología: Análisis forense primero — razonamiento de dominio antes que exploración estadística*

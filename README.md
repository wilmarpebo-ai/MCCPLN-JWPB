# Fase 4 - Diseño y Construcción de Dashboard de Inteligencia de Negocios

**Curso:** Métodos Cuantitativos y Cualitativos para los Negocios (Código: 107071)  
**Programa:** Maestría en Administración de las Organizaciones  
**Institución:** Universidad Nacional Abierta y a Distancia (UNAD) — Escuela de Ciencias Administrativas, Contables, Económicas y de Negocios (ECACEN)  
**Presentado por:** José Wilmar Peralta Bonilla  
**Tutor:** Yeime Leandro Muñoz Serna  
**Fecha:** Diciembre de 2026  
**Repositorio:** `wilmarpebo-ai/MCCPLN-JWPB`

---

## 1. Introducción

En el entorno organizacional contemporáneo, caracterizado por una alta volatilidad competitiva y una expansión exponencial de datos estructurados y no estructurados, la toma de decisiones directivas exige trascender los esquemas tradicionales de reporte descriptivo. La inteligencia estratégica de negocio responde a este desafío mediante la convergencia de métodos cuantitativos y cualitativos capaces de transformar grandes volúmenes de información científica, sectorial y operativa en conocimiento accionable.

El presente proyecto corresponde al desarrollo individual e integral de la **Fase 4: Diseño y construcción de dashboard de inteligencia de negocios**, evaluación final del curso *Métodos Cuantitativos y Cualitativos para los Negocios (107071)* de la UNAD. Metodológicamente, el estudio sigue un flujo de trabajo analítico secuencial y reproducible sobre Jupyter Notebook (Google Colab) y GitHub que articula mapeo cienciométrico con `bibliometrix`, análisis de sentimientos mediante Procesamiento de Lenguaje Natural (NLP con BERT multilingüe), modelado estocástico de series temporales con Funciones de Densidad de Probabilidad (PDF) y algoritmos de Machine Learning (ML), culminando en un dashboard dinámico asistido por un Gran Modelo de Lenguaje (LLM) y un sistema de Indicadores Clave de Desempeño (KPIs) para fundamentar decisiones gerenciales en el Sistema General de Seguridad Social en Salud (SGSSS) de Colombia.

---

## 2. Justificación

La realización de este estudio responde a la necesidad crítica que enfrentan las organizaciones del sector salud y aseguramiento de superar los reportes retrospectivos aislados para consolidar sistemas de inteligencia estratégica capaces de anticipar tendencias sectoriales y mitigar riesgos actuariales y operativos:

- **Pertinencia teórico-metodológica:** Articula sinérgicamente cinco pilares analíticos sobre una misma problemática de negocio: bibliometría (`bibliometrix`) para cartografiar la estructura intelectual, conceptual y social del conocimiento (Aria & Cuccurullo, 2022); NLP para extraer polaridad semántica de textos científicos no estructurados; Funciones de Densidad de Probabilidad (PDF) y Machine Learning (ML) para cuantificar la incertidumbre y proyectar escenarios futuros (Raschka et al., 2023; Zhang et al., 2023); y Grandes Modelos de Lenguaje (LLM) para generar narrativas explicativas automatizadas sobre visualizaciones complejas (Hoque & Islam, 2024).
- **Rigor técnico y reproducibilidad:** La ejecución completa del flujo en cuadernos computacionales interactivos (Project Jupyter, s. f.) gestionados con control de versiones distribuido en GitHub (Microsoft, s. f.) garantiza la trazabilidad del código, la auditabilidad de los modelos y la transparencia metodológica.
- **Impacto organizacional y académico:** La traducción de los hallazgos empíricos en estrategias diferenciadas por nivel de gobernanza y 12 KPIs auditables demuestra el dominio integral del ciclo de vida de la analítica avanzada aplicada a la dirección de organizaciones modernas.

---

## 3. Objetivos

### Objetivo General

Diseñar y construir un dashboard dinámico de inteligencia estratégica de negocios en un entorno analítico reproducible (Jupyter Notebook y GitHub) que integre análisis bibliométrico, procesamiento de lenguaje natural, modelado estocástico mediante funciones de densidad de probabilidad, algoritmos de Machine Learning y grandes modelos de lenguaje, con el fin de identificar tendencias sectoriales, diagnosticar percepciones críticas y fundamentar la toma de decisiones estratégicas.

### Objetivos Específicos

1. **Fundamentación teórica:** Sustentar teórica y metodológicamente los pilares de la inteligencia estratégica de negocio —bibliometría (`bibliometrix`), Procesamiento de Lenguaje Natural (NLP), Funciones de Densidad de Probabilidad (PDF), aprendizaje automático (ML) y Grandes Modelos de Lenguaje (LLM)— mediante una revisión crítica de la literatura especializada del curso.
2. **Arquitectura reproducible:** Configurar un entorno de trabajo reproducible en Jupyter Notebook respaldado por un repositorio público con control de versiones y documentación técnica (`README.md`) en GitHub, garantizando la trazabilidad en la ingesta y depuración de datos.
3. **Mapeo cienciométrico y análisis de sentimientos:** Ejecutar un análisis bibliométrico con `bibliometrix` y un análisis de sentimientos mediante NLP sobre los resúmenes documentales, identificando la estructura intelectual y conceptual del campo de estudio así como la polaridad temática frente al problema empresarial.
4. **Modelado estocástico y predictivo:** Modelar la serie temporal del crecimiento de publicaciones y proyectar escenarios futuros mediante el ajuste estadístico de Funciones de Densidad de Probabilidad (PDF) y algoritmos predictivos de Machine Learning (ML).
5. **Dashboard interactivo y gobernanza estratégica:** Construir un dashboard dinámico con narrativas interpretativas generadas automáticamente por un LLM sobre las visualizaciones obtenidas, formulando estrategias de negocio concretas y sus respectivos Indicadores Clave de Desempeño (KPIs).

---

## 4. Desarrollo Metodológico por Pasos (Pasos 1 al 10)

### Paso 1: Revisión Bibliográfica y Fundamentación Teórica

La inteligencia estratégica de negocio evoluciona desde el Business Intelligence (BI) descriptivo tradicional hacia un enfoque prospectivo y anticipatorio sustentado en cinco pilares científicos y una infraestructura reproducible:

- **Bibliometría (`bibliometrix`):** Aplicación de métodos matemáticos y estadísticos en R sobre metadatos indexados (Scopus) para cartografiar la **estructura intelectual** (autores seminales, fuentes núcleo bajo la Ley de Bradford, productividad según la Ley de Lotka y redes de cocitación), la **estructura conceptual** (co-ocurrencia de palabras clave y diagramas estratégicos de centralidad frente a densidad) y la **estructura social** (redes de coautoría institucional e internacional) (Aria & Cuccurullo, 2022).
- **Natural Language Processing (NLP) y NLG:** Técnicas computacionales para extraer polaridad emocional, tópicos latentes y entidades de corpus no estructurados, articuladas con la Generación de Lenguaje Natural (NLG) aplicada a visualizaciones mediante extracción de características gráficas, planificación comunicativa y realización superficial del texto (Hoque & Islam, 2024).
- **Funciones de Densidad de Probabilidad (PDF):** Caracterización matemática de variables aleatorias continuas $X$ mediante la integral definida bajo la curva de densidad $P(a \le X \le b) = \int_a^b f(x)\,dx$, cumpliendo no negatividad ($f(x) \ge 0$) y normalización unitaria ($\int_{-\infty}^{\infty} f(x)\,dx = 1$), con especial énfasis en la distribución gaussiana $f(x) = [1 / (\sigma\sqrt{2\pi})] \cdot \exp(-\frac{1}{2}((x-\mu)/\sigma)^2)$ para cuantificar riesgo financiero, intervalos de predicción y detección de valores atípicos (Zhang et al., 2023; Raschka et al., 2023).
- **Machine Learning (ML) y Deep Learning:** Tuberías supervisadas y no supervisadas que integran preprocesamiento riguroso, escalado de características, reducción de dimensionalidad (PCA y LDA), validación cruzada estratificada $k$-fold y perceptrones multicapa (MLP) con regularización L2 y *dropout* para capturar patrones no lineales sin sobreajuste (Raschka et al., 2023; Zhang et al., 2023).
- **Large Language Models (LLM):** Arquitecturas neuronales Transformer basadas en mecanismos de autoatención preentrenadas sobre corpus masivos para interpretación multimodal de gráficos, síntesis ejecutiva contextualizada y asistencia en escenarios estratégicos bajo controles estrictos contra alucinaciones (Hoque & Islam, 2024).
- **Infraestructura Reproducible:** Integración de código ejecutable, formulación matemática y narrativa en **Jupyter Notebook** (Project Jupyter, s. f.) junto con control de versiones distribuido y trazabilidad documental en **GitHub** (Microsoft, s. f.).

---

### Paso 2: Alistamiento del Entorno

- **Entorno computacional en la nube:** Configuración y ejecución del cuaderno interactivo en Google Colaboratory (`Taller_LLM_Scopus jose.ipynb` / `Taller_LLM_Scopus_jose fin.ipynb`) con soporte de aceleración por GPU para inferencia de modelos Transformer.
- **Control de versiones en GitHub:** Creación y estructuración del repositorio público `wilmarpebo-ai/MCCPLN-JWPB` en la rama `main` con documentación técnica en `README.md`.

---

### Paso 3: Carga de Información y Artefactos de Datos

- **Fuente principal de vigilancia científica:** Importación y depuración en Python (`pandas`) del corpus bibliográfico extraído de Scopus (`base scopus crisis salud.csv`, $N = 482$ documentos indexados entre 2022 y 2026).
- **Datasets analíticos derivados:** Generación y trazabilidad de resultados enriquecidos en formato CSV (`sentimiento_resumenes.csv`, `evolucion_sentimiento_anual.csv`, `proyecciones_pdf_ml.csv` y `parametros_pdf_predictivas.csv`).

---

### Paso 4: Identificación de la Problemática de Negocio

**Problemática:** Modelado probabilístico de costos asistenciales y gestión del riesgo financiero en la atención de accidentes de tránsito en Colombia, extrapolado a las tensiones actuariales y de sostenibilidad financiera del Sistema General de Seguridad Social en Salud (SGSSS).

- **Diagnóstico empírico (Base de accidentes de tránsito, $N = 34.306$ registros totales; $34.175$ registros numéricos válidos en costos y $37$ atributos):**
  - **Asimetría extrema y sesgo de tendencia central:** Media de COP 785.438,67 frente a una mediana ($Q_2$) de COP 157.337,00, con desviación estándar ($\sigma$) de COP 2.875.986,00 ($\sigma > 3,66\,\mu$). El promedio aritmético quintuplica el costo típico de atención e invalida los presupuestos lineales tradicionales.
  - **Inflación de ceros (costos nulos):** Valor mínimo de COP 0 en atenciones sin cargo monetario directo, lo que exige modelar en dos componentes la probabilidad de ocurrencia frente a la severidad continua del gasto.
  - **Valores atípicos severos (colas pesadas):** El 75 % de los casos cuesta $\le$ COP 310.266,00 ($Q_3$), con rango intercuartílico ($\text{IQR}$) de COP 244.728,00 y límite superior de Tukey en COP 677.358,00, pero el máximo alcanza COP 262.529.900,00 (387 veces el umbral operativo normal), absorbiendo súbitamente las reservas técnicas.
  - **Brechas de registro y oportunidad asistencial:** De 34.179 registros válidos en costos, solo 25.285 reportan fecha de atención médica y cerca de 11.920 documentan oportunidad en horas/minutos, dificultando la auditoría RIPS y el recobro a EPS/SOAT.
- **Pregunta gerencial de negocio:** ¿Cómo modelar probabilísticamente la ocurrencia y severidad de los costos asistenciales, cuantificando la incertidumbre asociada a los valores extremos, para fortalecer la planeación presupuestal, la gestión del riesgo financiero y la eficiencia operativa en la toma de decisiones estratégicas?

---

### Paso 5: Análisis Bibliométrico con Bibliometrix

El mapeo cienciométrico ejecutado en RStudio mediante el paquete `bibliometrix` y su interfaz web `Biblioshiny` sobre `base scopus crisis salud.csv` consolidó un corpus de **482 documentos científicos** publicados en **288 fuentes editoriales** durante el periodo **2022–2026**:

- **Auditoría de calidad de metadatos:** Completitud del 100,00 % en resumen (`AB`), título (`TI`), año de publicación (`PY`), revista (`SO`), citaciones totales (`TC`), tipo de documento (`DT`) e idioma (`LA`). Las palabras clave de autor (`DE`) alcanzaron una cobertura del 89,42 % (431 de 482 documentos; 1.475 términos únicos), superando el 72,82 % de `Keywords Plus` (`ID`).
- **Dinámica temporal de producción:** Tasa de crecimiento anual compuesta ($\text{CAGR}$) del **13,06 %**, con una serie anual de **82** documentos en 2022, **72** en 2023, **70** en 2024, **124** en 2025 (salto del +77,14 %) y **134** en 2026 (+8,06 %).
- **Impacto y colaboración científica:** Promedio de **4,929 citaciones por documento**, antigüedad media de **1,68 años**, **17.772 referencias citadas**, **2.663 autores totales**, **6,28 coautores por documento** (solo 33 trabajos individuales) y una **coautoría internacional del 41,91 %**.

---

### Paso 6: Análisis de Sentimientos sobre Resúmenes mediante NLP

Se implementó en Python (Google Colab) un pipeline bidireccional basado en el modelo Transformer preentrenado `nlptown/bert-base-multilingual-uncased-sentiment` (`max_length = 512`, `batch_size = 16`) sobre los 482 resúmenes de Scopus, mapeando la escala ordinal de 1 a 5 estrellas hacia un índice continuo de polaridad en $[-1, +1]$ y triangulando los resultados con LLMs:

- **Distribución global de sentimientos ($N = 482$):**
  - **Polaridad media global:** $-0,0353$ (desviación estándar $\text{DE} = 0,8986$; mediana $= 0,0000$) y confianza promedio de clasificación de **$0,6796$** ($\text{DE} = 0,1327$; rango $0,5000$ a $0,9500$).
  - **Categoría Negativo (1–2 estrellas):** **203 documentos (42,12 %)** con confianza media de **$0,7197$**, enfocados en inequidades socioeconómicas, mortalidad, fragmentación financiera, insuficiencia actuarial de la UPC y barreras de acceso.
  - **Categoría Positivo (4–5 estrellas):** **186 documentos (38,59 %)** con confianza media de **$0,7179$**, centrados en resiliencia organizacional pospandemia, expansión de telemedicina, modelos de Pago Global Prospectivo (PGP) basados en valor y gobernanza intercultural.
  - **Categoría Neutro (3 estrellas):** **93 documentos (19,29 %)** con confianza media de **$0,5156$**, correspondientes a evaluaciones económicas comparadas, análisis normativos descriptivos y protocolos metodológicos.
- **Evolución temporal del sentimiento (2022–2026):**
  - **2022 ($n = 82$):** Sentimiento BERT $-0,0122$ ($\text{DE} = 0,8818$), polaridad léxica $-0,0090$, confianza $0,6745$ (37,80 % Positivo, 23,17 % Neutro, 39,02 % Negativo).
  - **2023 ($n = 72$):** Sentimiento BERT $0,0000$ ($\text{DE} = 0,8881$), polaridad léxica $+0,0155$, confianza $0,6684$ (38,89 % Positivo, 22,22 % Neutro, 38,89 % Negativo).
  - **2024 ($n = 70$ — Inflexión crítica):** Caída abrupta a **$-0,1571$** ($\text{DE} = 0,9423$), polaridad léxica $-0,0797$, confianza $0,6994$, con **52,86 % Negativo**, 37,14 % Positivo y 10,00 % Neutro, coincidiendo con el escalamiento de alertas sobre iliquidez y desfinanciamiento de la UPC.
  - **2025 ($n = 124$ — Rebote propositivo):** Repunte a **$+0,0081$** ($\text{DE} = 0,9151$), polaridad léxica $+0,0179$, confianza $0,6745$ (41,94 % Positivo, 16,94 % Neutro, 41,13 % Negativo).
  - **2026 ($n = 134$):** Estabilización en **$-0,0448$** ($\text{DE} = 0,8831$), polaridad léxica $-0,0389$, confianza $0,6833$ (36,57 % Positivo, 22,39 % Neutro, 41,04 % Negativo).
- **Auditoría metodológica NLP:** Se documentaron tres limitaciones críticas: el sesgo léxico del dominio clínico-epidemiológico (palabras descriptivas como *mortalidad* o *infarto* activan polaridad negativa), el truncamiento contextual de BERT a 512 tokens y la distinción entre volumen editorial y validación empírica.

---

### Paso 7: Modelado de Series de Tiempo y Predicción Mediante Estadística (PDF) y Machine Learning (2022–2030)

Sobre la serie histórica anual ($Y = [82, 72, 70, 124, 134]$; media $= 96,40$; $\text{DE} = 30,31$; $\text{CAGR} = +13,06\,\%$), se contrastaron tres modelos estadísticos paramétricos con Funciones de Densidad de Probabilidad (PDF) y cuatro algoritmos supervisados de Machine Learning hacia el horizonte **2027–2030**:

- **Modelos Estadísticos Clásicos y PDF Predictivas:**
  - **Regresión Lineal Ordinaria (MCO + PDF):** $\hat{Y}_t = 65,20 + 15,60t$ ($\text{MAE} = 14,08$; $\text{RMSE} = 15,76$; $\text{MAPE} = 16,98\,\%$; $R^2 = 0,6622$). Proyecta **143,2** (2027), **158,8** (2028), **174,4** (2029) y **190,0** (2030).
  - **Modelo Exponencial (Ley de Price con corrección de Duan $\phi = 1,0141$):** $\hat{Y}_t = 68,36 \cdot e^{0,1526t} \cdot 1,0141$ (expansión del 16,48 % anual; $\text{MAE} = 13,26$; $\text{RMSE} = 14,60$; $\text{MAPE} = 15,68\,\%$; $R^2 = 0,7102$). Proyecta **148,7** (2027), **173,2** (2028), **201,7** (2029) y **235,0** (2030).
  - **Modelo Lineal Generalizado (GLM Poisson con enlace logarítmico):** $\ln(\hat{\mu}_t) = 4,2145 + 0,1637t$ ($p < 0,0001$; $\text{MAE} = 12,62$; $\text{RMSE} = 14,35$; $\text{MAPE} = 15,18\,\%$; $R^2 = 0,7199$). Proyecta **153,4** (2027), **180,7** (2028), **212,8** (2029) y **250,6** (2030).
  - **Parámetros de las PDF Gaussianas Predictivas $f(y \mid \hat{\mu}_t, \hat{\sigma}_{\text{pred}}^2)$:** El ajuste MLE marginal arroja $\mathcal{N}(\mu = 96,40; \sigma = 27,11)$ y Log-Normal ($\sigma_{\ln} = 0,2750$; mediana $= 92,76$). Para el horizonte futuro:
    - **2027 ($t = 5$):** $\hat{\mu} = 143,20$; $\hat{\sigma}_{\text{pred}} = 29,48$; $f(\hat{\mu}) = 0,0135$; IC 95 % $[49,4;\; 237,0]$; $P(Y > 134) = 62,3\,\%$; $P(Y > 150) = 40,9\,\%$; $P(Y > 180) = 10,6\,\%$.
    - **2028 ($t = 6$):** $\hat{\mu} = 158,80$; $\hat{\sigma}_{\text{pred}} = 34,04$; $f(\hat{\mu}) = 0,0117$; IC 95 % $[50,5;\; 267,1]$; $P(Y > 134) = 76,7\,\%$; $P(Y > 150) = 60,2\,\%$; $P(Y > 180) = 26,7\,\%$.
    - **2029 ($t = 7$):** $\hat{\mu} = 174,40$; $\hat{\sigma}_{\text{pred}} = 39,13$; $f(\hat{\mu}) = 0,0102$; IC 95 % $[49,9;\; 298,9]$; $P(Y > 134) = 84,9\,\%$; $P(Y > 150) = 73,4\,\%$; $P(Y > 180) = 44,3\,\%$.
    - **2030 ($t = 8$):** $\hat{\mu} = 190,00$; $\hat{\sigma}_{\text{pred}} = 44,57$; $f(\hat{\mu}) = 0,0090$; IC 95 % $[48,2;\; 331,8]$; $P(Y > 134) = 89,6\,\%$; $P(Y > 150) = 81,5\,\%$; $P(Y > 180) = 58,9\,\%$.
- **Modelos de Machine Learning:**
  - **ML Ridge AR(1) + $t$ (Recursivo, $\alpha = 1,0$ — Mejor desempeño):** $\text{MAE} = 9,22$; $\text{RMSE} = 12,72$; **$\text{MAPE} = 10,35\,\%$**; **$R^2 = 0,8106$**. Proyecta **153,3** (2027), **174,8** (2028), **196,5** (2029) y **218,3** (2030).
  - **ML Ridge Polinómico (Grado 2, $\alpha = 1,5$):** $\text{MAE} = 9,77$; $\text{RMSE} = 11,32$; $\text{MAPE} = 10,96\,\%$; $R^2 = 0,8256$. Proyecta **178,9** (2027), **229,1** (2028), **289,1** (2029) y **358,9** (2030).
  - **Support Vector Regression (SVR lineal, $C = 50,0$; $\varepsilon = 1,0$):** $\text{MAE} = 13,00$; $\text{RMSE} = 19,34$; $\text{MAPE} = 17,72\,\%$; $R^2 = 0,4909$. Proyecta **146,0** (2027), **159,0** (2028), **172,0** (2029) y **185,0** (2030).
  - **Gradient Boosting Regressor (GBR):** $\text{MAE} = 0,01$; $R^2 = 1,0000$ dentro de muestra por memorización de los 5 nodos anuales, pero proyecta **134,0** constante al carecer de extrapolación monotónica fuera de rango.
- **Consenso estratégico:** El escenario moderado recomendado articula **ML Ridge AR(1) + $t$**, la **Ley de Price** y el **GLM Poisson**, delimitando un corredor de **218,3 a 250,6 artículos anuales hacia 2030**.

---

### Paso 8: Diseño de Dashboard Dinámico y Reporte Automático Asistido por LLM

Se diseñó el **Observatorio Analítico de la Crisis y Reforma de los Sistemas de Salud en Colombia (2022–2030)**, una interfaz interactiva que sincroniza:

- **Filtros dinámicos:** Rango temporal histórico (2022–2026), selector de escenario de proyección (Consenso Híbrido ML Ridge AR(1)+t, Conservador MCO, GLM Poisson, Expansivo Polinómico) y enfoque temático comparado (SGSSS vs. Reino Unido, Alemania y Costa Rica).
- **Indicadores ejecutivos y visualizaciones:** Tarjetas de síntesis (482 docs, CAGR +13,06 %, polaridad $-0,0353$, balance 42,1 % vs. 38,6 %, pronóstico 2030 de 218,3 arts. y $P(Y > 134) = 89,6\,\%$) acompañadas de cuatro gráficos interactivos con botones *"Interpretar este gráfico con LLM"*.
- **Motor generativo por perfil:** Síntesis ejecutiva adaptada a tres audiencias directivas: Gerencia de EPS/IPS, Ministerio de Salud/Regulador y Dirección de Investigación Académica.

---

### Paso 9: Diseño de Estrategias de Negocio por Nivel de Gobernanza

A partir de la triangulación empírica (Pasos 5 a 8) y el análisis comparado frente a **Reino Unido** (evaluación económica de tecnologías sanitarias bajo el estándar NICE), **Alemania** (compensación ex-post por morbilidad Morbi-RSA) y **Costa Rica** (integración territorial de redes y APS en la CCSS), se estructuraron recomendaciones en cuatro niveles:

- **Nivel 1 — Aseguradores (EPS) y Redes Prestadoras (IPS):**
  - Migración progresiva desde el pago por evento hacia contratación basada en valor mediante **Pago Global Prospectivo (PGP)** ligado a desenlaces clínicos en cohortes crónicas (hipertensión, diabetes, enfermedad renal).
  - Saneamiento de cartera hospitalaria mediante mesas permanentes de conciliación contable, auditoría concurrente automatizada y giro directo condicionado.
  - Despliegue de un sistema de alerta temprana mensual basado en BERT/NLP para anticipar choques regulatorios y recalibrar reservas técnicas.
- **Nivel 2 — Política Pública, Regulación Actuarial y Supervisión Prudencial (Minsalud, ADRES, Supersalud):**
  - Reingeniería actuarial de la Unidad de Pago por Capitación (UPC) incorporando ajuste ex-post por severidad epidemiológica y carga de morbilidad crónica (referente Morbi-RSA).
  - Creación de una agencia técnica vinculante de evaluación económica de tecnologías sanitarias (estándar NICE) e integración territorial de redes (estándar CCSS).
  - Exigencia de disciplina predictiva presupuestal mediante modelos regularizados (`Ridge AR(1)+t`) y control prudencial de activos líquidos que respaldan las reservas técnicas.
- **Nivel 3 — Transformación Digital, Interoperabilidad y Atención Primaria (APS):**
  - Escalamiento costo-efectivo de nodos regionales de telemedicina interactiva y teleexperticia en municipios rurales y PDET del régimen subsidiado.
  - Interoperabilidad obligatoria de la Historia Clínica Electrónica bajo el estándar internacional **HL7 FHIR** con incentivos financieros y asistencia técnica.
  - Fortalecimiento resolutivo de equipos extramurales de Atención Primaria en Salud (APS) con enfoque intercultural y capacidad diagnóstica *point-of-care*.
- **Nivel 4 — Analítica Avanzada y Transferencia de Conocimiento Científico:**
  - Triangulación mediante flujos ETL auditables entre el observatorio cienciométrico/NLP y los microdatos en tiempo real de **RIPS**, **HIS** y reportes financieros de la **Superintendencia Nacional de Salud**.
  - Conformación de consorcios universidad-empresa-Estado para acelerar la transferencia de evidencia científica local hacia guías de práctica clínica.
- **Hoja de ruta de implementación (2026–2030):**
  - **Corto plazo (2026–2027):** Despliegue del observatorio BERT/LLM, mesas de conciliación de cartera y depuración ETL con RIPS/HIS.
  - **Mediano plazo (2028):** Ajuste ex-post por morbilidad en la UPC, 44,0 % de contratación bajo PGP y expansión de nodos de teleexperticia.
  - **Largo plazo (2029–2030):** Conectividad clínica HL7 FHIR al 90,0 %, operación vinculante de agencia ETS (NICE) y resolutividad APS intercultural al 86,0 %.

---

### Paso 10: Diseño de Indicadores Clave de Desempeño (KPIs)

Se diseñó un sistema integrado de **12 KPIs SMART** articulados con las cuatro perspectivas del Cuadro de Mando Integral (Kaplan & Norton, 1996, 2004) y gobernanza mediante semaforización operativa (Verde: Óptimo; Ámbar: Precaución; Rojo: Crítico):

#### Estrategia 1: Gestión Contractual Basada en Valor (PGP) y Vigilancia Temprana NLP en EPS/IPS

- **KPI 1.1 — Porcentaje de Contratación bajo Pago Global Prospectivo Basado en Resultados (PCPGP):**
  - *Perspectiva / Frecuencia:* Procesos Clínicos | Trimestral.
  - *Fórmula:* $(\text{Valor Contratado bajo PGP con Metas Clínicas} / \text{Valor Total de Contratación Asistencial}) \times 100$.
  - *Trayectoria:* Base 2026: **22,0 %** $\rightarrow$ Meta 2028: **44,0 %** $\rightarrow$ Meta 2030: **68,0 %**.
  - *Umbrales y Acción:* Verde $\ge 60,0\,\%$; Ámbar $40,0\,\% - 59,9\,\%$; Rojo $< 40,0\,\%$ (reestructuración contractual de cohortes crónicas y auditoría de notas técnicas PGP).
- **KPI 1.2 — Índice de Recuperación de Cartera Hospitalaria Corriente (IRCH):**
  - *Perspectiva / Frecuencia:* Financiera | Mensual.
  - *Fórmula:* $(\text{Cartera Recaudada } \le 90 \text{ Días en el Trimestre} / \text{Total Facturación Radicada Aceptada}) \times 100$.
  - *Trayectoria:* Base 2026: **61,5 %** $\rightarrow$ Meta 2028: **76,0 %** $\rightarrow$ Meta 2030: **88,0 %**.
  - *Umbrales y Acción:* Verde $\ge 85,0\,\%$; Ámbar $70,0\,\% - 84,9\,\%$; Rojo $< 70,0\,\%$ (mesas de conciliación de cartera y giro directo prioritario).
- **KPI 1.3 — Índice de Alerta Temprana de Riesgo Regulatorio y Reputacional NLP (IAT-NLP):**
  - *Perspectiva / Frecuencia:* Aprendizaje y Datos | Mensual.
  - *Fórmula:* $(1 / N_t) \sum \text{Polaridad\_BERT}_i$, con $\text{Polaridad\_BERT}_i \in [-1, +1]$.
  - *Trayectoria:* Base 2026: **$-0,045$** $\rightarrow$ Meta 2028: **$+0,050$** $\rightarrow$ Meta 2030: **$+0,150$**.
  - *Umbrales y Acción:* Verde $\ge +0,05$; Ámbar $-0,09 \text{ a } +0,04$; Rojo $\le -0,10$ (despliegue de comité de gestión de riesgo regulatorio y revisión de alertas BERT).
- **KPI 1.4 — Tasa de Reducción de Siniestralidad Evitable en Cohorte Crónica (TRSE):**
  - *Perspectiva / Frecuencia:* Procesos Clínicos | Semestral.
  - *Fórmula:* $[(\text{Tasa Hospitalización Base} - \text{Tasa Hospitalización Observada}) / \text{Tasa Hospitalización Base}] \times 100$.
  - *Trayectoria:* Base 2026: **4,2 %** $\rightarrow$ Meta 2028: **14,0 %** $\rightarrow$ Meta 2030: **25,0 %**.
  - *Umbrales y Acción:* Verde $\ge 20,0\,\%$; Ámbar $10,0\,\% - 19,9\,\%$; Rojo $< 10,0\,\%$ (refuerzo de seguimiento domiciliario y estratificación predictiva de alto riesgo).

#### Estrategia 2: Blindaje Actuarial de la UPC, Liquidez Sistémica y Convergencia Internacional

- **KPI 2.1 — Índice de Suficiencia Actuarial de la Unidad de Pago por Capitación (ISA-UPC):**
  - *Perspectiva / Frecuencia:* Financiera-Actuarial | Trimestral.
  - *Fórmula:* $\text{Ingresos Reconocidos por UPC Ajustada por Riesgo} / \text{Gasto Médico Técnico Observado}$.
  - *Trayectoria:* Base 2026: **0,93** $\rightarrow$ Meta 2028: **0,99** $\rightarrow$ Meta 2030: **1,03**.
  - *Umbrales y Acción:* Verde $\ge 1,00$; Ámbar $0,95 - 0,99$; Rojo $< 0,95$ (recálculo actuarial extraordinario de prima pura y ajuste por severidad epidemiológica).
- **KPI 2.2 — Razón de Liquidez de Reservas Técnicas y Solvencia (RLRS):**
  - *Perspectiva / Frecuencia:* Financiera-Actuarial | Mensual.
  - *Fórmula:* $\text{Activos Líquidos de Inversión de Reservas Técnicas} / \text{Pasivos Corrientes por Siniestros Liquidados}$.
  - *Trayectoria:* Base 2026: **0,84** $\rightarrow$ Meta 2028: **0,96** $\rightarrow$ Meta 2030: **1,05**.
  - *Umbrales y Acción:* Verde $\ge 1,00$; Ámbar $0,90 - 0,99$; Rojo $< 0,90$ (plan de capitalización prudencial y restricción de gastos administrativos).
- **KPI 2.3 — Índice de Convergencia con Estándares Comparados de Gobernanza (ICG-OCDE):**
  - *Perspectiva / Frecuencia:* Procesos de Gobernanza | Anual.
  - *Fórmula:* $[\sum (w_j \cdot \text{Cumplimiento\_Mecanismo}_j) / 3] \times 100$ (mecanismos NICE, Morbi-RSA y CCSS).
  - *Trayectoria:* Base 2026: **30,0 %** $\rightarrow$ Meta 2028: **60,0 %** $\rightarrow$ Meta 2030: **85,0 %**.
  - *Umbrales y Acción:* Verde $\ge 80,0\,\%$; Ámbar $55,0\,\% - 79,9\,\%$; Rojo $< 55,0\,\%$ (hoja de ruta regulatoria vinculante para adopción de estándares NICE y Morbi-RSA).
- **KPI 2.4 — Error Porcentual Absoluto Medio de Proyección Actuarial del Gasto (MAPE-Actuarial):**
  - *Perspectiva / Frecuencia:* Aprendizaje y Datos | Trimestral.
  - *Fórmula:* $(100 / n) \sum |(\text{Gasto\_Real}_t - \text{Gasto\_Proyectado}_t) / \text{Gasto\_Real}_t|$.
  - *Trayectoria:* Base 2026: **14,8 %** $\rightarrow$ Meta 2028: **9,5 %** $\rightarrow$ Meta 2030: **6,5 %**.
  - *Umbrales y Acción:* Verde $\le 8,0\,\%$; Ámbar $8,1\,\% - 12,0\,\%$; Rojo $> 12,0\,\%$ (reentrenamiento de modelos ML regularizados Ridge/GLM y depuración de RIPS).

#### Estrategia 3: Transformación Digital, Telesalud, Interoperabilidad y APS Intercultural

- **KPI 3.1 — Cobertura Efectiva de Telemedicina y Teleexperticia Territorial (CETT):**
  - *Perspectiva / Frecuencia:* Usuarios y Equidad | Trimestral.
  - *Fórmula:* $(\text{Atenciones Efectivas por Telesalud en Régimen Subsidiado} / \text{Total Atenciones Especializadas Requeridas}) \times 100$.
  - *Trayectoria:* Base 2026: **18,5 %** $\rightarrow$ Meta 2028: **40,0 %** $\rightarrow$ Meta 2030: **65,0 %**.
  - *Umbrales y Acción:* Verde $\ge 60,0\,\%$; Ámbar $35,0\,\% - 59,9\,\%$; Rojo $< 35,0\,\%$ (expansión de nodos de teleexperticia y conectividad satelital en municipios PDET).
- **KPI 3.2 — Índice de Interoperabilidad de Historia Clínica Electrónica (II-HCE):**
  - *Perspectiva / Frecuencia:* Procesos Digitales | Semestral.
  - *Fórmula:* $(\text{IPS y EPS Conectadas con Intercambio Clínico Activo HL7 FHIR} / \text{Total Entidades de la Red}) \times 100$.
  - *Trayectoria:* Base 2026: **25,0 %** $\rightarrow$ Meta 2028: **58,0 %** $\rightarrow$ Meta 2030: **90,0 %**.
  - *Umbrales y Acción:* Verde $\ge 85,0\,\%$; Ámbar $55,0\,\% - 84,9\,\%$; Rojo $< 55,0\,\%$ (incentivos financieros por certificación HL7 FHIR y asistencia técnica a IPS).
- **KPI 3.3 — Índice de Resolutividad de la Atención Primaria Intercultural (IR-APSI):**
  - *Perspectiva / Frecuencia:* Usuarios y Equidad | Trimestral.
  - *Fórmula:* $(\text{Consultas Resueltas en Primer Nivel sin Remisión Innecesaria} / \text{Total Consultas APS}) \times 100$.
  - *Trayectoria:* Base 2026: **64,0 %** $\rightarrow$ Meta 2028: **76,0 %** $\rightarrow$ Meta 2030: **86,0 %**.
  - *Umbrales y Acción:* Verde $\ge 82,0\,\%$; Ámbar $70,0\,\% - 81,9\,\%$; Rojo $< 70,0\,\%$ (capacitación de equipos extramurales y dotación diagnóstica en primer nivel).
- **KPI 3.4 — Índice de Transferencia de Evidencia Científica a Protocolos Clínicos (ITEC):**
  - *Perspectiva / Frecuencia:* Aprendizaje y Datos | Anual.
  - *Fórmula:* $(\text{Guías y Protocolos Actualizados con Evidencia Empírica Local} / \text{Total Protocolos Vigentes}) \times 100$.
  - *Trayectoria:* Base 2026: **28,0 %** $\rightarrow$ Meta 2028: **55,0 %** $\rightarrow$ Meta 2030: **80,0 %**.
  - *Umbrales y Acción:* Verde $\ge 75,0\,\%$; Ámbar $50,0\,\% - 74,9\,\%$; Rojo $< 50,0\,\%$ (alianzas universidad-empresa-Estado para transferencia rápida de evidencia Scopus).

Documentos anexos: 

Fase 4 - Diseño y construcción de dashboard de inteligencia de negocios wil.docx 

Taller_LLM_Scopus_jose.ipynb 

Análisis Técnico y Estructurado del Dashboard de Inte.pdf 

Reporte_Ejecutivo_LLM_Salud_Colombia_2022_2030.md 

base scopus crisis salud.csv

dashboard_crisis_salud.html

evolucion_sentimiento_anual.csv

exercise_phase_jose_peralta final.ipynb

rbol_de_problemas_selecci_n_del_problema_central_y_objetivos_del_proyecto.md

---

## 5. Conclusiones

1. **Convergencia metodológica:** La integración secuencial de mapeo cienciométrico (`bibliometrix`), procesamiento de lenguaje natural profundo (`BERT` multilingüe), modelado predictivo de series de tiempo (`PDF` y `Ridge AR(1)+t`) y un Cuadro de Mando Integral asistido por LLM permite superar la fragmentación entre el diagnóstico académico y la toma de decisiones directivas en el SGSSS de Colombia.
2. **Diagnóstico empírico y prospectivo:** El análisis de los 482 documentos indexados en Scopus (2022–2026) confirma una marcada bipolaridad discursiva (42,12 % negativo; polaridad global $-0,0353$ y punto crítico de $-0,1571$ en 2024 por iliquidez e insuficiencia de la UPC) acompañada de una expansión sostenida en soluciones de salud digital y gestión basada en valor ($\text{CAGR} = 13,06\,\%$; corredor de 218 a 251 publicaciones anuales hacia 2030).
3. **Gobernanza y control preventivo:** La articulación de lecciones internacionales comparadas (NICE, Morbi-RSA y CCSS) con 12 KPIs SMART dotados de umbrales semáforo y flujos ETL auditables hacia el observatorio LLM transforma el seguimiento retrospectivo en un sistema preventivo de alertas tempranas capaz de activar protocolos correctivos oportunos.

---

## 6. Referencias Bibliográficas (APA 7.ª Edición)

- Aria, M., & Cuccurullo, C. (2017). bibliometrix: An R-tool for comprehensive science mapping analysis. *Journal of Informetrics*, 11(4), 959–975. https://doi.org/10.1016/j.joi.2017.08.007
- Banco Mundial. (2023). *Sostenibilidad financiera y eficiencia del gasto en salud en América Latina y el Caribe*. Grupo Banco Mundial. https://www.bancomundial.org/
- Box, G. E. P., Jenkins, G. M., Reinsel, G. C., & Ljung, G. M. (2015). *Time series analysis: Forecasting and control* (5.ª ed.). John Wiley & Sons.
- Busse, R., Blümel, M., Knieps, F., & Bärnighausen, T. (2017). Statutory health insurance in Germany: A health system shaped by 135 years of solidarity, self-governance, and competition. *The Lancet*, 390(10097), 882–897. https://doi.org/10.1016/S0140-6736(17)31280-1
- Congreso de la República de Colombia. (1993, 23 de diciembre). *Ley 100 de 1993: Por la cual se crea el sistema de seguridad social integral y se dictan otras disposiciones*. Diario Oficial No. 41.148.
- Congreso de la República de Colombia. (2015, 16 de febrero). *Ley Estatutaria 1751 de 2015: Por medio de la cual se regula el derecho fundamental a la salud y se dictan otras disposiciones*. Diario Oficial No. 49.427.
- Cylus, J., Richardson, E., Findley, L., Longley, M., O'Neill, C., & Steel, D. (2015). United Kingdom: Health system review. *Health Systems in Transition*, 17(5), 1–126. European Observatory on Health Systems and Policies.
- Devlin, J., Chang, M.-W., Lee, K., & Toutanova, K. (2019). BERT: Pre-training of deep bidirectional transformers for language understanding. En *Proceedings of the 2019 Conference of the North American Chapter of the Association for Computational Linguistics: Human Language Technologies* (Vol. 1, pp. 4171–4186). Association for Computational Linguistics. https://doi.org/10.18653/v1/N19-1423
- Hoque, M. N., & Islam, M. S. (2024). Predictive analytics in business decision-making: Applications of machine learning and statistical models. *Journal of Business Analytics and Data Science*, 8(2), 112–129.
- Hyndman, R. J., & Athanasopoulos, G. (2021). *Forecasting: Principles and practice* (3.ª ed.). OTexts. https://otexts.com/fpp3/
- Kaplan, R. S., & Norton, D. P. (1996). *The balanced scorecard: Translating strategy into action*. Harvard Business School Press.
- Kaplan, R. S., & Norton, D. P. (2004). *Strategy maps: Converting intangible assets into tangible outcomes*. Harvard Business School Press.
- Ministerio de Salud y Protección Social. (2022). *Decreto 441 de 2022: Por medio del cual se sustituye el Capítulo 4 del Título 3 de la Parte 5 del Libro 2 del Decreto 780 de 2016 relativo a los acuerdos de voluntades entre las entidades responsables de pago, los prestadores de servicios de salud y los proveedores de tecnologías en salud*.
- Naveed, H., Khan, A. U., Qiu, S., Saqib, M., Anwar, S., Usman, M., Akhtar, N., Barnes, N., & Mian, A. (2023). *A comprehensive overview of large language models* (arXiv preprint No. 2307.06435). arXiv. https://doi.org/10.48550/arXiv.2307.06435
- Organización para la Cooperación y el Desarrollo Económicos. (2023). *Health at a glance 2023: OECD indicators*. OECD Publishing. https://doi.org/10.1787/7a7afb35-en
- Organización Panamericana de la Salud. (2023). *Salud en las Américas: Acelerar la transformación digital y la atención primaria de salud*. OPS. https://www.paho.org/
- Overleaf. (2026). *Overleaf: Online LaTeX editor and collaborative scientific publishing platform*. Digital Science. https://www.overleaf.com/
- Parmenter, D. (2019). *Key performance indicators: Developing, implementing, and using winning KPIs* (4.ª ed.). John Wiley & Sons.
- Project Jupyter. (2024). *Jupyter Notebook y Google Colaboratory: Entornos interactivos de computación científica en Python*. NumFOCUS. https://jupyter.org/
- Raschka, S., Liu, Y., & Mirjalili, V. (2023). *Machine Learning con PyTorch y Scikit-Learn* (1.ª ed.). Marcombo.
- Sáenz, M. R., Acosta, M., Muiser, J., & Bermúdez, J. L. (2011). Sistema de salud de Costa Rica. *Salud Pública de México*, 53(Supl. 2), s156–s167.
- Supriyono, Wibowo, A. P., & Nugroho, S. (2024). Advancements in natural language processing: Transformers, sentiment analysis, and enterprise applications. *Journal of Artificial Intelligence and Data Mining*, 12(1), 45–62.
- Vaswani, A., Shazeer, N., Parmar, N., Uszkoreit, J., Jones, L., Gomez, A. N., Kaiser, Ł., & Polosukhin, I. (2017). *Attention is all you need* (arXiv preprint No. 1706.03762). arXiv. https://doi.org/10.48550/arXiv.1706.03762
- Young, T., Hazarika, D., Poria, S., & Cambria, E. (2018). Recent trends in deep learning based natural language processing. *IEEE Computational Intelligence Magazine*, 13(3), 55–75. https://doi.org/10.1109/MCI.2018.2840738

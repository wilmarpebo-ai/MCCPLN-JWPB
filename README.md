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
- **Large Language Models (LLM):** Arquitecturas neuronales Transformer basadas en mecanismos de autoatención preentrenadas sobre corpus masivos para interpretación multimodal de gráficos, síntesis ejecutiva contextualizada y asistencia en escenarios estratégicos bajo

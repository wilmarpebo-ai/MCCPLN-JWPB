# 🌳 Diagnóstico Estratégico: Árbol de Problemas, Selección del Problema Central y Formulación de Objetivos

**Proyecto:** Observatorio Analítico de la Crisis y Reforma de los Sistemas de Salud en Colombia (SGSSS)  
**Curso:** Métodos Cuantitativos y Cualitativos para los Negocios (Código: 107071)  
**Programa:** Maestría en Administración de las Organizaciones — ECACEN (UNAD)  
**Investigador:** José Wilmar Peralta Bonilla  
**Tutor:** Yeime Leandro Muñoz Serna  
**Fecha:** Diciembre de 2026  

---

## 1. Visualización Estructural: Árbol de Problemas (Diagrama Mermaid)

El siguiente diagrama causal articula las **causas raíz** (directas e indirectas) identificadas mediante el análisis exploratorio de costos asistenciales ($N = 34.306$ registros), el mapeo cienciométrico en Scopus ($N = 482$ artículos, $2022\text{--}2026$) y el análisis de sentimiento con BERT multilingüe ($42,12\,\%$ de polaridad negativa; punto crítico de $-0,1571$ en $2024$), vinculándolas con el **problema central** y sus **efectos organizacionales y sistémicos** sobre el Sistema General de Seguridad Social en Salud (SGSSS) en Colombia.

```mermaid
flowchart BT
    %% ESTILOS DE NODOS
    classDef efectoFin fill:#7f1d1d,stroke:#450a0a,stroke-width:2px,color:#ffffff,font-weight:bold;
    classDef efectoDir fill:#b91c1c,stroke:#7f1d1d,stroke-width:2px,color:#ffffff;
    classDef problema fill:#1e3a8a,stroke:#172554,stroke-width:3px,color:#ffffff,font-weight:bold;
    classDef causaDir fill:#0f766e,stroke:#115e59,stroke-width:2px,color:#ffffff;
    classDef causaInd fill:#334155,stroke:#1e293b,stroke-width:1.5px,color:#f8fafc;

    %% CAUSAS INDIRECTAS (NIVEL INFERIOR)
    CI1["<b>CI 1.1:</b> Uso de promedios aritméticos simples (COP 785.438)<br/>sobre distribuciones de cola pesada (Mediana COP 157.337; σ > 3,66μ)"]:::causaInd
    CI2["<b>CI 1.2:</b> Mezcla de eventos de costo cero (COP 0) con<br/>siniestros catastróficos (hasta COP 262,5 millones)"]:::causaInd
    CI3["<b>CI 2.1:</b> Esquemas retrospectivos de pago por evento<br/>que incentivan el volumen sobre los desenlaces clínicos"]:::causaInd
    CI4["<b>CI 2.2:</b> Subregistro de oportunidad clínica en RIPS<br/>(solo 34,8 % reporta tiempos de atención) y glosas"]:::causaInd
    CI5["<b>CI 3.1:</b> Ausencia de monitoreo automatizado (NLP/BERT)<br/>sobre alertas científicas y regulatorias del sector"]:::causaInd
    CI6["<b>CI 3.2:</b> Desconexión entre proyecciones actuariales<br/>y modelos estocásticos (PDF) o de Machine Learning"]:::causaInd

    %% CAUSAS DIRECTAS (TRONCO INFERIOR)
    CD1["<b>CAUSA DIRECTA 1:</b><br/>Subestimación actuarial del riesgo de cola y<br/>descalce financiero en el cálculo de primas (UPC)"]:::causaDir
    CD2["<b>CAUSA DIRECTA 2:</b><br/>Fragmentación contractual entre EPS e IPS y<br/>baja trazabilidad operativa en la cadena de pagos"]:::causaDir
    CD3["<b>CAUSA DIRECTA 3:</b><br/>Dependencia de reportes descriptivos estáticos sin<br/>analítica predictiva ni vigilancia temprana asistida por IA"]:::causaDir

    %% PROBLEMA CENTRAL (TRONCO)
    PC["<b>PROBLEMA CENTRAL</b><br/>Alta vulnerabilidad financiera, iliquidez operativa e ineficiencia en la asignación<br/>de recursos asistenciales en las organizaciones del SGSSS en Colombia,<br/>derivada de la incapacidad para modelar probabilísticamente la incertidumbre<br/>de costos extremos y anticipar riesgos sectoriales mediante analítica avanzada."]:::problema

    %% EFECTOS DIRECTOS (COPA INFERIOR)
    ED1["<b>EFECTO DIRECTO 1:</b><br/>Agotamiento prematuro de reservas técnicas y<br/>crecimiento acelerado de cartera vencida (> 90 días)"]:::efectoDir
    ED2["<b>EFECTO DIRECTO 2:</b><br/>Incremento en hospitalizaciones evitables y barreras<br/>de acceso oportuno en redes prestadoras (IPS)"]:::efectoDir
    ED3["<b>EFECTO DIRECTO 3:</b><br/>Toma de decisiones gerenciales y regulatorias<br/>reactivas con alto margen de error presupuestal"]:::efectoDir

    %% EFECTOS FINALES (COPA SUPERIOR)
    EF1["<b>EFECTO FINAL 1:</b><br/>Riesgo sistémico de insolvencia del aseguramiento<br/>y deterioro de la sostenibilidad financiera del SGSSS"]:::efectoFin
    EF2["<b>EFECTO FINAL 2:</b><br/>Ampliación de brechas de equidad territorial y<br/>pérdida de calidad y oportunidad en la atención en salud"]:::efectoFin

    %% CONEXIONES CAUSALES
    CI1 --> CD1
    CI2 --> CD1
    CI3 --> CD2
    CI4 --> CD2
    CI5 --> CD3
    CI6 --> CD3

    CD1 --> PC
    CD2 --> PC
    CD3 --> PC

    PC --> ED1
    PC --> ED2
    PC --> ED3

    ED1 --> EF1
    ED2 --> EF2
    ED3 --> EF1
    ED3 --> EF2
```

---

## 2. Metodología de Selección del Problema Central

Para determinar con rigor metodológico el problema central que articula las dimensiones cuantitativas y cualitativas del estudio, se evaluaron cuatro problemáticas candidatas emergentes del diagnóstico empírico mediante una **Matriz Multicriterio de Priorización (Matriz de Vester Adaptada)**, ponderando cinco dimensiones estratégicas en una escala de $1$ (bajo) a $5$ (crítico):

1. **Magnitud e Impacto Financiero ($25\,\%$):** Efecto directo sobre la liquidez, suficiencia actuarial y solvencia de EPS e IPS.
2. **Evidencia Empírica en los Datos ($25\,\%$):** Respaldo verificable en la base operativa ($N = 34.306$) y el corpus Scopus ($N = 482$).
3. **Capacidad de Modelado Cuantitativo/Cualitativo ($20\,\%$):** Viabilidad de abordaje mediante PDF, Machine Learning, Bibliometría y NLP.
4. **Relevancia para la Gobernanza y Política Pública ($15\,\%$):** Alineación con reformas regulatorias (PGP, UPC, HL7 FHIR, APS).
5. **Viabilidad de Seguimiento mediante KPIs ($15\,\%$):** Posibilidad de traducción en indicadores SMART auditables.

### Matriz de Evaluación y Selección del Problema Central

| Problemática Candidata Evaluada | Impacto Financiero ($25\,\%$) | Evidencia Empírica ($25\,\%$) | Modelado Analítico ($20\,\%$) | Gobernanza Sectorial ($15\,\%$) | Medición KPIs ($15\,\%$) | Puntaje Ponderado | Decisión |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **P1 (Seleccionado): Vulnerabilidad financiera y descalce actuarial en la gestión de costos extremos e incertidumbre del SGSSS por ausencia de analítica predictiva y vigilancia estratégica** | **5,0** | **5,0** | **5,0** | **4,8** | **5,0** | **4,97 / 5,00** | **✅ Problema Central** |
| **P2:** Deficiencias en el registro administrativo RIPS y oportunidad asistencial en servicios de urgencias por siniestralidad vial | 3,8 | 4,5 | 3,5 | 3,6 | 4,2 | 3,93 / 5,00 | Causa Indirecta (CI 2.2) |
| **P3:** Fragmentación en la adopción de interoperabilidad de historia clínica electrónica (HL7 FHIR) y telesalud rural | 3,5 | 4,0 | 3,8 | 4,5 | 4,5 | 3,99 / 5,00 | Eje de Solución (E3) |
| **P4:** Rezago en la transferencia de producción científica académica hacia protocolos clínicos institucionales | 2,8 | 4,2 | 4,0 | 3,4 | 3,8 | 3,63 / 5,00 | Causa Indirecta (CI 3.1) |

### Justificación Técnica de la Selección

La problemática **P1** obtiene la máxima calificación ponderada (**$4,97 / 5,00$**) porque actúa como el **nodo articulador** entre los hallazgos microeconómicos del sector salud y las tendencias macroestructurales de la literatura científica:

* **Evidencia microoperativa:** En la base de atenciones por accidentes de tránsito ($N = 34.306$), el costo medio ($\text{COP } 785.438,67$) quintuplica la mediana ($\text{COP } 157.337,00$) y los eventos catastróficos alcanzan $\text{COP } 262.529.900,00$ ($387$ veces el límite superior de Tukey), demostrando que la gestión basada en promedios destruye la solvencia técnica.
* **Evidencia macrocientífica:** En el corpus de Scopus ($N = 482$, $2022\text{--}2026$), el $42,12\,\%$ de las publicaciones registra polaridad negativa (alcanzando $-0,1571$ en $2024$) concentrada en la iliquidez del aseguramiento, la cartera hospitalaria y la insuficiencia de la UPC, mientras la producción sobre analítica y salud digital crece a un $\text{CAGR} = 13,06\,\%$.

---

## 3. Elaboración de Objetivos del Proyecto (Árbol de Objetivos)

Al transformar las condiciones negativas del árbol de problemas en estados positivos deseados y verificables, se estructuran el **objetivo general** y los **objetivos específicos** del proyecto:

```mermaid
flowchart TD
    %% ESTILOS
    classDef objGen fill:#064e3b,stroke:#022c22,stroke-width:3px,color:#ffffff,font-weight:bold;
    classDef objEsp fill:#0369a1,stroke:#0c4a6e,stroke-width:2px,color:#ffffff;
    classDef resEsp fill:#f1f5f9,stroke:#475569,stroke-width:1.5px,color:#0f172a;

    OG["<b>OBJETIVO GENERAL DEL PROYECTO</b><br/>Diseñar y construir un dashboard dinámico de inteligencia estratégica de negocios<br/>en un entorno reproducible (Jupyter Notebook y GitHub) que integre bibliometría,<br/>NLP, Funciones de Densidad de Probabilidad (PDF), Machine Learning y LLMs<br/>para diagnosticar riesgos financieros y fundamentar decisiones en el SGSSS."]:::objGen

    OE1["<b>Objetivo Específico 1</b><br/>Fundamentación Teórica<br/>y Metodológica"]:::objEsp
    OE2["<b>Objetivo Específico 2</b><br/>Arquitectura Reproducible<br/>y Gobernanza de Datos"]:::objEsp
    OE3["<b>Objetivo Específico 3</b><br/>Mapeo Cienciométrico y<br/>Análisis de Sentimientos NLP"]:::objEsp
    OE4["<b>Objetivo Específico 4</b><br/>Modelado Estocástico (PDF)<br/>y Predictivo (ML)"]:::objEsp
    OE5["<b>Objetivo Específico 5</b><br/>Dashboard LLM, Estrategias<br/>y Sistema de KPIs SMART"]:::objEsp

    R1["Síntesis crítica de Bibliometrix,<br/>NLP, PDF, ML, LLM y Jupyter/GitHub"]:::resEsp
    R2["Repositorio GitHub con README.md,<br/>auditoría de datos y diagnóstico de costos"]:::resEsp
    R3["Red científica (N = 482, CAGR 13,06 %)<br/>y polaridad BERT (-0,0353; pico 2024)"]:::resEsp
    R4["Curvas PDF gaussianas e híbrido<br/>ML Ridge AR(1)+t (MAPE 10,35 %) al 2030"]:::resEsp
    R5["Observatorio interactivo con LLM,<br/>4 niveles estratégicos y 12 KPIs semáforo"]:::resEsp

    OG --> OE1 & OE2 & OE3 & OE4 & OE5
    OE1 --> R1
    OE2 --> R2
    OE3 --> R3
    OE4 --> R4
    OE5 --> R5
```

### 3.1. Objetivo General

**Diseñar y construir un dashboard dinámico de inteligencia estratégica de negocios** en un entorno analítico reproducible (Jupyter Notebook y GitHub) que integre análisis bibliométrico (`bibliometrix`), Procesamiento de Lenguaje Natural (`BERT`), modelado estocástico mediante Funciones de Densidad de Probabilidad (`PDF`), algoritmos de aprendizaje automático (`Machine Learning`) y Grandes Modelos de Lenguaje (`LLM`), con el fin de identificar tendencias sectoriales, diagnosticar percepciones críticas sobre la sostenibilidad financiera y fundamentar la toma de decisiones estratégicas mediante indicadores clave de desempeño (`KPIs`) en el Sistema General de Seguridad Social en Salud (SGSSS) en Colombia.

### 3.2. Objetivos Específicos

1. **Fundamentación teórica y metodológica:** Sustentar los pilares conceptuales y matemáticos de la inteligencia estratégica de negocio —bibliometría (`bibliometrix`), Procesamiento de Lenguaje Natural (`NLP`), Funciones de Densidad de Probabilidad (`PDF`), aprendizaje automático (`ML`) y Grandes Modelos de Lenguaje (`LLM`)— mediante una revisión crítica de la literatura especializada del curso.
2. **Configuración de arquitectura reproducible:** Implementar un entorno de trabajo auditable en Jupyter Notebook (Google Colab) respaldado por un repositorio público con control de versiones y documentación técnica (`README.md`) en GitHub, asegurando la trazabilidad en la ingesta, limpieza y diagnóstico exploratorio de las fuentes de datos vinculadas a la problemática de negocio.
3. **Vigilancia cienciométrica y minería de percepción:** Ejecutar un mapeo cienciométrico con `bibliometrix` y un análisis supervisado de sentimientos mediante arquitecturas Transformer (`BERT` multilingüe) sobre los resúmenes científicos indexados en Scopus ($N = 482$), identificando la estructura intelectual del campo y la evolución longitudinal de la polaridad frente a la crisis financiera del sector salud.
4. **Modelado estocástico y pronóstico predictivo:** Modelar la serie temporal de producción científica y proyectar escenarios hacia el horizonte $2027\text{--}2030$ mediante el contraste entre modelos estadísticos paramétricos con Funciones de Densidad de Probabilidad (`PDF`) y algoritmos supervisados de `Machine Learning` regularizado, cuantificando intervalos de confianza y probabilidades acumuladas de riesgo.
5. **Despliegue de observatorio interactivo y gobernanza estratégica:** Construir un dashboard dinámico asistido por un `LLM` capaz de generar narrativas ejecutivas automatizadas sobre las visualizaciones obtenidas, formulando a partir de dichos hallazgos estrategias organizacionales diferenciadas por nivel de gobernanza y un Cuadro de Mando Integral con $12$ `KPIs` bajo criterios SMART.
# Análisis Integral y Rationale Curricular — Ingeniería en Informática de Base Tecnológica (CAPE 2028 · Horizonte 2032)

**Fecha de consolidación:** Diciembre 2026

**Alcance:** Rediseño curricular de Ingeniería en Informática (4 años / 8 semestres) bajo criterios internacionales de **Ingeniería de Base Tecnológica (IBT — Acuerdo de Sídney / Acredita CI)**, con **Plan Común de 3 semestres**, **Salida Intermedia TNS al 5° semestre**, **Credencial S3 + Programa CERTIFIKA**, **5 Especialidades (IA, Ciencia de Datos, Desarrollo de Software, Ciberseguridad y Redes 2032)**, **Ecosistema de 7 Minors Online Sincrónicos (≤ 40 h/sem)** y **80 Fichas Curriculares** alineadas a la **Taxonomía de Bloom (L3 → L6)**.

## 1. Marco de Referencia: Requisitos para Ingeniería de Base Tecnológica (IBT) en Chile

En Chile, el estándar vigente de referencia para clasificar y acreditar carreras de **Ingeniería de Base Tecnológica** (en contraste con ingenierías civiles de base científica bajo el Acuerdo de Washington) corresponde al **Acuerdo de Sídney (*Sydney Accord*, International Engineering Alliance)**, aplicado localmente por **Acredita CI** según su *Manual Marco para la Acreditación bajo Criterios Internacionales de Carreras de Ingeniería de Base Tecnológica (Versión 1, Ciclo 2025–2026)*.

### 1.1 Requisitos estructurales e institucionales

* **Duración y grado:** Proceso formativo de **no más de 4 años** (8 semestres), conducente al título profesional de Ingeniero/a en la especialidad (pudiendo otorgar o no Licenciatura).

* **Institución habilitada:** Impartida por una Institución de Educación Superior **autónoma** en Chile (Universidad o Instituto Profesional).

* **Naturaleza de los problemas abordados:** Orientada a diseñar y desarrollar soluciones a **problemas de ingeniería definidos a grandes rasgos** (*broadly-defined engineering problems*): problemas aplicados con múltiples asuntos técnicos, modelos probados, componentes dentro de sistemas complejos y grupos de interés con necesidades contrapuestas.

* **Condiciones de acceso a acreditación internacional:** Contar con al menos **2 cohortes de titulados** ejerciendo la profesión, impartirse en jornada diurna presencial regular y presentar simultáneamente todas las sedes, jornadas y modalidades. *(Acreditación internacional voluntaria, no vinculante ante la CNA).*

### 1.2 Perfil de Conocimientos obligatorio (Criterio 4 — 9 Pilares)

1. **Ciencias básicas y ciencias sociales:** Comprensión sistemática y teórica de las ciencias básicas del mundo físico aplicables a la especialidad (física, mecánica, electricidad, señales, etc.), más conciencia de ciencias sociales relevantes.

2. **Matemáticas e informática formal:** Matemáticas basadas en conceptos, análisis numérico, análisis de datos, estadística y aspectos formales de las ciencias computacionales e informática para justificar modelos.

3. **Ciencias de la ingeniería:** Formulación sistemática y teórica de los fundamentos de ingeniería requeridos en la especialidad.

4. **Conocimiento especializado en ingeniería:** Marcos teóricos y cuerpos de conocimiento propios de la especialidad.

5. **Diseño sostenible y ciclo de vida:** Uso eficiente de recursos, impactos ambientales, costo del ciclo de vida, reutilización y **carbono neto cero**.

6. **Tecnologías de la ingeniería:** Dominio de tecnologías aplicables al área de práctica.

7. **Tecnología y sociedad:** Papel de la tecnología en la sociedad, seguridad pública y desarrollo sostenible (17 ODS de la ONU).

8. **Literatura tecnológica y pensamiento crítico:** Compromiso con literatura técnica actual y pensamiento crítico.

9. **Ética, normativa e inclusión:** Ética profesional, cumplimiento legal nacional/internacional, diversidad e inclusión.

### 1.3 Elementos curriculares obligatorios adicionales (Criterio 4)

* **4.c:** Cuantificación del trabajo académico real en unidades comparables (**créditos SCT u horas cronológicas**).

* **4.d:** Integración explícita de teoría y práctica.

* **4.e:** Prácticas profesionales consistentes con el perfil de egreso, con orientación institucional (convenios/alianzas).

* **4.f:** Al menos una **experiencia integradora tipo *capstone*** en cursos superiores, **distinta a la práctica profesional**, enfocada en problemas definidos a grandes rasgos.

* **4.h:** **Actividad de titulación** integrada formalmente dentro de la duración declarada de 4 años.

### 1.4 Los 11 Atributos del Graduado (Acuerdo de Sídney)

1. Conocimiento de ingeniería · 2. Análisis de problemas · 3. Diseño/desarrollo de soluciones · 4. Indagación (investigación aplicada y diseño experimental) · 5. Uso de herramientas modernas de ingeniería y TI · 6. El ingeniero y el mundo (impactos de los 17 ODS) · 7. Ética, normativa, diversidad e inclusión · 8. Trabajo individual y en equipo (diverso, multidisciplinario, presencial y remoto) · 9. Comunicación eficaz e inclusiva · 10. Gestión de proyectos y finanzas en ingeniería · 11. Aprendizaje permanente y pensamiento crítico.

## 2. Diagnóstico del Borrador Inicial CAPE 2028

Al analizar el borrador de trabajo publicado en `green-bush-078eab210.4.azurestaticapps.net` (*Propuesta Malla de Plan Común — CAPE 2028*, 4 semestres, 20 asignaturas, perfil "Estratega Tecnológico"), se detectaron fortalezas importantes (actualización en Cloud/DevOps, ML, LLMs/Agentes y dos asignaturas de ética) junto a **brechas críticas para IBT**:

1. **Ausencia de Ciencias Básicas del mundo físico (Pilar 1):** La línea *Ciencias Básicas y Matemáticas* solo incluía matemáticas/estadística, sin física ni fundamentos físicos para hardware, redes e IoT.

2. **Ausencia de Sostenibilidad, Ciclo de Vida y Carbono Neto Cero (Pilar 5 / AG 3 y 6).**

3. **Ausencia de Gestión de Proyectos y Finanzas en Ingeniería (AG 10)** en S1–S4.

4. **Falta de cuantificación académica (créditos SCT / horas)** y ausencia de publicación del ciclo S5–S8 (*Capstone*, Práctica Profesional y Actividad de Titulación).

5. **Etiquetado Bloom optimista en S1:** El borrador ubicaba asignaturas iniciales ya en L4–L6 (*Analyze/Evaluate/Create*), cuando pedagógicamente conviene mostrar una progresión honesta desde **L3 Aplicar** hacia **L6 Crear**.

## 3. Arquitectura de la Propuesta Rediseñada (Plan Común 3 Semestres + 5 Especialidades)

Para resolver todas las brechas y responder a la estrategia institucional, se diseñó una arquitectura de **8 semestres** dividida en:

* **Ciclo 1 — Plan Común (Semestres 1 a 3):** Cubre el **60% de los requisitos IBT** (11 asignaturas `★ IBT` de 13 totales = **70 SCT · 1.896 h cronológicas**), incluyendo **Física Aplicada a TI** (S2), Cálculo/Matemática Discreta, Álgebra Lineal, Probabilidad/Análisis Numérico, Programación/Algoritmos, Arquitectura/SS.OO., Bases de Datos, Redes/Cloud/Ciberseguridad Base, Full Stack/Ingeniería de Software y Comunicación/Ética.

* **Ciclo 2A — Especialidad Nivel Técnico (Semestres 4 a 5):** Agrega **8 asignaturas** (**44 SCT**), incluyendo el hito habilitante **Portafolio y Práctica Laboral (TNS S5)** y **Ética, Regulación, Sostenibilidad y ODS**. Al completar S5 se alcanzan **114 SCT y 3.096 h cronológicas totales** (**2.322 módulos de 40 min de docencia directa**, superando el mínimo legal chileno de 1.600 h del DFL N.º 2 / Ley 20.370).

* **Ciclo 2B — Continuidad Ingeniería IBT (Semestres 6 a 8):** Completa el **40% restante de requisitos IBT** (**11 asignaturas · 58 SCT**), incorporando transversalmente **Gestión de Proyectos y Finanzas TI** (S6), **Metodología de Indagación y Experimentación Aplicada** (S6), **Proyecto Integrador Capstone** distinto a la práctica (S7), **Práctica Profesional de Ingeniería** (S8) y **Actividad de Titulación** dentro de S8.

### Escalera de Credenciales Articulada (S3 → S5 → S7/S8 → S8)

1. **Semestre 3 (70 SCT — Credencial Institucional + CERTIFIKA Base):** *Certificado en Fundamentos de Informática, Cloud y Datos* + 4 Microcredenciales verificables (*Open Badges*), ya que la ley chilena no permite otorgar TNS en menos de 4 semestres. Articulado con certificaciones *fundamentals/entry-level* del **Programa CERTIFIKA**: AWS Certified Cloud Practitioner (CLF-C02), Microsoft Azure Fundamentals (AZ-900), Google Cloud Digital Leader y CertiProf (`certiprof.com`: DEPC®, SMPC®, CSFPC™).

2. **Semestre 5 (114 SCT — Salida Intermedia Oficial TNS):**

   * IA → **Técnico en Inteligencia Artificial**

   * Ciencia de Datos → **Técnico en Ciencia de Datos**

   * Desarrollo de Software → **Analista Programador**

   * Ciberseguridad → **Técnico en Ciberseguridad**

   * Redes 2032 → **Técnico en Redes Inteligentes e Infraestructura Cloud**

3. **Semestre 7 u 8 (Opcional — Minor Cruzado o Temático):** **+14 SCT (360 h, 3 ramos S5–S7)** o **+20 SCT (528 h, 4 ramos S5–S8)**.

4. **Semestre 8 (172 SCT base — Título Profesional IBT):** **Ingeniero/a en Informática** con mención en la especialidad cursada (20–21 asignaturas `★ IBT`, **3.492 módulos de 40 min de docencia directa**, superando las 3.200 h lectivas tradicionales).

## 4. Modelo Horario: Módulos de 40 Minutos, SCT-Chile y Tope de 4 Asignaturas

### 4.1 Equivalencia SCT-Chile

En Chile, **1 SCT equivale a 24–31 horas cronológicas** totales a lo largo del semestre (estándar referencial: **27 h/SCT**). En un semestre de **18 semanas**, 1 SCT ≈ 1,5 h/semana y 30 SCT ≈ 45 h/semana.

### 4.2 Cálculo exacto con módulos de 40 minutos (50% docencia directa / 50% trabajo autónomo)

| Tipo de asignatura | Módulos/semana (40 min) | Horas cronológicas/semana | Horas cronológicas/semestre (18 sem) | Equivalencia SCT-Chile | 
| ----- | ----- | ----- | ----- | ----- | 
| **Compleja** | **14 mód.** (7 doc. + 7 aut.) | 9,33 h (4,67 h D + 4,67 h A) | **168 h** | **6 SCT** (28,0 h/SCT) | 
| **Menos compleja** | **8 mód.** (4 doc. + 4 aut.) | 5,33 h (2,67 h D + 2,67 h A) | **96 h** | **4 SCT** (24,0 h/SCT; en 16 sem = 3 SCT) | 

### 4.3 Distribución semestral (máximo 4 asignaturas, S3 excepcional con 5)

| Semestre | N.º Ramos | Composición | Módulos/sem | Horas/sem | Horas/semestre (18 sem) | SCT | 
| ----- | ----- | ----- | ----- | ----- | ----- | ----- | 
| **S1** | 4 | 3×14m + 1×8m | 50 mód. | 33,3 h | 600 h | 22 SCT | 
| **S2** | 4 | 3×14m + 1×8m | 50 mód. | 33,3 h | 600 h | 22 SCT | 
| **S3** *(Excepcional)* | 5 | 3×14m + 2×8m | 58 mód. | 38,7 h | 696 h | 26 SCT | 
| **S4** | 4 | 3×14m + 1×8m | 50 mód. | 33,3 h | 600 h | 22 SCT | 
| **S5** *(Salida TNS)* | 4 | 3×14m + 1×8m | 50 mód. | 33,3 h | 600 h | 22 SCT | 
| **S6** | 4 | 2×14m + 2×8m | 44 mód. | 29,3 h | 528 h | 20 SCT | 
| **S7** *(Capstone)* | 4 | 3×14m + 1×8m | 50 mód. | 33,3 h | 600 h | 22 SCT | 
| **S8** *(Práctica + Título)* | 3 | 2×14m + 1×8m | 36 mód. | 24,0 h | 432 h | 16 SCT | 
| **TOTAL CARRERA** | **32** | — | — | **Prom. 31,9 h** | **4.656 h cron.** | **172 SCT** | 

## 5. Reglamento Académico Duoc UC (2026) y Benchmarking Nacional e Internacional

### 5.1 Evaluaciones sumativas (pruebas parciales)

* **Duoc UC (Nuevo Reglamento Académico, Res. N.º 07/2026, 25 mayo 2026):**

  * **Art. 26:** Exige **al menos 3 evaluaciones parciales** en asignaturas semestrales + **1 evaluación final transversal** (sin tope máximo fijo; el número exacto se define en la Maleta Didáctica).

  * **Art. 25:** 4 tipos de situaciones evaluativas: ejecuciones prácticas, entregas de encargo, presentaciones y pruebas escritas.

  * **Art. 28 y 35:** 60% nota de presentación + 40% examen; plazo máximo de **8 días hábiles** para entregar notas y prohibición de evaluar sin haber entregado la nota anterior con al menos 2 días de anticipación.

  * **Ventaja del tope de 4 ramos:** Baja la carga evaluativa de 15–18 parciales + 5–6 exámenes a **12 parciales + 4 exámenes por semestre**, habilitando evaluaciones auténticas alineadas a Bloom L4–L6.

* **Ecosistema chileno:** IP INACAP (mín. 2 hasta 60 h / 3 desde 61 h), UDP (mín. 3 incl. examen), UC (mín. 2), USS (mín. 2 solemnes), USACH Fac. Tecnológica (mín. 2 en teoría), UCT (mín. 3, máx. 50% c/u).

### 5.2 Benchmarking de carga académica vs. jornada laboral chilena (42 h en 2026 / 40 h en 2028)

| Institución / Ecosistema | Carga estándar | Dedicación semanal | % jornada laboral (42 h / 40 h) | 
| ----- | ----- | ----- | ----- | 
| **Duoc UC actual (Ing. en Informática)** | \~17,1 SCT/sem (135–139 total) | \~25–26 h/sem | 61% / 64% | 
| **Duoc UC actual (Otras Ingenierías)** | \~18,8 SCT/sem (145–156 total) | \~27–29 h/sem | 67% / 70% | 
| **Propuesta IBT (Máx. 4 ramos)** | **21,5 SCT/sem (172 total)** | **\~32–33 h/sem (máx. 38,7)** | **77% / 81%** | 
| **Universidades chilenas** (PUC, U. de Chile, UANDES, PUCV, UCT, USACH) | 30 SCT/sem | \~45–50 h/sem | 108%–119% / 114%–125% | 
| **Europa — Univ. Ciencias Aplicadas** (*Fachhochschulen*, *HBO*, *AMK*) | 30 ECTS/sem (25–30 h/ECTS) | \~38–45 h/sem | 90%–107% / 95%–113% | 
| **Singapur — SIT** (univ. aplicada + IWSP 8–12 meses) | 24–30 cr./trimestre (25 h/cr.) | \~43–53 h/sem | 102%–126% / 108%–133% | 
| **EE.UU. — *Engineering Technology* / Community Colleges** | 12–15 cr. US/sem (3 h/cr.) | \~36–45 h/sem | 86%–107% / 90%–113% | 
| **EE.UU. — Stanford** (trimestral) | 15 units/quarter | \~45 h/sem | 107% / 113% | 
| **EE.UU. — MIT** | 48 units/sem (**4 ramos × 12 h**) | \~48 h/sem | 114% / 120% | 

## 6. Progresión Cognitiva — Taxonomía de Bloom (L3 → L6)

Se adoptó la **escala progresiva completa `L3 Aplicar → L4 Analizar → L5 Evaluar → L6 Crear`** en toda la malla:

* **S1–S2:** Piso realista en **L3 Aplicar** (ciencias básicas y fundamentos) con transición a **L4 Analizar** (arquitectura, algoritmos, bases de datos) y **L5 Evaluar** inicial en ética/comunicación.

* **S3:** Consolidación en **L4–L5** y primer **L6 Crear** guiado en *Desarrollo Full Stack e Ingeniería de Software*.

* **S4–S5 (TNS):** Dominio de **L4–L5** y **L6 operativo** sobre problemas acotados (*Portafolio y Práctica TNS*).

* **S6–S8 (IBT):** Concentración plena en **L5 Evaluar** y **L6 Crear autónomo** frente a problemas definidos a grandes rasgos (*Capstone* S7 y *Actividad de Titulación* S8).

## 7. Estrategia de Minors Online Sincrónicos (≤ 40 h/sem · Lun–Vie desde 17:30)

### 7.1 Definición y comparativa

* **EE.UU.:** 15–24 créditos US (5–6 cursos), reutilización de cursos regulares de facultad.

* **Chile:** Certificación institucional (no grado legal): **PUC** (50 cr. UC = 30 SCT, 5 cursos reutilizados), **UANDES** (12 cr. = 360 h, 3 cursos en franjas reservadas), **UAI** (4 electivos).

### 7.2 Holgura matemática (Techo 40 h/sem = 60 módulos/semana exactos)

* **S5 (base 50m = 33,3 h):** Holgura 10m → cabe **1 ramo de 8m (4 SCT)** → **58m = 38,7 h/sem (26 SCT)** ✅.

* **S6 (base 44m = 29,3 h):** Holgura 16m → cabe **1 ramo de 14m (6 SCT)** → **58m = 38,7 h/sem (26 SCT)** ✅.

* **S7 (base 50m = 33,3 h):** Holgura 10m → cabe **1 ramo de 8m (4 SCT)** → **58m = 38,7 h/sem (26 SCT)** ✅.

* **S8 (base 36m = 24,0 h):** Holgura 24m → cabe **1 ramo de 14m (6 SCT)** → **50m = 33,3 h/sem (22 SCT)** ✅ *(opcional; modo 3 ramos deja S8 libre para Titulación)*.

* **Total 3 ramos (S5–S7):** **+14 SCT = 360 horas cronológicas** (96 h + 168 h + 96 h; idéntico al estándar de 360 h de UANDES). **Total 4 ramos (S5–S8):** **+20 SCT = 528 horas cronológicas**.

### 7.3 Ajuste operativo Online Sincrónico (Lunes a Viernes desde las 17:30, máx. 3 módulos/día)

Para respetar **máximo 3 módulos diarios (120 min = 2 h: franja principal `17:30–19:30` y espejo `19:40–21:40`)** sin crear asignaturas nuevas:

* **Ramo de 8 mód. (S5 y S7):** **1 día/semana** = 3 módulos sincrónicos (37,5%) + 5 módulos guiados en LMS (62,5%) = 96 h / 4 SCT.

* **Ramo de 14 mód. (S6 y opc. S8):** **2 días/semana** = 6 módulos sincrónicos (3+3, 42,9%) + 8 módulos guiados en LMS (57,1%) = 168 h / 6 SCT.

### 7.4 Ecosistema completo de 7 Minors

* **4 Minors Cruzados (reutilizan ramos de las mallas):** Ciberseguridad, IA, Ciencia de Datos, Desarrollo de Software (+ opción Redes 2032).

* **3 Minors Temáticos Ad Hoc (abiertos a todas las especialidades):**

  1. **Ingeniería de Datos:** S5 *Modelamiento de Datos, DWH y SQL Analítico* (8m) · S6 *Ingeniería de Pipelines ETL/ELT y Streaming* (14m) · S7 *Arquitecturas Lakehouse, DataOps y FinOps Cloud* (8m) · S8 opc. *Plataformas de Datos para IA y Feature Stores* (14m).

  2. **Automatización e Hiperautomatización:** S5 *Modelamiento de Procesos (BPM) y RPA Empresarial* (8m) · S6 *Hiperautomatización, Orquestación y Agentes IA* (14m) · S7 *IoT, Edge Computing y Gobierno de Procesos Autónomos* (8m) · S8 opc. *Centros de Excelencia (CoE) y Automatización Sostenible* (14m).

  3. **Redes, Cloud y Telecomunicaciones:** S5 *Enrutamiento Avanzado, Conmutación y Seguridad Perimetral* (8m) · S6 *Redes Definidas por Software (SDN) y Automatización IaC* (14m) · S7 *Conectividad 5G, IoT y Resiliencia de Centros de Datos* (8m) · S8 opc. *Arquitecturas Multi-Cloud y Continuidad Operacional* (14m).

## 8. Diagnóstico de Redes Actual (Plan 1445101) y Diseño de la 5ª Especialidad 2032

La malla vigente de *Ingeniería en Redes y Telecomunicaciones* de Duoc UC (`Plan 1445101`, 134–136 SCT) dedica demasiado espacio a soporte manual/legado (*IT Essentials*, *Instalaciones*, *Comunicaciones Corporativas*, *Telepresencia*), introduce programación/IA recién en S6–S7 y carece de Física Aplicada, Cálculo/Probabilidad y de los ejes 2032 (**AI Networking / GPU Fabrics**, **5G Privado / 6G / Satelital LEO**, **SASE / Zero Trust / Criptografía Post-Cuántica** y **Green Networking**).

La 5ª especialidad diseñada —**Infraestructura Autónoma, Cloud y Telecomunicaciones (Redes 2032)**, con salida TNS *Técnico en Redes Inteligentes e Infraestructura Cloud*— se monta sobre el Plan Común de 3 semestres para formar arquitectos de redes programables, autónomas (AIOps y Gemelos Digitales) y resilientes.

## 9. Anexo Completo: 80 Fichas Curriculares (Competencia Clave + 5 Contenidos Claves)

### 9.1 Plan Común (Semestres 1 a 3 — 13 Asignaturas)

#### 1. Fundamentos de Programación y Pensamiento Computacional

**Competencia clave:** Aplica principios de lógica computacional y programación estructurada para construir programas modulares que resuelvan problemas algorítmicos acotados (Bloom L3).

**5 Contenidos claves:**

1. **Descomposición y pensamiento algorítmico:** abstracción de problemas, pseudocódigo, diagramas de flujo y trazabilidad de ejecución paso a paso.

2. **Estructuras de control y modularidad:** condicionales, ciclos, funciones con paso de parámetros, alcance de variables y manejo básico de excepciones.

3. **Estructuras de datos básicas:** arreglos, listas, diccionarios, conjuntos y manipulación de cadenas de texto en memoria.

4. **Persistencia simple y entrada/salida:** lectura y escritura de archivos estructurados (CSV, JSON) y consumo básico de datos externos.

5. **Buenas prácticas y control de versiones:** depuración sistemática, pruebas unitarias iniciales, estilo de código y flujo básico con Git.

#### 2. Matemática Aplicada: Cálculo y Matemática Discreta

**Competencia clave:** Aplica herramientas de cálculo diferencial/integral y matemática discreta para formalizar modelos computacionales, tasas de cambio y estructuras lógicas (Bloom L3).

**5 Contenidos claves:**

1. **Lógica proposicional y demostración:** tablas de verdad, cuantificadores, equivalencias lógicas e inducción matemática aplicada a algoritmos.

2. **Teoría de conjuntos, relaciones y grafos:** funciones, combinatoria básica, árboles y representación formal de redes y estados.

3. **Funciones y límites en contexto TI:** crecimiento asintótico de funciones, continuidad y comportamiento en el límite para análisis computacional.

4. **Cálculo diferencial aplicado:** derivadas, regla de la cadena, optimización básica de funciones y análisis de sensibilidad.

5. **Cálculo integral y series:** integración definida, áreas bajo la curva y sumatorias aplicadas a probabilidades y desempeño de sistemas.

#### 3. Arquitectura de Computadores y Sistemas Operativos

**Competencia clave:** Analiza el funcionamiento interno del hardware y del sistema operativo para diagnosticar rendimiento, concurrencia y uso de recursos computacionales (Bloom L4).

**5 Contenidos claves:**

1. **Representación de datos y lógica digital:** sistemas binarios, aritmética de punto flotante, compuertas lógicas y organización CPU-memoria.

2. **Jerarquía de memoria y almacenamiento:** caché, memoria virtual, paginación y su impacto directo en latencia y rendimiento de aplicaciones.

3. **Gestión de procesos e hilos:** planificación de CPU, concurrencia, condiciones de carrera, semáforos y prevención de bloqueos mutuos.

4. **Sistemas de archivos y permisos:** inodos, particiones, control de acceso, usuarios y administración operativa en entornos Linux.

5. **Automatización en línea de comandos:** shell scripting, monitoreo de recursos del sistema y diagnóstico de fallas de infraestructura base.

#### 4. Comunicación Técnica, Trabajo en Equipo y Ética Prof.

**Competencia clave:** Evalúa dilemas éticos y normativos en contextos tecnológicos mientras comunica informes técnicos de forma inclusiva y lidera dinámicas colaborativas (Bloom L5).

**5 Contenidos claves:**

1. **Comunicación técnica efectiva:** redacción estructurada de informes de ingeniería, documentación técnica y presentaciones ejecutivas.

2. **Trabajo en equipos multidisciplinarios:** roles, liderazgo colaborativo, gestión de conflictos y coordinación en entornos presenciales y remotos.

3. **Ética profesional en ingeniería TI:** códigos de conducta, responsabilidad social, propiedad intelectual e integridad en el ejercicio técnico.

4. **Diversidad, inclusión y accesibilidad:** sesgos inconscientes, diseño inclusivo y comunicación respetuosa con grupos de interés diversos.

5. **Marco normativo base en Chile:** derechos digitales, protección de datos personales y responsabilidades legales del profesional TI.

#### 5. Paradigmas de Programación y Análisis de Algoritmos

**Competencia clave:** Analiza y selecciona paradigmas de programación, estructuras de datos y algoritmos eficientes justificando su complejidad temporal y espacial (Bloom L4).

**5 Contenidos claves:**

1. **Programación orientada a objetos y funcional:** encapsulamiento, polimorfismo, composición, inmutabilidad y funciones de orden superior.

2. **Estructuras de datos avanzadas:** pilas, colas, tablas hash, árboles balanceados y grafos con sus operaciones y costos asociados.

3. **Análisis de complejidad algorítmica:** notación asintótica (Big-O, Omega, Theta), recurrencias y comparación empírica de rendimiento.

4. **Estrategias de diseño algorítmico:** dividir y conquistar, algoritmos voraces (greedy), búsqueda en grafos y programación dinámica.

5. **Principios de diseño limpio:** principios SOLID, manejo de dependencias y pruebas automatizadas de correctitud y rendimiento.

#### 6. Álgebra Lineal y Estadística Descriptiva para TI

**Competencia clave:** Aplica operaciones matriciales, espacios vectoriales y estadística descriptiva para transformar, resumir e interpretar conjuntos de datos tecnológicos (Bloom L3).

**5 Contenidos claves:**

1. **Vectores y matrices en computación:** operaciones matriciales, sistemas de ecuaciones lineales, rango y factorización básica.

2. **Transformaciones lineales y valores propios:** espacios vectoriales, proyecciones, autovalores/autovectores y base para reducción de dimensionalidad.

3. **Estadística descriptiva univariada:** medidas de tendencia central, dispersión, asimetría y detección de valores atípicos (outliers).

4. **Análisis bivariado y correlación:** covarianza, correlación lineal y de rango, tablas de contingencia y visualización exploratoria.

5. **Implementación computacional:** uso de librerías numéricas (NumPy/Pandas) para automatizar cálculos matriciales y reportes descriptivos.

#### 7. Fundamentos de Bases de Datos y Modelamiento

**Competencia clave:** Analiza requerimientos de información para diseñar, normalizar y consultar bases de datos relacionales y no relacionales asegurando integridad y desempeño (Bloom L4).

**5 Contenidos claves:**

1. **Modelamiento conceptual y lógico:** diagramas entidad-relación, cardinalidad, reglas de negocio y paso a modelo relacional.

2. **Normalización e integridad de datos:** formas normales (1FN a BCNF), llaves primarias/foráneas y restricciones declarativas.

3. **Lenguaje SQL aplicado:** consultas complejas, joins, subconsultas, agregaciones, vistas y funciones de ventana.

4. **Transacciones y concurrencia:** propiedades ACID, niveles de aislamiento, bloqueos e introducción a índices y planes de ejecución.

5. **Introducción a NoSQL:** criterios de selección y modelamiento básico para bases documentales y clave-valor.

#### 8. Física Aplicada a TI: Electricidad, Señales y Sistemas

**Competencia clave:** Aplica principios físicos de electricidad, electromagnetismo y teoría de señales para comprender hardware, sensores y medios de transmisión de datos (Bloom L3).

**5 Contenidos claves:**

1. **Fundamentos de electricidad y circuitos:** ley de Ohm, potencia eléctrica, circuitos DC/AC y consumo energético en equipos computacionales.

2. **Semiconductores y electrónica digital base:** diodos, transistores, conversión analógico-digital (ADC/DAC) e interfaz con sensores.

3. **Ondas y propagación electromagnética:** frecuencia, longitud de onda, espectro radioeléctrico, atenuación e interferencia en medios inalámbricos.

4. **Óptica física aplicada a fibra óptica:** reflexión total interna, dispersión, ancho de banda óptico y pérdidas de señal.

5. **Análisis de señales y ruido:** dominio del tiempo y frecuencia (nociones de Fourier), relación señal-ruido (SNR) y capacidad de canal.

#### 9. Probabilidad, Inferencia Estadística y Análisis Numérico

**Competencia clave:** Evalúa modelos cuantitativos e hipótesis mediante inferencia estadística y métodos numéricos para sustentar decisiones de ingeniería bajo incertidumbre (Bloom L5).

**5 Contenidos claves:**

1. **Probabilidad y variables aleatorias:** probabilidad condicional, teorema de Bayes y distribuciones discretas y continuas clave.

2. **Muestreo y estimación:** teorema del límite central, estimadores puntuales, intervalos de confianza y tamaño muestral.

3. **Pruebas de hipótesis e inferencia:** errores tipo I/II, p-valor, pruebas paramétricas/no paramétricas y análisis de varianza (ANOVA).

4. **Regresión lineal y validación:** mínimos cuadrados, evaluación de residuos, bondad de ajuste y diagnóstico de supuestos.

5. **Métodos numéricos computacionales:** propagación de errores, resolución numérica de ecuaciones, interpolación y aproximación.

#### 10. Redes, Infraestructura Cloud y Ciberseguridad Base

**Competencia clave:** Evalúa arquitecturas de redes digitales, servicios cloud y controles de ciberseguridad para asegurar conectividad confiable y resiliencia operativa (Bloom L5).

**5 Contenidos claves:**

1. **Modelo OSI/TCP-IP y direccionamiento:** subredes IPv4/IPv6, enrutamiento básico, conmutación LAN y protocolos DNS/HTTP/TLS.

2. **Servicios fundamentales de Cloud:** modelos IaaS/PaaS/SaaS, responsabilidad compartida, cómputo, almacenamiento y redes virtuales (VPC).

3. **Fundamentos de ciberseguridad:** tríada CIA, vectores de ataque comunes, gestión de identidades (IAM) y principios de seguridad por diseño.

4. **Resiliencia y continuidad operativa:** respaldos, alta disponibilidad básica, monitoreo de servicios y respuesta inicial ante incidentes.

5. **Alineación a certificaciones base:** preparación práctica vinculada a AWS Cloud Practitioner, Azure AZ-900 y CertiProf CSFPC.

#### 11. Desarrollo Full Stack e Ingeniería de Software

**Competencia clave:** Crea aplicaciones web Full Stack aplicando procesos de ingeniería de software, arquitectura en capas y metodologías ágiles con foco en calidad (Bloom L6).

**5 Contenidos claves:**

1. **Ingeniería de requisitos y modelamiento:** historias de usuario, criterios de aceptación, casos de uso y prototipado funcional.

2. **Desarrollo Frontend moderno:** arquitectura basada en componentes, consumo de APIs, gestión de estado y accesibilidad web.

3. **Desarrollo Backend y APIs REST:** diseño de endpoints, autenticación/autorización, validación de datos e integración con bases de datos.

4. **Ciclo de vida y metodologías ágiles:** Scrum, Kanban, gestión de backlog, revisiones de código y entrega incremental.

5. **Aseguramiento de calidad inicial:** pruebas automatizadas, estándares de codificación, documentación técnica y despliegue funcional.

#### 12. Análisis de Datos y Fundamentos de IA Aplicada

**Competencia clave:** Analiza conjuntos de datos reales y aplica modelos base de aprendizaje automático para extraer patrones, visualizar hallazgos y apoyar decisiones (Bloom L4).

**5 Contenidos claves:**

1. **Limpieza y preparación de datos:** tratamiento de valores faltantes, transformación de variables y construcción de datasets analíticos.

2. **Análisis exploratorio y visualización:** diseño de gráficos efectivos, detección de patrones y comunicación clara de insights.

3. **Fundamentos de Machine Learning:** aprendizaje supervisado (regresión, clasificación) y no supervisado (clustering) con scikit-learn.

4. **Evaluación básica de modelos:** partición entrenamiento/prueba, métricas (accuracy, precisión, recall, RMSE) y sobreajuste.

5. **Uso responsable de IA generativa:** fundamentos de LLMs, prompting estructurado, límites técnicos y verificación de resultados.

#### 13. DevOps, Contenedores y Calidad de Software

**Competencia clave:** Analiza y automatiza flujos de integración, despliegue continuo y contenedorización para elevar la confiabilidad y calidad del software (Bloom L4).

**5 Contenidos claves:**

1. **Cultura DevOps y flujo de entrega:** colaboración desarrollo-operaciones, métricas DORA y automatización de entornos.

2. **Contenedores y virtualización ligera:** creación de imágenes Docker, redes de contenedores, volúmenes y orquestación local (Compose).

3. **Pipelines CI/CD:** automatización de compilación, pruebas unitarias, análisis estático de código y despliegue en la nube.

4. **Aseguramiento de calidad automatizado:** pruebas de integración, cobertura de código, gestión de defectos y control de versiones.

5. **Alineación a CERTIFIKA:** prácticas orientadas a CertiProf DevOps Essentials (DEPC) y buenas prácticas de operación.

### 9.2 Núcleo IBT Transversal y Salida Intermedia TNS (Semestres 4 a 8 — 7 Asignaturas)

#### 1. Ética, Regulación, Sostenibilidad y ODS en TI

**Competencia clave:** Evalúa el impacto social, legal, ético y ambiental de soluciones tecnológicas considerando ODS, costo de ciclo de vida y carbono neto cero (Bloom L5).

**5 Contenidos claves:**

1. **Desarrollo sostenible y 17 ODS:** evaluación de impactos positivos y externalidades de proyectos TI en sociedad y medio ambiente.

2. **Green IT y carbono neto cero:** medición de huella energética en software, nube e IA, eficiencia de recursos y economía circular.

3. **Costo del ciclo de vida tecnológico:** análisis integral desde diseño y operación hasta obsolescencia y disposición responsable.

4. **Marco regulatorio tecnológico:** protección de datos personales (Ley 21.719), ciberseguridad, propiedad intelectual y gobernanza de IA.

5. **Ética aplicada, diversidad e inclusión:** auditoría de sesgos, accesibilidad universal y responsabilidad profesional ante la sociedad.

#### 2. Portafolio de Título Técnico y Práctica Laboral (TNS)

**Competencia clave:** Crea e implementa soluciones técnicas integradas en un entorno laboral real, demostrando autonomía operativa para el título Técnico de Nivel Superior (Bloom L6).

**5 Contenidos claves:**

1. **Diagnóstico en contexto productivo:** levantamiento de requerimientos técnicos y operación de sistemas en una organización real.

2. **Ejecución técnica supervisada:** implementación de componentes, pruebas funcionales y resolución de incidencias bajo estándares del rubro.

3. **Integración de competencias del ciclo técnico:** articulación práctica de conocimientos del Plan Común y de los semestres S4–S5.

4. **Documentación y portafolio de evidencias:** registro verificable de entregables, métricas de desempeño y lecciones aprendidas.

5. **Defensa y ética en el trabajo:** presentación técnica de resultados, trabajo en equipo y cumplimiento de normas de seguridad laboral.

#### 3. Gestión de Proyectos, Evaluación Econ. y Finanzas TI

**Competencia clave:** Evalúa la factibilidad técnica y financiera de proyectos de ingeniería TI, planificando alcance, presupuestos, riesgos y equipos multidisciplinarios (Bloom L5).

**5 Contenidos claves:**

1. **Formulación y planificación de proyectos:** alcance, cronograma, EDT/WBS, metodologías híbridas (ágiles y predictivas) y KPIs.

2. **Evaluación económica y financiera:** flujos de caja, VAN, TIR, periodo de recuperación (Payback), CAPEX/OPEX y ROI tecnológico.

3. **Gestión de presupuestos y costos TI:** estimación de licencias, nube (FinOps básico), equipo humano y costo total de propiedad (TCO).

4. **Gestión de riesgos, proveedores y contratos:** identificación de riesgos técnicos/financieros, SLAs y planes de mitigación.

5. **Liderazgo y gobierno de equipos:** gestión de stakeholders, toma de decisiones y comunicación ejecutiva de avances.

#### 4. Metodología de Indagación y Experimentación Aplicada

**Competencia clave:** Evalúa problemas de ingeniería mediante búsqueda en literatura técnica, formulación de hipótesis y diseño experimental riguroso (Bloom L5).

**5 Contenidos claves:**

1. **Formulación de problemas de ingeniería:** delimitación de preguntas técnicas, alcance, restricciones y estado del arte.

2. **Búsqueda crítica en literatura y estándares:** revisión de papers, RFCs, normas ISO/IEEE, códigos técnicos y bases de datos.

3. **Diseño de experimentos aplicados:** variables independientes/dependientes, control de sesgos, benchmarks y reproducibilidad.

4. **Recolección y análisis de evidencia:** validación estadística de resultados, interpretación de limitaciones y análisis de errores.

5. **Comunicación científica y técnica:** estructuración de artículos técnicos, reportes experimentales y citación ética.

#### 5. Proyecto Integrador de Especialidad (Capstone)

**Competencia clave:** Crea una solución de ingeniería aplicada para un problema definido a grandes rasgos, integrando restricciones de seguridad, costo, normativa y sostenibilidad (Bloom L6).

**5 Contenidos claves:**

1. **Análisis de problema definido a grandes rasgos:** diagnóstico con contraparte real, múltiples asuntos técnicos e intereses contrapuestos.

2. **Diseño arquitectónico con restricciones:** evaluación de alternativas considerando seguridad pública, presupuesto, ciclo de vida y carbono neto cero.

3. **Construcción e integración de prototipo funcional:** desarrollo iterativo, pruebas de validación y documentación de ingeniería.

4. **Verificación experimental de desempeño:** medición de métricas técnicas, usabilidad, seguridad y cumplimiento normativo.

5. **Defensa técnica ante comité:** presentación ejecutiva, justificación de trade-offs y demostración de los Atributos del Graduado.

#### 6. Práctica Profesional de Ingeniería

**Competencia clave:** Crea y gestiona soluciones de ingeniería aplicada en un entorno organizacional real, asumiendo responsabilidad técnica, ética y colaborativa (Bloom L6).

**5 Contenidos claves:**

1. **Inserción en equipos de ingeniería:** diagnóstico organizacional, análisis de arquitectura vigente y definición de plan de trabajo.

2. **Diseño y desarrollo de mejoras aplicadas:** aporte concreto a sistemas, modelos, software o infraestructura en producción.

3. **Gestión de calidad, riesgos y seguridad:** aplicación de estándares profesionales, control de cambios y cumplimiento normativo.

4. **Colaboración multidisciplinaria y comunicación:** reporte a jefaturas técnicas, coordinación con usuarios y trabajo en equipo.

5. **Evaluación de desempeño profesional:** reflexión crítica sobre brechas, aprendizaje autónomo y validación de competencias de egreso.

#### 7. Actividad de Titulación (Proyecto de Ing. Aplicada)

**Competencia clave:** Crea, valida y defiende integralmente un proyecto de ingeniería aplicada que evidencia el logro de los 11 Atributos del Graduado IBT (Bloom L6).

**5 Contenidos claves:**

1. **Definición formal y justificación del proyecto:** problema aplicado de ingeniería, objetivos, estado del arte y viabilidad económica.

2. **Ingeniería de diseño y arquitectura:** especificación detallada de componentes, estándares, seguridad y sostenibilidad ambiental.

3. **Implementación y validación empírica:** desarrollo de la solución, pruebas experimentales y análisis cuantitativo de resultados.

4. **Evaluación de impactos y ciclo de vida:** análisis financiero, operativo, legal, ético y de huella de carbono de la solución.

5. **Memoria técnica y defensa ante comisión:** redacción formal de ingeniería y sustentación oral rigurosa ante pares evaluadores.

### 9.3 Especialidad 1: Inteligencia Artificial (12 Asignaturas)

#### 1. Optimización y Matemática para IA

**Competencia clave:** Analiza los fundamentos matemáticos de optimización y cálculo multivariable que sustentan el entrenamiento y convergencia de modelos de IA (Bloom L4).

**5 Contenidos claves:**

1. **Cálculo multivariable aplicado:** derivadas parciales, gradientes, jacobianos, hessianos y regla de la cadena en grafos computacionales.

2. **Álgebra matricial para aprendizaje:** descomposiciones SVD, PCA, normas vectoriales y proyecciones en espacios de alta dimensión.

3. **Optimización convexa y no convexa:** mínimos locales/globales, condiciones de optimalidad y restricciones con multiplicadores de Lagrange.

4. **Algoritmos de optimización modernos:** descenso de gradiente estocástico (SGD), momentum, Adam y tasas de aprendizaje adaptativas.

5. **Regularización y estabilidad numérica:** penalizaciones L1/L2, condicionamiento numérico y convergencia en entrenamiento a escala.

#### 2. Machine Learning Aplicado

**Competencia clave:** Analiza y construye modelos de aprendizaje supervisado y no supervisado seleccionando algoritmos y métricas acordes al problema de ingeniería (Bloom L4).

**5 Contenidos claves:**

1. **Modelos supervisados clásicos:** regresión regularizada, árboles de decisión, Random Forest, Gradient Boosting (XGBoost/LightGBM) y SVM.

2. **Aprendizaje no supervisado:** clustering (K-means, DBSCAN, jerárquico), reducción de dimensionalidad y detección de anomalías.

3. **Ingeniería de características y pipelines:** codificación, escalamiento, selección de variables y prevención de fuga de datos (data leakage).

4. **Validación rigurosa y ajuste:** validación cruzada estratificada, búsqueda de hiperparámetros y curvas ROC-AUC / Precisión-Recall.

5. **Interpretación de resultados:** importancia de variables, análisis de errores y empaquetamiento inicial de modelos.

#### 3. Procesamiento de Datos e Infraestructura GPU/Cloud

**Competencia clave:** Analiza y opera entornos de procesamiento de datos y cómputo acelerado por GPU/Cloud para entrenar modelos de IA de manera eficiente (Bloom L4).

**5 Contenidos claves:**

1. **Preparación de datasets a escala:** curación, versionado de datos, balanceo de clases y formatos optimizados (Parquet, TFRecord).

2. **Arquitectura de aceleradores:** fundamentos de GPUs/TPUs, memoria VRAM, paralelismo de datos y precisión mixta (FP16/BF16).

3. **Entrenamiento distribuido en la nube:** gestión de instancias GPU, contenedores optimizados y almacenamiento de alto rendimiento.

4. **Pipelines de ingestión para IA:** automatización de preprocesamiento, streaming de lotes y monitoreo de cuellos de botella I/O.

5. **Control de costos y eficiencia:** estimación de consumo computacional, uso de instancias spot y perfilado de rendimiento.

#### 4. Deep Learning, NLP y Visión por Computador

**Competencia clave:** Evalúa y entrena arquitecturas de redes neuronales profundas aplicadas a lenguaje natural y visión por computador con validación experimental (Bloom L5).

**5 Contenidos claves:**

1. **Redes neuronales profundas y entrenamiento:** backpropagation, funciones de activación, normalización, dropout y transfer learning.

2. **Visión por computador aplicada:** redes convolucionales (CNN), detección de objetos, segmentación y aumento de datos.

3. **Procesamiento de lenguaje natural (NLP):** tokenización, embeddings semánticos, búsqueda vectorial y clasificación de texto.

4. **Arquitectura Transformer:** mecanismos de atención, encoders/decoders y adaptación de modelos preentrenados (fine-tuning).

5. **Evaluación comparativa de modelos:** benchmarks de latencia, memoria, exactitud y robustez ante datos fuera de distribución.

#### 5. Evaluación de Sesgos, Explicabilidad y Seguridad IA

**Competencia clave:** Evalúa riesgos éticos, sesgos algorítmicos y vulnerabilidades de seguridad en sistemas de IA aplicando técnicas de explicabilidad y marcos regulatorios (Bloom L5).

**5 Contenidos claves:**

1. **Auditoría de sesgos y equidad (Fairness):** métricas de disparidad demográfica, detección de sesgos en datos y técnicas de mitigación.

2. **Inteligencia Artificial Explicable (XAI):** SHAP, LIME, mapas de saliencia y trazabilidad comprensible para usuarios y auditores.

3. **Seguridad adversarial en IA:** ataques de evasión, envenenamiento de datos, prompt injection y fuga de información sensible.

4. **Evaluación de alucinaciones y confiabilidad:** pruebas de estrés (red teaming de IA), calibración de incertidumbre y guardrails.

5. **Cumplimiento normativo y estándares:** ISO/IEC 42001, NIST AI RMF y regulación emergente de sistemas de IA de alto riesgo.

#### 6. Prototipado y Despliegue de Soluciones de IA

**Competencia clave:** Crea y despliega aplicaciones productivas que integran modelos de IA mediante APIs, interfaces usables y monitoreo básico de operación (Bloom L6).

**5 Contenidos claves:**

1. **Empaquetamiento y serving de modelos:** exposición mediante FastAPI, ONNX Runtime, colas asíncronas y contenedores Docker.

2. **Integración de modelos en aplicaciones:** diseño de flujos extremo a extremo, manejo de latencia, caché y degradación elegante.

3. **Evaluación con usuarios reales:** pruebas de usabilidad, métricas de negocio vs. métricas de ML y ciclos de retroalimentación.

4. **Despliegue en servicios cloud:** publicación automatizada, gestión de secretos, escalamiento básico y registro de eventos.

5. **Documentación técnica de productos IA:** model cards, contratos de API y guía de operación para equipos técnicos.

#### 7. IA Generativa, LLMs y Sistemas Agénticos

**Competencia clave:** Crea soluciones avanzadas basadas en LLMs, arquitecturas RAG y agentes autónomos evaluando precisión, costo, latencia y seguridad (Bloom L6).

**5 Contenidos claves:**

1. **Ingeniería de prompts y salidas estructuradas:** técnicas avanzadas, esquemas JSON estrictos y evaluación sistemática (evals).

2. **Arquitecturas RAG en producción:** chunking, bases vectoriales, búsqueda híbrida, reranking y citación verificable de fuentes.

3. **Adaptación de modelos fundacionales:** fine-tuning eficiente (LoRA/PEFT), selección open-weights vs. APIs y gestión de contexto.

4. **Sistemas agénticos y uso de herramientas:** function calling, memoria, planificación multi-paso y orquestación multi-agente.

5. **Control y supervisión en producción:** guardrails, human-in-the-loop, trazabilidad de llamadas y control de costos por token.

#### 8. MLOps y Despliegue Sostenible (Green AI)

**Competencia clave:** Crea pipelines MLOps automatizados y sostenibles que monitorean deriva, calidad y huella energética de modelos en producción (Bloom L6).

**5 Contenidos claves:**

1. **Registro y trazabilidad de experimentos:** versionado de código, datos y modelos (MLflow/DVC) con reproducibilidad garantizada.

2. **CI/CD/CT para Machine Learning:** automatización de pruebas de datos, reentrenamiento continuo y despliegues canary/shadow.

3. **Monitoreo en producción:** detección de data drift, concept drift, degradación de métricas y alertas automatizadas.

4. **Green AI y eficiencia energética:** medición de emisiones de entrenamiento/inferencia, optimización de cómputo y carbono neto cero.

5. **Operación confiable y gobierno MLOps:** control de accesos, auditoría de versiones y planes de rollback ante fallas.

#### 9. Arquitectura Empresarial de IA y Gobierno

**Competencia clave:** Crea arquitecturas corporativas de IA alineadas al negocio, estableciendo gobierno, gestión de riesgos y escalamiento organizacional (Bloom L6).

**5 Contenidos claves:**

1. **Arquitectura de referencia empresarial:** integración de plataformas de datos, modelos, APIs y sistemas legados corporativos.

2. **Gobierno y ciclo de vida de portafolio IA:** priorización de casos de uso, comités de ética y políticas internas de adopción.

3. **Gestión de riesgos y continuidad:** dependencia de proveedores, soberanía de datos, privacidad y planes de contingencia.

4. **Seguridad y cumplimiento a escala:** control de accesos empresariales, auditoría continua y alineación con ISO 42001.

5. **Adopción organizacional y valor:** gestión del cambio, medición de impacto económico y habilitación de equipos internos.

#### 10. Edge AI y Aprendizaje por Refuerzo

**Competencia clave:** Crea modelos compactos para dispositivos de borde y agentes de aprendizaje por refuerzo optimizando latencia, memoria y consumo energético (Bloom L6).

**5 Contenidos claves:**

1. **Compresión y optimización de modelos:** cuantización, poda (pruning) y destilación de conocimiento para hardware limitado.

2. **Despliegue en dispositivos Edge:** inferencia en microcontroladores, SBCs y móviles (TensorRT, TFLite, ONNX) con baja latencia.

3. **Fundamentos de aprendizaje por refuerzo:** procesos de decisión de Markov (MDP), funciones de valor y políticas óptimas.

4. **Deep Reinforcement Learning:** Q-learning profundo, métodos de gradiente de política y entrenamiento en entornos simulados.

5. **Evaluación de eficiencia energética:** trade-offs entre exactitud, consumo eléctrico y autonomía en aplicaciones embebidas.

#### 11. Electivo de Profundización en IA

**Competencia clave:** Evalúa e integra tendencias emergentes y aplicaciones sectoriales de IA adaptadas a industrias estratégicas como salud, agro, minería o finanzas (Bloom L5).

**5 Contenidos claves:**

1. **Estado del arte sectorial:** análisis de casos reales de IA en industrias clave y restricciones específicas del dominio.

2. **Selección de arquitecturas especializadas:** modelos multimodales, series temporales profundas o grafos según necesidad.

3. **Integración con datos y normativa sectorial:** estándares de interoperabilidad, privacidad y validación con expertos de dominio.

4. **Evaluación de desempeño e impacto:** comparación experimental frente a soluciones tradicionales y análisis costo-beneficio.

5. **Prototipo aplicado de profundización:** desarrollo y presentación crítica de una solución sectorial verificable.

#### 12. Seminario de Tendencias y Certificación CERTIFIKA (IA)

**Competencia clave:** Evalúa críticamente avances recientes en IA y consolida su preparación para certificaciones internacionales mediante aprendizaje autónomo (Bloom L5).

**5 Contenidos claves:**

1. **Lectura crítica de literatura técnica:** análisis de papers recientes, reportes de industria y evaluación de madurez tecnológica.

2. **Preparación para certificaciones hyperscalers:** dominios clave de AWS Certified AI Practitioner y Microsoft Azure AI Fundamentals.

3. **Certificaciones ad hoc CertiProf:** repaso aplicado de Generative AI (GAIPC), Prompt Engineering y AI Governance.

4. **Simulacros y cierre de brechas:** diagnósticos de examen, resolución de escenarios prácticos y retroalimentación.

5. **Plan de desarrollo profesional continuo:** hoja de ruta de actualización tecnológica y portafolio público profesional.

### 9.4 Especialidad 2: Ciencia de Datos (12 Asignaturas)

#### 1. Inferencia Estadística Avanzada y Modelos Lineales

**Competencia clave:** Analiza fenómenos complejos mediante modelos lineales generalizados y estadística multivariante validando supuestos con rigor matemático (Bloom L4).

**5 Contenidos claves:**

1. **Estimación avanzada y máxima verosimilitud:** propiedades de estimadores, pruebas de razón de verosimilitud e intervalos asintóticos.

2. **Regresión lineal múltiple y diagnóstico:** multicolinealidad, heterocedasticidad, influencia, transformación y selección de modelos.

3. **Modelos lineales generalizados (GLM):** regresión logística, Poisson y binomial negativa aplicadas a conteos y clasificación.

4. **Análisis multivariante:** componentes principales (PCA), análisis factorial, análisis discriminante y distancias estadísticas.

5. **Estadística no paramétrica y remuestreo:** bootstrap, permutaciones y pruebas robustas ante violación de normalidad.

#### 2. Machine Learning Estadístico

**Competencia clave:** Analiza y compara algoritmos de aprendizaje estadístico controlando el equilibrio sesgo-varianza y la capacidad de generalización (Bloom L4).

**5 Contenidos claves:**

1. **Teoría de aprendizaje estadístico:** descomposición sesgo-varianza, sobreajuste, validación cruzada y criterios AIC/BIC.

2. **Regularización y selección de variables:** Ridge, Lasso, Elastic Net y modelos aditivos generalizados (GAM).

3. **Ensambles y árboles avanzados:** Bagging, Random Forest, Gradient Boosting y calibración de probabilidades.

4. **Manejo de desbalance y métricas de negocio:** curvas PR, costos asimétricos de error y selección óptima de umbrales.

5. **Interpretabilidad estadística:** efectos parciales (PDP/ICE), intervalos de predicción y comunicación transparente de incertidumbre.

#### 3. Bases de Datos Analíticas y Narrativa Visual de Datos

**Competencia clave:** Analiza grandes volúmenes de datos en motores analíticos y diseña visualizaciones narrativas que guían decisiones estratégicas (Bloom L4).

**5 Contenidos claves:**

1. **Modelamiento analítico y SQL avanzado:** esquemas estrella, CTEs recursivas, funciones de ventana y optimización de consultas OLAP.

2. **Principios de percepción visual y diseño:** elección de gráficos, jerarquía visual, accesibilidad cromática y prevención de engaños.

3. **Tableros ejecutivos interactivos:** construcción de KPIs, filtros dinámicos y drill-down en herramientas BI y Python.

4. **Data Storytelling:** estructuración de hallazgos complejos en narrativas claras adaptadas a audiencias técnicas y directivas.

5. **Automatización de reportes analíticos:** actualización programada, control de consistencia y validación de fuentes.

#### 4. Diseño de Experimentos e Inferencia Causal

**Competencia clave:** Evalúa relaciones de causa-efecto mediante experimentos controlados y métodos cuasi-experimentales para validar intervenciones reales (Bloom L5).

**5 Contenidos claves:**

1. **Fundamentos de causalidad:** contrafactuales, sesgo de selección, variables confusoras y diagramas causales (DAGs).

2. **Experimentación controlada (A/B Testing):** aleatorización, cálculo de potencia estadística, tamaño muestral y pruebas secuenciales.

3. **Diseños experimentales avanzados:** bloques aleatorizados, diseños factoriales y manejo de múltiples comparaciones.

4. **Inferencia causal observacional:** Propensity Score Matching, diferencias en diferencias (DiD) y regresión discontinua.

5. **Ética y validez experimental:** amenazas a la validez interna/externa y comunicación honesta de efectos estimados.

#### 5. Gobernanza, Calidad y Privacidad de Datos

**Competencia clave:** Evalúa políticas de calidad, privacidad y gobierno de datos asegurando cumplimiento regulatorio y uso ético de la información (Bloom L5).

**5 Contenidos claves:**

1. **Marcos de gobierno de datos:** DAMA-DMBOK, roles (Data Owner/Steward), catálogos de datos y trazabilidad de linaje.

2. **Dimensiones y métricas de calidad:** completitud, exactitud, consistencia, oportunidad y monitoreo automatizado de anomalías.

3. **Privacidad y protección de datos:** Ley 21.719 en Chile, consentimiento informado, minimización y gestión de datos sensibles.

4. **Técnicas de anonimización y seguridad:** seudonimización, k-anonimato, privacidad diferencial básica y control de acceso.

5. **Auditoría y ética analítica:** evaluación de sesgos en fuentes de datos, transparencia y responsabilidad organizacional.

#### 6. Series de Tiempo y Minería de Datos No Estructurados

**Competencia clave:** Evalúa y construye modelos de pronóstico temporal y extracción de conocimiento desde texto y datos no estructurados (Bloom L5).

**5 Contenidos claves:**

1. **Descomposición y estacionariedad:** tendencia, estacionalidad, autocorrelación (ACF/PACF) y transformaciones temporales.

2. **Modelos clásicos de pronóstico:** suavizamiento exponencial (Holt-Winters), ARIMA/SARIMA y modelos con regresores externos.

3. **Pronóstico moderno y validación temporal:** backtesting rodante, Prophet/ML para series y evaluación de intervalos de pronóstico.

4. **Minería de texto aplicada:** preprocesamiento, TF-IDF, modelado de tópicos, análisis de sentimiento y embeddings.

5. **Análisis de grafos y redes:** medidas de centralidad, detección de comunidades y extracción de patrones relacionales.

#### 7. Investigación de Operaciones y Optimización

**Competencia clave:** Crea modelos matemáticos de optimización prescriptiva para asignar recursos escasos y resolver problemas complejos bajo restricciones (Bloom L6).

**5 Contenidos claves:**

1. **Programación lineal y análisis de sensibilidad:** formulación, método simplex, precios sombra y holguras económicas.

2. **Programación entera y mixta (MILP):** variables binarias, decisiones lógicas, localización de instalaciones y ruteo.

3. **Optimización en redes:** flujo máximo, camino más corto, transporte y asignación óptima de recursos.

4. **Metaheurísticas y problemas a escala:** algoritmos genéticos, búsqueda tabú y recocido simulado para problemas NP-hard.

5. **Implementación en solvers computacionales:** modelamiento en Python (PuLP/OR-Tools) y traducción a decisiones de negocio.

#### 8. Analítica Avanzada en la Nube y AnalyticsOps

**Competencia clave:** Crea flujos analíticos escalables en la nube operacionalizando modelos predictivos con monitoreo continuo y control de costos (Bloom L6).

**5 Contenidos claves:**

1. **Procesamiento analítico distribuido:** arquitectura de Spark/PySpark, particionamiento y consultas sobre grandes volúmenes.

2. **Plataformas analíticas en la nube:** integración de notebooks, almacenes cloud y servicios gestionados de ciencia de datos.

3. **AnalyticsOps y ciclo de vida:** automatización de entrenamiento, versionado, pruebas de regresión y despliegue reproducible.

4. **Monitoreo de desempeño en producción:** seguimiento de métricas de negocio, deriva estadística y alertas de recalibración.

5. **Eficiencia y costos analíticos:** optimización de consultas, cómputo bajo demanda y sostenibilidad operativa.

#### 9. Simulación de Sistemas y Análisis de Riesgo

**Competencia clave:** Crea modelos de simulación estocástica para cuantificar riesgos, analizar sensibilidad y evaluar escenarios bajo alta incertidumbre (Bloom L6).

**5 Contenidos claves:**

1. **Modelamiento probabilístico de entradas:** ajuste de distribuciones empíricas, generación de números aleatorios y dependencias.

2. **Simulación Monte Carlo:** propagación de incertidumbre en proyectos, demanda, finanzas y confiabilidad operativa.

3. **Simulación de eventos discretos:** colas, cuellos de botella, utilización de recursos y rediseño de procesos de servicio.

4. **Análisis de sensibilidad y escenarios:** pruebas de estrés, valor en riesgo (VaR) y comparación de políticas de decisión.

5. **Validación y comunicación de riesgo:** verificación de modelos simulados y visualización clara de distribuciones de resultados.

#### 10. Analítica para Sostenibilidad e Impacto ESG

**Competencia clave:** Evalúa indicadores ambientales, sociales y de gobernanza (ESG) mediante modelos analíticos que apoyan estrategias de carbono neto cero (Bloom L5).

**5 Contenidos claves:**

1. **Métricas ESG y estándares internacionales:** GRI, SASB, Alcances 1-2-3 de huella de carbono y trazabilidad con los ODS.

2. **Analítica energética y de recursos:** modelamiento de consumo eléctrico, agua, residuos y detección de ineficiencias operativas.

3. **Evaluación cuantitativa de ciclo de vida:** indicadores de impacto ambiental y trade-offs económico-ecológicos.

4. **Modelamiento de riesgo climático y social:** integración de datos geoespaciales, climáticos y socioeconómicos.

5. **Reportabilidad verificable:** diseño de tableros ESG auditables y prevención de greenwashing con evidencia estadística.

#### 11. Electivo de Especialidad en Ciencia de Datos

**Competencia clave:** Evalúa metodologías cuantitativas especializadas aplicadas a un dominio elegido como analítica financiera, geoespacial o estadística bayesiana (Bloom L5).

**5 Contenidos claves:**

1. **Fundamentos del dominio elegido:** variables críticas, fuentes de datos y preguntas estratégicas del sector.

2. **Modelamiento estadístico especializado:** técnicas avanzadas acordes al área (bayesiano, espacial o scoring de riesgo).

3. **Integración de fuentes heterogéneas:** enriquecimiento de datos abiertos, APIs sectoriales y validación de calidad.

4. **Evaluación comparativa de desempeño:** contraste riguroso con benchmarks del rubro y análisis de limitaciones.

5. **Caso aplicado integral:** desarrollo y defensa de una solución analítica lista para decisión.

#### 12. Seminario de Tendencias y Certificación CERTIFIKA (Datos)

**Competencia clave:** Evalúa tendencias emergentes en ciencia de datos y consolida su preparación para certificaciones internacionales de analítica y nube (Bloom L5).

**5 Contenidos claves:**

1. **Revisión crítica de tendencias:** IA aplicada a analítica, automatización de insights y evolución del ecosistema de datos.

2. **Preparación certificaciones cloud:** dominios clave de Microsoft Azure Data Fundamentals (DP-900) y Google Data Practitioner.

3. **Certificaciones ad hoc CertiProf:** preparación en AI Professional (CAIPC), Lean Six Sigma Yellow Belt y OKR.

4. **Práctica con casos de examen:** simulacros cronometrados, resolución de brechas y análisis de escenarios.

5. **Proyección profesional continua:** construcción de portafolio reproducible y plan de aprendizaje autónomo.

### 9.5 Especialidad 3: Desarrollo de Software (12 Asignaturas)

#### 1. Arquitectura de Software y Patrones de Diseño

**Competencia clave:** Crea arquitecturas de software modulares y escalables aplicando estilos arquitectónicos, patrones de diseño y atributos de calidad (Bloom L6).

**5 Contenidos claves:**

1. **Atributos de calidad y trade-offs:** escalabilidad, disponibilidad, seguridad, rendimiento, mantenibilidad y modabilidad.

2. **Estilos arquitectónicos modernos:** arquitectura en capas, hexagonal (puertos y adaptadores), limpia y orientada a eventos.

3. **Patrones de diseño clásicos y empresariales:** creacionales, estructurales, de comportamiento y DDD táctico.

4. **Documentación de arquitectura:** modelo C4, vistas arquitectónicas y registros de decisiones de arquitectura (ADR).

5. **Evaluación arquitectónica:** detección de anti-patrones, cuellos de botella y validación mediante prototipos técnicos.

#### 2. Ingeniería de Requisitos y Diseño Centrado en Usuario

**Competencia clave:** Evalúa necesidades de negocio y usuarios para especificar requisitos verificables y diseñar interfaces accesibles e inclusivas (Bloom L5).

**5 Contenidos claves:**

1. **Elicitación y análisis de requisitos:** entrevistas, talleres con stakeholders, mapeo de procesos y requisitos funcionales/no funcionales.

2. **Especificación y trazabilidad:** historias de usuario, modelos de dominio, criterios de aceptación y gestión de cambios.

3. **Diseño centrado en el usuario (UX/UI):** arquitectura de información, wireframes, prototipos interactivos y heurísticas de usabilidad.

4. **Accesibilidad universal (WCAG):** diseño inclusivo para diversidad funcional, pruebas de contraste y navegación asistiva.

5. **Validación temprana con usuarios:** pruebas de usabilidad, métricas de experiencia e iteración basada en evidencia.

#### 3. Desarrollo Móvil, APIs e Interoperabilidad

**Competencia clave:** Analiza y construye aplicaciones móviles multiplataforma e interfaces de programación interoperables bajo estándares de industria (Bloom L4).

**5 Contenidos claves:**

1. **Desarrollo móvil multiplataforma:** arquitectura de apps, ciclo de vida, almacenamiento local, sensores y experiencia offline-first.

2. **Diseño de APIs robustas:** especificación OpenAPI/REST, GraphQL, gRPC, versionado, paginación y manejo uniforme de errores.

3. **Seguridad e identidad en APIs:** OAuth 2.0, OpenID Connect, JWT, rate limiting y protección de credenciales en clientes móviles.

4. **Patrones de integración empresarial:** webhooks, mensajería, API Gateways e interoperabilidad con sistemas externos.

5. **Rendimiento y publicación:** perfilado de batería/red, pruebas en dispositivos y empaquetamiento para tiendas.

#### 4. Verificación, Validación y Pruebas de Software (QA)

**Competencia clave:** Evalúa la calidad de sistemas de software diseñando estrategias experimentales de verificación, pruebas automatizadas y aseguramiento continuo (Bloom L5).

**5 Contenidos claves:**

1. **Estrategia y pirámide de pruebas:** pruebas unitarias, de integración, de contrato, end-to-end y de aceptación (BDD/TDD).

2. **Automatización de pruebas funcionales:** frameworks modernos de testing web/API, mocks, stubs y datos de prueba aislados.

3. **Pruebas no funcionales:** pruebas de carga, estrés, rendimiento, concurrencia y verificación de accesibilidad.

4. **Gestión de calidad y métricas:** cobertura útil, densidad de defectos, análisis de causa raíz y normas ISO/IEC 25010.

5. **Integración en CI/CD:** quality gates automatizados, reportes de regresión y cultura de calidad compartida.

#### 5. Sistemas Distribuidos, Microservicios y DevSecOps

**Competencia clave:** Crea sistemas distribuidos resilientes basados en microservicios integrando seguridad automatizada en todo el ciclo DevSecOps (Bloom L6).

**5 Contenidos claves:**

1. **Fundamentos de sistemas distribuidos:** teorema CAP, consistencia eventual, tolerancia a fallos, idempotencia y consenso básico.

2. **Diseño de microservicios y eventos:** descomposición por dominios, comunicación síncrona/asíncrona (Kafka/RabbitMQ) y sagas.

3. **Patrones de resiliencia:** circuit breaker, retries con backoff, bulkheads, descubrimiento de servicios y balanceo de carga.

4. **DevSecOps en pipelines CI/CD:** análisis SAST/DAST, escaneo de dependencias/contenedores (SBOM) y gestión segura de secretos.

5. **Despliegue sin interrupción:** estrategias blue-green, canary, feature flags y pruebas de resiliencia.

#### 6. Ingeniería de Datos y Persistencia de Alto Tráfico

**Competencia clave:** Evalúa y optimiza capas de persistencia, caché y búsqueda para sostener aplicaciones transaccionales de alta concurrencia (Bloom L5).

**5 Contenidos claves:**

1. **Optimización de bases relacionales:** índices avanzados, particionamiento, planes de ejecución y tuning de consultas críticas.

2. **Persistencia políglota:** selección e integración de motores relacionales, documentales, columnares y de búsqueda full-text.

3. **Estrategias de caché distribuido:** Redis/Memcached, patrones cache-aside/write-through, invalidación y control de latencia.

4. **Escalabilidad y replicación:** réplicas de lectura, sharding, pools de conexiones y manejo de contención transaccional.

5. **Integridad y migraciones seguras:** evolución de esquemas sin tiempo de inactividad (zero-downtime migrations) y respaldos.

#### 7. Mantenibilidad, Refactorización y Ciclo de Vida

**Competencia clave:** Evalúa sistemas existentes para gestionar deuda técnica, ejecutar refactorizaciones seguras y optimizar el costo del ciclo de vida del software (Bloom L5).

**5 Contenidos claves:**

1. **Deuda técnica y análisis estático:** métricas de acoplamiento, cohesión, complejidad ciclomática y detección de code smells.

2. **Técnicas de refactorización segura:** red de pruebas de caracterización, patrones de refactorización y mejora incremental.

3. **Modernización de sistemas legados:** patrón Strangler Fig, encapsulamiento de módulos críticos y migración controlada.

4. **Economía del ciclo de vida:** costo total de mantenimiento, documentación viva y decisiones de construir vs. comprar.

5. **Gobierno técnico y revisión de pares:** estándares de equipo, code reviews constructivos y transferencia de conocimiento.

#### 8. Arquitectura Cloud-Native y Observabilidad

**Competencia clave:** Crea aplicaciones nativas de la nube orquestadas con contenedores, observabilidad integral y control financiero FinOps (Bloom L6).

**5 Contenidos claves:**

1. **Principios Cloud-Native y 12-Factor App:** aplicaciones sin estado, configuración externalizada y portabilidad entre nubes.

2. **Orquestación con Kubernetes:** pods, despliegues, servicios, ingress, autoescalado y políticas de red y recursos.

3. **Infraestructura como Código (IaC):** aprovisionamiento declarativo con Terraform y gestión reproducible de ambientes.

4. **Observabilidad de tres pilares:** logs estructurados, métricas (Prometheus) y trazas distribuidas (OpenTelemetry).

5. **FinOps para ingeniería de software:** visibilidad de costos por servicio, dimensionamiento óptimo y eficiencia de recursos.

#### 9. Confiabilidad de Sitios (SRE) y Software Verde

**Competencia clave:** Crea estrategias de confiabilidad operativa (SRE) y prácticas de Green Coding para maximizar disponibilidad y reducir la huella de carbono (Bloom L6).

**5 Contenidos claves:**

1. **Ingeniería de confiabilidad (SRE):** definición de SLIs, SLOs, presupuestos de error (error budgets) y reducción de trabajo manual (toil).

2. **Gestión de incidentes y postmortems:** respuesta coordinada, severidad, comunicación de crisis y análisis sin culpables.

3. **Ingeniería del caos y recuperación:** inyección controlada de fallos, planes DRP/BCP y pruebas de recuperación ante desastres.

4. **Software Verde (Green Coding):** medición de intensidad de carbono (SCI), eficiencia algorítmica y reducción de transferencia de datos.

5. **Operación sostenible en la nube:** programación consciente de energía (carbon-aware computing) y optimización de ciclo de vida.

#### 10. Ingeniería de Software Asistida por IA

**Competencia clave:** Evalúa e integra herramientas y agentes de IA en el ciclo de desarrollo manteniendo rigor de verificación, seguridad y autoría profesional (Bloom L5).

**5 Contenidos claves:**

1. **Flujos de desarrollo asistido por IA:** generación guiada por especificaciones, refactorización asistida y documentación automática.

2. **Verificación y control de calidad sobre código IA:** revisión crítica, detección de alucinaciones, pruebas automatizadas y trazabilidad.

3. **Seguridad y licenciamiento:** prevención de vulnerabilidades introducidas por IA, fuga de código propietario y derechos de autor.

4. **Integración de capacidades IA en apps:** consumo responsable de APIs de modelos, evaluación de latencia y fallback determinista.

5. **Productividad y métricas de ingeniería:** medición real de impacto en calidad, mantenibilidad y velocidad del equipo.

#### 11. Electivo de Especialidad en Software

**Competencia clave:** Evalúa arquitecturas y tecnologías especializadas de software emergente seleccionadas según tendencias y demanda productiva (Bloom L5).

**5 Contenidos claves:**

1. **Análisis de paradigma especializado:** sistemas en tiempo real, WebAssembly, arquitecturas reactivas o soluciones fintech.

2. **Diseño técnico de alto rendimiento:** gestión de memoria, concurrencia avanzada y optimización de latencia.

3. **Integración con ecosistemas modernos:** interoperabilidad, estándares abiertos y seguridad específica del dominio.

4. **Evaluación comparativa mediante benchmarks:** medición empírica frente a stacks convencionales.

5. **Prototipo funcional verificable:** implementación documentada y defensa de decisiones técnicas.

#### 12. Seminario de Estándares y Certificación CERTIFIKA (SW)

**Competencia clave:** Evalúa estándares internacionales de ingeniería de software y consolida su preparación para certificaciones ágiles y cloud (Bloom L5).

**5 Contenidos claves:**

1. **Estándares internacionales de software:** panorama aplicado de normas ISO/IEC/IEEE 12207, 25010 y buenas prácticas SWEBOK.

2. **Preparación certificaciones cloud:** dominios clave de AWS Cloud Practitioner/Developer, Azure AZ-900 y Google ACE.

3. **Certificaciones ad hoc CertiProf:** repaso aplicado de Scrum Developer (SDPC), Scrum Master (SMPC) y DevOps (DEPC).

4. **Resolución de escenarios de examen:** simulacros técnicos, análisis de casos y cierre de brechas individuales.

5. **Estrategia de aprendizaje permanente:** portafolio profesional, contribución técnica y actualización autónoma.

### 9.6 Especialidad 4: Ciberseguridad (12 Asignaturas)

#### 1. Criptografía Aplicada y Seguridad Matemática

**Competencia clave:** Analiza fundamentos matemáticos y protocolos criptográficos modernos para proteger confidencialidad, integridad y autenticidad de la información (Bloom L4).

**5 Contenidos claves:**

1. **Base matemática de la criptografía:** aritmética modular, números primos, teoría de números aplicada y aleatoriedad criptográfica.

2. **Criptografía simétrica y funciones hash:** AES, modos de operación autenticados (GCM), SHA-2/3 y códigos HMAC.

3. **Criptografía asimétrica y curvas elípticas:** RSA, Diffie-Hellman, ECC, firmas digitales e intercambio seguro de llaves.

4. **Infraestructura de llave pública (PKI) y protocolos:** certificados X.509, autoridades certificadoras, TLS 1.3 y gestión de ciclo de vida.

5. **Errores de implementación y transición:** vulnerabilidades criptográficas comunes e introducción a criptografía post-cuántica.

#### 2. Seguridad en Redes, SS.OO. y Hardening

**Competencia clave:** Analiza y endurece sistemas operativos, contenedores y arquitecturas de red perimetral para reducir la superficie de ataque (Bloom L4).

**5 Contenidos claves:**

1. **Hardening de sistemas operativos:** aseguramiento de Linux y Windows Server, CIS Benchmarks, mínimo privilegio y control de parches.

2. **Seguridad en contenedores y virtualización:** aislamiento de kernels, imágenes firmadas, gestión de secretos y políticas de ejecución.

3. **Arquitectura segura de redes:** segmentación VLAN/DMZ, firewalls de nueva generación (NGFW), VPNs seguras y NAC.

4. **Detección y prevención de intrusiones:** despliegue y ajuste de IDS/IPS, análisis de paquetes y defensa contra ataques DDoS.

5. **Gestión de identidades y accesos:** autenticación multifactor (MFA), directorios corporativos y auditoría de privilegios.

#### 3. Gestión de Riesgos, Estándares y Marco Legal (GRC)

**Competencia clave:** Evalúa riesgos de ciberseguridad y diseña controles de gobierno y cumplimiento alineados a ISO 27001, NIST y la Ley Marco chilena (Bloom L5).

**5 Contenidos claves:**

1. **Gobierno de ciberseguridad y SGSI:** estructura de ISO/IEC 27001, políticas corporativas, roles y mejora continua.

2. **Gestión cuantitativa y cualitativa de riesgos:** metodologías ISO 27005 / NIST RMF, matrices de impacto y tratamiento de riesgos.

3. **Marco legal chileno vigente:** Ley Marco de Ciberseguridad (Ley 21.663), Ley de Delitos Informáticos y Protección de Datos (Ley 21.719).

4. **Estándares internacionales y continuidad:** NIST CSF 2.0, CIS Controls, gestión de terceros y planes de continuidad (BCP).

5. **Indicadores y reporte ejecutivo:** métricas de madurez, auditoría de cumplimiento y comunicación de riesgos al directorio.

#### 4. Seguridad Ofensiva y Hacking Ético (Pentesting)

**Competencia clave:** Evalúa vulnerabilidades en sistemas y redes mediante pruebas de penetración controladas, éticas y metodológicamente documentadas (Bloom L5).

**5 Contenidos claves:**

1. **Metodologías y marco ético-legal:** PTES, OWASP, reglas de enfrentamiento (RoE), autorización formal y responsabilidad legal.

2. **Reconocimiento y escaneo:** OSINT, enumeración de servicios, mapeo de superficie de ataque y priorización de vulnerabilidades.

3. **Explotación controlada en laboratorio:** vectores en red, aplicaciones web, escalamiento de privilegios y movimiento lateral.

4. **Evaluación de contraseñas y configuraciones:** pruebas de robustez, validación de controles defensivos y evasión básica.

5. **Reportabilidad técnica y ejecutiva:** redacción de informes de pentesting, puntuación CVSS y planes priorizados de remediación.

#### 5. Seguridad en Aplicaciones (AppSec) y Cloud Zero Trust

**Competencia clave:** Evalúa y diseña controles de desarrollo seguro y arquitecturas Cloud Zero Trust para proteger aplicaciones e identidades distribuidas (Bloom L5).

**5 Contenidos claves:**

1. **Modelamiento de amenazas:** metodologías STRIDE/PASTA desde la fase de diseño de software y APIs.

2. **Vulnerabilidades web y APIs:** OWASP Top 10, OWASP API Security, revisión segura de código y pruebas SAST/DAST.

3. **Seguridad en plataformas Cloud:** responsabilidad compartida, IAM mínimo privilegio, CSPM y protección de almacenamiento y secretos.

4. **Arquitecturas Zero Trust:** verificación explícita, microsegmentación, acceso condicional y protección de identidades de máquina.

5. **Integración en DevSecOps:** automatización de controles de seguridad en pipelines CI/CD sin frenar la entrega.

#### 6. Monitoreo, Detección y Operaciones SOC/SIEM

**Competencia clave:** Evalúa eventos de seguridad y opera herramientas SIEM/SOAR para detectar amenazas activas y coordinar respuestas tempranas (Bloom L5).

**5 Contenidos claves:**

1. **Operación de un Centro de Operaciones (SOC):** niveles L1–L3, procesos de triaje, escalamiento y gestión de alertas.

2. **Recolección y correlación en SIEM:** ingestión de logs, normalización, creación de reglas de detección y reducción de falsos positivos.

3. **Inteligencia de amenazas y MITRE ATT&CK:** mapeo de tácticas, técnicas y procedimientos (TTPs) e indicadores de compromiso (IoCs).

4. **Caza proactiva de amenazas (Threat Hunting):** formulación de hipótesis, análisis de comportamiento y telemetría EDR/XDR.

5. **Orquestación y automatización (SOAR):** diseño de playbooks de contención rápida y métricas MTTD/MTTR.

#### 7. Respuesta a Incidentes e Informática Forense Digital

**Competencia clave:** Evalúa incidentes críticos de seguridad aplicando protocolos de contención, preservación de evidencia digital y análisis forense válido (Bloom L5).

**5 Contenidos claves:**

1. **Ciclo de respuesta a incidentes:** preparación, identificación, contención, erradicación, recuperación y lecciones aprendidas (NIST).

2. **Cadena de custodia y validez legal:** preservación forense, hashing de evidencias y documentación admisible en procesos legales.

3. **Análisis forense en sistemas y memoria:** adquisición de discos y RAM, línea de tiempo, artefactos de Windows/Linux y persistencia.

4. **Análisis forense de red y malware base:** inspección de capturas PCAP, logs de tráfico y triaje seguro de artefactos maliciosos.

5. **Comunicación de crisis y reporte regulatorio:** notificación obligatoria ante CSIRT Nacional y gestión de partes interesadas.

#### 8. Seguridad en Infraestructuras Críticas, IoT y OT

**Competencia clave:** Crea estrategias de protección para entornos industriales OT, dispositivos IoT y servicios esenciales resguardando la seguridad pública (Bloom L6).

**5 Contenidos claves:**

1. **Arquitectura de redes industriales (OT/ICS):** modelo Purdue, SCADA, PLCs y diferencias críticas entre seguridad IT y OT.

2. **Protocolos industriales y vulnerabilidades:** análisis de Modbus, OPC-UA, MQTT y mitigación sin interrumpir procesos físicos.

3. **Seguridad en ecosistemas IoT:** firmware, arranque seguro, actualización OTA, cifrado ligero y segmentación de dispositivos.

4. **Protección de infraestructura crítica:** operadores de importancia vital (OIV), estándares IEC 62443 y seguridad física-digital.

5. **Resiliencia y seguridad pública:** evaluación de impactos en salud, energía, agua y continuidad de servicios esenciales.

#### 9. Arquitectura Empresarial de Ciberseguridad y Auditoría

**Competencia clave:** Crea arquitecturas corporativas de ciberseguridad resilientes y ejecuta auditorías técnicas independientes evaluando costo y cumplimiento (Bloom L6).

**5 Contenidos claves:**

1. **Arquitectura de seguridad empresarial:** marcos SABSA/TOGAF Security, defensa en profundidad y alineación con el negocio.

2. **Diseño resiliente y ciclo de vida:** evaluación económica de controles (ALE/ROSI), presupuesto de seguridad y sostenibilidad.

3. **Auditoría técnica de ciberseguridad:** planificación, muestreo, pruebas de controles técnicos y verificación de evidencias.

4. **Continuidad operacional y recuperación:** pruebas de respaldo inmutable, ransomware readiness y planes de recuperación.

5. **Informe de auditoría y plan de cierre:** comunicación de hallazgos críticos, priorización y seguimiento de planes de remediación.

#### 10. IA en Ciberseguridad y Taller Red/Blue/Purple Team

**Competencia clave:** Crea estrategias de defensa asistida por IA y ejecuta ejercicios integrados Red/Blue/Purple Team para validar resiliencia real (Bloom L6).

**5 Contenidos claves:**

1. **IA aplicada a defensa cibernética:** detección de anomalías, clasificación automatizada de alertas y asistentes para analistas SOC.

2. **Seguridad de sistemas de IA:** protección de modelos, APIs de LLMs, datos de entrenamiento y marco OWASP Top 10 for LLM.

3. **Dinámica Red Team vs. Blue Team:** simulación realista de adversarios, detección en vivo y contención coordinada.

4. **Ejercicios Purple Team:** retroalimentación inmediata entre ataque y defensa para cerrar brechas de visibilidad y reglas.

5. **Evaluación post-ejercicio:** métricas de efectividad defensiva, mejora de playbooks y documentación técnica.

#### 11. Electivo de Especialidad en Ciberseguridad

**Competencia clave:** Evalúa técnicas avanzadas en un área focalizada de ciberseguridad como análisis de malware, criptografía post-cuántica o ciberinteligencia (Bloom L5).

**5 Contenidos claves:**

1. **Profundización técnica especializada:** fundamentos y herramientas del dominio elegido en ciberseguridad avanzada.

2. **Análisis práctico en laboratorio aislado:** disección de muestras, protocolos o fuentes de inteligencia.

3. **Tendencias y amenazas emergentes:** evolución de actores maliciosos y contramedidas de nueva generación.

4. **Evaluación de riesgos e impacto sectorial:** aplicabilidad en banca, telecomunicaciones, Estado o industria.

5. **Entrega técnica aplicada:** informe técnico de hallazgos y propuesta de mitigación verificada.

#### 12. Seminario de Tendencias y Certificación CERTIFIKA (Ciber)

**Competencia clave:** Evalúa el panorama cambiante de ciberamenazas y consolida su preparación para certificaciones internacionales de ciberseguridad (Bloom L5).

**5 Contenidos claves:**

1. **Tendencias globales en ciberseguridad:** amenazas emergentes, regulación comparada y evolución de arquitecturas defensivas.

2. **Preparación certificaciones cloud:** dominios clave de Microsoft SC-900 y seguridad base en AWS/Google Cloud.

3. **Certificaciones ad hoc CertiProf:** preparación en Cybersecurity Foundation (CSFPC), Ethical Hacking (CEHPC) e ISO 27001.

4. **Simulacros y resolución de casos:** práctica de examen, análisis de escenarios de riesgo y cierre de brechas.

5. **Trayectoria profesional ética:** comunidades técnicas, divulgación responsable y plan de formación continua.

### 9.7 Especialidad 5: Infraestructura Autónoma, Cloud y Telco — Redes 2032 (12 Asignaturas)

#### 1. Sistemas de Transmisión, Fibra Óptica y Medios 5G/LEO

**Competencia clave:** Analiza el comportamiento físico y desempeño de enlaces ópticos, radioeléctricos 5G y satelitales LEO para diseñar sistemas de transmisión (Bloom L4).

**5 Contenidos claves:**

1. **Fundamentos de transmisión de datos:** modulación digital, multiplexación (WDM/OFDM), capacidad de canal y presupuesto de enlace.

2. **Redes ópticas de alta capacidad:** fibra monomodo/multimodo, dispersión, amplificación óptica y estándares 100G/400G/800G.

3. **Sistemas inalámbricos 5G y evolución 6G:** bandas de espectro, beamforming, MIMO masivo y propagación en entornos complejos.

4. **Redes no terrestres (NTN) y satelitales LEO:** latencia, handoff orbital, enlaces híbridos e integración con redes terrestres.

5. **Medición y certificación física:** pruebas con OTDR, analizadores de espectro y diagnóstico de pérdidas e interferencias.

#### 2. Enrutamiento Avanzado, SDN y Programabilidad (NetDevOps)

**Competencia clave:** Analiza y programa redes corporativas mediante enrutamiento dinámico avanzado, SDN y prácticas NetDevOps como código (Bloom L4).

**5 Contenidos claves:**

1. **Enrutamiento dinámico avanzado:** OSPF multiárea, BGP, políticas de ruteo, ingeniería de tráfico y diseño de redes resilientes.

2. **Redes Definidas por Software (SDN):** separación plano de control y datos, controladores SDN, SD-WAN y overlays (VXLAN/EVPN).

3. **Programabilidad de redes (NetDevOps):** automatización con Python, APIs NETCONF/RESTCONF, modelos YANG y Ansible.

4. **Control de versiones y CI/CD para redes:** infraestructura de red como código, pruebas automatizadas de configuración y rollback.

5. **Intent-Based Networking:** traducción de políticas de negocio a configuraciones verificables y consistentes.

#### 3. Arquitecturas Cloud Híbridas, Contenedores e IaC

**Competencia clave:** Evalúa e implementa arquitecturas de conectividad cloud híbrida y redes de contenedores mediante Infraestructura como Código (Bloom L5).

**5 Contenidos claves:**

1. **Networking en la nube pública:** VPC/VNet, tránsito global, peering, enlaces dedicados (Direct Connect/ExpressRoute) y DNS cloud.

2. **Conectividad híbrida y multi-cloud:** interconexión segura on-premise a nube, balanceadores globales y enrutamiento resiliente.

3. **Redes de contenedores y Kubernetes:** modelos CNI, políticas de red, Ingress, Service Mesh y descubrimiento de servicios.

4. **Infraestructura como Código (IaC):** despliegue declarativo de topologías de red con Terraform y módulos reutilizables.

5. **Evaluación de desempeño y costos cloud:** latencia entre regiones, costos de transferencia (egress) y optimización arquitectónica.

#### 4. Seguridad de Red Zero Trust, SASE y Criptografía en Transporte

**Competencia clave:** Evalúa y diseña controles de seguridad de red basados en Zero Trust, SASE y cifrado de transporte para proteger comunicaciones críticas (Bloom L5).

**5 Contenidos claves:**

1. **Arquitectura Zero Trust Networking:** microsegmentación, acceso basado en identidad y contexto, y eliminación de confianza implícita.

2. **SASE y seguridad en el borde:** convergencia SD-WAN con SWG, CASB, FWaaS y ZTNA para fuerza laboral distribuida.

3. **Criptografía en capa de transporte:** IPsec, WireGuard, TLS 1.3, MACsec y gestión automatizada de certificados de red.

4. **Defensa perimetral avanzada:** mitigación DDoS volumétrico/aplicación, inspección cifrada y protección de BGP (RPKI).

5. **Auditoría y cumplimiento de seguridad de red:** pruebas de segmentación, endurecimiento de plano de control y trazabilidad.

#### 5. Redes Privadas 5G, IoT Industrial y Convergencia IT/OT

**Competencia clave:** Evalúa e integra redes privadas 5G y conectividad IoT/OT para habilitar operaciones autónomas en sectores productivos estratégicos (Bloom L5).

**5 Contenidos claves:**

1. **Redes celulares privadas 5G:** arquitectura standalone, network slicing, baja latencia (URLLC) y casos en minería, puertos y energía.

2. **Conectividad masiva IoT:** tecnologías LPWAN (LoRaWAN, NB-IoT, LTE-M), Wi-Fi 6E/7 y selección por alcance y consumo.

3. **Convergencia IT/OT en planta y campo:** integración segura entre redes industriales, sensores, actuadores y plataformas cloud.

4. **Edge Computing de telecomunicaciones:** MEC (Multi-access Edge Computing) para procesamiento local con latencia determinista.

5. **Confiabilidad en entornos hostiles:** redundancia de enlaces, interferencia industrial y mantenimiento predictivo de conectividad.

#### 6. Observabilidad, Telemetría en Tiempo Real y Automatización

**Competencia clave:** Crea plataformas de observabilidad y automatización cerrada de red usando telemetría en tiempo real para prevenir caídas de servicio (Bloom L6).

**5 Contenidos claves:**

1. **Telemetría moderna de red:** streaming telemetry (gNMI), NetFlow/IPFIX, sFlow y superación de límites del polling SNMP.

2. **Recolección y visualización operativa:** pipelines de métricas, logs y trazas en Prometheus, Grafana y plataformas de observabilidad.

3. **Detección temprana de anomalías:** líneas base de latencia, jitter, pérdida de paquetes y alertas basadas en impacto al servicio.

4. **Automatización de remediación (Closed-Loop):** disparadores de eventos, playbooks autorreparables y validación post-cambio.

5. **Gestión de SLAs y capacidad:** pronóstico de saturación de enlaces y reportes ejecutivos de disponibilidad.

#### 7. Redes Autónomas (AIOps), Agentes y Gemelos Digitales

**Competencia clave:** Crea arquitecturas de red autónomas apoyadas en AIOps, agentes inteligentes y gemelos digitales para simular y operar infraestructura compleja (Bloom L6).

**5 Contenidos claves:**

1. **Niveles de autonomía de red:** marco TM Forum (L0–L5), orquestación autónoma y gobernanza con supervisión humana.

2. **AIOps aplicado a telecomunicaciones:** correlación inteligente de alarmas, predicción de fallas y análisis automatizado de causa raíz.

3. **Gemelos digitales de red (Network Digital Twins):** modelado y simulación de topologías (Containerlab/Batfish) antes de producción.

4. **Agentes de IA para operación de red:** asistentes de diagnóstico, generación verificada de configuraciones y guardrails de seguridad.

5. **Validación experimental de cambios:** pruebas automatizadas de impacto en latencia, enrutamiento y políticas de seguridad.

#### 8. AI Networking y Data Centers de Alta Densidad (GPU Fabrics)

**Competencia clave:** Crea diseños de infraestructura de red de alta densidad y ultrabaja latencia para centros de datos modernos y clústeres de IA (Bloom L6).

**5 Contenidos claves:**

1. **Arquitecturas de Data Center modernas:** topologías Spine-Leaf, Clos no bloqueantes y diseño modular escalable.

2. **Redes para clústeres de IA (GPU Fabrics):** demandas de tráfico colectivo, RoCEv2, Ultra Ethernet e InfiniBand.

3. **Control de congestión y baja latencia:** ECN, PFC, balanceo adaptativo y eliminación de pérdida de paquetes (lossless networking).

4. **Interconexión óptica de ultra alta densidad:** transceptores 400G/800G/1.6T, cableado estructurado y enfriamiento asociado.

5. **Operación y validación de fábricas de IA:** pruebas de throughput, tail latency y dimensionamiento técnico-económico.

#### 9. Resiliencia Crítica, Criptografía Post-Cuántica y Continuidad

**Competencia clave:** Crea planes y arquitecturas de resiliencia para infraestructura crítica integrando migración a criptografía post-cuántica y continuidad país (Bloom L6).

**5 Contenidos claves:**

1. **Diseño de alta disponibilidad extrema:** diversidad de rutas físicas, enlaces híbridos (fibra + LEO/5G) y eliminación de puntos únicos de falla.

2. **Transición a Criptografía Post-Cuántica (PQC):** estándares NIST PQC, agilidad criptográfica e hibridación en VPNs y TLS.

3. **Infraestructura crítica y servicios esenciales:** exigencias de la Ley Marco de Ciberseguridad para telecomunicaciones y energía.

4. **Recuperación ante desastres y emergencias:** conmutación por falla (failover) automatizada, pruebas de corte y resiliencia sísmica.

5. **Gestión integral de continuidad operacional:** métricas RTO/RPO, simulacros y coordinación con organismos sectoriales.

#### 10. Green Networking, Eficiencia Energética y Regulación Telco

**Competencia clave:** Evalúa la eficiencia energética de redes y data centers junto al marco regulatorio de telecomunicaciones para diseñar infraestructuras sostenibles (Bloom L5).

**5 Contenidos claves:**

1. **Eficiencia energética en redes y data centers:** métricas PUE, WUE y CUE, consolidación de hardware y modos de bajo consumo.

2. **Carbono neto cero en telecomunicaciones:** integración de energías renovables, economía circular de equipamiento y ciclo de vida.

3. **Regulación chilena de telecomunicaciones:** rol de SUBTEL, concesiones, espectro radioeléctrico, neutralidad de red y calidad de servicio.

4. **Estándares internacionales y espectro:** UIT-R, 3GPP, IEEE 802 y gobernanza global de Internet (ICANN/LACNIC).

5. **Evaluación técnico-regulatoria:** análisis de cumplimiento, licenciamiento y sostenibilidad en proyectos de despliegue.

#### 11. Electivo: Redes Satelitales NTN / 6G / Minería Autónoma

**Competencia clave:** Evalúa arquitecturas de conectividad de próxima generación aplicadas a sectores productivos estratégicos y zonas extremas de Chile (Bloom L5).

**5 Contenidos claves:**

1. **Conectividad NTN y constelaciones LEO/MEO:** integración directo-a-dispositivo (D2D), backhaul satelital y cobertura rural.

2. **Hoja de ruta hacia 6G:** comunicaciones integradas con sensado (ISAC), frecuencias sub-THz y redes nativas de IA.

3. **Conectividad para minería y operaciones autónomas:** teleoperación de maquinaria, baja latencia y cobertura subterránea/rajo abierto.

4. **Evaluación experimental de escenarios:** modelado de cobertura, confiabilidad y análisis costo-beneficio de despliegue.

5. **Propuesta aplicada sectorial:** diseño técnico justificado para un desafío real de conectividad.

#### 12. Seminario de Tendencias y CERTIFIKA (DevNet / AWS / CNCF)

**Competencia clave:** Evalúa avances emergentes en infraestructura autónoma y consolida su preparación para certificaciones globales de redes y cloud (Bloom L5).

**5 Contenidos claves:**

1. **Vigilancia tecnológica en infraestructura:** análisis crítico de estándares IETF/3GPP/CNCF y evolución de redes autónomas.

2. **Preparación certificaciones cloud y red:** dominios de AWS Networking/Cloud, Azure AZ-900, Cisco DevNet y Kubernetes.

3. **Certificaciones ad hoc CertiProf:** repaso en DevOps Essentials (DEPC), Cybersecurity Foundation (CSFPC) y continuidad.

4. **Resolución de laboratorios y simulacros:** escenarios de troubleshooting automatizado, exámenes de práctica y cierre de brechas.

5. **Plan de desarrollo profesional continuo:** hoja de ruta de certificaciones y actualización autónoma post-egreso.

## 10. Validación Prospectiva 2032 (WEF, OCDE, OIT, BID, Gartner, McKinsey, IDC, EY y Accenture)

### 10.1 Diagnóstico de suficiencia hacia 2032

Al contrastar la arquitectura completa contra los reportes prospectivos 2025–2026 de **WEF, OCDE, OIT, BID, Gartner, McKinsey & Co, IDC, EY y Accenture**, la estrategia cubre aproximadamente el **85% de las demandas críticas proyectadas hacia 2032**:

* **WEF (*Future of Jobs 2025*):** Cubre los 3 vectores tecnológicos de mayor crecimiento (*IA y Big Data*, *Redes y Ciberseguridad*, *Alfabetización Tecnológica*) junto a *pensamiento analítico* y *aprendizaje permanente*.

* **OCDE y OIT (2025–2026):** Responde directamente al llamado de **currículos modulares, microcredenciales y doble transición verde-digital** mediante S3 (CERTIFIKA), S5 (TNS), S7 (Minor) y S8 (IBT).

* **BID / EY / Accenture:** Ataca el principal cuello de botella regional —confianza, sesgos y gobernanza— integrando ética, regulación y explicabilidad desde S1, S4 y S5.

* **Gartner & McKinsey (2026):** Requiere reforzar explícitamente cuatro focos dentro de las fichas de S6–S7 sin agregar más ramos: **Eval-Driven Development**, **Harness Engineering**, **Agent Sandboxing**, **Local/Sovereign AI** y perfil **Forward-Deployed Engineer (FDE)** en el *Capstone*.

### 10.2 Minor en Robótica y Sistemas Ciberfísicos (*Physical AI*) — ¿Por qué Minor y no Especialidad?

* **Justificación:** Una especialidad completa en robótica exige mecánica, dinámica y electrónica de potencia fuera del Plan Común de Informática y encarece los laboratorios en todas las sedes. Como **Minor de 3 o 4 asignaturas (14 SCT / 360 h o 20 SCT / 528 h)**, se enfoca en *Software-Defined Robotics* (ROS 2, gemelos digitales, *Physical AI*, Edge y seguridad OT) y opera en modalidad **online sincrónica (desde 17:30) con simulación 3D en la nube + hitos presenciales acotados en laboratorio CITT**.

* **Especialidades a las que complementa (orden de sinergia):**

  1. **Inteligencia Artificial (Match #1 — Máxima sinergia):** Genera el perfil de ***Physical AI*** **y Sistemas Autónomos** (visión por computador, *Edge AI* y aprendizaje por refuerzo aplicados a robots/drones).

  2. **Redes 2032 (Match #2 — Muy alta):** Genera el perfil de **Conectividad Industrial y Telco Autónoma** (redes privadas 5G URLLC, *Edge Computing* MEC y convergencia IT/OT).

  3. **Ciberseguridad (Match #3 — Nicho crítico):** Genera el perfil de **Ciberseguridad OT/ICS e Infraestructura Crítica** (protección de PLCs, protocolos industriales y sistemas físicos).

  4. **Desarrollo de Software (Match #4):** Orienta al desarrollador hacia **software embebido, tiempo real, ROS 2 y gemelos digitales**.

### 10.3 Fichas del Minor en Robótica y Sistemas Ciberfísicos (*Physical AI*)

#### 1. Robótica Software-Defined (ROS 2), Sensores y Actuadores

**Competencia clave:** Analiza arquitecturas robóticas definidas por software con ROS 2, integrando sensores, nodos y simulación física para prototipos ciberfísicos (Bloom L4).

**5 Contenidos claves:**

1. **Arquitectura ROS 2:** nodos, tópicos, servicios, acciones y comunicación determinista DDS en sistemas robóticos.

2. **Sensórica y percepción base:** integración de LiDAR, cámaras de profundidad, IMU y calibración de datos.

3. **Cinemática básica y control por software:** transformación de coordenadas (TF2) y comandos de movimiento a actuadores.

4. **Simulación 3D en la nube:** montaje y prueba de robots virtuales en Gazebo/Isaac Sim durante sesiones online sincrónicas.

5. **Integración en laboratorio CITT:** validación física acotada en kits Edge y prototipos robóticos.

#### 2. Sistemas Ciberfísicos, Gemelos Digitales y Physical AI

**Competencia clave:** Crea soluciones de Physical AI integrando percepción multimodal, navegación autónoma y gemelos digitales 3D para entornos productivos (Bloom L6).

**5 Contenidos claves:**

1. **Sistemas ciberfísicos (CPS):** lazos cerrados percepción-decisión-actuación en tiempo real y tolerancia a fallos.

2. **Navegación autónoma y SLAM:** mapeo simultáneo, localización, planificación de trayectorias y evasión de obstáculos.

3. **Physical AI y modelos multimodales:** visión por computador y modelos visión-lenguaje-acción (VLA) en robots.

4. **Gemelos digitales industriales:** simulación física realista (Isaac Sim) para entrenar y validar antes del despliegue.

5. **Validación experimental:** métricas de precisión, latencia de control y seguridad operacional humano-robot.

#### 3. IoT Industrial, Edge Computing y Ciberseguridad OT

**Competencia clave:** Evalúa e implementa redes de sensores IoT/OT e inferencia en el borde garantizando ciberseguridad física-digital en sistemas autónomos (Bloom L5).

**5 Contenidos claves:**

1. **Protocolos industriales y robóticos:** interoperabilidad mediante OPC-UA, Modbus, MQTT y DDS seguro.

2. **Edge Computing y tiempo real:** despliegue de modelos compactos en hardware embebido (Jetson/ARM) con baja latencia.

3. **Conectividad industrial resiliente:** integración con redes privadas 5G (URLLC) y manejo de desconexiones en terreno.

4. **Ciberseguridad OT/CPS:** segmentación de redes industriales, arranque seguro y mitigación de riesgos físicos.

5. **Cumplimiento y seguridad funcional:** estándares IEC 62443 y resguardo de integridad de operadores.

#### 4. Flotas Autónomas, Agentes en Terreno y Operación Sostenible

**Competencia clave:** Crea arquitecturas de orquestación para flotas de robots y drones autónomos optimizando energía, mantenimiento predictivo y operación remota (Bloom L6).

**5 Contenidos claves:**

1. **Orquestación multi-robot:** asignación de tareas, coordinación de flotas de drones/AGVs y gestión de tráfico.

2. **Agentes inteligentes en terreno:** toma de decisiones autónoma con supervisión humana remota (human-in-the-loop).

3. **Mantenimiento predictivo:** telemetría de baterías, motores y detección temprana de anomalías mecánicas/eléctricas.

4. **Operación sostenible:** optimización de rutas y consumo energético en logística, minería y agricultura de precisión.

5. **Proyecto integrador ciberfísico:** demostración extremo a extremo simulada y/o en laboratorio CITT.

---

## 11. Ajustes Finales v2 (Incorporando Auditoría de Expertos en Educación y Trabajo)

Tras someter la maqueta a evaluación crítica de dos agentes expertos independientes (**Futuro de la Educación** y **Futuro del Trabajo 2032**), se aplicaron las siguientes correcciones estructurales directamente sobre la arquitectura curricular y la maqueta descargable:

1. **Aplanamiento de S3 a 4 asignaturas troncales (Convergencia crítica 1 / Mejora #1):** Se eliminó la excepción de 5 asignaturas en el Semestre 3 integrando *Contenedores Docker* en *Redes, Cloud, Contenedores y Ciberseguridad Base* (14 mód. / 6 SCT) y *CI/CD y Calidad Automatizada* en *Desarrollo Full Stack, Ingeniería de Software y Calidad* (14 mód. / 6 SCT). Con ello, S3 baja de 58 a **50 módulos troncales (22 SCT · 33,3 h/sem)**, eliminando el principal punto de deserción temprana.
2. **Línea paralela obligatoria de Inglés Técnico S1–S6 (Mejora #5):** Se incorporó **Inglés Técnico I a VI** como asignatura paralela transversal de **4 módulos/semana (2 SCT = 48 h semestrales)** desde S1 hasta S6 (**12 SCT totales**), llevando al estudiante de nivel A2+ a B2 Técnico sin superar el techo de **36,0 h/sem** en S1–S5. En S7 (*Capstone*) y S8 (*Actividad de Titulación*), el inglés pasa a inmersión aplicada (ADRs, Model Cards, RFCs y defensa ejecutiva bilingüe). Total base de la carrera: **180 SCT** (Plan Común S1–S3 = **72 SCT** · Salida TNS S5 = **120 SCT**).
3. **Desacoplamiento del Minor de la Práctica Laboral S5 y formato *Async-First* (Mejora #2):** Para evitar la colisión entre Práctica Laboral TNS (S5) y carga del Minor, el Minor cruzado/temático de **3 ramos (14 SCT · 360 h)** se traslada a **S6 (8m / 4 SCT), S7 (8m / 4 SCT) y S8 (14m / 6 SCT)**, manteniendo el peak máximo semanal de toda la carrera (Core + Inglés + Minor) en **38,7 h/sem ≤ 40 h**. Además, adopta modalidad ***Async-First*** (cápsulas grabadas + laboratorio LMS + clínica sincrónica opcional 17:30 o sábado AM), haciéndolo accesible a estudiantes trabajadores y vespertinos.
4. **Inyección de competencias 2032 y elevación de CERTIFIKA S8 a nivel *Associate* (Convergencia 3.2 / Mejoras #4 y #5):** Se actualizaron las fichas de S4–S8 incorporando **Eval-Driven Development**, **Harness Engineering**, **Agent Sandboxing**, **Local / Sovereign AI** (Ley 21.719), **Economía Unitaria de la IA (*Model Routing* / *Inference FinOps*)**, **arqueología de legados asistida por IA** y enfoque **Forward-Deployed Engineering (FDE)** en el *Capstone*. Asimismo, las certificaciones *Foundational* permanecen en S3 y los seminarios de S8 pasan a preparación de nivel **Associate** (AWS Associate, AZ-104/AI-102, CompTIA Security+, Cisco CCNA/DevNet, CKAD).

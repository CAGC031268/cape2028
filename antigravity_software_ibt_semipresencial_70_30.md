# Especificación Completa para Antigravity IDE (Modo WEB) — Ingeniería en Desarrollo de Software IBT (Modalidad Semipresencial 70/30 | 40% Directa / 60% Autónoma)

> **Instrucción para Antigravity IDE:** Este documento contiene la arquitectura completa, la justificación estratégica/regulatoria, las fórmulas matemáticas exactas, el catálogo de 34 asignaturas (S1–S8) y los textos de **tooltips** listos para construir en la aplicación web la variante **"Ingeniería en Desarrollo de Software IBT — Semipresencial (70% Presencial / 30% Online)"**. Puede integrarse como una nueva ruta/pestaña o selector de modalidad junto a la malla diurna multi-especialidad, sin desarmar los componentes existentes.

---

## 1. Estrategia de Diseño y Despliegue: ¿Por qué cambia la modalidad pero se mantiene el Título y el Reconocimiento IBT?

*(Incluir este bloque como sección/modal **"Estrategia de Diseño y Reconocimiento IBT"** en la interfaz web).*

### 1.1 Por qué se escoge una estrategia de diseño y despliegue diferente
1. **Autorización Ministerial del 30% Online:** Permite trasladar exactamente **54 SCT (30,0%)** de asignaturas teóricas, normativas, de idiomas y de gobernanza a modalidad online, concentrando los **126 SCT (70,0%)** de laboratorios intensivos, talleres de código, *Capstone* y práctica en presencialidad.
2. **Nuevo Régimen 40% Docencia Directa / 60% Trabajo Autónomo:** Aumenta la autonomía guiada por plataformas *cloud*, *sandboxes* de programación e IA tutora, reduciendo la presencialidad física en sede a **10,0–10,7 horas semanales (15–16 módulos de 40 min)**, equivalentes a **3 noches por semana** en jornada vespertina.
3. **Focalización Monotemática 100% en Desarrollo de Software desde S1:** A diferencia de la malla diurna multi-especialidad (que dedica 72 SCT a un Plan Común para 5 especialidades y suma +14 SCT de *Minor*), esta variante elimina la dispersión en otras áreas y enfoca **todos los 180 SCT** en ingeniería de software, manteniendo la carga semanal compatible con trabajadores de **40 h/semana (Ley 21.561, abril 2028)**.

### 1.2 Por qué se mantiene intacto el Perfil de Egreso, el Título y el Reconocimiento Formal IBT
- **Mismo Título y Duración:** **Ingeniero/a en Desarrollo de Software** (4 años / 8 semestres / **180 SCT**), con salida intermedia **Técnico de Nivel Superior (TNS) en Desarrollo de Software** en el Semestre 5 (**114 SCT = 3.420 h**, muy por encima del mínimo legal de 1.600 h).
- **Respaldo Literal en Acredita CI (Artículo 3.b del Manual Marco IBT v.1, 2025–2026):**
  - El reglamento exige que la carrera se imparta en **jornada diurna presencial** para ser admisible, pero **autoriza expresamente** que la jornada vespertina se imparta en **modalidad presencial o semipresencial**, siempre que todas las jornadas/modalidades se presenten simultáneamente al proceso de acreditación y demuestren **equivalencia de resultados**.
  - Por tanto, esta malla **mantiene el mismo perfil de egreso y título** que la versión diurna de *Desarrollo de Software* al garantizar:
    1. **Los 9 pilares del *Knowledge Profile* (Acuerdo de Sídney):** Ciencias Físicas Aplicadas (S2), Matemática Aplicada (S1), Probabilidad/Estadística (S3), Ética/ODS (S2) y *Green Software Engineering Net-Zero* (S6).
    2. **Los 11 *Graduate Attributes*** con progresión Bloom **L3 → L6**.
    3. **Hitos obligatorios Acredita CI:** cálculo SCT/horas (**4.c**), *Capstone* FDE en S7 distinto de la práctica (**4.f**), *Práctica Profesional* en S8 (**4.e**) y *Actividad de Titulación* dentro de los 4 años (**4.h**).
    4. **Misma capa de competencias 2030+ (SkillsFuture SFw for ICT + GenAI 2025):** Nivel *Associate* en S5 → *Engineer* en S8, bloques *AI Users*, *AI Practitioners*, *Ética y Red Teaming (TSC #8–#9)*, *Critical Core Skills* y marco legal chileno (Leyes 21.719 y 21.663).

---

## 2. Fórmulas Matemáticas y KPIs del Sistema (Para Cálculos en UI)

Antigravity debe programar o validar las métricas con estas constantes exactas:

- **Semestre:** `18` semanas.
- **Módulo de docencia directa:** `40` minutos (`2/3` de hora cronológica).
- **Equivalencia por 1 SCT (régimen 40% directa / 60% autónoma):**
  - `1 SCT` = `1` módulo semanal de docencia directa $\times 18$ semanas = **`12 h` directas (40%)** + **`18 h` autónomas (60%)** = **`30 h` cronológicas totales**.
- **Totales Globales de la Carrera (8 Semestres):**
  - **Total SCT:** `180 SCT` (`5.400 h` totales = `2.160 h` directas + `3.240 h` autónomas).
  - **Presencial (70,0% exacto):** `126 SCT` (`3.780 h` totales = `1.512 h` directas + `2.268 h` autónomas).
  - **Online (30,0% exacto):** `54 SCT` (`1.620 h` totales = `648 h` directas + `972 h` autónomas).
  - **Línea de Inglés Técnico I–VI (S1–S6):** `12 SCT` (`360 h` totales, 100% Online, progresión A2+ → B2 Técnico).
  - **Salida Intermedia TNS (S1–S5 acumulados):** `114 SCT` (`3.420 h` totales).
- **Reglamentación Evaluativa Duoc UC (Res. N° 07/2026):** Mínimo 3 evaluaciones parciales (60%) + 1 examen transversal (40%); 8 días hábiles para publicación de notas.

### 2.1 Resumen por Semestre

| Sem | Total SCT | Presencial (SCT) | Online (SCT) | Horas Totales | Directa (40%) | Autónoma (60%) | Presencial en Sede (h/sem) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **S1** | 22 | 16 | 6 | 660 h | 264 h | 396 h | 10,7 h/sem (16 mód) |
| **S2** | 23 | 16 | 7 | 690 h | 276 h | 414 h | 10,7 h/sem (16 mód) |
| **S3** | 23 | 16 | 7 | 690 h | 276 h | 414 h | 10,7 h/sem (16 mód) |
| **S4** | 23 | 16 | 7 | 690 h | 276 h | 414 h | 10,7 h/sem (16 mód) |
| **S5** | 23 | 16 | 7 | 690 h | 276 h | 414 h | 10,7 h/sem (16 mód) |
| **S6** | 22 | 15 | 7 | 660 h | 264 h | 396 h | 10,0 h/sem (15 mód) |
| **S7** | 22 | 15 | 7 | 660 h | 264 h | 396 h | 10,0 h/sem (15 mód) |
| **S8** | 22 | 16 | 6 | 660 h | 264 h | 396 h | 10,7 h/sem (16 mód) |
| **Total** | **180** | **126 (70%)** | **54 (30%)** | **5.400 h** | **2.160 h** | **3.240 h** | **10,0–10,7 h/sem** |

---

## 3. Tooltips Globales de Interfaz (KPIs, Badges y Alertas)

Implementar estos textos exactos en el atributo `title` o componente `<Tooltip>` de los indicadores principales:

- **Badge `70% Presencial / 30% Online`:**
  > *"Distribución exacta sobre 180 SCT: 126 SCT presenciales (talleres de código, arquitectura, Capstone y prácticas) y 54 SCT online (inglés técnico, fundamentos teóricos, ética, gobernanza y seguridad IA), cumpliendo la autorización ministerial del 30% online."*
- **Badge `40% Directa / 60% Autónoma`:**
  > *"Cada 1 SCT equivale a 30 h totales en 18 semanas: 12 h de docencia directa (1 módulo semanal de 40 min) y 18 h de trabajo autónomo guiado en laboratorios cloud y plataformas asistidas por IA."*
- **Badge `3 Noches en Sede (Vespertino)`:**
  > *"La carga presencial se concentra en 15 a 16 módulos semanales (10,0 a 10,7 h cronológicas/sem), permitiendo cursar la presencialidad en 3 noches a la semana y realizar el 30% online más el 60% autónomo con flexibilidad horaria."*
- **Badge `Acredita CI — Art. 3.b (IBT)`:**
  > *"El Manual Marco IBT permite dictar jornada vespertina en modalidad semipresencial siempre que la carrera exista en jornada diurna presencial, se presenten ambas juntas a acreditación y mantengan idéntico perfil de egreso, Capstone, práctica y titulación en 4 años."*
- **Badge `Salida TNS (S5 — 114 SCT)`:**
  > *"Al aprobar el 5.º semestre se alcanzan 114 SCT (3.420 h cronológicas), superando ampliamente las 1.600 h mínimas legales para el título intermedio de Técnico de Nivel Superior en Desarrollo de Software (nivel Associate SFw)."*
- **Badge `Capstone FDE (S7)`:**
  > *"Requisito obligatorio 4.f del Acuerdo de Sídney: proyecto integrador de ingeniería de software (Forward-Deployed Engineering) distinto de la Práctica Profesional, orientado a resolver problemas reales con sistemas multiagente y cumplimiento ético-normativo."*

---

## 4. Catálogo Completo de Asignaturas (S1–S8) con Metadatos y Tooltips

Antigravity debe poblar las tarjetas de la malla con estos **34 objetos**. Cada asignatura incluye su `tooltip` listo para renderizar en *hover/click*.

### Semestre 1 (22 SCT | 16 P / 6 O | 660 h)

1. **`SW-101` — Fundamentos de Programación y Lógica**
   - **SCT:** `6` (`72 h` dir / `108 h` aut / `180 h` tot) | **Mód/sem:** `6` | **Modalidad:** `Presencial` | **Bloom:** `L3` | **SFw:** `Associate`
   - **Tooltip:** *"Laboratorio presencial intensivo de algoritmia, control de flujo y programación estructurada en Python/TypeScript. Va presencial para asegurar acompañamiento directo en la lógica base y depuración temprana."*
2. **`SW-102` — Matemática Aplicada para Computación**
   - **SCT:** `5` (`60 h` dir / `90 h` aut / `150 h` tot) | **Mód/sem:** `5` | **Modalidad:** `Presencial` | **Bloom:** `L3` | **Eje IBT:** `Knowledge Profile (Ciencias Matemáticas)`
   - **Tooltip:** *"Matemática discreta, lógica proposicional, grafos y álgebra lineal aplicada a gráficos, estructuras y modelos de IA. Requisito fundacional del Knowledge Profile IBT."*
3. **`SW-103` — Arquitectura de Computadores y Sistemas Operativos**
   - **SCT:** `5` (`60 h` dir / `90 h` aut / `150 h` tot) | **Mód/sem:** `5` | **Modalidad:** `Presencial` | **Bloom:** `L3` | **SFw:** `Associate`
   - **Tooltip:** *"Funcionamiento de CPU, memoria, concurrencia, Linux CLI y virtualización básica orientada a desarrolladores (sin relleno de infraestructura telco)."*
4. **`SW-104` — Herramientas de IA y Productividad Digital (AI Users)**
   - **SCT:** `4` (`48 h` dir / `72 h` aut / `120 h` tot) | **Mód/sem:** `4` | **Modalidad:** `Online` | **Bloom:** `L3` | **GenAI:** `TSC #1–#2 (AI Users)`
   - **Tooltip:** *"Asignatura 100% online alineada al bloque AI Users de SkillsFuture (2025): ingeniería de prompts estructurada, uso crítico de asistentes de código, validación de salidas y automatización de flujo de trabajo."*
5. **`ING-101` — Inglés Técnico I**
   - **SCT:** `2` (`24 h` dir / `36 h` aut / `60 h` tot) | **Mód/sem:** `2` | **Modalidad:** `Online` | **CCS:** `Global Mindset`
   - **Tooltip:** *"Primera de seis asignaturas paralelas online (12 SCT totales, A2+ → B2 Técnico). Enfocada en lectura de documentación técnica, repositorios e interfaces de desarrollo."*

### Semestre 2 (23 SCT | 16 P / 7 O | 690 h)

6. **`SW-201` — Estructuras de Datos y Algoritmos**
   - **SCT:** `6` (`72 h` dir / `108 h` aut / `180 h` tot) | **Mód/sem:** `6` | **Modalidad:** `Presencial` | **Bloom:** `L4` | **SFw:** `Associate`
   - **Tooltip:** *"Árboles, grafos, tablas hash, complejidad temporal/espacial (Big-O) y optimización algorítmica aplicada a software de alto rendimiento."*
7. **`SW-202` — Modelamiento y Bases de Datos**
   - **SCT:** `6` (`72 h` dir / `108 h` aut / `180 h` tot) | **Mód/sem:** `6` | **Modalidad:** `Presencial` | **Bloom:** `L4` | **SFw:** `Associate`
   - **Tooltip:** *"Diseño relacional (SQL), bases NoSQL y fundamentos de bases vectoriales para aplicaciones modernas con IA."*
8. **`SW-203` — Ciencias Físicas Aplicadas y Modelado**
   - **SCT:** `4` (`48 h` dir / `72 h` aut / `120 h` tot) | **Mód/sem:** `4` | **Modalidad:** `Presencial` | **Bloom:** `L3–L4` | **Eje IBT:** `Knowledge Profile (Ciencias Físicas)`
   - **Tooltip:** *"Pilar obligatorio del Acuerdo de Sídney: física computacional, señales, sensores, consumo energético de hardware y simulación de sistemas físicos."*
9. **`FG-201` — Ética, Sostenibilidad y ODS en Ingeniería**
   - **SCT:** `5` (`60 h` dir / `90 h` aut / `150 h` tot) | **Mód/sem:** `5` | **Modalidad:** `Online` | **Eje IBT:** `17 ODS & Ética`
   - **Tooltip:** *"Asignatura online que cubre los criterios de ética profesional, inclusión y los 17 Objetivos de Desarrollo Sostenible (ODS) exigidos por Acredita CI."*
10. **`ING-201` — Inglés Técnico II**
    - **SCT:** `2` (`24 h` dir / `36 h` aut / `60 h` tot) | **Mód/sem:** `2` | **Modalidad:** `Online` | **CCS:** `Global Mindset`
    - **Tooltip:** *"Comprensión auditiva y redacción técnica básica de issues, commits y reportes de incidencias en entornos de desarrollo."*

### Semestre 3 (23 SCT | 16 P / 7 O | 690 h) — *Hito S3: Credencial Institucional + CERTIFIKA Foundational*

11. **`SW-301` — Desarrollo Web Full-Stack**
    - **SCT:** `6` (`72 h` dir / `108 h` aut / `180 h` tot) | **Mód/sem:** `6` | **Modalidad:** `Presencial` | **Bloom:** `L4` | **SFw:** `Associate`
    - **Tooltip:** *"Construcción presencial de aplicaciones web modernas (frontend reactivo, APIs REST/GraphQL y persistencia), preparando al estudiante para su primera credencial laboral en S3."*
12. **`SW-302` — Ingeniería de Requisitos y Diseño Ágil**
    - **SCT:** `5` (`60 h` dir / `90 h` aut / `150 h` tot) | **Mód/sem:** `5` | **Modalidad:** `Presencial` | **Bloom:** `L4` | **CCS:** `Collaboration / Sense Making`
    - **Tooltip:** *"Levantamiento de requerimientos, historias de usuario, prototipado rápido y metodologías ágiles centradas en valor de negocio."*
13. **`SW-303` — Redes y Protocolos para Aplicaciones**
    - **SCT:** `5` (`60 h` dir / `90 h` aut / `150 h` tot) | **Mód/sem:** `5` | **Modalidad:** `Presencial` | **Bloom:** `L4` | **SFw:** `Associate`
    - **Tooltip:** *"HTTP/3, TLS, DNS, WebSockets y APIs de red desde la perspectiva del desarrollador de software (sin cableado ni configuración de hardware telco)."*
14. **`SW-304` — Probabilidad y Estadística Aplicada**
    - **SCT:** `5` (`60 h` dir / `90 h` aut / `150 h` tot) | **Mód/sem:** `5` | **Modalidad:** `Online` | **Bloom:** `L4` | **Eje IBT:** `Knowledge Profile`
    - **Tooltip:** *"Asignatura online enfocada en inferencia estadística, pruebas A/B, métricas de confiabilidad de software y base matemática para evaluación de modelos de IA."*
15. **`ING-301` — Inglés Técnico III**
    - **SCT:** `2` (`24 h` dir / `36 h` aut / `60 h` tot) | **Mód/sem:** `2` | **Modalidad:** `Online` | **CCS:** `Global Mindset`
    - **Tooltip:** *"Consolidación de nivel intermedio (B1) para participación en ceremonias ágiles y documentación de APIs."*

### Semestre 4 (23 SCT | 16 P / 7 O | 690 h)

16. **`SW-401` — Arquitectura de Software y Patrones**
    - **SCT:** `6` (`72 h` dir / `108 h` aut / `180 h` tot) | **Mód/sem:** `6` | **Modalidad:** `Presencial` | **Bloom:** `L5` | **SFw:** `Associate → Engineer`
    - **Tooltip:** *"Diseño modular, arquitectura limpia, Domain-Driven Design (DDD), patrones de diseño y toma de decisiones arquitectónicas."*
17. **`SW-402` — Desarrollo Móvil y Multiplataforma**
    - **SCT:** `5` (`60 h` dir / `90 h` aut / `150 h` tot) | **Mód/sem:** `5` | **Modalidad:** `Presencial` | **Bloom:** `L4–L5` | **SFw:** `Associate`
    - **Tooltip:** *"Desarrollo de aplicaciones nativas/multiplataforma con foco en experiencia de usuario, almacenamiento offline y consumo seguro de servicios."*
18. **`SW-403` — Calidad de Software y Testing Automatizado**
    - **SCT:** `5` (`60 h` dir / `90 h` aut / `150 h` tot) | **Mód/sem:** `5` | **Modalidad:** `Presencial` | **Bloom:** `L5` | **SFw:** `Associate`
    - **Tooltip:** *"Pruebas unitarias, de integración, end-to-end, TDD/BDD y generación/auditoría de suites de pruebas asistidas por IA."*
19. **`SW-404` — Seguridad en el Ciclo de Desarrollo (DevSecOps)**
    - **SCT:** `5` (`60 h` dir / `90 h` aut / `150 h` tot) | **Mód/sem:** `5` | **Modalidad:** `Online` | **Bloom:** `L5` | **Eje:** `Security by Design`
    - **Tooltip:** *"Asignatura online sobre OWASP Top 10, análisis estático/dinámico (SAST/DAST), gestión de secretos y seguridad en pipelines CI/CD."*
20. **`ING-401` — Inglés Técnico IV**
    - **SCT:** `2` (`24 h` dir / `36 h` aut / `60 h` tot) | **Mód/sem:** `2` | **Modalidad:** `Online` | **CCS:** `Global Mindset`
    - **Tooltip:** *"Comunicación técnica oral y escrita para revisiones de código (code reviews) y presentaciones de avance."*

### Semestre 5 (23 SCT | 16 P / 7 O | 690 h) — *Hito S5: Salida Intermedia TNS en Desarrollo de Software (114 SCT)*

21. **`SW-501` — Sistemas Distribuidos y Microservicios**
    - **SCT:** `6` (`72 h` dir / `108 h` aut / `180 h` tot) | **Mód/sem:** `6` | **Modalidad:** `Presencial` | **Bloom:** `L5` | **SFw:** `Associate → Engineer`
    - **Tooltip:** *"Mensajería asíncrona, consistencia eventual, resiliencia y diseño de servicios distribuidos de alta disponibilidad."*
22. **`SW-502` — Portafolio y Práctica Laboral TNS**
    - **SCT:** `10` (`120 h` dir / `180 h` aut / `300 h` tot) | **Mód/sem:** `10` | **Modalidad:** `Presencial` | **Bloom:** `L4–L5` | **SFw:** `Associate`
    - **Tooltip:** *"Validación integradora para el título TNS en Desarrollo de Software. En jornada vespertina es articulable vía Reconocimiento de Aprendizajes Previos (RAP) o proyecto en el empleo actual del estudiante."*
23. **`SW-503` — Gestión de Proyectos y FinOps Cloud**
    - **SCT:** `5` (`60 h` dir / `90 h` aut / `150 h` tot) | **Mód/sem:** `5` | **Modalidad:** `Online` | **Bloom:** `L5` | **CCS:** `Transdisciplinary Thinking`
    - **Tooltip:** *"Asignatura online enfocada en estimación, gestión de portafolio técnico y control financiero de infraestructura cloud y consumo de APIs de IA (FinOps)."*
24. **`ING-501` — Inglés Técnico V**
    - **SCT:** `2` (`24 h` dir / `36 h` aut / `60 h` tot) | **Mód/sem:** `2` | **Modalidad:** `Online` | **CCS:** `Global Mindset`
    - **Tooltip:** *"Lectura y defensa de especificaciones arquitectónicas y estándares internacionales de ingeniería de software."*

### Semestre 6 (22 SCT | 15 P / 7 O | 660 h)

25. **`SW-601` — Ingeniería Cloud-Native y Contenedores**
    - **SCT:** `6` (`72 h` dir / `108 h` aut / `180 h` tot) | **Mód/sem:** `6` | **Modalidad:** `Presencial` | **Bloom:** `L5–L6` | **SFw:** `Engineer`
    - **Tooltip:** *"Docker, Kubernetes, Infraestructura como Código (IaC) y despliegue continuo en entornos multicloud/híbridos."*
26. **`SW-602` — Integración de IA Generativa y RAG (AI Practitioners)**
    - **SCT:** `5` (`60 h` dir / `90 h` aut / `150 h` tot) | **Mód/sem:** `5` | **Modalidad:** `Presencial` | **Bloom:** `L5–L6` | **GenAI:** `TSC #3–#7`
    - **Tooltip:** *"Desarrollo de aplicaciones con LLMs en producción: arquitecturas RAG, servidores de inferencia (TGI/vLLM), cuantización y evaluación automatizada de respuestas."*
27. **`SW-603` — Green Software Engineering (Ciclo de Vida Net-Zero)**
    - **SCT:** `4` (`48 h` dir / `72 h` aut / `120 h` tot) | **Mód/sem:** `4` | **Modalidad:** `Presencial` | **Bloom:** `L5` | **Eje IBT:** `Net-Zero & Lifecycle`
    - **Tooltip:** *"Cumplimiento directo del criterio carbono neto cero y costo de ciclo de vida del Acuerdo de Sídney: medición de huella energética del software, eficiencia de cómputo e inferencia verde."*
28. **`SW-604` — Gobernanza de Datos y Leyes 21.719 / 21.663**
    - **SCT:** `5` (`60 h` dir / `90 h` aut / `150 h` tot) | **Mód/sem:** `5` | **Modalidad:** `Online` | **Bloom:** `L5` | **Eje:** `Regulación Chilena`
    - **Tooltip:** *"Asignatura online sobre cumplimiento obligatorio en Chile: Ley 21.719 de Protección de Datos Personales, Ley Marco de Ciberseguridad 21.663 y privacidad por diseño en software."*
29. **`ING-601` — Inglés Técnico VI**
    - **SCT:** `2` (`24 h` dir / `36 h` aut / `60 h` tot) | **Mód/sem:** `2` | **Modalidad:** `Online` | **CCS:** `Global Mindset (B2 Técnico)`
    - **Tooltip:** *"Cierre de la línea de inglés (12 SCT totales) alcanzando nivel B2 Técnico para desempeño en equipos globales y preparación de defensa en S7–S8."*

### Semestre 7 (22 SCT | 15 P / 7 O | 660 h)

30. **`SW-701` — Capstone de Ingeniería de Software (FDE)**
    - **SCT:** `9` (`108 h` dir / `162 h` aut / `270 h` tot) | **Mód/sem:** `9` | **Modalidad:** `Presencial` | **Bloom:** `L6` | **Eje IBT:** `Requisito 4.f`
    - **Tooltip:** *"Requisito obligatorio 4.f de Acredita CI (distinto de la práctica). Proyecto real con enfoque Forward-Deployed Engineering donde equipos diseñan y despliegan una solución compleja end-to-end."*
31. **`SW-702` — Orquestación Multiagente y Verificación Formal**
    - **SCT:** `6` (`72 h` dir / `108 h` aut / `180 h` tot) | **Mód/sem:** `6` | **Modalidad:** `Presencial` | **Bloom:** `L6` | **SFw:** `Engineer` | **GenAI:** `Agentic AI & SAT/SMT`
    - **Tooltip:** *"Frontera 2030+: diseño, coordinación y auditoría de sistemas multiagente autónomos, combinando patrones agénticos con verificación formal (SAT/SMT) para garantizar confiabilidad."*
32. **`SW-703` — Seguridad, Red Teaming y Ética de IA (GenAI TSC #8–#9)**
    - **SCT:** `7` (`84 h` dir / `126 h` aut / `210 h` tot) | **Mód/sem:** `7` | **Modalidad:** `Online` | **Bloom:** `L6` | **GenAI:** `TSC #8–#9`
    - **Tooltip:** *"Asignatura online basada en el bloque de Ética y Gobernanza de SkillsFuture (2025): red teaming de aplicaciones IA, defensa contra prompt injection/jailbreaks, control de alucinaciones y matrices de riesgo."*

### Semestre 8 (22 SCT | 16 P / 6 O | 660 h) — *Hito S8: Título IBT Ingeniero/a en Desarrollo de Software + CERTIFIKA Associate*

33. **`SW-801` — Práctica Profesional de Ingeniería**
    - **SCT:** `10` (`120 h` dir / `180 h` aut / `300 h` tot) | **Mód/sem:** `10` | **Modalidad:** `Presencial` | **Bloom:** `L6` | **Eje IBT:** `Requisito 4.e`
    - **Tooltip:** *"Requisito obligatorio 4.e de Acredita CI en entorno productivo real (o proyecto de ingeniería validado en la empresa empleadora para estudiantes vespertinos con ejercicio en TI)."*
34. **`SW-802` — Actividad de Titulación (Proyecto Aplicado)**
    - **SCT:** `6` (`72 h` dir / `108 h` aut / `180 h` tot) | **Mód/sem:** `6` | **Modalidad:** `Presencial` | **Bloom:** `L6` | **Eje IBT:** `Requisito 4.h`
    - **Tooltip:** *"Requisito obligatorio 4.h: defensa profesional dentro del límite de los 4 años (8 semestres), demostrando logro integral de los 11 Atributos del Graduado del Acuerdo de Sídney."*
35. **`SW-803` — Observabilidad AI-Native y Confiabilidad (SRE)**
    - **SCT:** `6` (`72 h` dir / `108 h` aut / `180 h` tot) | **Mód/sem:** `6` | **Modalidad:** `Online` | **Bloom:** `L6` | **SFw:** `Engineer`
    - **Tooltip:** *"Asignatura online de cierre 2030+: telemetría distribuida, SLOs/SLIs para sistemas con IA en producción, detección de deriva (drift) y respuesta automatizada a incidentes."*

---

## 5. Checklist de Validación para Antigravity IDE

Al compilar la vista web con estos datos, verificar automáticamente:

1. **Suma Exacta de Créditos:** Total = `180 SCT` (`126 SCT` Presenciales = `70.0%` | `54 SCT` Online = `30.0%`).
2. **Suma Exacta por Semestre:** S1=`22`, S2=`23`, S3=`23`, S4=`23`, S5=`23`, S6=`22`, S7=`22`, S8=`22`.
3. **Verificación 40% / 60%:** En cada asignatura y en el total semestral, confirmar `horasDirectas === sct * 12`, `horasAutonomas === sct * 18` y `horasTotales === sct * 30`.
4. **Hitos IBT Visibles:** Confirmar que la UI marque explícitamente `TNS S5 (114 SCT / 3.420 h)`, `Capstone FDE (S7)` y `Práctica + Titulación (S8)` junto al badge explicativo del **Artículo 3.b de Acredita CI**.
5. **Tooltips Activos:** Confirmar que los 6 tooltips globales de KPIs y los 35 tooltips de asignaturas se rendericen accesibles tanto en escritorio (*hover*) como en móvil (*tap*).

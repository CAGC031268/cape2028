# Especificación Delta para Antigravity IDE (Modo WEB) — Proyecto IBT 2028–2032

> **Instrucción para Antigravity IDE:** Este documento define **únicamente los elementos nuevos y ajustes de consistencia** que deben integrarse de forma **incremental y no destructiva** en la aplicación web actual. **No reconstruyas ni desarmes** la arquitectura de componentes, rutas, cálculos de horas/SCT ni la estructura base de las mallas. Aplica estos cambios como capas de datos, *badges*, descriptores de perfil, textos contextuales y validaciones.

---

## 1. Invariantes del Proyecto (NO MODIFICAR)

Mantener intactas las siguientes reglas estructurales y métricas en toda la aplicación web:

- **Estructura Base:** 4 años / 8 semestres / **180 SCT** totales (módulos de **40 minutos**, 50% docencia directa / 50% trabajo autónomo, semestres de 18 semanas).
  - Asignaturas complejas: **14 módulos** = **6 SCT** / **168 h** semestrales.
  - Asignaturas menos complejas: **8 módulos** = **4 SCT** / **96 h** semestrales.
- **Plan Común (S1–S3):** **72 SCT** (cubre el 60% de los requisitos IBT). 4 asignaturas troncales/semestre + **Inglés Técnico I–III** como 5.ª asignatura paralela. Hito S3: Credencial institucional + *CERTIFIKA Foundational*.
- **Salida Intermedia (S5):** **TNS** al completar **120 SCT**, con *Portafolio y Práctica Laboral TNS* desacoplada del Minor.
- **Línea de Inglés (S1–S6):** *Inglés Técnico I–VI* como 5.ª asignatura paralela (4 mód/sem = 2 SCT = 48 h/semestre; **12 SCT totales**, progresión A2+ → B2 Técnico) + inmersión bilingüe en S7–S8.
- **Minors Async-First (S6–S8):** 3 asignaturas (**14 SCT / 360 h**: S6 8 mód/4 SCT, S7 8 mód/4 SCT, S8 14 mód/6 SCT). Tope de carga semanal combinada: **≤ 38.7 h/sem** (compatible con Ley 21.561 de **40 h/sem** vigente desde abril 2028). 4 Minors transversales + 4 Minors temáticos ad-hoc (incluye *Robótica y Sistemas Ciberfísicos / Physical AI*).
- **Cierre IBT (S7–S8):** S7 *Capstone* (enfoque FDE, distinto de la práctica) y S8 *Práctica Profesional*, *Actividad de Titulación* y *CERTIFIKA Associate*.
- **Reglamentación Académica Duoc UC (Res. N° 07/2026):** Mínimo 3 evaluaciones parciales (60%) + 1 examen transversal (40%); 8 días hábiles para publicar notas; 4 tipos de evaluación.
- **Nombres Oficiales de las 5 Especialidades (S4–S8, 40% restante IBT):**
  1. `Inteligencia Artificial`
  2. `Ciencia de Datos`
  3. `Desarrollo de Software`
  4. `Ciberseguridad`
  5. `Redes e Infraestructura Cloud` *(nombre definitivo; asegurar que no queden referencias residuales a "Redes 2032", "Ingeniería en Redes y Telecomunicaciones" ni "Infraestructura Autónoma, Cloud y Telco")*.

---

## 2. Nuevo Elemento A: Contexto Estratégico IBT y Comparativa de Acuerdos Internacionales

**Dónde integrarlo en la Web:** En la sección o modal de *Fundamento Estratégico / Marco de Acreditación* (sin alterar la navegación principal).

### 2.1 Qué es una IBT y por qué el Acuerdo de Sídney
- **Definición:** La **Ingeniería de Base Tecnológica (IBT)** es una formación profesional de **máximo 4 años** enfocada en diseñar, implementar, operar y gobernar soluciones tecnológicas complejas con base científica-matemática aplicada, orientada a la resolución de problemas de ingeniería ampliamente definidos (*broadly-defined engineering problems*).
- **Acreditación Nacional e Internacional:** En Chile se acredita bajo el marco de **Acredita CI** alineado con el **Acuerdo de Sídney (Sydney Accord)** de la *International Engineering Alliance (IEA)*. Exige:
  - **9 pilares del *Knowledge Profile*** (incluye ciencias físicas aplicadas, diseño de ciclo de vida *net-zero*, 17 ODS de la ONU, ética e inclusión).
  - **11 *Graduate Attributes*** con progresión Bloom **L3 → L6**.
  - Requisitos críticos: cálculo SCT y horas cronológicas (**4.c**), *Práctica Profesional* (**4.e**), *Capstone* obligatorio distinto de la práctica (**4.f**), *Actividad de Titulación* dentro de los 4 años (**4.h**), al menos 2 cohortes de egresados y oferta diurna presencial.

### 2.2 Tabla Comparativa de Estándares (Lista para renderizar en UI)

| Acuerdo IEA | Duración Típica | Perfil de Egreso | Enfoque Principal | Relación con Proyecto CAPE 2028 |
| :--- | :--- | :--- | :--- | :--- |
| **Washington Accord** | 5 a 6 años | Ingeniero Civil / *Professional Engineer* | Problemas complejos abiertos, alta carga de ciencias básicas puras e I+D | No elegido: excede el tope de 4 años y la vocación técnico-profesional aplicada |
| **Sydney Accord (ELEGIDO)** | **3 a 4 años** | **Ingeniero de Base Tecnológica (IBT)** | Problemas ampliamente definidos, aplicación tecnológica, diseño, operación y sostenibilidad | **Estándar rector (S1–S8, 180 SCT)** vía Acredita CI |
| **Dublin Accord** | 2 a 3 años | Técnico de Nivel Superior / *Engineering Technician* | Problemas bien definidos, ejecución, mantenimiento y operación guiada | **Alineado con la salida intermedia TNS en S5 (120 SCT)** |
| **Seoul Accord** | 3 a 4 años | Profesional de Computación y TI | Disciplinas específicas de *Computing/CS/IT* | Complementario en lo disciplinar, pero no habilita acreditación ingenieril IBT transversal |

---

## 3. Nuevo Elemento B: Taxonomía SkillsFuture Singapore (SFw for ICT) + GenAI (2025)

**Cómo integrarlo en la Web:** **No** reemplazar la malla ni copiar los 123 roles de Singapur. Usarlo como **capa de metadatos y descriptores** (*Knowledge* vs. *Abilities*, niveles de progresión y *badges* de competencias transversales) sobre los perfiles existentes y fichas de especialidad.

- **Referencia documental:** *Skills Framework for Infocomm Technology (SFw for ICT)* de IMDA y SkillsFuture Singapore (edición consolidada 2022–2023 de 8 Tracks / 33 Sub-tracks / 123 roles / 18 *Critical Core Skills*, más el **Anexo de Inteligencia Artificial Generativa publicado en marzo de 2025**).

### 3.1 Mapeo de Niveles de Progresión (S5 vs. S8)
Agregar este indicador de nivel en las tarjetas de perfil de egreso y progresión curricular:
- **Salida Intermedia TNS (Semestre 5, 120 SCT) ↔ Nivel *Associate* (SFw Niveles 2–3 / Bloom L3–L4):** Desempeño operativo y táctico en sistemas definidos, uso supervisado de herramientas de IA, pruebas, soporte, despliegue guiado y aseguramiento básico de calidad.
- **Egreso IBT (Semestre 8, 180 SCT) ↔ Nivel *Engineer / Analyst* (SFw Niveles 4–5 / Bloom L5–L6):** Diseño arquitectónico, orquestación de sistemas autónomos y multiagente, evaluación de riesgos, cumplimiento normativo y liderazgo técnico en *Capstone* FDE.

### 3.2 Incorporación del Anexo GenAI (Marzo 2025) por Alcance Curricular
Etiquetar asignaturas y resultados de aprendizaje según estos 3 bloques de competencias técnicas (*TSC*):
1. **Bloque *AI Users* (TSC #1–#2) → Transversal en Plan Común (S1–S3):** Uso productivo, ingeniería de *prompts* estructurada, validación crítica de salidas y automatización de flujos cotidianos.
2. **Bloque *AI Practitioners* (TSC #3–#7) → Núcleo en `Inteligencia Artificial`, `Ciencia de Datos` y `Desarrollo de Software`:** Arquitecturas *RAG*, servidores de inferencia (*TGI/vLLM*), cuantización y optimización de modelos, *RLHF/RLAIF*, sistemas agénticos (*Agentic AI*) y verificación formal (*SAT/SMT*).
3. **Bloque *Ética, Seguridad y Gobernanza IA* (TSC #8–#9) → Transversal Obligatorio + Eje en `Ciberseguridad` y *Capstone* S7:** *Red teaming* de modelos, defensa frente a *jailbreaks* y *prompt injection*, mitigación de alucinaciones, trazabilidad y matrices de riesgo algorítmico.

### 3.3 *Critical Core Skills* (CCS) Prioritarias para Etiquetado UI
Incorporar estas etiquetas (*tags*) transversales en las fichas de *Capstone* (S7), *Minors* (S6–S8) y *Prácticas* (S5 y S8):
- `Transdisciplinary Thinking` (Pensamiento transdisciplinario)
- `Sense Making` (Construcción de sentido ante ambigüedad)
- `Learning Agility` (Agilidad de aprendizaje continuo)
- `Digital Fluency` (Fluidez digital avanzada)
- `Global Mindset` (Mentalidad global, articulada con Inglés Técnico B2)
- `Creative Thinking`, `Collaboration` y `Problem Solving`

### 3.4 Mapeo Específico de Roles Emergentes SFw a la Malla
- **Business Analyst / AI Translator** → Refuerza la especialidad `Ciencia de Datos` y los *Minors* de gestión/producto.
- **Automation & Orchestration Engineer / Network Slicing + Data Centre Facilities + Sustainability Management** → Refuerza `Redes e Infraestructura Cloud` (conectando infraestructura *cloud* con eficiencia energética *net-zero* exigida por Sídney).
- **Embedded Systems Engineering** → Refuerza el Minor de *Robótica y Sistemas Ciberfísicos / Physical AI*.

---

## 4. Nuevo Elemento C: Proyección de Frontera 2030–2032 (Lo que supera al marco de Singapur)

Dado que la cohorte CAPE 2028 alcanzará el TNS en **2030** y egresará como IBT en **2031–2032**, la web debe explicitar que el currículo adopta la taxonomía de Singapur pero **la supera en 5 ejes críticos para 2030+**:

1. **De roles junior aislados a Orquestación Multiagente:** El diseño formativo asume que las tareas de ejecución básica estarán automatizadas; el egresado diseña, supervisa y audita flujos con agentes autónomos.
2. **Physical AI y Robótica:** Expansión más allá del *Embedded* clásico hacia sistemas ciberfísicos autónomos e interacción con el entorno físico.
3. **Criptografía Post-Cuántica (PQC):** Incorporación progresiva en `Ciberseguridad` y `Redes e Infraestructura Cloud`.
4. **FinOps de IA, Observabilidad *AI-Native* y Cómputo Soberano / *Edge*:** Control de costos de inferencia, telemetría de modelos en producción y arquitecturas híbridas locales.
5. **Marco Regulatorio Chileno Obligatorio:** Integración explícita de **Ley 21.719** (Protección de Datos Personales), **Ley 21.663** (Ley Marco de Ciberseguridad) y **Ley 21.561** (Jornada de 40 horas semanales).

---

## 5. Checklist de Implementación Segura para Antigravity IDE

Al aplicar este documento sobre el proyecto web existente, verificar en orden:

1. **Preservación de Estado y Layout:** No alterar la estructura de datos de los 8 semestres, el cálculo de 180 SCT ni los componentes interactivos de simulación/malla ya construidos.
2. **Normalización de Nombres:** Ejecutar búsqueda global en archivos `.ts/.tsx/.js/.html/.json` para confirmar que la 5.ª especialidad figure exactamente como `Redes e Infraestructura Cloud`.
3. **Inyección de Capa Contexto IBT:** Añadir la tabla comparativa (Washington vs. Sídney vs. Dublín vs. Seúl) y el bloque de requisitos Acredita CI en la vista de fundamentos o documentación.
4. **Inyección de Metadatos SFw + 2030+:** Agregar los campos opcionales `nivelSFw` (`Associate` en S5 / `Engineer` en S8), `bloqueGenAI` (`AI Users` / `AI Practitioners` / `Ética y Gobernanza`) y `ccsTags` en los objetos JSON/TS de especialidades y perfiles sin romper el tipado actual (usar propiedades opcionales `?` si es TypeScript).
5. **Validación Final:** Comprobar que la suma de créditos siga mostrando exactamente **72 SCT** (Plan Común S1–S3), **120 SCT** (TNS S5), **180 SCT** (Base IBT S8), **12 SCT** (Inglés Técnico I–VI) y **+14 SCT** (Minor Async-First S6–S8, máx. **38.7 h/sem**).

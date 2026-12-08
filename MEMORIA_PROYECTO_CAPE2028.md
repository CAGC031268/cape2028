# Memoria Completa del Proyecto — CAPE 2028–2032 (Duoc UC · Ingeniería con Base Tecnológica)

> **Propósito de este documento:** Bitácora técnica, curricular y de diseño exhaustiva para retomar el proyecto sin pérdida de contexto desde cualquier otra cuenta, sesión o agente de IA.  
> **Última actualización:** 2026-12-08 (15:05 CLT)  
> **Workspace local:** `c:\experimentos\cape2028`  
> **Sistema Operativo / Shell:** Windows (PowerShell 5.1 — usar `;` en lugar de `&&` y cmdlets de PowerShell).

---

## 1. Identidad, Repositorio y Entornos

| Elemento | Valor exacto |
| :--- | :--- |
| **Repositorio GitHub** | `https://github.com/CAGC031268/cape2028.git` (rama principal: `main`, usuario `gh` autenticado: `CAGC031268`) |
| **URL Producción (Azure Static Web Apps)** | `https://green-bush-078eab210.4.azurestaticapps.net` |
| **Workflow CI/CD** | `.github/workflows/azure-static-web-apps-green-bush-078eab210.yml` (`skip_app_build: true`, `output_location: ""`; despliega `/` automáticamente en ~35–45 s al hacer `git push origin main`) |
| **Respaldo versión v1 (Plan Común 4 sem.)** | Rama `backup/v1-plan-comun-2026` y tag `v1.0-plan-comun` en GitHub; copia local en `backup_v1_plan_comun/` y `backup_v1_plan_comun.zip` (excluidos en `.gitignore`) |
| **Preview Local (Dev)** | `http://localhost:8080` (servidor estático Node.js con `Cache-Control: no-store` sirviendo `c:/experimentos/cape2028`) |
| **Contenedor alternativo** | `Dockerfile` (`nginx:alpine` escuchando en `$PORT`/8080, conectado a Cloud Run si se despliega en GCP) |

---

## 2. Inventario de Archivos del Proyecto

### Archivos web productivos (servidos en producción)
- **`index.html`** (~325 KB): Aplicación web SPA estática completa (HTML + Tailwind CDN + CSS personalizado + Vanilla JS). Contiene las 7 pestañas, datos de las 5 especialidades diurnas (Profesional y TNS), perfiles de egreso, 80 fichas curriculares, 8 Minors, 9 Pilares IBT + 11 AG + 4 Acuerdos IEA, metadatos SkillsFuture Singapore (SFw/GenAI/CCS), la pestaña completa **`Carrera Vespertina 70/30`** (35 asignaturas + 3 esquemas horarios) y la pestaña **`Referencias utilizadas`** (26 fuentes).
- **`estrategia_formativa.html`** (~56 KB): Documento editorial técnico embebido vía `<iframe>` autoajustable dentro de la pestaña **`Estrategia formativa`**. Incluye fundamentos de WEF, OCDE, UNESCO, Taxonomía de Bloom (`L3→L6`), HOTS, 5 brechas IBT cerradas, 2 gráficos SVG validados sin desbordes, benchmarking internacional de carga académica, proyección de frontera 2030–2032 y 18 fuentes trazables.

### Documentos fuente y especificaciones (`.md`)
- **`analisis_y_rationale_mallas_ibt_2028_2032.md`** (~102 KB): Documento base de análisis curricular, benchmarking de carga, Reglamento Duoc 2026, 80 fichas y evolución de Redes.
- **`perfiles_egreso_y_competencias_ibt_2028_2032.md`** (~9 KB): Perfiles de egreso, núcleo común, 3 competencias distintivas y certificaciones Associate de las 5 especialidades.
- **`antigravity_ibt_2030_delta_spec.md`** (~11 KB): Especificación delta integrada (Acuerdos IEA, SkillsFuture Singapore SFw for ICT + Anexo GenAI marzo 2025 + CCS + 5 ejes 2030+).
- **`antigravity_software_ibt_semipresencial_70_30.md`** (~23 KB): Especificación completa de la modalidad vespertina semipresencial 70/30 (40% directa / 60% autónoma) para Ingeniería en Desarrollo de Software IBT (35 asignaturas, 6 KPIs y tooltips).
- **`notas_despliegue_horario_vespertino.md`** (~3 KB): Nota técnica con los 3 esquemas horarios recomendados (3, 4 y 5 noches/sem) y las 2 modalidades para el componente online (4,0–4,7 h/sem).
- **`MEMORIA_PROYECTO_CAPE2028.md`**: Este archivo de memoria integral.

### Archivos locales de respaldo/referencia (NO subir a Git)
- `.gitignore` excluye `*.zip` y `backup_v1_plan_comun/`.
- Zips locales: `backup_v1_plan_comun.zip`, `maqueta_ibt_2028_2032.zip`, `estrategia_y_perfiles_ibt_2028_2032.zip`.
- PDFs de referencia locales (sin trackear en Git; **no hacer `git add .`** para no subirlos): `SkillsFutureSingapure.pdf` (~5.2 MB) y `sfw-for-ict-skills-in-genai.pdf` (~2.8 MB).

---

## 3. Reglas Inquebrantables de Diseño, Contenido y Estilo

Cualquier agente o colaborador que edite el proyecto **DEBE respetar todas estas decisiones explícitas del usuario**:

1. **Sistema Visual McKinsey & Company:**
   - Paleta principal: Deep Blue `#051C2C`, Electric Blue `#2251FF`, Bright Cyan `#00A9F4`, Teal `#027B7F`, Plum Minors `#3D2C6D`.
   - Tipografía: `Source Serif 4` (títulos editoriales `.mck-serif`) + `Inter` (UI) en `index.html`; `Space Grotesk` + `IBM Plex Sans` + `IBM Plex Mono` en `estrategia_formativa.html`.
   - Bordes arquitectónicos rectos (`rounded-[2px]`), sin sombras exageradas.
   - Los 3 ciclos de la malla diurna usan **3 tonos de azul claramente diferenciados**: `#051C2C` (Ciclo 1), `#2251FF` (Ciclo 2A), `#007EC6` (Ciclo 2B).
2. **Títulos de asignaturas:**
   - Siempre **sin negrita (`font-normal`)** y en **negro puro (`text-black`)** en mallas, minors, fichas y vista vespertina.
3. **Alineación y altura uniforme en Mallas Diurnas:**
   - Todas las tarjetas de asignatura en `S1–S8` tienen altura fija (`108px` en pantalla, `88px` en `@media print`), organizadas en `.malla-rows-grid` (`repeat(4, 108px); gap: 0.65rem;`).
   - La fila 5 (Línea Paralela de Inglés Técnico `S1–S6`) va separada al **doble de distancia** (`.malla-english-slot`: `height: 108px; margin-top: 1.3rem;`).
   - **NO agregar badges extra dentro de `.course-card` en la malla diurna** que rompan los `108px` (los metadatos SFw/GenAI/CCS van en el perfil de egreso, el modal de detalle y `Detalle de Asignaturas`).
   - **NO mostrar recuadros punteados vacíos (*placeholders*)** en `S5`, `S7` o `S8`. En `S8`, sus 3 asignaturas van agrupadas arriba en filas 1–3 y los espacios vacíos son divs invisibles para mantener alineación horizontal.
4. **Separación estricta Carrera Profesional vs. Carrera Técnica (TNS):**
   - Existen **dos botones explícitos** bajo el título del banner:
     - **`Ver propuesta de carreras profesionales`** (`tnsMode = false`, 8 semestres, **176 SCT base** / **190 SCT con Minor**, **SIN** la asignatura de Salida TNS en `S5`).
     - **`Ver propuesta de carreras técnicas`** (`tnsMode = true`, 5 semestres `S1–S5`, **120 SCT**, **CON** `Portafolio y Práctica Laboral (TNS)` en `S5`).
   - **Regla crítica:** La asignatura de salida TNS **NUNCA** debe aparecer en la malla profesional.
5. **Nombres oficiales y colores de las 5 especialidades (carrera por defecto: `Inteligencia Artificial`):**
   - Cada botón de especialidad tiene una **franja vertical izquierda (`border-l-[5px]`)** de color ad hoc (fondo blanco en activo, `#0D2C44` en inactivo):
     1. **`Inteligencia Artificial`** (`ia`, default) — Violeta `#8B5CF6` | TNS: *Técnico en Inteligencia Artificial*
     2. **`Ciencia de Datos`** (`ciencia_datos`) — Cian `#00A9F4` | TNS: *Técnico en Ciencia de Datos*
     3. **`Desarrollo de Software`** (`desarrollo`) — Esmeralda `#10B981` | TNS: *Analista Programador*
     4. **`Ciberseguridad`** (`ciberseguridad`) — Carmesí `#F43F5E` | TNS: *Técnico en Ciberseguridad*
     5. **`Redes e Infraestructura Cloud`** (`redes_2032`, clave interna preservada) — Ámbar `#F59E0B` | Título Prof: **`Ingeniería en Redes e Infraestructura Cloud`** | TNS: **`Técnico en Redes Inteligentes e Infraestructura Cloud`** | Minor: **`Minor en Redes e Infraestructura Cloud`**.
   - **Prohibido en textos visibles:** `"Redes 2032"`, `"Ingeniería en Redes y Telecomunicaciones"`, `"Infraestructura Autónoma, Cloud y Telco"`.
6. **Prohibición léxica estricta (español de Chile):**
   - **NUNCA usar la palabra `"pico"` ni `"picos"`** en ningún archivo del proyecto. Usar siempre **`"peak"`**.
7. **Etiquetas IBT limpias:**
   - **Sin estrella `★`** en los badges o indicadores IBT (dejar solo **`IBT`**).
8. **Tooltips sin recorte (*clipping*) e interceptación de clics:**
   - `.course-card` usa `overflow-hidden` para mantener `108px`; por eso todos los tooltips (`[data-ibt-code]` y `[data-vesp-tip]`) se renderizan mediante el elemento flotante global `#ibt-tooltip` (`position: fixed; z-[80]`).
   - Las píldoras `P1–P9` / `AG1–AG11` / `4.e/4.f/4.h` dentro de `<button class="course-card">` son `<span>` (no `<button>` anidados) interceptados en fase de captura (`document.addEventListener('click', ..., true)`) para saltar a su tarjeta anclada en `Ingenierías IBT` sin abrir el modal de la asignatura.

---

## 4. Arquitectura de Navegación (7 Pestañas)

En la franja inferior derecha del banner (`<nav>`), las 7 pestañas en orden exacto son:

| # | Pestaña (`id` / `viewMode`) | Controles de banner visibles | Contenido principal |
| :-: | :--- | :--- | :--- |
| 1 | **`Estrategia formativa`** (`mode-estrategia` / `estrategia`, **vista por defecto**) | Ocultos (`#row-proposal` y `#row-filters` hidden) | Embebe `estrategia_formativa.html` en `<iframe>` autoajustable con fundamentos WEF, OCDE, UNESCO, Bloom `L3→L6`, HOTS, 5 brechas IBT, gráficos SVG, benchmarking internacional y frontera 2030–2032. |
| 2 | **`Ingenierías IBT`** (`mode-ibt` / `ibt`) | Visibles | Tarjeta de Perfil de Egreso + Introducción Sydney Accord/Acredita CI + **Tabla Comparativa de 4 Acuerdos IEA** (Washington, Sídney, Dublín, Seúl) + Requisitos críticos Acredita CI (`4.c/4.e/4.f/4.h`, ≥2 cohortes, oferta diurna) + Síntesis 5 ejes 2030+ + **9 Pilares (`P1–P9`)** con trazabilidad clicable a asignaturas de la especialidad activa + **11 Atributos del Graduado (`AG1–AG11`)** e hitos `4.e/4.f/4.h`. |
| 3 | **`Mallas propuestas`** (`mode-single` / `single`) | Visibles (Propuesta Prof/TNS, 5 Especialidades, Minor S6–S8, Línea formativa) | Tarjeta de **Perfil de Egreso** (con progresión SFw, GenAI 2025, roles emergentes y núcleo común desplegable) + Franja descriptiva de 3 ciclos (`Plan Común`, `Salida Intermedia`, `Carrera Modular y Flexible`) + Malla horizontal alineada (`S1–S8` o `S1–S5`) + Banda horizontal Minor (`S6–S8`) + CERTIFIKA + Leyenda horaria completa (`14 mód.`, `8 mód.`, `4 mód. Inglés`). |
| 4 | **`Carrera Vespertina 70/30`** (`mode-vespertino` / `vespertino`) | Ocultos (despliegue dedicado 100% Desarrollo de Software) | Estrategia de despliegue vespertino + **6 KPIs con tooltips exactos** (incl. **Art. 3.b Acredita CI**) + Justificación en 2 columnas + Malla interactiva 8 semestres (**35 asignaturas · 180 SCT**, filtro Todas/Presencial 70%/Online 30%, tooltips y modal de detalle) + Tabla de verificación matemática (`S1–S8`) + **Notas de Despliegue Horario** (Opciones A 3 noches, B 4 noches, C 5 noches + 2 modalidades online). |
| 5 | **`Minors`** (`mode-minors` / `minors`) | Propuesta + Minor/Línea (Especialidad oculta) | Parrilla semanal Lunes–Viernes (`17:30–19:30` y `19:40–21:40`) de los 8 Minors + franja de 8 *Critical Core Skills* (CCS) + 8 tarjetas resumen (incluyendo vínculo de Robótica/Physical AI con *Embedded Systems Engineering*). |
| 6 | **`Detalle de Asignaturas`** (`mode-fichas` / `fichas`) | Visibles | Tarjeta de Perfil de Egreso + Catálogo de fichas (competencia clave + 5 contenidos claves + Bloom + Pilares IBT + badges SFw GenAI y CCS) filtrado por especialidad y línea formativa. |
| 7 | **`Referencias utilizadas`** (`mode-referencias` / `referencias`) | Ocultos | 26 referencias trazables con enlaces clicables agrupadas en 4 categorías: Acreditación y Marco Legal Chileno, Organismos Multilaterales, Marcos TIC/Pedagogía/Industria y Ecosistema CERTIFIKA. |

- Botón superior derecho del banner: **`Imprimir propuesta`** (`#btn-print`, imprime la vista actual o el `<iframe>` si está en `Estrategia formativa`).

---

## 5. Invariantes Numéricas y Curriculares

### A. Modelo Diurno Multi-Especialidad (5 Especialidades · 50% Directa / 50% Autónoma)
- **Módulo:** `40 min` · **Semestre:** `18 semanas` · **Tope laboral:** `40 h/sem` (Ley 21.561, abril 2028).
- **Tramos de asignaturas:**
  - Compleja: `14 mód./sem` = `6 SCT` (`9,3 h/sem` · `168 h` totales).
  - Menos compleja: `8 mód./sem` = `4 SCT` (`5,3 h/sem` · `96 h` totales).
  - Inglés Técnico (`S1–S6`): `4 mód./sem` = `2 SCT` (`2,7 h/sem` · `48 h` totales; **12 SCT** totales, A2+ → B2).
- **Plan Común (`S1–S3`):** **72 SCT** (60% requisitos IBT, 4 troncales + Inglés por semestre). Hito S3: Credencial Institucional + CERTIFIKA Base.
- **Carrera TNS (`S1–S5`):** **120 SCT** (25 asignaturas, incluye *Portafolio y Práctica Laboral TNS* de 4 SCT en S5).
- **Carrera Profesional IBT (`S1–S8`, sin ramo TNS en S5):** **176 SCT base** (36 asignaturas = 30 base + 6 Inglés).
- **Minor *Async-First* (`S6–S8`):** 3 asignaturas (**+14 SCT · 360 h**), llevando la Carrera Profesional a **190 SCT** con **peak máximo semanal = 38,7 h/sem ≤ 40 h**.

### B. Modelo Vespertino Semipresencial 70/30 (Ingeniería en Desarrollo de Software IBT · 40% Directa / 60% Autónoma)
- **Respaldo regulatorio:** **Artículo 3.b del Manual Marco IBT de Acredita CI (2025–2026)** + Autorización ministerial 30% Online.
- **Fórmula:** `1 SCT` = `1 mód./sem` (40 min) × 18 sem = **`12 h` directas (40%)** + **`18 h` autónomas (60%)** = **`30 h` totales**.
- **Totales exactos (35 asignaturas · S1–S8):**
  - **Total:** `180 SCT` (`5.400 h` = `2.160 h` directas + `3.240 h` autónomas).
  - **Presencial (70,0% exacto):** `126 SCT` (`3.780 h` = `1.512 h` dir. + `2.268 h` aut.), **15–16 mód./sem en sede = 10,0–10,7 h/sem**.
  - **Online (30,0% exacto):** `54 SCT` (`1.620 h` = `648 h` dir. + `972 h` aut.), **6–7 mód./sem online = 4,0–4,7 h/sem**.
  - **SCT por semestre:** `S1=22, S2=23, S3=23, S4=23, S5=23, S6=22, S7=22, S8=22`.
  - **Salida Intermedia TNS (S1–S5):** `114 SCT` (`3.420 h` > 1.600 h legales, articulable vía RAP/empleo TI).
  - **Inglés Técnico I–VI (S1–S6):** `12 SCT` (`360 h`, 100% Online).
- **Opciones de despliegue presencial en sede:**
  - **Opción A (Recomendada):** 3 días/sem (5–6 mód./día = 3h20–3h33, Lu–Mi–Vi 19:00–22:35).
  - **Opción B:** 4 días/sem (4 mód./día = 2h40, Lu–Ju 19:00–21:45).
  - **Opción C:** 5 días/sem (3 mód./día = 2h00–2h08, Lu–Vi 19:00–21:10).

---

## 6. Historial de Commits y Estado Actual del Working Tree

### Últimos commits en `origin/main`
- `cfbfe45` — Integra delta IBT 2030 (IEA, SFw/GenAI/CCS, frontera 2030+), tab Referencias utilizadas y franja descriptiva de ciclos.
- `f621fa1` — Integra tab Estrategia formativa (primera pestaña) con fundamentos WEF/OCDE/UNESCO/Bloom/benchmarking y perfiles de egreso por especialidad.
- `c9957ac` — Botón Redes e Infraestructura Cloud; agrega fuentes estrategia_formativa.html y perfiles de egreso.
- `8cbefba` — UI: navegación tipo web, botón Profesionales/Técnicas, colores por especialidad, Redes e Infraestructura Cloud, limpieza de filtros y leyendas.
- `02182b7` — Ordenar líneas formativas por fila y unificar altura de fichas.
- `da6bd78` — Deploy nueva versión Maqueta Completa IBT 2028–2032.

### Estado local pendiente de commit y push (al momento de escribir esta memoria)
- **Modificado (`M`):** `index.html` — contiene la nueva pestaña **`Carrera Vespertina 70/30`** completa (35 asignaturas, 6 KPIs con tooltips, tabla matemática y bloque de notas de despliegue horario).
- **Nuevos por versionar (`??`):**
  - `antigravity_software_ibt_semipresencial_70_30.md`
  - `notas_despliegue_horario_vespertino.md`
  - `MEMORIA_PROYECTO_CAPE2028.md`
- **No versionar (dejar locales):** `SkillsFutureSingapure.pdf` y `sfw-for-ict-skills-in-genai.pdf`.

---

## 7. Guía Rápida para Retomar el Proyecto (Otra Cuenta / Nueva Sesión)

1. **Levantar servidor local (PowerShell 5.1):**
   ```powershell
   node -e "const http=require('http'),fs=require('fs'),path=require('path');const root='c:/experimentos/cape2028';const mime={'.html':'text/html; charset=utf-8','.css':'text/css; charset=utf-8','.js':'application/javascript; charset=utf-8','.md':'text/markdown; charset=utf-8','.svg':'image/svg+xml','.json':'application/json; charset=utf-8'};http.createServer((req,res)=>{let p=decodeURIComponent(req.url.split('?')[0]);if(p==='/')p='/index.html';const fp=path.join(root,p);if(!fp.replace(/\\\\/g,'/').startsWith(root)){res.writeHead(403);return res.end();}fs.readFile(fp,(err,data)=>{if(err){res.writeHead(404);return res.end('Not found');}res.writeHead(200,{'Content-Type':mime[path.extname(fp)]||'application/octet-stream','Cache-Control':'no-store'});res.end(data);});}).listen(8080,'127.0.0.1',()=>console.log('http://localhost:8080'));"
   ```
2. **Validar sintaxis JS de `index.html` antes de cualquier commit:**
   ```powershell
   node -e "const fs=require('fs'),vm=require('vm');const html=fs.readFileSync('c:/experimentos/cape2028/index.html','utf8');const m=html.match(/<script>([\s\S]*?)<\/script>/g);new vm.Script(m[m.length-1].replace(/^<script>|<\/script>$/g,''));console.log('JS syntax OK');"
   ```
3. **Publicar a producción (Azure Static Web Apps):**
   ```powershell
   cd c:\experimentos\cape2028
   git add index.html estrategia_formativa.html antigravity_software_ibt_semipresencial_70_30.md notas_despliegue_horario_vespertino.md MEMORIA_PROYECTO_CAPE2028.md
   git commit -m "Agrega pestana Carrera Vespertina 70/30, notas de despliegue horario y memoria del proyecto"
   git push origin main
   ```
4. **Verificar despliegue en GitHub Actions y producción:**
   ```powershell
   gh run list --repo CAGC031268/cape2028 --limit 1
   Invoke-WebRequest -Uri "https://green-bush-078eab210.4.azurestaticapps.net/" -UseBasicParsing | Select-Object StatusCode
   ```

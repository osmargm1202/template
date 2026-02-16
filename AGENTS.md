# [NOMBRE DEL PROYECTO]

**Al abrir este template en un proyecto nuevo:** lo primero que debe hacer el agente es pedir al usuario que complete: (1) **Descripción del problema**, (2) **Contexto del proyecto** y (3) **Fases** (títulos y alcance). Solo cuando eso esté definido se avanza a discusión, planeación, ejecución, verificación y cierre de cada fase.

---

## Skills instaladas en el proyecto

*(Listar aquí las skills disponibles, por nombre o ruta. Ejemplo: `ask-questions-if-underspecified` en `.agents/skills/` o `.cursor/skills/`.)*

| Skill | Ubicación |
|-------|-----------|
| ask-questions-if-underspecified | `.agents/skills/ask-questions-if-underspecified/SKILL.md` |

---

## Uso de skills (Cursor / agente)

- **Siempre activas:** Skills que el agente debe aplicar en cada interacción relevante.  
  *Ejemplo: [ninguna por defecto; añadir si hay alguna.]*

- **Según solicitud:** Skills que el agente solo usa cuando el usuario pide explícitamente la funcionalidad (crear regla, PRD, modificar settings, etc.). No se invocan por defecto.

- **Para tareas específicas:** Skills que se usan solo en ciertos pasos del flujo:
  - **ask-questions-if-underspecified:** en el paso de **Discusión** (para cerrar el acuerdo antes de escribir `fase_N_discuss.md`) y en el paso de **Planeación** (para aclarar dudas técnicas antes de fijar `fase_N_plan.md`). Ver flujo de trabajo por fases más abajo.

---

## Descripción del problema

*(Al copiar este template a un proyecto nuevo, lo primero que debe hacer el agente es pedir al usuario que complete esta sección: qué problema resuelve el proyecto y qué se espera lograr.)*

[Describir aquí el problema que el proyecto aborda y los objetivos principales.]

---

## Contexto del proyecto

*(Completar junto con el problema: entorno, restricciones, fuentes de datos, dependencias externas, decisiones ya tomadas.)*

[Contexto técnico y de negocio necesario para entender el proyecto.]

---

## Estructura de archivos del proyecto

*(Opcional: listar carpetas y archivos clave para que el agente sepa dónde está cada cosa.)*

- `.planning/` — Planes por fase: `fase_N_discuss.md`, `fase_N_plan.md`, `fase_N_execution.md`, `fase_N_verification.md` (opcional).
- `.agents/skills/` o `.cursor/skills/` — Skills del proyecto (ver tabla en “Skills instaladas en el proyecto”).
- [Añadir aquí las rutas relevantes del proyecto.]

---

## Flujo de trabajo por fases

Cada fase se trabaja en **5 pasos**:

1. **Discusión** — Tras las preguntas iniciales que hagan falta, el agente usa la skill **ask-questions-if-underspecified** para clarificar objetivo, alcance y criterios de “hecho”. No se escribe el documento hasta tener respuestas suficientes. Luego se redacta y guarda el acuerdo en `.planning/fase_N_discuss.md`.
2. **Planeación** — Al redactar `.planning/fase_N_plan.md`, el agente usa **ask-questions-if-underspecified** para aclarar dudas técnicas de implementación que no hayan quedado resueltas en la discusión. El plan se fija solo cuando esas dudas están resueltas o asumidas por el usuario.
3. **Ejecución** — Llevar a cabo según el plan; registro en `.planning/fase_N_execution.md`.
4. **Verificación** — Comprobar que lo ejecutado cumple lo acordado (checklist o documento en `.planning/fase_N_verification.md` si se desea).
5. **Fase finalizada** — Marcar la fase como finalizada en la tabla de esta sección.

**Regla importante:** Solo cuando una fase está **finalizada** se avanza a la siguiente. No se modifican partes de un proceso ya finalizado a menos que el usuario lo solicite o que el agente **indique explícitamente** que es necesario modificar algo de una fase anterior para poder continuar con las siguientes; en ese caso, el agente debe informar al usuario antes de proponer cambios en fases ya cerradas.

---

## Fases

*(Al usar el template en un proyecto nuevo, el agente debe pedir que se definan las fases aquí. Sustituir los ejemplos por las fases reales del proyecto.)*

---

### Fase 1 — [Título de la fase 1]

[Breve descripción del alcance de la fase.]

| Paso | Estado | Documento |
|------|--------|-----------|
| 1. Discusión de la fase | Pendiente | `.planning/fase_1_discuss.md` |
| 2. Planeación | Pendiente | `.planning/fase_1_plan.md` |
| 3. Ejecución | Pendiente | `.planning/fase_1_execution.md` |
| 4. Verificación | Pendiente | `.planning/fase_1_verification.md` (opcional) |
| 5. Fase finalizada | Pendiente | — |

---

### Fase 2 — [Título de la fase 2]

[Breve descripción del alcance de la fase.]

| Paso | Estado | Documento |
|------|--------|-----------|
| 1. Discusión de la fase | Pendiente | `.planning/fase_2_discuss.md` |
| 2. Planeación | Pendiente | `.planning/fase_2_plan.md` |
| 3. Ejecución | Pendiente | `.planning/fase_2_execution.md` |
| 4. Verificación | Pendiente | `.planning/fase_2_verification.md` (opcional) |
| 5. Fase finalizada | Pendiente | — |

---

### Fase 3 — [Título de la fase 3]

[Breve descripción del alcance de la fase.]

| Paso | Estado | Documento |
|------|--------|-----------|
| 1. Discusión de la fase | Pendiente | `.planning/fase_3_discuss.md` |
| 2. Planeación | Pendiente | `.planning/fase_3_plan.md` |
| 3. Ejecución | Pendiente | `.planning/fase_3_execution.md` |
| 4. Verificación | Pendiente | `.planning/fase_3_verification.md` (opcional) |
| 5. Fase finalizada | Pendiente | — |

---

*(Añadir más fases según el proyecto. Para cada una: título, descripción breve y tabla con los 5 pasos.)*

---

## Dependencias clave

*(Opcional: lenguajes, frameworks, herramientas principales.)*

[Por ejemplo: Python (uv), Rust, bases de datos, APIs externas.]

---

## Python: desarrollo y corrección de código

- **Desarrollo:** Usar **uv** para gestión del entorno, dependencias y ejecución (por ejemplo `uv run`, `uv add`, `uv sync`).
- **Corrección de código:** Tras cambios en código Python, ejecutar en este orden:
  1. `uv run ruff check`
  2. `uv run ruff format`
  3. `uv run ty check`
  4. `uv run pyrefly check`

  En **pyrefly check** se pueden ignorar errores que sean solo por ubicación de archivos (p. ej. `src/`, `app/` u otra estructura de carpetas que el proyecto no use). El resto de errores de pyrefly debe corregirse.

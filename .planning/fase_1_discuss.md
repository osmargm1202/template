# Fase 1 — Discusión: Base de datos inicial y población manual (desde 01/01/2025)

## Objetivo de la Fase 1

Tener la base de datos PostgreSQL que usará el proyecto, y si no tiene datos, poder poblarla con data manual que tú descargas, comenzando desde el **1 de enero de 2025**.

---

## Estado actual del proyecto (al momento de discutir)

- **DATABASE_URL:** Definida en `.env` (PostgreSQL; por ejemplo Neon). `.env` está en `.gitignore`.
- **Carpeta `data/`:**
  - En `.gitignore` está `data/*` (no se versiona contenido de data).
  - No hay en el repo una estructura `data/2025/...` ni scripts que la usen aún.
- **Conocimiento existente:**
  - `conocimiento/oc_xlsx.md` describe el flujo de informes PDD: Organizado (Diario/XLSX), Consolidados, hojas Limitación ER / Limitación ER (Nueva), Curtailment por central (columnas AA, AB, AC), producción por planta.
  - La documentación asume rutas como `data/<año>/Organizado/Diario/XLSX/`, `data/<año>/Consolidados/`, etc.
- **Código:**
  - No hay `pyproject.toml` en la raíz (AGENTS.md menciona `scripts/` y ruff/ty).
  - No hay carpeta `scripts/` con código de población ni migraciones.
  - Rust (scraping/descarga) queda para Fase 4.
- **Fase 2** (siguiente) se define como: pruebas de población y **definición de columnas y tablas**. Eso sugiere que en Fase 1 podría no estar cerrado el esquema definitivo, o que Fase 1 es “BD lista para recibir datos” y Fase 2 “esquema definitivo y pruebas”.

---

## Alcance que se asume para Fase 1 (a confirmar)

- Usar **solo** la variable de entorno **DATABASE_URL** (no hardcodear conexiones).
- La data manual que tú descargarás son los **informes diarios (PDD)** en formato XLSX (o el formato que realmente uses en 2025).
- “Empezando con 01/01/2025” = la base debe poder contener datos desde esa fecha como mínimo; el resto (hasta qué fecha se puebla en Fase 1) hay que aclararlo.

---

## Preguntas de clarificación (responder antes de pasar a planeación)

### 1) ¿Qué entregables debe tener Fase 1?

- **a)** Solo que la BD exista y tenga un **esquema mínimo** (tablas vacías creadas por migraciones o scripts SQL), y documentación de cómo conectarse y qué tablas hay. La población real se hace a mano (INSERTs) o en Fase 2.
- **b)** Esquema **y** un **script/herramienta** (p. ej. Python) que lea XLSX desde `data/` e inserte en PostgreSQL, para que “poblar con data manual” sea ejecutar ese script. *(Recomendado si quieres poder repetir la carga.)*
- **c)** Esquema + script que **genere .sql** con INSERTs a partir de los XLSX, y tú (o un comando) ejecuta ese .sql contra la BD. Así queda respaldo en .sql para “reiniciar 2025” como comentas en el contexto.

Responde: **1a**, **1b**, **1c** (o combina, ej. “1b y también guardar .sql”).

---

### 2) Estructura de `data/` en Fase 1

¿Dónde pondrás los archivos que descargarás manualmente?

- **a)** Estructura como en `oc_xlsx.md`: p. ej. `data/2025/Organizado/Diario/XLSX/` con archivos tipo `PDD DD-MM.xlsx`. El script de Fase 1 (si aplica) leería de ahí.
- **b)** Una carpeta más simple, p. ej. `data/2025/` con todos los PDD sueltos (o por mes). Definimos nombre y formato exacto en esta fase.
- **c)** En Fase 1 no importa la estructura; solo dejamos la BD lista y en Fase 2 definimos columnas/tablas y entonces la estructura de `data/`.

Responde: **2a**, **2b**, **2c**.

---

### 3) Migraciones de esquema

- **a)** Fase 1 incluye un **sistema de migraciones** (carpeta `migrations/` o similar) con versionado (ej. 001_create_curtailment.sql), para poder reproducir el esquema en cualquier entorno.
- **b)** Solo **scripts SQL one-off** (ej. `schema.sql` o `fase1_init.sql`) que se ejecutan una vez para crear tablas. Sin versionado formal.
- **c)** No seguro — usar **recomendado**: **(a)** si planeas varios entornos o repetir desde cero; **(b)** si solo es tu entorno y quieres algo rápido.

Responde: **3a**, **3b**, **3c**.

---

### 4) Hasta qué fecha se considera “población manual” en Fase 1

“Empezando con 01/01/2025” está claro. ¿Hasta qué fecha debe estar cubierta la data en esta fase?

- **a)** Solo el **primer día** (01/01/2025) como prueba; el resto se agrega en fases siguientes.
- **b)** **Todo 2025** que tengas disponible en XLSX al momento de ejecutar Fase 1.
- **c)** Desde 01/01/2025 hasta **una fecha tope** que definamos (ej. fin de un mes concreto).
- **d)** No importa el tope en Fase 1; solo que el diseño permita datos desde 01/01/2025 y el proceso de población esté claro.

Responde: **4a**, **4b**, **4c**, **4d**.

---

### 5) Herramienta de población en Fase 1 (si aplica 1b o 1c)

Si en Fase 1 hay script que lee XLSX y escribe en la BD (o genera .sql):

- **a)** **Python** (openpyxl/polars, como en AGENTS.md), porque Rust queda para Fase 4.
- **b)** **Rust** ya en Fase 1 para esta parte (avanzar algo de Fase 4).
- **c)** Solo **SQL manual** o un script mínimo que no lea XLSX (p. ej. solo CREATE TABLE y algún INSERT de ejemplo).

Responde: **5a**, **5b**, **5c**.

---

## Cómo responder

Puedes responder en formato corto, por ejemplo:

- `1b 2a 3a 4d 5a`
- O: “1b y que también genere .sql (1c). 2a. 3a. 4d. 5a.”
- Si algo no te importa: “defaults” o “usa lo recomendado” y se tomarán las opciones **(b)** donde se indicó recomendado.

Cuando tengas las respuestas, se actualizará este documento con las **decisiones** y luego se redactará el plan en `.planning/fase_1_plan.md`.

---

## Decisiones (respuestas del usuario)

### Resumen de opciones elegidas

- **Entregables:** Esquema + binario Rust **oc-cli** que organiza, extrae y puebla la BD (o genera .sql). Se reutilizan .sql existentes o se crean nuevos si se agregan más días. Inserción en bulk (ej. 10k filas) para máxima velocidad.
- **Estructura de data:** Definida por el usuario (ver abajo). Dos fuentes: **Operación** y **Planificación**.
- **Esquema BD:** Scripts SQL one-off (opción b), sin sistema de migraciones versionado.
- **Alcance población:** Todo 2025.
- **Herramienta:** Rust (oc-cli).
- **Contexto nuevo:** Se elimina la descarga automática de archivos. Toda la data se coloca **manualmente** en la carpeta `data/` (como volumen); no hay proceso que descargue archivos automáticamente.

---

### Estructura de datos en disco

```
data/
  <año>/                    # ej. 2025
    Operacion/               # ZIPs de informes de operación (manual)
      <mes>/                 # ej. 01. Enero
        ...                  # ZIPs (V0/V1), organizar los extrae
    Planificacion/
      Diaria/                # usamos solo Diaria (no Semanal)
        <mes>/               # ej. 01. Enero
          PROPUESTO/
          DEFINITIVO/        # solo este
            PDD 01-01-25.zip  # nombre: PDD DD-MM-YY
    Organizado/              # creado por oc-cli organizar
      Operacion/
        <mes>/               # ej. 01. Enero
          01.xlsx            # 1 enero, 02.xlsx = 2 enero, etc.
      Planificacion/
        <mes>/
          01.xlsx
          ...
```

- **Origen Operación:** el usuario coloca ZIPs en `data/<año>/Operacion/` (por mes). Dentro de cada ZIP: preferir versión **V1** si existe, si no **V0**. Solo se extrae el XLSX.
- **Origen Planificación:** `data/<año>/Planificacion/Diaria/<mes>/DEFINITIVO/`. Archivos `PDD DD-MM-YY.zip`; dentro hay PDF y XLSX — solo se usa el XLSX. Los archivos **extraídos** (XLSX en Organizado) se pueden borrar tras cargar a BD; los **originales** (ZIP) siempre se dejan intactos.

---

### Binario Rust: oc-cli

**Comando 1: `organizar --ano 2025`**

- Crea `data/<año>/Organizado/`.
- **Operación:** recorre `data/<año>/Operacion/` por mes; de cada ZIP extrae el XLSX (V1 si existe, si no V0). En `Organizado/Operacion/<mes>/` guarda un XLSX por día con nombre `DD.xlsx` (ej. `01.xlsx` = 1 de enero).
- **Planificación:** recorre `data/<año>/Planificacion/Diaria/<mes>/DEFINITIVO/`; de cada `PDD DD-MM-YY.zip` extrae solo el XLSX; en `Organizado/Planificacion/<mes>/` guarda `DD.xlsx`.
- Los ZIPs originales no se modifican.

**Comando 2: `extraer`**

- Lee los XLSX en `Organizado/` (Operación y/o Planificación según corresponda) y extrae pestañas a tablas en PostgreSQL (o a archivos .sql).

---

### Tablas y pestañas (Operación — desde Organizado/Operacion)

Origen: XLSX en `data/<año>/Organizado/Operacion/<mes>/DD.xlsx`.

**1. Potencia Programada** (pestaña "Potencia Programada" si existe)

- Columnas en hoja: CODIGO (columna B), UNIDAD/PERIODO, horas 1..24, TOTAL.
- **Filtro:** solo filas cuyo **código empieza con G3**. Omitir filas con código vacío; no agregar datos sin código ni unidad.
- **TOTAL:** calculado como suma de las horas 1–24 (no leer de la hoja). Unidades: MWh.
- En BD: además de lo anterior, columna **fecha** (fecha del día).

**2. PostDespacho** (pestaña "PostDespacho" si existe)

- Misma estructura y condiciones que Potencia Programada: código en B, UNIDAD/PERIODO, 1..24, TOTAL calculado; solo códigos que empiezan con G3; omitir vacíos; columna **fecha** en BD.

**3. Posdespacho Régimen Especial** (pestaña "Posdespacho Régimen Especial" si existe)

- Columna A = código, luego unidad (tomar del listado temporal: codigo, unidad), luego columnas horas 1–24, luego total (calculado como suma 1–24).
- Se mantendrá un listado temporal código → unidad para rellenar "unidad".
- En BD: código, unidad, h1..h24, total (calculado), **fecha**.

---

### Tabla desde Planificación (Limitación ER)

Origen: XLSX en `data/<año>/Organizado/Planificacion/<mes>/DD.xlsx` (generados por `organizar` desde Planificacion/Diaria/.../DEFINITIVO).

**4. Limitación ER** (pestaña "Limitación ER")

- Estructura en hoja: columna A = códigos, luego unidad, luego horas 1–24, luego total.
- **Particularidad:** cada código aparece **dos veces** en dos filas distintas:
  - **Primera aparición** del código → registrar como **con curtailment**.
  - **Segunda aparición** del mismo código → registrar como **sin curtailment**.
- En BD: agregar columna **tipo**: `'sin curtailment'` | `'con curtailment'`. Total siempre **calculado** (suma de horas 1–24), no tomado de la hoja.
- Todas las tablas en BD incluyen columna **fecha** del día.

---

### Reglas comunes a todas las tablas

- **Totales:** siempre **calculados** (suma de columnas 1–24), nunca tomados de las pestañas.
- **Fecha:** todas las tablas tienen columna de **fecha del día** agregada.

---

### Población de la base de datos (Rust)

- Usar **.sql** ya creados si existen, o **crear nuevos** si se agregaron más días.
- Elegir la forma **más rápida** de poblar: inserciones en **bulk** (ej. bloques de 10k filas o el tamaño óptimo que permita PostgreSQL).
- Variable de entorno **DATABASE_URL** para la conexión.

---

### Contexto general del proyecto (actualización)

- **Sin descarga automática:** no habrá función que descargue archivos por URL. La carpeta `data/` es un volumen donde el usuario coloca **manualmente** los ZIPs (Operación y Planificación); oc-cli solo organiza y extrae desde ahí.

---

## Cierre de la discusión

Decisiones registradas. Siguiente paso: redactar **`.planning/fase_1_plan.md`** con el plan de ejecución de la Fase 1.

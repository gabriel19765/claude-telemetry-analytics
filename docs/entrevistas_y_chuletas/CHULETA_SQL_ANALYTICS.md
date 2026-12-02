<!--
╔═══════════════════════════════════════════════════════════════╗
║    CHULETA DE QUERYS Y OPERACIONES SQL — GABRIEL CARDONA      ║
║    src/analytics.py · Explicación en Castellano Simple       ║
╚═══════════════════════════════════════════════════════════════╝
-->

# 📖 Chuleta Explicativa: Operaciones SQL & Funciones (`src/analytics.py`)

Esta guía explica en lenguaje llano qué hace cada función y cada palabra clave de SQL para que respondas con total seguridad si te preguntan en la entrevista técnica.

---

## 🔤 GLOSARIO DE OPERACIONES SQL (Las palabras clave)

| Comando / Función | ¿Qué significa en español? | ¿Para qué sirve en la práctica? |
|---|---|---|
| `SELECT ... FROM` | "Pídeme estas columnas de esta tabla" | Selecciona qué datos quieres mostrar. |
| `GROUP BY` | "Agrupa las filas por este campo" | Junta todos los eventos de un mismo modelo, usuario o tool para calcular métricas globales. |
| `ORDER BY ... DESC` | "Ordénalo de mayor a menor" | Pone arriba del todo lo más caro, lo más lento o lo que más falla. |
| `COUNT(*)` | "Cuenta cuántas filas/eventos hay" | Cuenta el total de peticiones, errores o llamadas a herramientas. |
| `SUM(cost_usd)` | "Suma todo el dinero gastado" | Calcula el coste total acumulado. |
| `AVG(duration_ms)` | "Calcula la media de tiempo" | Da el tiempo medio de respuesta (latencia media). |
| `PERCENTILE_CONT(0.95)` | "Percentil 95 (P95)" | Muestra el tiempo en el que el **95% de las llamadas son más rápidas**. Es mejor que la media porque no se contamina por un pico raro. |
| `COALESCE(val, 0)` | "Si es nulo/vacío, pon un 0" | Evita que la matemática falle si un valor viene vacío (`NULL`). |
| `NULLIF(a, 0)` | "Si es 0, conviértelo en NULL" | **Protección contra división por cero**: evita que la app truene si divides entre 0. |
| `FULL OUTER JOIN` | "Junta dos tablas aunque falten datos en una" | Junta peticiones y errores aunque un modelo no haya tenido errores. |
| `TRY_CAST(campo AS FLOAT)` | "Intenta convertirlo a número, si no puedes pon NULL" | **Limpieza de datos**: si el JSON traía un string corrupto (ej: `"cost_usd": "abc"`), no tumba el programa. |

---

## ⚙️ DESGLOSE DE FUNCIONES DE `src/analytics.py`

### 1. `kpi_summary()` — Resumen Ejecutivo de la Plataforma
- **¿Qué responde?**: "¿Cuál es la foto global del sistema?"
- **Operaciones clave**:
  - `COUNT(*)` en cada fact table para contar totales (peticiones, herramientas, errores, prompts).
  - `SUM(cost_usd)` para sacar el gasto total en dólares.
  - `COUNT(DISTINCT user_email)` para contar cuántos desarrolladores únicos usaron la herramienta.

### 2. `model_cost_summary()` — Coste y Uso por Modelo de IA
- **¿Qué responde?**: "¿En qué modelo de Claude (Sonnet, Opus, Haiku) nos gastamos más dinero?"
- **Operaciones clave**:
  - `GROUP BY model`: Agrupa datos por tipo de modelo de Claude.
  - `SUM(cost_usd)`: Suma de dinero gastado por modelo.
  - `SUM(input_tokens)` / `SUM(output_tokens)`: Suma de tokens procesados.

### 3. `cost_by_practice()` — Coste por Área de la Empresa
- **¿Qué responde?**: "¿Qué departamento (DevOps, Data, Backend) gasta más dinero en Claude Code?"
- **Operaciones clave**:
  - `JOIN dim_employees USING (user_email)`: Conecta los eventos de uso con la tabla de empleados para saber el departamento de cada usuario.
  - `GROUP BY e.practice`: Agrupa los gastos por práctica o departamento.

### 4. `high_latency_tools()` — Herramientas más Lentas
- **¿Qué responde?**: "¿Qué herramientas (Bash, File Write, Read) tardan más en responder?"
- **Operaciones clave**:
  - `AVG(duration_ms)`: Latencia media.
  - `PERCENTILE_CONT(0.95)`: Latencia P95 (cuánto tardan los casos más lentos).
  - `ORDER BY p95_ms DESC`: Muestra arriba la herramienta más problemática.

### 5. `error_rate_by_model()` — Tasa de Errores por Modelo
- **¿Qué responde?**: "¿Qué porcentaje de peticiones falla en cada modelo?"
- **Operaciones clave**:
  - `FULL OUTER JOIN`: Junta la lista de peticiones con la lista de errores.
  - `e.cnt * 100.0 / NULLIF(...)`: Regla de tres para calcular el % de error sin riesgo de dividir entre cero.

### 6. `tool_rejection_rates()` — Herramientas Rechazadas por el Usuario
- **¿Qué responde?**: "¿Cuántas veces el usuario dijo 'No' a una acción propuesta por el agente?"
- **Operaciones clave**:
  - `WHERE decision = 'rejected'`: Filtra solo las herramientas que el usuario canceló o rechazó.

### 7. `session_interaction_stats()` — Estadísticas de Sesiones
- **¿Qué responde?**: "¿Cómo interactúan los desarrolladores con el CLI?"
- **Operaciones clave**:
  - `GROUP BY session_id`: Junta todos los prompts enviados en una misma sesión de trabajo.
  - `COUNT(*)`: Cantidad de prompts por sesión.
  - `AVG(prompt_length)`: Longitud media de las instrucciones escritas por los desarrolladores.

---

## 💡 CÓMO RESPONDER SI TE PREGUNTAN EN LA ENTREVISTA

- **Si preguntan: "¿Cómo calculas la latencia?"**
  > *"No uso solo la media (`AVG`), sino el Percentil 95 (`PERCENTILE_CONT(0.95)`). El P95 nos muestra la experiencia real del 95% de los usuarios sin distorsionarse por un pico aislado de red."*

- **Si preguntan: "¿Cómo previenes fallos en las consultas SQL?"**
  > *"Uso `COALESCE` para manejar valores nulos y `NULLIF` en los denominadores para evitar errores de división por cero al calcular tasas porcentuales."*

- **Si preguntan: "¿Por qué usas JOINs en las analíticas?"**
  > *"Porque mi arquitectura es un Star Schema. La tabla de hechos de peticiones se une mediante `user_email` con la dimensión de empleados para agrupar costes por departamento o seniority."*

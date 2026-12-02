<!--
╔═══════════════════════════════════════════════════════════════╗
║       TECHNICAL INTERVIEW CHEAT SHEET — GABRIEL CARDONA      ║
║       PROVECTUS · SENIOR ENGINEERING EVALUATION              ║
╚═══════════════════════════════════════════════════════════════╝
-->

# 🧠 Technical Deep-Dive — Gabriel Cardona × Provectus

> **Fase**: Senior Engineering Technical Evaluation  
> **Repositorio**: `https://github.com/gabriel19765/claude-telemetry-analytics`  
> **Tests**: **32/32 passing** · GitHub Actions CI/CD on every push

---

## 🗺️ ARQUITECTURA DEL SISTEMA (Mencionarla al abrir)

```
[CloudWatch JSONL + OTel Logs]  +  [employees.csv]
                │
                ▼
   ┌─────────────────────────────┐
   │  src/ingestion.py           │  ← TRY_CAST data hygiene
   │  (ETL + Star Schema build)  │  ← Idempotent: CREATE OR REPLACE
   └────────────┬────────────────┘
                │
                ▼
   ┌─────────────────────────────────────────────┐
   │        data/telemetry.duckdb                │  ← DuckDB OLAP
   │  dim_employees + 4 fact tables              │  ← Star Schema
   └─────┬────────────┬───────────────┬──────────┘
         │            │               │
         ▼            ▼               ▼
   src/ml.py    src/analytics.py   agent/skills/
   (Z-Score     (SQL query layer)  telemetry_analyzer.py
    & IQR)           │             (Agent CLI Skill)
         │            │
         ▼            ▼
   src/app.py    src/api.py
   (Streamlit)   (FastAPI REST)
```

---

## 🥇 PRIORIDAD 1 — DuckDB OLAP & `TRY_CAST` Data Hygiene *(Lo más importante)*

**¿Por qué DuckDB?**
- Embedded columnar engine → **zero external infra** (no Spark, no Postgres)
- Vectorized execution → procesa **450,000 eventos en ~8 segundos**
- `COPY FROM` bulk ingestion directa desde JSONL/CSV

**¿Por qué `TRY_CAST` y no `CAST`?**
- Raw JSON logs tienen números stringificados: `"cost_usd": "0.062"` (string, no float)
- `CAST` lanzaría una excepción y tumbaría el pipeline
- `TRY_CAST` convierte malformed data → `NULL` de forma segura **+ cuenta filas rechazadas explícitamente**
- Resultado: pipeline resiliente + data quality observable

```python
# Ejemplo de defensa en entrevista:
TRY_CAST(raw->>'cost_usd' AS FLOAT)   -- NULL si falla, nunca crash
```

---

## 🥈 PRIORIDAD 2 — Star Schema Design & JOIN Efficiency

**Diseño:**
- **1 Dimension Table**: `dim_employees` (name, practice, level, location, join_date)
- **4 Fact Tables**: `fact_api_requests` · `fact_tool_usage` · `fact_api_errors` · `fact_user_prompts`
- **Foreign Key**: `user_email` — enlaza todos los eventos a su empleado

**Ventaja analítica:**
```sql
-- Coste total por área de práctica — 1 JOIN, sub-segundo
SELECT e.practice, SUM(r.cost_usd) AS total_cost
FROM fact_api_requests r
JOIN dim_employees e USING (user_email)
GROUP BY e.practice
ORDER BY total_cost DESC;
```

---

## 🥉 PRIORIDAD 3 — Value-Add Enhancements (Las 3 capas extra)

### 1. ML Anomaly Detection (`src/ml.py`)
| Algoritmo | Target | Umbral |
|---|---|---|
| **Z-Score** | Cost spikes per user | `z > 3.0` standard deviations |
| **IQR** | Tool latency outliers | `value > Q3 + 1.5 × IQR` |

```python
# Z-Score cost spike detection
z_scores = (costs - costs.mean()) / costs.std()
anomalies = z_scores[z_scores.abs() > 3.0]
```

### 2. FastAPI REST Layer (`src/api.py`)
- Endpoints programáticos para integración con **Datadog / Grafana / CI pipelines**
- Schema-validated responses con **Pydantic**

### 3. CI/CD Automatizado (`.github/workflows/ci.yml`)
- **32 unit tests** en **pytest** pasando en **GitHub Actions** en cada push
- Validación de ingestion, analytics, ML, y API endpoints

---

## 🏅 PRIORIDAD 4 — Custom Agent Skill & Spec-Driven Engineering

**Custom Agent CLI Skill** (`agent/skills/telemetry_analyzer.py`):
```bash
# Un agente LLM puede ejecutar esto directamente:
python agent/skills/telemetry_analyzer.py --tables
python agent/skills/telemetry_analyzer.py --schema fact_api_requests
python agent/skills/telemetry_analyzer.py "SELECT model, SUM(cost_usd) FROM fact_api_requests GROUP BY model"
```

**Domain Rules** (`agent/rules/telemetry_rules.md` + `AGENTS.md`):
- Enforza DuckDB vectorized execution, `TRY_CAST` safety, e idempotencia
- Spec-Driven Development: las reglas guían tanto al agente LLM como al humano

---

## 🎖️ PRIORIDAD 5 — Trade-offs & Production Scale Roadmap

**Trade-off actual:** Batch Python parsing en memoria (~12s para 500MB)  
**A escala de producción (>10M eventos/día):**

| Problema | Solución |
|---|---|
| Ingesta en tiempo real | **Apache Kafka / AWS Kinesis** consumer → DuckDB |
| Actualizaciones incrementales | **CDC watermarking** + DuckDB `MERGE / UPSERT` |
| Storage escalable | Migración a **Apache Iceberg / Parquet** en S3 |
| Procesamiento distribuido | **Apache Spark** o **AWS Glue** ETL jobs |

> *"The current solution is optimized for the internship scale. For production I would add Kafka streaming ingestion and DuckDB MERGE primitives for incremental CDC-based updates."*

---

## 💡 FRASES DE DEFENSA RÁPIDAS (Si el técnico presiona)

| Pregunta | Respuesta de 1 línea |
|---|---|
| "¿Por qué no Postgres?" | *"DuckDB is embedded, zero-config, and OLAP-optimized. Postgres is OLTP — wrong tool for analytical workloads."* |
| "¿Por qué no Spark?" | *"Spark adds orchestration overhead. DuckDB vectorized execution is faster for single-node sub-billion row analytics."* |
| "¿Qué pasa si hay datos corruptos?" | *"`TRY_CAST` to NULL + explicit rejected row count — data quality is observable, not hidden."* |
| "¿Por qué FastAPI y no Flask?" | *"FastAPI is async-native, auto-generates OpenAPI docs, and has Pydantic schema validation built-in."* |
| "¿Cómo escalaría esto?" | *"Kafka for streaming ingestion, DuckDB MERGE for CDC incremental updates, Iceberg for storage."* |

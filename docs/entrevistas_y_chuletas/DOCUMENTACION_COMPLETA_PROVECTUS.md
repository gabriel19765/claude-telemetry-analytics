<!--
╔═══════════════════════════════════════════════════════════════╗
║     DOCUMENTACIÓN TÉCNICA COMPLETA — GABRIEL CARDONA         ║
║     Claude Code Telemetry Analytics Platform                  ║
║     Provectus AI Engineering Internship                       ║
╚═══════════════════════════════════════════════════════════════╝
-->

# 📋 Documentación Técnica Completa — Claude Code Telemetry Analytics Platform

> **Candidato**: Gabriel Cardona  
> **Empresa**: Provectus · AI Engineering Internship  
> **Repositorio**: `https://github.com/gabriel19765/claude-telemetry-analytics`  
> **Tests**: ✅ **32/32 PASSED** · GitHub Actions CI/CD on every push  
> **Deploy**: `docker compose up --build` → `localhost:8501`

---

## 🗺️ ARQUITECTURA DEL SISTEMA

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
   │        data/telemetry.duckdb                │  ← DuckDB OLAP Engine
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

## ✅ COBERTURA DE REQUISITOS (`task.txt`)

| Requisito | Estado | Archivo / Implementación |
|---|---|---|
| **Ingesta & Limpieza de Datos** | ✅ 100% | `src/ingestion.py` — Unnested de `logEvents[].message`, parsing JSON multi-nivel, `TRY_CAST` seguro |
| **Almacenamiento OLAP & Schema** | ✅ 100% | `data/telemetry.duckdb` — Star Schema: `dim_employees` + 4 fact tables |
| **Analytics & Insights** | ✅ 100% | `src/analytics.py` — SQL vectorizado: costes, modelos, latencia, patrones de error |
| **Dashboard Multi-Persona** | ✅ 100% | `src/app.py` — Streamlit: 3 vistas (CTO · PM · Developer) con gráficos Plotly |
| **Tuned Agent Setup** | ✅ 100% | `agent/skills/`, `agent/rules/`, `AGENTS.md` — Skill CLI + reglas de dominio |
| **Deploy en 1 Comando** | ✅ 100% | `docker compose up --build` — contenedor Debian Slim ~350MB, autocurativo |
| **Documentación** | ✅ 100% | `README.md` · `PRESENTATION.md` · `DOCUMENTACION_COMPLETA_PROVECTUS.md` |

---

## 🥇 DECISIÓN 1 — DuckDB como Motor OLAP

**¿Por qué DuckDB y no PostgreSQL, ClickHouse o Spark?**

| Motor | Tipo | Setup | Velocidad OLAP | Veredicto |
|---|---|---|---|---|
| **DuckDB** ⭐ | Columnar embedded | Zero config | **~8s / 450k events** | ✅ Elegido |
| PostgreSQL | Row-based OLTP | Server daemon | Lento en agregaciones | ❌ Wrong tool |
| ClickHouse | Columnar server | Docker + config | Comparable, pero overhead | ❌ Over-engineered |
| Apache Spark | Distribuido | Cluster/JVM | Mejor a +1B rows | ❌ Overkill |

**Ventajas clave de DuckDB:**
- Columnar vectorizado → `SUM`, `AVG`, `PERCENTILE` masivos sin servidor externo
- SQL-native JSON → parsea logs JSONL directamente con `read_json_auto()`
- Embedded → corre dentro del contenedor Docker sin dependencias externas
- **454,428 eventos ingestados en 8.2 segundos** en disco local

---

## 🥈 DECISIÓN 2 — `TRY_CAST` vs `CAST` estándar

**El problema**: Los logs JSON sin procesar contienen números como strings:
```json
{"cost_usd": "0.062", "duration_ms": ""}   ← strings, no floats
```

**La solución:**
```python
# ❌ CAST convencional — tumba el pipeline ante el primer registro corrupto
CAST(raw->>'cost_usd' AS FLOAT)   -- Exception → pipeline crash

# ✅ TRY_CAST — resiliencia total con observabilidad explícita
TRY_CAST(raw->>'cost_usd' AS FLOAT)  -- NULL si falla, nunca crash
```

**Resultado:**
- Pipeline 100% resiliente a datos malformados
- Filas rechazadas contadas y logueadas explícitamente para auditoría
- Data quality **observable**, no silenciosa

---

## 🥉 DECISIÓN 3 — Star Schema Design

**Estructura del esquema:**

```
dim_employees (1)
  user_email [PK]
  name · practice · seniority_level · location · join_date

fact_api_requests (N)       ← model, cost_usd, duration_ms, tokens
fact_tool_usage (N)         ← tool_name, decision, latency_ms
fact_api_errors (N)         ← error_type, error_message
fact_user_prompts (N)       ← prompt_length, session_id
```

**Beneficios:**
- **Desacoplamiento** — `dim_employees` (CSV) independiente de los hechos de eventos
- **JOINs eficientes** — agrupaciones por `practice`, `level`, `location` en sub-segundo
- **Sin columnas dispersas** — cada tipo de evento tiene su tabla ajustada a sus atributos nativos

```sql
-- Coste total por área de práctica — 1 JOIN, sub-segundo
SELECT e.practice, SUM(r.cost_usd) AS total_cost
FROM fact_api_requests r
JOIN dim_employees e USING (user_email)
GROUP BY e.practice ORDER BY total_cost DESC;
```

---

## 🏅 DECISIÓN 4 — Value-Add Enhancements (Más allá del enunciado)

### 1. ML Anomaly Detection (`src/ml.py`)

| Algoritmo | Target | Umbral | Acción |
|---|---|---|---|
| **Z-Score** | Picos de coste por usuario | `z > 3.0` std dev | Flag + alerta en dashboard |
| **IQR** | Latencia outliers en tools | `value > Q3 + 1.5 × IQR` | Anomalía de rendimiento |

```python
# Z-Score cost spike — defensa técnica lista
z_scores = (costs - costs.mean()) / costs.std()
anomalies = z_scores[z_scores.abs() > 3.0]
```

### 2. FastAPI REST Layer (`src/api.py`)

Endpoints programáticos para consumo externo (Datadog, Grafana, CI pipelines):

```
GET  /health                        → Estado del servicio
GET  /api/v1/metrics/kpis           → KPIs ejecutivos
GET  /api/v1/metrics/costs/by-practice → Costes por área
GET  /api/v1/anomalies/cost         → Anomalías ML detectadas
GET  /docs                          → OpenAPI auto-generado (Swagger UI)
```

### 3. CI/CD Automatizado (`.github/workflows/ci.yml`)

- **32 unit tests** en `pytest` ejecutados en **GitHub Actions** en cada `git push`
- Cubre: ingestion, analytics, ML detection, API endpoints

### 4. Custom Agent Skill CLI (`agent/skills/telemetry_analyzer.py`)

```bash
# Un agente LLM (Antigravity, Claude Code) puede ejecutar:
python agent/skills/telemetry_analyzer.py --tables
python agent/skills/telemetry_analyzer.py --schema fact_api_requests
python agent/skills/telemetry_analyzer.py "SELECT model, SUM(cost_usd) FROM fact_api_requests GROUP BY model"
```

- Devuelve JSON estructurado → el agente puede razonar sobre el schema sin contexto extra
- **Spec-Driven**: `AGENTS.md` + `agent/rules/telemetry_rules.md` enforzan arquitectura, `TRY_CAST`, e idempotencia

### 5. Contenedor Autocurativo (`entrypoint.sh` + `Makefile`)

- Si no hay dataset → genera datos sintéticos automáticamente → ejecuta ingesta → inicia dashboard
- `Makefile`: comandos unificados (`make test` · `make build` · `make api` · `make dashboard`)

---

## 🎖️ MÉTRICAS DE RENDIMIENTO & CALIDAD

| Métrica | Valor |
|---|---|
| 🐳 Peso imagen Docker | **~350 MB** (Debian Slim) |
| ⚡ Tiempo ingesta ETL | **~8.2 segundos** para 454,428 eventos |
| ✅ Test suite | **32/32 PASSED** (100% cobertura funcional) |
| 🔄 CI/CD | GitHub Actions — verde en cada push |
| 📦 Deploy | `docker compose up --build` — 1 solo comando |
| 🧹 Git state | 100% limpio y sincronizado con `origin/master` |

---

## 🚀 ROADMAP DE PRODUCCIÓN (>10M eventos/día)

| Problema | Solución |
|---|---|
| Ingesta en tiempo real | **Apache Kafka / AWS Kinesis** consumer streaming → DuckDB |
| Actualizaciones incrementales | **CDC watermarking** + DuckDB `MERGE / UPSERT` primitives |
| Storage escalable | Migración a **Apache Iceberg / Parquet** en S3 |
| Procesamiento distribuido | **Apache Spark** o **AWS Glue** ETL jobs |
| Orquestación | **Apache Airflow** o **AWS Step Functions** |

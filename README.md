# Generative AI in Streaming Platforms: Big Data Analytics with Hive and Spark

The same 10,000-user dataset analysed with two big data engines: **Apache Hive** (HiveQL on single-node Hadoop) and **Apache Spark** (PySpark DataFrames). The question is how generative AI features relate to engagement, satisfaction, revenue and churn risk.

![Hive](https://img.shields.io/badge/Apache%20Hive-4.0.0-FDEE21?logo=apachehive&logoColor=black)
![Hadoop](https://img.shields.io/badge/Apache%20Hadoop-3.5.0-66CCFF?logo=apachehadoop&logoColor=black)
![Spark](https://img.shields.io/badge/Apache%20Spark-3.5-E25A1C?logo=apachespark&logoColor=white)
![Python](https://img.shields.io/badge/Python-3-3776AB?logo=python&logoColor=white)

## Key findings
- **Mood drives viewing time:** bored and stressed users watch about 165 min/day, almost twice as long as others (~88 min).
- **One AI feature stands out:** *Personalized Story Ending* has the highest satisfaction (7.27) and the lowest churn risk (0.22 vs ~0.28).
- **Premium AI-Plus** brings in ~54% of revenue from 25% of users, and has the lowest high-churn rate (8.55% vs 9.52% for Standard).
- **Shorts** make up ~85% of items watched in every region.
- **Churn doesn't correlate with any single metric** (all \|r\| < 0.06).

Both engines produced identical results on the shared analyses. *The dataset is synthetic, so these results demonstrate the method rather than real market behaviour.*

## Two engines, one dataset
| | Hive | Spark |
|---|---|---|
| Interface | HiveQL in Beeline | PySpark DataFrame API in a VS Code notebook |
| Storage | Text staging table → ORC, partitioned by platform | In-memory DataFrame (cached) |
| Data prep | CRLF fix, header filter, `CASE` banding | Null/blank/duplicate checks, column renaming, trimming, range validation, `when()` banding |
| Analysis | 5 DDL + 10 DML: views, window functions, joins, `CORR()` | `filter`, `groupBy`, `agg` (count/sum/avg/min/max), `orderBy` |
| Code | [`hive/sql/`](hive/sql/) | [`spark/ai_stream_pyspark.ipynb`](spark/ai_stream_pyspark.ipynb) |

## Repo
| Path | Contents |
|---|---|
| [`hive/sql/`](hive/sql/) | `01_ddl.hql` (tables, view) and `02_dml.hql` (load, ETL, analysis) |
| [`hive/screenshots/`](hive/screenshots/) | Beeline output for every query |
| [`hive/setup/`](hive/setup/environment.md) | Hadoop + Hive setup and troubleshooting log |
| [`spark/`](spark/) | PySpark notebook with outputs: loading, preprocessing, analysis |
| [`data/`](data/README.md) | Dataset link, column descriptions, prep steps |

## Run
**Hive**
```bash
beeline -u jdbc:hive2:// -f hive/sql/01_ddl.hql
beeline -u jdbc:hive2:// -f hive/sql/02_dml.hql   # set the CSV path in LOAD DATA first
```
**Spark** (requires Java 17 and Python 3)
```bash
python -m venv .venv
.venv\Scripts\activate          # Windows  (macOS/Linux: source .venv/bin/activate)
pip install pyspark jupyter ipykernel
code .
```
Open `spark/ai_stream_pyspark.ipynb` in VS Code, select the `.venv` kernel and click **Run All**. Place the CSV in `data/` first (see [`data/README.md`](data/README.md)).

## Challenges solved
Fixed Hive 4 failing on Java 17 (`Error caching map.xml`) with `--add-opens` JVM flags, CRLF line endings turning the last column into NULLs, and a header row that `skip.header.line.count` didn't remove. Details in [`hive/setup/environment.md`](hive/setup/environment.md).

**Dataset:** [AI-Stream Index 2026](https://www.kaggle.com/datasets/waddahali/ai-stream-index-2026) (Kaggle)

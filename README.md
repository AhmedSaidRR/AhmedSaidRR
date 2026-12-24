<p align="center">
  <img src="header.svg?v=2" alt="Ahmed Elshamy, data engineer in Cairo" width="100%">
</p>

<p align="center">
  <a href="https://linkedin.com/in/ahmed-elshamy-3a3148253"><img src="https://img.shields.io/badge/LinkedIn-ahmed--elshamy-1f6feb?style=for-the-badge&logo=linkedin&logoColor=white&labelColor=0b1220" alt="LinkedIn"></a>
  <a href="mailto:ahmed.s.elshamyrr@gmail.com"><img src="https://img.shields.io/badge/Email-say_hello-38bdf8?style=for-the-badge&logo=gmail&logoColor=white&labelColor=0b1220" alt="Email me"></a>
</p>

I'm a data engineer from Egypt. I graduated in 2026 in Artificial Intelligence from Menofia University, and since then I've been building pipelines end to end: a stream from Kafka into Spark, a warehouse modelled with dbt, a scraper that feeds a star schema through Airflow, and a small lake on S3 that I read with Athena.

The part I care about is what happens after the code runs once. Whether the numbers in the dashboard are the numbers that went in, whether a rerun doubles a day of data, and what the pipeline does when the stream stops at 3 AM. Most of the repos below are about that.

I'm looking for a data engineer role in Egypt or the Gulf, and I'm open to AI engineering work as well.

## Projects

**[streaming-pipeline](https://github.com/AhmedSaidRR/streaming-pipeline)** Crypto prices go from Kafka through Spark Structured Streaming into Postgres and an S3 lake. dbt builds the marts, Airflow gates the dbt run on a freshness check, and a Streamlit page shows ingestion lag and windows per hour. Bad messages go to a dead-letter area with their Kafka coordinates and can be replayed. 24 dbt tests, 18 pytest tests in CI, about 507 events a second in a load test, and one script that checks eight things across the stack.

**[books-dwh-pipeline](https://github.com/AhmedSaidRR/books-dwh-pipeline)** A daily scrape of 1,000 books into a PostgreSQL star schema through Airflow, with ten critical quality rules that block the load when one fails. Re-running a day leaves 1,000 rows, not 2,000. 47 unit tests.

**[weather-streaming-aws](https://github.com/AhmedSaidRR/weather-streaming-aws)** Weather for five Egyptian cities from Open-Meteo, through Kafka, into S3 as Hive-partitioned JSONL, then catalogued in Glue and queried in Athena.

**[Tapep-Ai](https://github.com/AhmedSaidRR/Tapep-Ai)** A medical assistant from my graduation project. It answers from a Pinecone knowledge base, falls back to a restricted web search when the index doesn't cover the question, and streams the answer to the browser as it is written. FastAPI, LangGraph, Gemini and Groq.

## What I work with

| Area | Tools |
| --- | --- |
| Languages | Python, SQL |
| Streaming and processing | Apache Kafka, Spark Structured Streaming |
| Orchestration and modelling | Apache Airflow, dbt |
| Storage and warehousing | PostgreSQL, Amazon S3 |
| Cloud | AWS: Glue, Athena, IAM |
| Containers and CI | Docker, Docker Compose, GitHub Actions |
| Dashboards | Power BI, Streamlit, Plotly, Dash |
| AI applications | FastAPI, LangGraph, Pinecone, RAG |

## Say hello

I'm on [LinkedIn](https://linkedin.com/in/ahmed-elshamy-3a3148253) and at ahmed.s.elshamyrr@gmail.com. If you're hiring a data engineer, I'd like to hear from you.

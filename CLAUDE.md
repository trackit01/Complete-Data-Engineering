# CLAUDE.md

## Repository Overview

This is a **documentation-only learning resource repository** for data engineering. It contains no executable source code, no build systems, and no tests. The repository serves as a structured curriculum index that links to external educational content (primarily Medium articles and online courses) covering the full data engineering stack.

- **Author:** Coder-World04
- **License:** MIT (2022)
- **Primary audience:** Students and professionals learning data engineering

## Repository Structure

```
Complete-Data-Engineering/
├── LICENSE          # MIT License
├── README.md        # Main content — curated curriculum with 20 topic sections
└── CLAUDE.md        # This file
```

The entire substance of the repository lives in `README.md`, which is organized as a 30-day curriculum with 20 numbered topic sections.

## Content Organization (README.md)

The README is structured into these major sections:

| # | Topic | Coverage |
|---|-------|----------|
| 1 | Data Engineering | Fundamentals, purpose, scope, role distinctions |
| 2 | Python for Data Engineering | Basic/advanced Python, optimization techniques |
| 3 | SQL Basics | Query structure, conditions, joins, stored procedures |
| 4 | Aggregations | Wildcards, grouping, filtering, subqueries, analytical functions |
| 5 | Window Functions | Row numbering, percentiles, advanced windowing |
| 6 | BigQuery | GCP BigQuery, CTEs, UNNEST, SQL vs NoSQL |
| 7 | Advanced Functions | Triggers, pivots, cursors, views, indexes |
| 8 | Performance Tuning | SQL query optimization |
| 9 | Relational Databases | MySQL, PostgreSQL, MongoDB comparison |
| 10 | Scripting & Automation | Shell scripting, ETL basics and tools |
| 11 | Relational Databases & SQL | Basic and advanced SQL |
| 12 | NoSQL & Map Reduce | Data warehouses, data lakes, data marts, MapReduce |
| 13 | Data Analysis | Pandas, NumPy, preprocessing, visualization, regression, feature engineering |
| 14 | Data Processing | Batch/stream processing, Apache Spark, Apache Kafka |
| 15 | Big Data | Hadoop (HDFS, YARN), Hive, Zookeeper, Pig, Cassandra, Sqoop |
| 16 | Data Pipelines & Workflows | Pipelines, transformations, Airflow, DAGs, monitoring |
| 17 | Infrastructure | Docker, Kubernetes, Snowflake |
| 18 | Power BI | Charts, DAX, joins, data profiling |
| 19 | Cloud Data Engineering | AWS services, Google Cloud Platform services |
| 20 | Machine Learning Algorithms | Regression, classification, clustering, neural networks |

The README also includes links to related learning series and recommended courses at the end.

## Technologies Referenced

This repository covers (as learning topics, not as project dependencies):

- **Languages:** Python, SQL, Bash/Shell
- **Databases:** MySQL, PostgreSQL, MongoDB, BigQuery, Snowflake, Cassandra
- **Big Data:** Hadoop (HDFS, YARN), Hive, Pig, Sqoop, Zookeeper, MapReduce
- **Processing:** Apache Spark, Apache Kafka
- **Orchestration:** Apache Airflow (DAGs)
- **Infrastructure:** Docker, Kubernetes
- **Cloud:** AWS, Google Cloud Platform
- **Analysis:** Pandas, NumPy, Plotly, Bokeh
- **BI:** Power BI (DAX)
- **ML:** Linear/Logistic Regression, Decision Trees, Random Forest, SVM, KNN, K-Means, Neural Networks, PyTorch

## Development & Contribution Guidelines

### What this repository is

A curated index of external links organized as a learning curriculum. All actual educational content is hosted externally (Medium, Substack, course platforms).

### What this repository is NOT

- Not a code project with source files, packages, or modules
- No build system, package manager, or dependency management
- No CI/CD pipelines, tests, or linting
- No data files, schemas, or executable scripts

### How to contribute

1. **Adding new topics or links:** Edit `README.md` directly, following the existing numbered section format
2. **Link format:** Use Markdown link syntax `[Topic Name](URL)`
3. **Section format:** Each numbered section has a title, followed by individual topic links, separated by horizontal rules (`-----------`)
4. **Keep sections ordered** by the existing 1-20 numbering scheme

### Conventions

- Topic links within a section should each be on their own line
- Sections are separated by horizontal rules (series of dashes)
- External links point primarily to Medium articles with `?sk=` share tokens
- The repository uses the `main` branch as its default remote branch

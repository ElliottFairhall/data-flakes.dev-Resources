# Data Engineering Resources

> Architecture and design rationale: [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md)

![Snowflake Logo](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcTGtsjtT26xLbvGO_eRAcJJ2drgv6wC9S7REQ&s)

A curated collection of essential resources for modern data engineering, covering Snowflake, dbt, data quality tools,
Python libraries, and the modern data stack.

Last reviewed: 27 December 2026. Tool licences, ownership and versions change often; check a project's own site before
relying on anything here.

______________________________________________________________________

## Table of Contents

- [Featured Projects](#featured-projects)
- [Snowflake Resources](#snowflake-resources)
- [dbt (Data Build Tool)](#dbt-data-build-tool)
- [Data Quality Tools](#data-quality-tools)
- [Python Data Engineering Libraries](#python-data-engineering-libraries)
- [Modern Data Stack Tools](#modern-data-stack-tools)

## Featured Projects

A selection of end-to-end data engineering projects demonstrating the practical application of the modern data stack.

### [TechTrend Database](https://github.com/ElliottFairhall/techtrend-database) 🏬

A learning project: a Snowflake data warehouse design for a fictional technology retailer. Features medallion
architecture, Kimball dimensional modelling (SCD Type 2), and automated ETL orchestration.

### [London Lions Analytics](https://github.com/ElliottFairhall/london-lions-analytics) 🦁

A learning project for a fictional football club: Python/Kaggle ingestion, MD5 change detection and a Single Player View
(SPV) design.

### [SecureLife Database](https://github.com/ElliottFairhall/securelife-database) 🛡️

Single Customer View (SCV) implementation for the insurance sector. Focuses on cross-product data integration, robust
data governance, and UK-specific fiscal standardisation.

### [dbt Composite Models](https://github.com/ElliottFairhall/dbt-composite-models) 📊

A learning project: a source-agnostic dbt model set for Snowflake, split into 31 projects by business domain. It builds
history, dimensions, facts and 176 reports from staging tables, and can be tested on DuckDB without an account or
deployed to Snowflake. See its
[deployment guide](https://github.com/ElliottFairhall/dbt-composite-models/blob/main/docs/DEPLOYMENT.md).

______________________________________________________________________

## Snowflake Resources

## Official Documentation 📚

- **Snowflake Documentation**: Comprehensive guides and references for all Snowflake features.
  [docs.snowflake.com](https://docs.snowflake.com/en/)

- **Getting Started**: Basic information and instructions for first-time users of Snowflake.
  [docs.snowflake.com](https://docs.snowflake.com/en/user-guide-getting-started)

- **Key Concepts & Architecture**: Overview of Snowflake's architecture and key concepts.
  [docs.snowflake.com](https://docs.snowflake.com/en/user-guide/intro-key-concepts)

## Training and Education 🎓

- **Snowflake University**: Offers on-demand courses and instructor-led training to help you and your team excel.
  [snowflake.com](https://www.snowflake.com/en/resources/learn/training/)

- **Hands-On Essentials**: Interactive, self-paced workshops designed for beginners.
  [snowflake.com](https://www.snowflake.com/en/resources/learn/snowflake-essentials-training/)

- **Course Catalogue**: Explore a variety of courses tailored to different roles and skill levels.
  [learn.snowflake.com](https://learn.snowflake.com/en/courses/)

- **Data Cloud Academy for Data Engineering**: Specialised training focusing on data engineering workflows in Snowflake.
  [snowflake.com](https://www.snowflake.com/en/resources/learn/training/)

## Snowflake Northstar Programme 🌟

- **Northstar Education**: The Snowflake Northstar Builder Education programme offers online, self-paced courses,
  in-person workshops, and virtual hands-on labs to upskill on Snowflake.
  [developers.snowflake.com](https://developers.snowflake.com/northstar/)

- **Northstar Builder Workshops**: Instructor-led labs, live demos of Snowflake features, and face time with Snowflake
  experts. [snowflake.com](https://www.snowflake.com/northstar-builder-workshops/)

## Developer Resources 💻

- **Developer Resources**: Access tutorials, eBooks, and blogs to build applications on Snowflake.
  [snowflake.com](https://www.snowflake.com/en/developers/)

- **Snowflake Notebooks**: An interactive development environment for data and AI teams.
  [snowflake.com](https://www.snowflake.com/en/data-cloud/notebooks/)

- **Snowflake Engineering Blog**: Technical insights and best practices from Snowflake's engineering team.
  [snowflake.com/engineering-blog](https://www.snowflake.com/engineering-blog/)

## Platform Features 🧊

- **Iceberg Tables**: Snowflake reads and writes Apache Iceberg tables, so other engines can share the same data.
  [docs.snowflake.com](https://docs.snowflake.com/en/user-guide/tables-iceberg)

- **Openflow**: Snowflake's data integration service for moving data into Snowflake.
  [docs.snowflake.com](https://docs.snowflake.com/en/user-guide/data-integration/openflow/about)

- **Cortex Code (CoCo)**: Snowflake's AI agent for data work, available in Snowsight, as a desktop app and as a
  command-line tool. The command-line tool is not available on standard trial accounts; Snowflake offers a separate
  trial. [docs.snowflake.com](https://docs.snowflake.com/en/user-guide/cortex-code/cortex-code)

- **Snowflake CLI**: Run SQL, deploy projects and manage connections from the command line.
  [docs.snowflake.com](https://docs.snowflake.com/en/developer-guide/snowflake-cli/index)

## Community and Support 🤝

- **Snowflake Community**: Join user groups and connect with other data professionals.
  [community.snowflake.com](https://community.snowflake.com/s/)

- **Resource Library**: Explore eBooks, guides, webinars, and more to empower your learning journey.
  [resources.snowflake.com](https://resources.snowflake.com/)

## Best Practices 🛠️

- **Optimising Resources**: Learn best practices for optimising resources and performance in Snowflake.
  [snowflake.com](https://www.snowflake.com/en/blog/10-best-practices-every-snowflake-admin-can-do-to-optimize-resources/)

## Tutorials 📖

- **Introduction to Snowflake for Beginners**: A comprehensive tutorial covering Snowflake's architecture and key
  features. [datacamp.com](https://www.datacamp.com/tutorial/introduction-to-snowflake-for-beginners)

## YouTube Channels 📺

- **Snowflake Developers**: Official channel offering product tips, demos, and tutorials created by builders, for
  builders. [youtube.com](https://www.youtube.com/@snowflakedevelopers)

- **Mastering Snowflake**: Channel by Adam Morton sharing personal experiences, proven approaches, and best practices
  for designing and implementing Snowflake. [youtube.com](https://www.youtube.com/@mastering_snowflake)

- **Snowflake Inc.**: Official Snowflake channel featuring webinars, case studies, and product announcements.
  [youtube.com](https://www.youtube.com/channel/UCs10x-muRrTQMJ4Ya-fmIlw)

## Additional Resources 🔗

- **Snowflake Inc.**: Learn about Snowflake's history and recent developments.
  [en.wikipedia.org](https://en.wikipedia.org/wiki/Snowflake_Inc.)

For more information and updates, visit the [Snowflake website](https://www.snowflake.com/).

______________________________________________________________________

## dbt (Data Build Tool)

dbt enables data analysts and engineers to transform data in their warehouse more effectively by writing modular SQL
with built-in testing and documentation.

### Official Documentation 📚

- **dbt Documentation**: Comprehensive guides for dbt Core and dbt Cloud. [docs.getdbt.com](https://docs.getdbt.com/)

- **dbt with Snowflake Quickstart**: Official guide for setting up dbt with Snowflake.
  [docs.getdbt.com](https://docs.getdbt.com/quickstarts/snowflake)

### Best Practices 🛠️

- **dbt Best Practices**: Official guidance on structuring and running dbt projects.
  [docs.getdbt.com](https://docs.getdbt.com/best-practices)

### dbt Fusion 🚀

- **dbt Core v2**: The Fusion engine runtime, open-sourced under Apache 2.0 as dbt Core v2.0. It was announced as an
  alpha on 1 June 2026, and the repository now tags v2.0.15 as a full release.
  [github.com](https://github.com/dbt-labs/dbt-core)

- **dbt Fusion engine**: A rewrite of dbt's runtime in Rust. [github.com](https://github.com/dbt-labs/dbt-fusion)

- **Fivetran and dbt Labs**: The two companies completed their merger on 1 June 2026.
  [getdbt.com](https://www.getdbt.com/blog/fivetran-dbt-labs-complete-merger-to-create-the-data-infrastructure-for-trusted-ai-agents)

- **Fusion on Snowflake**: dbt Projects on Snowflake has supported the Fusion engine since May 2026.
  [docs.snowflake.com](https://docs.snowflake.com/en/release-notes/2026/other/2026-05-19-dbt-projects-on-snowflake-updates)

### Testing and Quality 🧪

- **Unit Tests**: Test model logic against fixed inputs before it runs on real data.
  [docs.getdbt.com](https://docs.getdbt.com/docs/build/unit-tests)

- **dbt-duckdb**: The DuckDB adapter, for building and testing a project locally without a warehouse.
  [github.com](https://github.com/duckdb/dbt-duckdb)

- **dbt-bouncer**: Checks that a project follows your conventions, such as descriptions, tests and naming, from its
  artefacts. [godatadriven.github.io](https://godatadriven.github.io/dbt-bouncer/)

- **SQLFluff**: A linter and formatter for SQL, with a dbt templater. [docs.sqlfluff.com](https://docs.sqlfluff.com/)

### Packages and Snowflake 🧩

- **dbt_utils**: The standard package of macros and generic tests.
  [hub.getdbt.com](https://hub.getdbt.com/dbt-labs/dbt_utils/latest/)

- **Incremental Models**: How dbt builds only new or changed rows.
  [docs.getdbt.com](https://docs.getdbt.com/docs/build/incremental-models)

- **dbt Projects on Snowflake**: Run a dbt project as an object inside Snowflake and schedule it with tasks.
  [docs.snowflake.com](https://docs.snowflake.com/en/user-guide/data-engineering/dbt-projects-on-snowflake)

- **Dynamic Tables**: Tables that Snowflake keeps up to date from a query, an alternative to incremental models.
  [docs.snowflake.com](https://docs.snowflake.com/en/user-guide/dynamic-tables-about)

### Key Topics 📖

- **Environment Management**: Separate development, staging, and production environments
- **Incremental Models**: Efficient processing of only new or changed data
- **Testing & Documentation**: Built-in data quality tests and automatic documentation generation
- **CI/CD Integration**: Automated testing and deployment pipelines for dbt projects

______________________________________________________________________

## Data Quality Tools

Ensuring data quality is critical for reliable analytics and decision-making. Two tools are widely used for it. Check
each one's licence before adopting it, as both have changed hands or terms in 2026. dbt's own tests cover many checks
without a separate tool.

### Great Expectations 🎯

**Strengths**:

- Python-based framework offering maximum flexibility
- Extensive validation library with custom expectation support
- Deep integration with data pipelines (Airflow, Prefect, Dagster)
- Rich data profiling and documentation capabilities

**Best For**: Complex validation logic, Python-centric teams, custom expectations

**Status**: GX Core is Apache-2.0 licensed. GX Cloud was sold to FICO, and Fivetran announced in May 2026 that it would
steward GX Core.

**Resources**:

- **Official Documentation**: [docs.greatexpectations.io](https://docs.greatexpectations.io/)
- **GX Core GitHub**: [github.com/fivetran/great_expectations](https://github.com/fivetran/great_expectations)

### Soda Core ⚡

**Strengths**:

- YAML-based configuration for simple, declarative checks
- Real-time monitoring and alerting capabilities
- Faster learning curve for SQL-focused teams
- Built-in anomaly detection

**Best For**: Quick setup, SQL-focused teams, real-time monitoring

**Status**: Soda Core is source-available under the Elastic License 2.0, not an open-source licence.

**Resources**:

- **Official Documentation**: [docs.soda.io](https://docs.soda.io/)
- **Soda Core GitHub**: [github.com/sodadata/soda-core](https://github.com/sodadata/soda-core)

______________________________________________________________________

## Python Data Engineering Libraries

Python remains the dominant language for data engineering. Three tools overlap for local data processing: Pandas, Polars
and DuckDB.

### Pandas 🐼

**Overview**: The established standard for data manipulation in Python, continuously evolving with modern best
practices.

**Recent changes**: pandas 3.0 (January 2026) made Copy-on-Write the default.

- **Copy-on-Write (CoW)**: Default behaviour improving performance and memory efficiency
- **Enhanced type support**: Better integration with Arrow and Parquet
- **Improved string operations**: Faster string handling with PyArrow backend

**Best For**:

- Exploratory data analysis and data science workflows
- Integration with scikit-learn, matplotlib, and ML libraries
- Smaller datasets (\< 1GB) where ease of use is priority
- Teams already familiar with Pandas syntax

**Resources**:

- **Official Documentation**: [pandas.pydata.org](https://pandas.pydata.org/)

### Polars ⚡

**Overview**: Rust-backed DataFrame library focused on speed and efficiency.

**Key Features**:

- **Multi-threaded execution**: Automatic parallelization of operations
- **Lazy evaluation**: Query optimization before execution
- **Arrow-native**: Zero-copy integration with other Arrow tools
- **Memory efficiency**: Significantly lower memory footprint than Pandas

**Best For**:

- Large datasets (> 1GB) requiring high performance
- Production ETL pipelines with strict SLAs
- Teams prioritising speed and resource efficiency
- Modern data stack integration (Arrow, Parquet, DuckDB)

**Resources**:

- **Official Documentation**: [pola-rs.github.io/polars](https://pola-rs.github.io/polars/)

### DuckDB 🦆

**Overview**: An in-process analytical SQL database, like SQLite but built for analytics. It queries Parquet and CSV
files and DataFrames directly from Python.

**Best For**:

- SQL-first analysis of local files
- Joins and aggregations over data too large for Pandas
- Testing SQL pipelines without a warehouse, as the dbt Composite Models project does

**Resources**:

- **Official Documentation**: [duckdb.org](https://duckdb.org/docs/)

### When to Use Which? 🤔

- **Use Pandas**: Data exploration, ML pipelines, small-to-medium datasets, team familiarity
- **Use Polars**: Production ETL, large datasets, performance-critical operations, new projects
- **Use DuckDB**: SQL-first analysis, multi-table joins and aggregations, local testing of warehouse SQL

Published benchmarks of these three conflict, so test on your own data.

______________________________________________________________________

## Modern Data Stack Tools

The modern data stack emphasises modular, best-of-breed tools that integrate seamlessly.

### Data Integration 🔄

Moving data from sources to your warehouse efficiently and reliably.

#### Airbyte

**Overview**: Open-source data integration platform with a large catalogue of connectors.

**Strengths**:

- Fully open-source with community-driven connector development
- Self-hosted or cloud deployment options
- Custom connector development with Python CDK
- No vendor lock-in

**Best For**: Teams wanting control, custom connectors, cost-sensitive projects

**Resources**:

- **Official Website**: [airbyte.com](https://airbyte.com/)
- **Documentation**: [docs.airbyte.com](https://docs.airbyte.com/)
- **Connector Catalog**: [airbyte.com/connectors](https://airbyte.com/connectors)

#### Fivetran

**Overview**: Fully managed ELT platform with a large catalogue of pre-built connectors. Fivetran merged with dbt Labs
in June 2026.

**Strengths**:

- Zero-maintenance managed service
- Automatic schema drift detection and migration
- Enterprise-grade security and compliance

**Best For**: Enterprise teams, rapid deployment, minimal maintenance overhead

**Resources**:

- **Official Website**: [fivetran.com](https://fivetran.com/)
- **Documentation**: [fivetran.com/docs](https://fivetran.com/docs)

#### dlt

**Overview**: An open-source Python library (Apache-2.0) that loads data from APIs, files and databases into a warehouse
such as Snowflake. It is a library you run inside your own code, not a hosted service.

**Best For**: Python teams, custom sources, pipelines kept in version control

**Resources**:

- **Documentation**: [dlthub.com](https://dlthub.com/docs/intro)
- **GitHub**: [github.com/dlt-hub/dlt](https://github.com/dlt-hub/dlt)

### Workflow Orchestration 🎼

Coordinating and scheduling complex data pipelines.

#### Apache Airflow

**Overview**: Task-centric workflow orchestration platform, the established industry standard. Airflow 2 reached end of
life on 22 April 2026, so Airflow 3 is the supported line
([supported versions](https://airflow.apache.org/docs/apache-airflow/stable/installation/supported-versions.html)).

**Strengths**:

- Mature ecosystem with extensive provider support
- Dynamic DAG generation with Python
- Rich UI for monitoring and debugging
- Strong community and enterprise adoption

**Best For**: Task-based workflows, complex dependencies, teams familiar with Airflow

**Resources**:

- **Official Website**: [airflow.apache.org](https://airflow.apache.org/)
- **Documentation (Airflow 3)**:
  [airflow.apache.org/docs](https://airflow.apache.org/docs/apache-airflow/stable/index.html)

#### Dagster

**Overview**: Asset-centric orchestration platform focused on data asset management. In July 2026 Prefect agreed to
acquire Dagster Labs; Dagster says it keeps its name, open-source licence and roadmap.

**Strengths**:

- Asset-centric paradigm (focus on data, not tasks)
- Superior developer experience with type safety
- Built-in data lineage and cataloging
- Modern UI with asset dependency graphs

**Best For**: Data-centric workflows, modern teams, new projects prioritising maintainability

**Resources**:

- **Official Website**: [dagster.io](https://dagster.io/)
- **Documentation**: [docs.dagster.io](https://docs.dagster.io/)

#### Prefect

**Overview**: Python-first workflow orchestration (Apache-2.0). Write ordinary Python functions and Prefect handles
scheduling, retries and monitoring.

**Best For**: Teams that already write plain Python and want little framework overhead

**Resources**:

- **Official Website**: [prefect.io](https://www.prefect.io/)

### Integration Strategy 💡

These tools work together in the modern data stack:

1. **Ingestion**: Airbyte/Fivetran/dlt → Snowflake
2. **Transformation**: dbt within Snowflake
3. **Orchestration**: Airflow/Dagster/Prefect coordinates the pipeline
4. **Quality**: dbt tests, with Great Expectations/Soda where more is needed
5. **Analysis**: Pandas/Polars/DuckDB for custom processing

______________________________________________________________________

*Disclaimer: The information provided on this website is for general informational purposes only. While we strive to
keep the information up to date and correct, there may be instances where information is outdated or links are no longer
valid. We make no representations or warranties of any kind, express or implied, about the completeness, accuracy,
reliability, suitability, or availability with respect to the website or the information, products, services, or related
graphics contained on the website for any purpose. Any reliance you place on such information is therefore strictly at
your own risk.*

______________________________________________________________________

More projects on [Data Flakes](https://www.data-flakes.dev/projects/).

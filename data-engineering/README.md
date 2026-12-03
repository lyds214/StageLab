# StageLab — Audience Data Engineering

**Experiment 01 | Data Engineering | Planned**

A reusable data pipeline for collecting, processing, and storing audience feedback on the League of Legends Worlds 2026 opening ceremony. This project provides the data foundation for StageLab's audience intelligence and automated concert stage redesign.

## Overview

Audience feedback is scattered across online platforms and often contains inconsistent formats, missing information, and duplicate records. This project transforms that feedback into a structured, analysis-ready dataset that can support evidence-based concert design decisions.

## Objectives

- Collect public feedback from multiple permitted sources.
- Build a reliable, repeatable ETL (extract, transform, load) pipeline.
- Standardize and validate audience feedback.
- Store structured data in a relational database.
- Provide clean datasets for sentiment analysis and topic modeling in Experiment 02.

## Pipeline Architecture

```mermaid
flowchart LR
    A[Reddit] --> D[Python ingestion]
    B[YouTube] --> D
    C[Manual imports] --> D
    D --> E[Raw storage]
    E --> F[PostgreSQL staging]
    F --> G[dbt transformations and tests]
    G --> H[Analytics-ready tables]
    H --> I[Experiment 02: Audience Intelligence]
    J[Dagster orchestration] -.-> D
    J -.-> G
```

## Data Sources

| Source | Data | Collection method |
| --- | --- | --- |
| Reddit | Community discussions and replies | Official API, subject to approval |
| YouTube | Opening ceremony video comments | YouTube Data API |
| Ticketmaster and other sources | Attendee reviews and feedback | Permitted manual CSV imports |

Data collection is subject to platform access, terms, and retention requirements. Manual imports serve as a fallback when API access is unavailable.

## Key Features

- Source-specific API and file ingestion adapters
- Raw data preservation where permitted
- Timestamp normalization and schema validation
- Duplicate detection and idempotent loading
- SQL-based transformations and automated data quality tests
- Pipeline orchestration, logging, and retry handling
- Analysis-ready dataset export

## Tech Stack

| Technology | Purpose | Priority |
| --- | --- | --- |
| Python | Data extraction and processing | Core |
| Requests / HTTPX | API communication (choose one) | Core |
| PostgreSQL | Relational data storage | Core |
| SQL | Querying and transformation | Core |
| Docker Compose | Reproducible local environment | Core |
| Pydantic | Input schema validation | Core |
| pytest | Automated testing | Core |
| dbt Core | SQL transformation and data testing | Phase 2 |
| Dagster | Pipeline orchestration and monitoring | Phase 2 |
| GitHub Actions | Continuous integration | Optional |

## Database Design

| Table | Description |
| --- | --- |
| `events` | Event name, date, venue, and metadata |
| `sources` | Platform, discussion identifier, and source URL |
| `comments_raw` | Source payloads retained where permitted |
| `comments` | Standardized, deduplicated audience feedback |
| `ingestion_runs` | Execution status, record counts, and errors |

Core comment fields include `comment_id`, `source_id`, `platform_comment_id`, `comment_text`, `published_at`, `collected_at`, `source_url`, and nullable `engagement_count`. Platform and source identifiers establish provenance; sentiment and topic labels are added in Experiment 02 rather than treated as raw facts.

## Repository Structure

Proposed layout within `stagelab/data-engineering/`:

```text
data-engineering/
├── README.md
├── docker-compose.yml
├── .env.example
├── requirements.txt
├── extractors/        # Source-specific ingestion adapters
├── schemas/           # Data validation models
├── loaders/           # Database loading and deduplication
├── sql/               # Database schema and queries
├── dbt/               # Transformations and data quality tests
├── orchestration/     # Dagster definitions
├── tests/             # Automated tests and synthetic fixtures
└── docs/              # Architecture and data dictionary
```

## Development Roadmap

- [ ] **Milestone 1 — Foundations:** Define the schema, configure PostgreSQL, and ingest a small CSV dataset.
- [ ] **Milestone 2 — Extraction:** Implement permitted API adapters, pagination, validation, and deduplication.
- [ ] **Milestone 3 — Transformation:** Build dbt staging and analytics models with data quality tests.
- [ ] **Milestone 4 — Orchestration:** Configure Dagster, logging, retries, and repeatable execution.
- [ ] **Milestone 5 — Delivery:** Export the clean dataset, document setup, and complete integration tests.

## Success Criteria

| Metric | Target |
| --- | --- |
| Unique comments | 500+ where permitted |
| Data sources | At least 2 |
| Duplicate source comment identifiers | 0 within each platform |
| Missing required source identifiers | 0 |
| Pipeline reruns | No duplicate records introduced |
| Data quality | All required validation tests pass |
| Failure handling | Demonstrated using simulated API failures |
| Reproducibility | Documented local setup and execution |

These are proposed targets, not completed results. Dataset size may be adjusted based on authorized access.

## Expected Deliverables

- Working ETL pipeline and PostgreSQL database
- Database schema and data dictionary
- dbt transformation models and data quality tests
- Dagster orchestration workflow
- Automated tests and reproducible setup instructions
- Clean dataset for Experiment 02 — Audience Intelligence

## Learning Resources

- [Data Engineering Zoomcamp](https://github.com/DataTalksClub/data-engineering-zoomcamp)
- [PostgreSQL Documentation](https://www.postgresql.org/docs/current/tutorial.html)
- [Docker Documentation](https://docs.docker.com/get-started/)
- [dbt Documentation](https://docs.getdbt.com/)
- [Dagster Documentation](https://docs.dagster.io/)
- [YouTube Data API](https://developers.google.com/youtube/v3/docs/commentThreads/list)
- [Reddit API Documentation](https://www.reddit.com/dev/api/)

## Project Status

**Planned — Research and data foundations.** The architecture and technology stack are proposed. Installation and execution instructions will be added as the implementation becomes available.

## Data Ethics & Disclaimer

Use only authorized data collection methods. Respect platform policies, deletion requests, and redistribution restrictions. Do not commit API credentials, unnecessary personal identifiers, or restricted raw data. Use synthetic fixtures for public demonstrations where needed. Audience comments are self-selected opinions and do not represent all spectators.

StageLab is an independent educational portfolio project and is not affiliated with or endorsed by Riot Games.

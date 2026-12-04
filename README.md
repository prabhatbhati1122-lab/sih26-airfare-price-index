# sih26-airfare-price-index

# SIH 2026: Real-time Airfare Price Index (APIx)

A full-stack system that collects airfare data from Indian airlines and online travel agencies, and computes a CPI-style airfare price index. Built for the Smart India Hackathon 2026 (problem statement from NSO/RBI), with results back-tested against DGCA fare data.

> The source code lives in a private team repository. This page summarizes the project and my role in it. Deployment was restricted under SIH guidelines, so a recorded demo is provided instead of a live link.

## Demo
- Demo video: <link, jab ban jaye>

## Screenshots
<3-4 screenshots yahan daal>

### Tech Stack
| Layer | Technologies |
|---|---|
| Frontend | Next.js, React, TypeScript, Tailwind CSS, Framer Motion, d3-geo |
| Backend | Node.js, Express, Drizzle ORM |
| Database | Neon (serverless PostgreSQL) |
| Data | AWS S3 (CSV ingestion), csv-parser |

## Architecture

```mermaid
flowchart LR
    A[Airfare data sources] --> B[S3 CSV files]
    B --> C[Ingestion pipeline<br/>validate, transform, map sources]
    C --> D[(Database<br/>Drizzle ORM)]
    D --> E[Fare and index services]
    E --> F[REST APIs<br/>controllers and routes]
    F --> G[Frontend dashboard]
```

## Key Features
- Ingestion pipeline that processes airfare CSVs from S3 with validation and transformation
- Price index computation service for airfare data
- REST APIs for airfare, fare, index, route and source data
- Dashboard with date filters and charts
- <1-2 aur features>

## My Contribution (Full-stack)

**Backend**
- Configured Drizzle ORM and designed the database schema for airfare data
- Designed and built the REST API layer (controllers and routes) for airfare, fare, index, route and source endpoints
- Developed the fare and price index services
- Contributed to the data ingestion pipeline: S3 CSV processing, validation, transformation and source mapping

**Frontend** (built collaboratively with the team)
- <tune kya banaya, 2-3 bullets>

## Team
- Prabhat Bhati: Full-stack (backend APIs, database, services; frontend)
- Saif
- Anushka Goel
- Ayush Vibhor
- Shazan Zaidi Hussain

# sih26-airfare-price-index

# SIH 2026: Real-time Airfare Price Index (APIx)

A full-stack system that collects airfare data from Indian airlines and online travel agencies, and computes a CPI-style airfare price index. Built for the Smart India Hackathon 2026 (problem statement from NSO/RBI), with results back-tested against DGCA fare data.

> The source code lives in a private team repository. This page summarizes the project and my role in it. Deployment was restricted under SIH guidelines, so a recorded demo is provided instead of a live link.

## Screenshots
<img width="1600" height="1063" alt="image" src="https://github.com/user-attachments/assets/6712c2a4-4fb4-4118-b598-4197c9a6bcc7" />
<img width="1600" height="1066" alt="image" src="https://github.com/user-attachments/assets/fcb0d19a-d68a-44d9-8cea-d6ece212d39f" />
<img width="1600" height="1066" alt="image" src="https://github.com/user-attachments/assets/71907f03-a3c9-432e-8e3c-bdcdfbdbcee0" />
<img width="1600" height="1048" alt="image" src="https://github.com/user-attachments/assets/c5b7e948-2dfa-482f-baab-0a1c1564aedf" />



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
- Data provenance page: 6 OTA sources (EaseMyTrip, MakeMyTrip, Yatra, Cleartrip, Ixigo, Goibibo)
- Ingestion pipeline processing airfare CSVs from S3 with validation and transformation

## My Contribution (Full-stack)

**Backend**
- Configured Drizzle ORM and designed the database schema for airfare data
- Designed and built the REST API layer (controllers and routes) for airfare, fare, index, route and source endpoints
- Developed the fare and price index services
- Contributed to the data ingestion pipeline: S3 CSV processing, validation, transformation and source mapping

**Frontend** (Next.js, React, TypeScript, Tailwind CSS)
- Built the Dashboard page: current APIx value with period-over-period change, and an interactive APIx trend chart with 7D / 30D / 90D range filters
- Built the Route Analysis page: an India aviation network map (d3-geo) plotting airports and routes, with a sortable and searchable route table showing fare, APIx and % change
- Built the Data Sources page: source-wise quote counts, routes covered and connection status, along with the pipeline flow (scraping to cleaning to normalization to APIx)
- Integrated pages with backend REST APIs and added dark/light theming

## Team
- Prabhat Bhati: Full-stack (backend APIs, database, services; frontend)
- Harshit Agarwal
- Saif
- Anushka Goel
- Ayush Vibhor
- Shazan Zaidi Hussain

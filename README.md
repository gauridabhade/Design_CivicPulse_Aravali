# Design_CivicPulse_Aravali
# CivicPulse – Aravali

## Project Overview
CivicPulse is a data foundation and service analytics project developed for Aravali Estates Facility Services Private Limited.

The project focuses on collecting, processing, validating, and analyzing service-related data to support better monitoring and decision-making.

## Project Objectives
- Collect raw service-related data.
- Validate incoming records.
- Identify and handle invalid records.
- Maintain processing logs.
- Store structured data for analysis.
- Generate daily service analytics.

## Project Structure

- `data/raw/` – Stores raw input data.
- `src/` – Contains Python source code.
- `sql/` – Contains SQL scripts.
- `tests/` – Contains project test cases.
- `docs/` – Contains project documentation, including the database design document.

## Technologies Used
- Python
- DuckDB
- SQL
- GitHub

## Database Design
The database design document is available at:

`docs/design.md`

It describes the proposed DuckDB tables, their columns, and row-check reason codes.

## How to Run

```bash
python run.py pipeline
```

## Project Status
The project is under development. Database design and validation rules are subject to team review and mentor/client approval.

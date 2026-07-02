# Database Setup Guide

This guide explains how to set up and run the eCTD Submission Analytics Dashboard database.

## Automated Setup (GitHub Actions)

The database setup automatically runs on:
- **Push to main** (when `sql/` directory changes)
- **Pull Requests** to main
- **Manual trigger** (via workflow_dispatch)

### View Workflow Status
1. Go to **Actions** tab in the repository
2. Select **"Run SQL Database Setup"** workflow
3. Check the latest run status

### Download Database Export
After a successful workflow run:
1. Click on the completed workflow run
2. Scroll to **Artifacts** section
3. Download `ectd-database-export.csv`

---

## Local Setup (Manual)

### Prerequisites
- PostgreSQL 15+ installed
- PostgreSQL client tools (`psql`)

### Steps

#### 1. Create Database
```bash
createdb -U postgres ectd_analytics
```

#### 2. Run Setup Script
```bash
psql -U postgres -d ectd_analytics -f sql/setup_database.sql
```

#### 3. Verify Installation
```bash
psql -U postgres -d ectd_analytics -c "\dt"
```

You should see the `ectd_submission` table listed.

#### 4. Check Sample Data
```bash
psql -U postgres -d ectd_analytics -c "SELECT COUNT(*) FROM ectd_submission;"
```

---

## Database Schema

| Column | Type | Purpose |
|--------|------|---------|
| Application_ID | VARCHAR(10) | Unique submission identifier |
| Product_Name | VARCHAR(100) | Pharmaceutical product name |
| Region | VARCHAR(50) | Geographic region (North America, Europe, APAC) |
| Agency | VARCHAR(50) | Regulatory agency (FDA, EMA, PMDA, etc.) |
| Submission_Type | VARCHAR(30) | Standard or Priority submission |
| Submission_Date | DATE | Initial submission date |
| Publishing_Start | DATE | Publishing process start date |
| Publishing_End | DATE | Publishing completion date |
| Publishing_Days | INT | Days taken to complete publishing |
| Status | VARCHAR(30) | Completed, In Progress, Delayed |
| Module1-5 | VARCHAR(20) | Completion status per eCTD module |
| Validation_Errors | INT | Count of validation errors found |

---

## Common Tasks

### Export Data to CSV
```bash
psql -U postgres -d ectd_analytics -c "COPY ectd_submission TO STDOUT WITH CSV HEADER" > export.csv
```

### Insert New Data
```bash
psql -U postgres -d ectd_analytics -c "INSERT INTO ectd_submission VALUES (...)"
```

### Query Analytics
```bash
# Total submissions by region
psql -U postgres -d ectd_analytics -c "SELECT Region, COUNT(*) FROM ectd_submission GROUP BY Region;"

# Average publishing time
psql -U postgres -d ectd_analytics -c "SELECT AVG(Publishing_Days) FROM ectd_submission WHERE Status='Completed';"
```

---

## Troubleshooting

| Issue | Solution |
|-------|----------|
| Connection refused | Ensure PostgreSQL service is running |
| Table already exists | Drop with `DROP TABLE ectd_submission;` then re-run setup |
| Permission denied | Use correct PostgreSQL user with `psql -U postgres` |
| Workflow fails | Check Actions tab for error logs; ensure PostgreSQL service is healthy |

---

## Next Steps

1. **Configure Dashboard** - Update `index.html` with your database connection details
2. **Add More Data** - Populate with real submission records
3. **Create Analytics Views** - Build SQL views for dashboard queries
4. **Set up API** - Consider adding a REST API layer (Node.js, Python)


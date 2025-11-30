# Quick Start Guide

## 1. Generate Data (5 minutes)

```bash
cd scripts
python netflix_data_generator.py --members 100000 --events-per-day 1000000 --days 7
```

## 2. Load into Database (2 minutes)

```bash
python load_to_duckdb.py
```

## 3. Query the Data (1 minute)

```bash
duckdb ../netflix.duckdb
```

```sql
SELECT 
    event_date,
    COUNT(DISTINCT member_id) as daily_active_users
FROM viewing_events
GROUP BY event_date
ORDER BY event_date;
```

## 4. Set Up dbt (3 minutes)

```bash
./dbt_setup.sh
cd ../netflix_analytics
dbt run
dbt docs generate
dbt docs serve
```

## Next Steps

1. Read the interview prep questions: `docs/interview-prep/`
2. Follow the dbt training plan: `docs/dbt-training/`
3. Practice SQL: `sql_examples/`

**Ready to publish?** See `HOW_TO_PUBLISH.md`

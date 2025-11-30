# File Manifest

## Repository Contents

### Root Files
- `README.md` - Main repository documentation
- `LICENSE` - MIT License
- `requirements.txt` - Python dependencies
- `.gitignore` - Git ignore patterns
- `CONTRIBUTING.md` - Contribution guidelines
- `HOW_TO_PUBLISH.md` - Step-by-step GitHub publishing guide
- `SHARING_GUIDE.md` - How to share this repo with employers

### Documentation (`docs/`)

#### Interview Prep (`docs/interview-prep/`)
- `Netflix_Interview_Prep_Questions.md` - 200+ interview questions

#### dbt Training (`docs/dbt-training/`)
- `dbt_Training_Plan.md` - 14-day dbt mastery curriculum
- `dbt_Cheat_Sheet.md` - Quick reference for dbt

#### Data Setup (`docs/data-setup/`)
- `README_DATA_SETUP.md` - Data generation setup guide
- `Netflix_Scale_Data_Guide.md` - Comprehensive data guide

### Scripts (`scripts/`)
- `netflix_data_generator.py` - Generate Netflix-scale synthetic data
- `load_to_duckdb.py` - Load data into DuckDB
- `dbt_setup.sh` - Initialize dbt project

### SQL Examples (`sql_examples/`)
- `window_functions.sql` - Advanced window function examples
- `performance_optimization.sql` - Query optimization patterns

### dbt Template (`dbt_project_template/`)
- Starter structure for dbt projects

### CI/CD (`.github/workflows/`)
- `ci.yml` - GitHub Actions workflow

## Total Files

Run this to count:
```bash
dir /s /b | find /c /v ""
```

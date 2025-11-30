# dbt Project Template

This is a starter template for your dbt project. To use it:

1. Run the setup script: `../scripts/dbt_setup.sh`
2. This will initialize a proper dbt project structure
3. Follow the dbt training plan in docs/dbt-training/

## Structure

```
models/
  staging/     - Clean and standardize source data
  intermediate/- Business logic transformations
  marts/       - Final analytics-ready tables
tests/         - Data quality tests
macros/        - Reusable SQL functions
```

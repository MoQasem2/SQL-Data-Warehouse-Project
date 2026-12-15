# Datasets

The source CSV files are not included in this repository. The load
procedures expect ERP and CRM source files to be placed in this folder,
organised by source system, before running the Bronze load
(`bronze.load_bronze`). Adjust the file paths in
`scripts/bronze/proc_load_bronze.sql` to match your local layout.

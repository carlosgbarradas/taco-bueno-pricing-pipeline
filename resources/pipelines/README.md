# Pipelines

This project does not use a Lakeflow / Delta Live Tables pipeline.
Orchestration is handled by the Databricks Job in `resources/jobs/taco_bueno_pipeline.yml`,
which runs the notebooks in `src/transformations/`.
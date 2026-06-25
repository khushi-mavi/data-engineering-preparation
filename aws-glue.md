Glue provides serverless, scalable and managed platform for ETL.
we have to focus only on logic.
## GLUE CORE COMPONENTS
1. Glue Data Catalog
   central metadata repository.
   stores databases, table, schema, location, partitions, etc.
2. Glue Crawlers
   connect to data sources(s3, JDBC, etc),
   infer schema and update the Data Catalog.
3. Glue Jobs
   Serverless spark (pyspark) jobs that perform ETL(Extract, Transform, Load).
4. Workflows/Triggers
5. Orchehstrate crawlers and jobs in order.
   schedule using triggers or non-demand.

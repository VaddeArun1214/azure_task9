# Cosmos to Azure SQL Migration Function

1. This Azure Function migrates all documents from a Cosmos DB *Products* container into Azure SQL tables.  
2. The function reads Cosmos documents using continuation tokens to handle large datasets safely.  
3. Each product document is inserted into the SQL **Products** table (id, name, price, category).  
4. If a product contains a `tags` array, each tag is inserted into a **ProductTags** child table.  
5. SQL inserts use batching for speed and reduced network overhead.  
6. Cosmos requests are throttled using retry logic to handle 429 rate limits.  
7. All connections (Cosmos, SQL) used environment variables in `local.settings.json`.  
8. After processing, a migration summary is logged (total migrated, errors, duration).  
9. The function can be run once locally or deployed to Azure for one-time migration.  
10. This project enables a safe, scalable migration from NoSQL structures to relational SQL tables.

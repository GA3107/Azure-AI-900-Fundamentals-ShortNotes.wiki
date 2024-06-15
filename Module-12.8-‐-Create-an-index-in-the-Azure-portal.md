

| **Topic**               | **Summary**                                                                                                                                                       |
|-------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Supported Data Sources** | Azure AI Search supports various data sources including Cosmos DB (SQL API), Azure SQL (database, managed instance, SQL Server on Azure VM), and Azure Storage (Blob Storage, Table Storage, ADLS Gen2). |
| **Import Data Wizard**  | The Import data wizard in the Azure portal automates the creation of essential objects for Azure AI Search, including Data Sources, Indexes, Indexers, Skillsets, and Knowledge Stores. |
| **Objects Created**     | - **Data Source:** Stores connection info to source data, used exclusively with indexers. <br>- **Index:** Physical structure for full-text search and querying. <br>- **Indexer:** Configures data source, target index, AI skillset, and scheduling for data ingestion. <br>- **Skillset:** Defines transformations and enrichments, utilizing Azure AI services. <br>- **Knowledge Store:** Stores AI-enriched output in Azure Storage for independent analysis or downstream processing. |


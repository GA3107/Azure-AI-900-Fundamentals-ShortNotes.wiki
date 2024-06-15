

| **Topic**                            | **Summary**                                                                                                                                                          |
|--------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Indexing Documents**               | Azure AI Search requires documents to be in JSON format for indexing. This can be achieved using an indexer.                                                        |
| **Push Method**                      | Data is pushed into the search index via REST API or .NET SDK, providing flexibility in data source type, location, and execution frequency.                           |
| **Pull Method (Indexer)**            | Azure AI Search indexers pull data from Azure data sources, convert it to JSON if needed, and map source fields to index fields automatically.                      |
| **Data Import Monitoring**           | The service dashboard displays index health, document count, index usage, and storage metrics. Progress of document loading can be monitored through the portal.       |
| **Search Explorer**                  | Allows quick verification of indexed data and search results in JSON format, ensuring expected content is available for querying.                                    |
| **Updating an Index**                | Modifying field definitions in an index typically requires dropping and recreating the index. An iterative approach via code is recommended for faster schema updates. |
| **Changing Index Versions**          | To update an index without disruption, create a new index with changes, import data, and switch applications to use the new index.                                   |




| **Topic**                | **Summary**                                                                                                                                              |
|--------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Query Types**          | Azure AI Search supports HTTP/REST API requests for queries, returning responses in JSON format. Queries specify fields to search, result shaping, filtering, and sorting. |
| **Syntax Types**         | Two syntax types are supported: <br> - **Simple Syntax:** Covers common query scenarios. <br> - **Full Lucene Syntax:** Offers advanced capabilities. |
| **Example Query**        | Example: `coffee (-"busy" + "wifi")` <br> Breakdown: Searches for "coffee", excludes "busy", includes "wifi". <br> Operators (`-`, `+`) and verbatim phrases are used to refine search results. |
| **Behavior**             | - Matches search terms in any order. <br> - Verbatim phrases match exactly. <br> - Operators (`-`, `+`) refine inclusion/exclusion criteria. <br> - Parentheses group terms and set precedence. |
| **Default Syntax**       | Simple query syntax is default, focusing on common query needs without full Lucene's complexity.                                                             |

This summary provides an overview of Azure AI Search query syntax, focusing on its two types (simple and full Lucene), example usage, and default behavior for search operations.
Azure AI Document Intelligence provides robust capabilities through prebuilt models and custom model training, enabling efficient extraction and analysis of data from various document types. Here's a detailed summary of Azure AI Document Intelligence features and considerations:

### Azure AI Document Intelligence Features

| **Feature Type**       | **Description**                                                                                                                                                      |
|------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Prebuilt Models**    | - Pretrained models for common document types like invoices, receipts, ID cards, etc.<br>- Extracts specific fields such as customer details, transaction amounts, and more.                                             |
| **Custom Models**      | - Allows customization to identify unique fields not covered by prebuilt models.<br>- Enhances accuracy for specific document types and requirements.                                                                                         |
| **Document Analysis**  | - Provides structured data representations including regions of interest and relationships.<br>- Enables extraction of text, key-value pairs, and tables from documents.                                                                    |
| **Example Use Cases**  | - Automating expense reports and invoice processing.<br>- Enhancing compliance and regulatory document handling.<br>- Improving customer service through faster data retrieval from ID documents and contracts.            |
| **Prebuilt Models Details** | - **Receipt Model**: Processes various receipt types, extracting merchant details, purchase dates, itemized lists, totals, and taxes.<br>- Supports multiple languages and image formats for optimal performance.      |
| **Document Format**    | - Accepts JPEG, PNG, BMP, PDF, or TIFF formats.<br>- File size limitations apply (500 MB for paid tier, 4 MB for free tier).<br>- Image dimensions range and PDF constraints for efficient processing.                               |
| **Getting Started**    | - Utilize Document Intelligence Studio for model testing, prebuilt model usage, and custom model creation.<br>- Create Azure AI Document Intelligence or Azure AI services resource in Azure subscription for access. |

### Azure AI Document Intelligence Resource

- **Resource Creation**: Choose between Document Intelligence or Azure AI services resource in Azure portal.
- **Free Tier**: Offers limited processing (e.g., first two pages for PDF/TIFF documents), suitable for initial exploration and testing.
- **Resource Usage**: Integrate resource endpoints and keys into client applications for document analysis and data extraction.

Azure AI Document Intelligence streamlines document processing workflows, enhances accuracy, and facilitates automation in handling diverse document types. Whether utilizing prebuilt models or customizing for specific needs, organizations benefit from improved efficiency and decision-making capabilities.
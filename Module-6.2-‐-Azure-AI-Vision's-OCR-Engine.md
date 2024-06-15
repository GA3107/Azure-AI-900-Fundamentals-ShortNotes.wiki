| **Topic**                       | **Description**                                                                                                         |
|---------------------------------|-------------------------------------------------------------------------------------------------------------------------|
| **Intersection of AI Areas**    | Computer vision reads text, while natural language processing makes sense of it.                                        |
| **OCR Definition**              | Uses machine learning models to recognize shapes as letters, numerals, punctuation, or other text elements.             |
| **Early Applications**          | Initially used by postal services for automatic mail sorting based on postal codes.                                     |
| **State-of-the-Art**            | Modern models detect printed or handwritten text in images, reading line-by-line and word-by-word.                      |
| **Azure AI Vision's OCR Engine**| Azure AI Vision service extracts machine-readable text from images using the Read API.                                  |
| **Read API**                    | Known as the Read OCR engine, it extracts text from images, PDFs, and TIFF files using the latest recognition models.   |
| **Optimization**                | Optimized for images with significant text or visual noise, determining the proper model based on text lines and handwriting.|
| **OCR Process**                 | Identifies bounding boxes around text elements in an image.                                                             |
| **Read API Result Hierarchy**   | - **Pages:** Information about each page's size and orientation.                                                        |
|                                 | - **Lines:** Lines of text on a page.                                                                                   |
|                                 | - **Words:** Words in a line, including bounding box coordinates and text.                                              |
| **Bounding Boxes**              | Coordinates indicating the position of lines and words on a page.                                                       |
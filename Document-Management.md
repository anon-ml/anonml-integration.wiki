# Description
The document management service handles the upload of *PDF* documents. It extracts the plain text needed for further phases. Other than that, it can export finished documents to HTML.

# Installation
`mvn clean install`

# API
| Method | Path                  | Result | Comment |
|--------|-----------------------|--------|---------|
|POST|/document/import|the imported document|consumes multipart/form-data (doc=document)|
|PUT|/document/{documentId}|the updated document||
|GET|/document/{documentId}|the document||
|GET|/document|all documents||
|GET|/document/{id}/export|the document with anonymizations as a zip file||
|DELETE|/document/{documentId}||deletes the document|




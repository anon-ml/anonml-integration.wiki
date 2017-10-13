# Description
The Admin UI provides admin functionalities and a document managment view.
### Admin view
* Get information about current quality (precision, recall, f1) of the generated annotations
* View, edit and create rules
* Down- and upload training data for GermaNER
* Trigger retraining
* Obtain logfiles
### Document management
* Open an already uploaded file to anonymize it
* Bulk upload documents
* Export the anonymized document
* Download corresponding original pdf files
* Delete documents

# Installation
There are no additional dependencies.
`mvn clean install`

**Hint:** to use it locally it is necessary to set the _local_ property in the application.properties file to _true_

# API
The admin service does not offer any API.
The admin functionalities can be accessed via http://localhost:7000/anonmladmin/admin. 
In addition the service holds the document management view, which is available under http://localhost:7000/anonmladmin.
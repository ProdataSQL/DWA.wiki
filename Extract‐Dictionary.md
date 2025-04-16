### Description

Extract-Dictionary collects and stores metadata information from Data Warehouse into Lakehouse for data governance, backup and data cataloguing purpose. Metadata information could be notebook information, datasets, data warehouse tables. 

It needs a library helper function to establish connection with data warehouse. 

### Parameters
* edw: Name of the data warehouse from which metadata needs to be stored

   > Example: `'DW'`

* lh = Name of the lakehouse to store the data

   > Example: `'LH'`

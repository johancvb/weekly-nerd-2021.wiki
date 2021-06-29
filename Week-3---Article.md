# Storing data in data warehouses

## What is a data warehouse?

In computer science, a data warehouse is a system used for reporting, analyzing data, and is considered a core component of business intelligence (BI). 
A data warehouse is a central repository of integrated data from one or more individual sources. They store current and historical data in one place and are used for creating analytical reports for employees across a specific organization. To get data in the data warehouses, you have to use an ETL-process.

## What is an ETL-process?

An ETL-process is a process that takes the data from different RDBMS (Relational Database Management Systems), extracts it, then transforms the data (such as applying concatenation reforms, etc.) and finally loading the data into the data warehouse system. The full definition of ETL is: Extract, Transform and Load. It's a recurring activity (daily, weekly, monthly, yearly) of a data warehouse and must be flexible, automated and well documented.
What exactly happens in these stages of an ETL-process will be discussed next.

### Extract 

The first step in the ETL process is extraction. During the extraction, data is specifically identified and then extracted from many different locations; this is called the source. The source can be several things like files, spreadsheets, database tables, etc. The amount of extracted data depends on the needs and requirements of an organization. Some extractions consist of hundreds of kilobytes to gigabytes. This is also the case for the timespan between two extractions; some can range from days or hours. In the staging area, the data is validated so that corrupted data is not being stored directly into  the data warehouse. So you first want the data to be checked before it's stored directly into the data warehouse.

### Transform





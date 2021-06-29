# Storing data in data warehouses 💾

In organizations and companies, big datasets can be an issue. How do you store this data, and what is the most efficient way to do this? What if the data keeps refreshing or gets added every day? The answer to these questions is just one simple term; Data Warehouses. In this article, I will explain what a data warehouse is, and what it can be used for.

## What is a data warehouse?

In computer science, a data warehouse is a system used for reporting, analyzing data, and is considered a core component of business intelligence (BI). 
A data warehouse is a central repository of integrated data from one or more individual sources. They store current and historical data in one place and are used for creating analytical reports for employees across a specific organization. To get data in the data warehouses, you have to use an ETL-process.

## What is an ETL-process?

An ETL-process is a process that takes the data from different RDBMS (Relational Database Management Systems), extracts it, then transforms the data (such as applying concatenation reforms, etc.) and finally loading the data into the data warehouse system. The full definition of ETL is: Extract, Transform and Load. It's a recurring activity (daily, weekly, monthly, yearly) of a data warehouse and must be flexible, automated and well documented.
What exactly happens in these stages of an ETL-process will be discussed next. A visual representation of the ETL-process is seen in the picture below:
![](https://cdn.filestackcontent.com/auto_image//compress/cache=expiry:max/LjY9fP8fQWyBQ4aVlLy7)

### Extract 

The first step in the ETL-process is extraction. During the extraction, data is specifically identified and then extracted from many locations; this is called the source. The source can be several things like files, spreadsheets, database tables, etc. The amount of extracted data depends on the needs and requirements of an organization. Some extractions consist of hundreds of kilobytes to gigabytes. This is also the case for the timespan between two extractions; some can range from days or hours. In the staging area, the data is validated so that corrupted data is not being stored directly into  the data warehouse. So you first want the data to be checked before it's stored directly into the data warehouse.

### Transform

The next step in the ETL-process is transformation. After the data has been extracted, it must be transported to the target destination and be transformed into the proper format. This data transformation includes operations such as cleaning, merging and validating data.

### Load

The final step in the ETL-process is loading the transformed data into a system. This system can be a database or a data warehouse. 
There are two primary methods for loading data into a data warehouse: Full Load and Incremental Loading. The Full Load method loads a full data dump into the data warehouse. Incremental loading, on the other hand, takes place in regular intervals. These intervals can be streaming-increments (better for smaller data volumes) or batch-increments (better for larger data volumes).
There are three ways to load data:
1. Initial load: All tables are updated/filled in this process.
2. Incremental load: Applying changes where necessary.
3. Full refresh: All old data is removed from one or more tables and the data is reloaded.

### Additional: Analyze

Analyzing is not a part of the ETL-process, but is most likely to follow up the "Load" stage. In the analyzing stage, the data stored in the data warehouses is being analyzed. For organizations, this can lead to new insights in their datasets, or solve existing problems. Tools to analyze the data are, for example, Microsoft Power BI or Tableau. With both tools, you can create neat and clear data visualizations such as graphs, charts, and maps.

## Sources

ETL - Extract, Transform, Load. (z.d.). Capgemini Academy. https://academy.capgemini.nl/trainingen/data-analytics/etl-extract-transform-load
<br><br>
Portal, I. (2020, 28 juli). Waarom is datawarehousing belangrijk voor bedrijven om in te richten? ICT Portal. https://www.ictportal.nl/ict-lexicon/datawarehousing-dwh
<br><br>
https://cdn.filestackcontent.com/auto_image//compress/cache=expiry:max/LjY9fP8fQWyBQ4aVlLy7




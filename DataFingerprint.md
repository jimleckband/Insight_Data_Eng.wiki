# Welcome to DataFingerprint.
## Assuring your data is consistent. Everywhere.

DataFingerprint is a project constructed during the 2019 Spring Session of Data Engineering at Insight Data Science. Below I will walk through the project and show how fingerprinting data is an effective and efficient way of assuring data is the same across differing data storage platforms.

I will start with a brief statement of the problem. Then I will particularize the problem in the example of a fictitious company. I will then show how the DataFingerprint operates and how it helps solve the problem the company is facing. Finally, I will show the opportunities for improvement and modifications beyond this initial iteration.

## Is It a Bug? Or Is It the Data?

The online game "Over the Wall Baseball Simulation" (OWBS) is wildly popular. Their users generate 100s of MBs of baseball statistics a day. This data has been kept in a back-end MySQL database warehouse where OWBS's analytics team generates reports, alerts, summarizations, and other analytical tools to better tune OWBS's baseball engine to a rich gameplaying experience.

### I'm Running As Fast As I CAN!
However, the Data Warehouse is not able to keep up with what it is being asked to do. The analytics team is complaining about report generation taking far longer than they used to - and it is almost exponential in its worsening. The DBA and Data Engineering teams have noticed how the Extraction, Transform and Load (ETL) processes to get data into the database is threatening to take a significant portion of the day - delaying meaningful work that needs that data.

This problem has always been an issue with single server data warehouses. At some point in a growing business, the physical parameters of the computing environment just can't handle the load. Solutions that can be tried are scaling by beefing up the database server (vertical scaling), or putting the database into a cluster to share the load (horizontal scaling). However, OWBS was interesting in broadening the scope of their business.

### RDBMS/NoSQL Hybrid

The relational model that fit OWBS's traditional data warehouse so well might not be the best fit for OWBS's future. For instance, OWBS wants to incorporate a social media component among their users - a NoSQL graph database might be best for that. They also want a way to efficiently store, retrieve, and analyze semi-structured data like box scores and the fictional news stories that add a rich experience to their game. A NoSQL document store is an ideal solution for that problem. Encompassing all of these disparate data stores in a data lake is an attractive solution.

To create their data lake, OWBS has determined that they will migrate their warehouse to Amazon S3. In the future, their old warehouse data can then be extended with their new products. Warehouse table data will be converted into CSV files and put into appropriate partitions in OWBS's S3 bucket. 

Due to the size of the warehouse and the time it will take to extend/develop their analytical environment to the new system, a "live" migration model has been adopted. While data continually loads into the MySQL database, this new data as well as older data is copied into S3.

### Why Is It Different?

During this time, OWBS developers are re-developing their reports, dashboards, etc. to use the S3 data lake. However, the developers sometimes find differences when comparing reports from the S3 data lake to the same reports taken on the MySQL database. Since they are in the midst of developing, there could be bugs in their report. Another possibility is that the underlying data could be different and the report definition is correct. 

To save developer time and ensure the project's success, OWBS needs to know when or if the data are different between the two stores. DataFingerprint performs this function - and then resolves the differing data behind the scenes.

## Consistency and The Data "Fingerprint"

### Row-By-Row

The straightforward way to determine if data are inconsistent between two repositories is to compare each table, each row and each data field between the two. In Enterprise level data warehouses - this technique would be computationally expensive, overload networks, and take a long time to go through enormous amounts of data. Row-by-row would also affect the performance of both systems for other consumers of the system.

### Row Counts

Some ETL processes employ row counts to determine if a load was successful. This technique is valid when used immediately after data movement. However, if the source database can be modified afterwards - which is possible if the data warehouse is still being used in production during a migration - then a single row's update has put the databases out of sync, but the row counts would be the same. 

### The Fingerprint

The parameters of the solution I wanted to implement were:
* Change had to be captured at the individual data item level - change in a field in a row of table.
* The solution had to be relatively computationally inexpensive
* The solution had to be flexible in execution - preferably with queues that can be managed and distributed easily
* Resolution of the discrepancies is simple
* Detection and resolution are independent - again, with queues to turn off if needed

As I was brainstorming on how to go about this solution, I concluded I needed the simplicity of row counts, where a single number can be used for comparisons. But I also required the rigor of individual data item change capture. Research into possibilities quickly showed that the concept of the "checksum" was ideal. The basic idea of checksumming used in transmission error detection and cryptography is to generate a unique string (usually binary) for the data in question where the chance of a differing piece of data having the same checksum is extremely small.

By extending the concept of the checksum to database tables and their subsets, I can then generate a unique digital representation of **all** the data in the table or subset. More importantly, this representation is small and reproducible as long as the underlying data is the same - wherever it is. In many ways, this is like a fingerprint - a small, unique identifier of one person. Hence - DataFingerprint.

## The DataFingerprint Algorithm

The scheme I used to implement the DataFingerprint algorithm follows closely to that described by Periscope Data in their blog [post](https://www.periscopedata.com/blog/hashing-tables-to-ensure-consistency-in-postgres-redshift-and-mysql). 

For a table (or a subset of a table such as a partition) take the following steps:
1. Checksum each field in a table's row
2. Concatenate all of the data in a row to one string.
3. Take the checksum of this row using a built-in checksum function such as md5 that can be found on most major RDBMS's and OS's.
4. Now, with this checksum (in hexadecimal notation) break it into 4 equal chunks
5. Convert each chunk to an unsigned long integer.
6. For all the rows, sum up the integer chunks into 4 sums.
7. Now concatenate these 4 sums to produce the data fingerprint - a single number.

### Advantages of the DataFingerprint Algorithm

The DataFingerprint algorithm meets the criteria that I outlined above for a candidate solution. It is flexible, computationally inexpensive compared to row-by-row comparison and easy to understand and deploy. The md5 algorithm is widely implemented on database systems as well as OS's.

I have not calculated the probability that two differing pieces of data once they have been run through the 7 step process above (checksumming, concatenating, checksumming, and summing!) can come up with the same fingerprint, but it has to be negligently small from first principles. Furthermore, the consequences of a "collision" (the term-of-art for this occurrence) are that the data are re-loaded to the target data store, a slight overhead for the ease of DataFingerprint.

### Disadvantages of the DataFingerprint Algorithm

While taking a DataFingerprint is computationally less expensive than comparing data between two disparate data stores (like MySQL and S3), it still has to visit each byte of the data and compute a function. For a large data store constantly monitoring will incur an overhead on systems that are being fingerprinted.

If monitoring and fingerprinting is done in an independent and asynchronous manner (as described below) then there will be time lags between the times the data is rendered inconsistent (i.e. via an update statement), the times the data is fingerprinted, and the times they are resolved. These can be minimized, but one of the design principles of DataFingerprint is that these three procedures are independent.

Another limitation of the algorithm is that it restricts consistency checks to data that are schematically the same between data stores. A table in the RDBMS corresponds in a field-to-field manner to a similar structure in the target database or data store. In other words, aggregration and transformations with other data can render the comparisons moot. 

## Detection and Resolution

An algorithm is important - but putting it into action to resolve problems is also needed. In this section I explain the selection of [Apache Airflow](https://airflow.apache.org/) (or just "Airflow") as the optimal choice for rapid development and deployment and that met the needs of the DataFingerprint project.

### Airflow

Airflow was initially started by Airbnb developers but was an open source project from the beginning. Airflow combines ETL-as-code functionality with directed acyclic graphs (DAGs) to allow the creation of robust and dynamic pipelines. Airflow is not intended as a real-time stream processor like Kafka or Spark. Rather its value is in the simplicity of constructing, viewing, and monitoring data pipelines either in batch/interval or event driven situations. 

### Pipeline as Code

While there is a GUI to display DAGs and monitor their execution status and history, the DAGs themselves are the core of Airflow and are written as Python modules. These modules are deployed to the Airflow cluster and are discovered and compiled by the Airflow engines. The scheduling (like unix cron jobs) and event handling are all done in definition of the DAGs as well. 

The interface to the data sources are termed connectors. These can be to databases (MySQL, Postgres, Redshift etc.) or to other sources such as S3 or even html data. The connector code is part of the Airflow source distribution. Their configuration details such as IPs and connection/users are handled in the GUI. The DAG code uses these user named connectors in the Python code to access the data for the pipeline.

The code in the DAGs can reference database apis to do standard CRUD statements to obtain and manipulate data. Any retrieved data can be intermediately stored in Python data structures for further manipulation. Finally, the data can be moved on to the next destination.

One of the selling points in choosing Airflow is the plentiful array of structures to manipulate the pipeline. The nodes of the DAG can be decision nodes or parallelized compute nodes that can be performed at the same time by worker servers controlled by a master. The decision nodes direct the flow of the pipeline if conditions are or are not met.

### Asynchronicity

One of the main goals of the project was to construct a robust method of detecting and resolving data inconsistencies that did both functions independent of each other. This was so that the time scales and issues involved with one don't conflict with the other. The way I decided to implement this was by using queues for the fingerprinting and resolving DAGs. In this way the fingerprinting queue keeps a list of the next pieces of data (in our case, partitions) to fingerprint and the resolving queue keeps a list of the next pieces of data to move between MySQL and S3.

In usual operations of the data warehouse migration, a new day's data will create a new partition in the MySQL database. This operation will then add that day to the resolving queue which will then pick it up to move to the S3 store (and create a Redshift Spectrum external table partition for it). At the end of the DAG, the day is then put at the start of the fingerprinting queue to create the fingerprints for the data in each store. Currently, the fingerprints are stored in the MySQL database - but they could be stored anywhere that is convenient.

The fingerprint queue either takes a recent migrated data partition (since they are added at the front of the queue) or the stalest fingerprinted partition if there are no recent migrations. A fingerprint SQL statement is run on both systems and compared. If equal, then the fingerprints are stored and the DAG exits. If the fingerprints are different, then the partition is added to the data resolving/migration queue.

Currently, the fingerprinting and resolving DAGs are run using scheduled polling - the DAGs wake at the coded interval or time and performs the code through the end (or skips to the end if the decision node says to skip). Alternatively, Airflow has a "sensor" capability where the first node in the DAG "pokes" if a condition is met. The difference is that if the poke returns negative, there does not need to be a decision node later in the DAG to determine to terminate or not. In my case, I could have implemented a sensor to determine whether the migration queue had a partition to move. Essentially, a sensor is a gatekeeper to whether the DAG runs or not - whereas a scheduled DAG runs from the beginning to the end in normal operation.

### Parallelization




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

## The Data "Fingerprint"

### Row-By-Row

The straightforward way to determine if data are inconsistent between two repositories is to compare each table, each row and each data field between the two. In Enterprise level data warehouses - this technique would be computationally expensive, overload networks, and take a long time to go through enormous amounts of data. Row-by-row would also affect the performance of both systems for other consumers of the system.

### Row Counts

Some ETL processes employ row counts to determine if a load was successful. This technique is valid when used immediately after data movement. However, if the source database can be modified afterwards - which is possible if the data warehouse is still being used in production during a migration - then a single row's update has put the databases out of sync, but the row counts would be the same. 

### The Fingerprint

The parameters of the solution I wanted to implement were:
* Change had to be captured at the individual data item level - change in a field in a row of table.
* The solution had to be computationally inexpensive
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

### Pros and Cons of the DataFingerprint Algorithm

####Pros







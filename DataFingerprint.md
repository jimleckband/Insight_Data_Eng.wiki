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

The relational model that fit OWBS's traditional data warehouse so well might not be the best fit for OWBS's future. For instance, OWBS wants to incorporate a social media component among their users - a NoSQL graph database might be best for that. They also want a way to efficiently store, retrieve, and analyze semi-structured data like box scores and the fictional news stories that add a rich experience to their game. A NoSQL data lake is an ideal solution for that problem. 

OWBS has determined that they will move their warehouse to a data lake in S3. Data will be converted into CSV files and put into appropriate partitions in OWBS's S3 bucket. Due to the size of the warehouse and the time it will take to extend/develop their analytical 


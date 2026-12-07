RDD vs DataFrame Performance Comparison Using Apache Spark
The dataset contains online_retail transaction information, including invoice numbers, product descriptions, customer IDs, quantities, unit prices, and countries. The dataset was loaded into Apache Spark using PySpark. Missing values and invalid transactions were removed. A new column named TotalAmount was created by multiplying Quantity and UnitPrice.

RDD transformations were implemented using filter(), map(), reduceByKey(), and sortBy(). These operations were used to filter transactions, calculate purchase amounts, group customer purchases, and identify high-value customers.
DataFrame transformations were performed using filter(), withColumn(), groupBy(), agg(), and orderBy(). Spark SQL queries were also executed to calculate total sales by country.
RDDs provide greater flexibility because they allow developers to work directly with individual records. However, they generally require more manual coding. DataFrames provide structured operations and are easier to understand and maintain.

Performance optimization was investigated using caching, persistence, and repartitioning. Caching stores frequently accessed data in memory, reducing repeated computation. Persistence provides additional storage options, including memory and disk. Repartitioning changes the distribution of records across partitions to improve parallel execution.
Execution times were measured before and after applying optimization techniques. The results were recorded to identify performance differences.

The Spark UI was used to monitor jobs, stages, tasks, shuffle operations, and executor memory utilization. The Stages tab helped identify expensive operations, while the Storage tab displayed cached datasets. The Executors tab provided information about resource utilization.
The activity demonstrated that both RDD and DataFrame APIs support distributed data processing. RDDs are useful for flexible low-level transformations, whereas DataFrames are generally preferable for structured analytical workloads because Spark can optimize their execution using Catalyst and other internal optimizations.
Caching and partitioning can improve performance when applied appropriately. Overall, DataFrames and Spark SQL provide an efficient approach for large-scale analytical processing, while RDDs remain valuable for specialized transformation requirements

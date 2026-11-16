Relational Model vs Document Model
Document model is most suitable when it has one-to-many relationships. Representing other relationships may lead to duplication or we need to perform joins which worsens the performance.
When we want schema on read approach which means structure is implicit and interpreted when data is read.

Relational model represents many-to-one and many-to-many relationships effectively. We can perform complex joins easily.
When we want schema on write approach which means structure is explicit and database confirms to it.

**Storage and Retrieval**
Two types of storage engines: Log structured, Page-Oriented
Consider an example of key value datastore, where the data is added at end of log
Write operation is easy as data appending takes O(1) time
Read operation takes O(n) time as it needs full table scan to fetch data and consider the latest occurence of key.

For fast retrieval we need another data structure called index which maintains additional metadata that makes it easier to search.
Can have more than one index. But indexes degrade the write performance.
One approach is to maintain an in-memory hash map with key and byte offset. This increases read performance.
* To avoid running out of disk space, we divide log into segments and perform compaction.
* Compaction means process of removing duplicate key value pairs and keeping only latest value and also merging the segments.
* We will not modify the existing segments. We will perform compaction and write data into new segment file. 
* After compaction is done, we will delete old segments and redirects the requests to new files.
* We will maintain in-memory hash map for each segment containing latest value of key.

Issues we encounter when we follow the above approach
* CSV format is not suitable
* For deleting records we append a special record called tombstone which will be used while compaction to delete all the previous data.
* If the server restarts, the in-memory hashmap will be deleted. We need to built the hashmap from scratch.
* For partially wriiten records we use checksums to validate and then discard.
* For concurrency control, only one writer thread is used and since it is immutable, several threads can read it simultaneously.

Limitations of Hash Table indexes:
* Not suitable for range queries like if I want to fetch from user100 to user200. It requires getting value for each key.
* Hash map collisions cause O(n) time complexity
* The entire hashmap needs to be fit in RAM.

*** Sorted String Tables*** 
* We will maintain sorting order in key value pairs.
* We will use sparse index which will store key and offset values for few kilobytes.
* This will solve the problem of huge data in RAM.
* During compaction and merging merge sort algo will be used.

Constructing SSTable
* When a write request comes, it will be inserted in an in-memory Red-black or AVL tree called memtable
* Once it crosses threshold, the tree will be converted and write as SSTable file. This new file will be recent segement of the database.
* When a read request comes in, it will first search in memtable and then in latest segment of database.
* Run merging and compaction algos from time to time
 
Storage engines thar are based on the principle of merging and compacting sorted files are called Log Structured Merge Trees( LSM Trees)

** B-Trees **
* B-Trees are used as indexes in some traditional databases.
* In B-Trees, we maintain data in fixed sized blocks or pages
* Each page contains several keys and references to other pages.
* The number of references to child pages in one page of the B-tree is called the branching factor
* If there isn’t enough free space in the page to accommodate the new key, it is split into two half-full pages, and the parent page is updated to account for the new subdivision of key ranges.
* To make database resilient to crashes we maintain ana additional data structure called Write ahead log to which we write the data then we write to B-tree.

One database write leading to multiple disk writes is called write amplification. This directly affects the performance of the database. As frequent writes degrade the disk.

***LSM vs B-Trees***
* LSM are optimized for writes as they are sequential.
* Minimal disk arm movements. can use range/page level locks for concurrency. 
* Suffer from internal fragmentation as pages are scattered.

* B-Trees are optimized for reads and minimal for writes as several pages needs to be modified.
* Heavy disk arm movements. need to use in-memory lock tables for concurrency.
* Suffer from background compaction processes.

In indexes, value will be stored either as actual row which is clustered index or as reference to row stored elsewhere which is nonclustered index
The place where data is stored in an unorganized way is called heap file.
We use the heap file approach so that we won't duplicate data for multiple indexes.

In nonclustered index, one approach is to refer to a heap file and other approach is to point to clustered index.
Several hopping will impact performnace.
Covering index -> the index with only certain columns, for some of the queries only these indexes are sufficient.

Online Transaction Processing involves read and write to databases with low latency
Online Analytics Processing involves performing aggregate operations such as statistics on data.
The OLAP involves extracting from OLTP databases, transform data and storing into data warehouses which can be used later for analytics.
There are two schemas followed in OLAP databases which is star schema and snowflake schema.
Star schema refers to a table at center called facts table which has data on events and also refers to different tables called dimension tables.

Column oriented storage:
Data related to columns are stored together. 
For faster analytics on data warehouses like snowflake bit-map index is used.
It works efficiently if the columns have repeated values or less distinct values
Example 

orders table with 5 rows (indexed 0 through 4). In a columnar store, each column is saved on disk as its own separate array in the exact same row order:
• country column array: ['SG', 'US', 'SG', 'UK', 'SG']
• status column array: ['paid', 'pending', 'paid', 'paid', 'cancelled']
• amount column array: [100, 250, 50, 300, 75]


The Bitmap Indexes

For the low-cardinality columns (country and status), the database maintains precomputed bitmaps where each bit position (0 to 4) maps directly to the array index above:
• Bitmaps for country:
	• SG: 1 0 1 0 1 (1s at index 0, 2, 4)
	• US: 0 1 0 0 0 (1 at index 1)
	• UK: 0 0 0 1 0 (1 at index 3)
• Bitmaps for status:
	• paid: 1 0 1 1 0 (1s at index 0, 2, 3)
	• pending: 0 1 0 0 0 (1 at index 1)
	• cancelled: 0 0 0 0 1 (1 at index 4)

3. Executing a Query
sql
SELECT SUM(amount) FROM orders WHERE country = 'SG' AND status = 'paid';
Use code with caution.
Here is how the database executes it without touching the amount column yet:
• Step 1: Fetch the two bitmaps.
	• country = 'SG' → 1 0 1 0 1
	• status = 'paid' → 1 0 1 1 0
• Step 2: Run a bitwise AND.text
  1 0 1 0 1   (SG)
& 1 0 1 1 0   (paid)
-----------
  1 0 1 0 0   (Result)
Use code with caution.
• Step 3: Read the matching positions.
	• The result bitmap 1 0 1 0 0 has 1s only at position 0 and position 2.
• Step 4: Jump directly to amount using array math.
	• The database never had to read the amount values for rows 1, 3, or 4.
	• Because amount is an array of 4-byte integers starting at memory/disk offset 0, it jumps straight to:
	• Index 0: 0 + (0 * 4 bytes) → reads 100
	• Index 2: 0 + (2 * 4 bytes) → reads 50
• Finally, it adds them together (100 + 50) and returns 150.


* We can create a cache for frequent aggregates which is called materialized views. 
* A special case of materialized view is OLAP Cube. It is grid by grouping data from different dimensions
* Lets take an example of two dimension , which we can imagine as a graph. 
* It will be more easier to use data cube and get analytics data quickly.


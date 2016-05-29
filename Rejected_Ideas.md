# Rejected Ideas

## Database System versus Json Files (Output)

First there was the idea of Json Files for the storage of meta information and the HTML code of the news article. But this solution implicates many problems like the processing of meta information. Following the thought about implementing a database system (DBMS) instead. Below some collected advantages and disadvantages of using a DBMS are listed.

### Advantages of using DBMS
* easier to implement (using SQL)
* the handling of too long URLs is easier
* less data system problems like write permissions and folder strucutre
* easier creation of historie
* quick handling of querries
* easier resuming (latching is visible, e. g. by using auxiliary tables that show the already downloaded articles; on-the-fly entries of results)
* consistency (data structure: cannot easily delete something that is based on other data)
* easier processing of meta data

### Disadvantages of using DBMS
* not easy to export/ copy outputs
* difficult migration of data set
* performance problems e. g. by handling of many blobs


**After weighing up we decide us to use DBMS. In general, DBMS are not suitable for the storage of (huge) HTML files. We solve this problem by using a DBMS for the storage of meta-information and a separate file system for saving the HTML code. An attribute of the database table contains a path description of the according HTML code on the server/ computer.**




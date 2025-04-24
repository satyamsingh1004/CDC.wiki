* Change Data Capture (CDC) is a technique used to track changes in a data source (like a database) and propagate those changes to other systems in real-time or near real-time. 

* Log-based CDC: Relies on the database's transaction logs. These logs record every change made to the database. Changes are captured at the source with minimal delay and low impact on the database's performance.
* Query-based CDC: Periodically queries the source database to check for changes. Typically uses a timestamp or version number column to identify modified data.

https://www.change-data-capture.com/

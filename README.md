# PycoDB
## Definition
A simple module for working with NocoDB
## Installation and getting started
1. First, let's create a database and a table. Let it be a kind of SpecificData database with a Topics table that is filled with test values.
2. Next, install the pycodb and requests modules using the PyPI package manager:
```
pip3 install requests pycodb
```
3. Great. Now we can import the module into the code of our service, register the domain or IP address where NocoDB is available, and the access key:
```
from pycodb import DataBase, BaseTable

DataBase.DOMAIN = 'Your_NocoDB_Domain_or_IP'
DataBase.NOCODB_API_KEY = 'Your_NocoDB_API_KEY'
```
4. The next step is to describe the structure. To do this, we will need two main superclasses from which RepositoryData will be inherited: the database class and tables.
```
from pycodb import DataBase, BaseTable

DataBase.DOMAIN = 'Your_NocoDB_Domain_or_IP'
DataBase.NOCODB_API_KEY = 'Your_NocoDB_API_KEY'

class SpecificData(DataBase):
   class Topics(BaseTable):
       view_id = 'View_Id'
       table_id = 'Table_Id'
```
## Getting data
You can start working with NocoDB. Now the REST API is as hidden as possible behind the object model (but without unnecessary abstractions, since it is a service layer) and we can, for example, display a list of all records:
```
all_topics = SpecificData(table_name='Topics').data
print(all_topics)
```
Output:
```
DataProxy([<DataItem Id=1, username=username1, Date time=2025-11-11 21:31:13+00:00, hash=hash1>, <DataItem Id=2, username=username2, Date time=2025-11-11 21:31:24+00:00, hash=hash2>, <DataItem Id=3, username=username3, Date time=2025-11-11 21:31:29+00:00, hash=hash3>, <DataItem Id=4, username=username4, Date time=2025-11-11 21:31:32+00:00, hash=hash4>])
```
Great! We got the DataProxy collections as entries in the Topics table.
## Data filtering
If there is no goal to get all the data in a row, we can use the ```filter``` method:
```
filtered_topics = Transactions(table_name='Topics').filter(where='(username,eq,username1)')
print(filtered_topics)
```
Output:
```
DataProxy([<DataItem Id=1, username=username1, Date time=2025-11-11 21:31:13+00:00, hash=hash1>])
```
In general, using the filter method, you can set any query parameters that simplify getting data from NocoDB. The full list can be viewed in the table.
## Getting specific fields
Let's assume that there is confidential data in the table, which should not be obtained on the backend once again in order to avoid leaks. In this case, you can use the ```values``` method:
```
limited_topics = Transactions(table_name='Topics').values(['Id', 'username'])
print(limited_topics)
```
Output:
```
DataProxy([<DataItem Id=1, username=username1>, <DataItem Id=2, username=username2>, <DataItem Id=3, username=username3>, <DataItem Id=4, username=username4>])
```
## Appending data
Finally, if you need to add a new record to the table, just use the ```append``` method and the ```target``` parameter:
```
Transactions(table_name='Topics').append(target={
   'username':'username9999', 'hash':'hash9999'
})

new_topic = Transactions(table_name='Topics').filter(where='(username,eq,username9999)')
print(new_topic)
```
Output:
```
DataProxy([<DataItem Id=5, username=username9999, Date time=2025-11-11 22:23:41+00:00, hash=hash9999>])
```

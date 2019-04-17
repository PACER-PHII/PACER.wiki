db is a basic postgresql server that both cqlStorage and jobManagementSystem depends on.

## How To Connect
db has no publicly facing network address; only other containers have direct access to the database. However if you need to access the database directly behind, point an in-network db-connection to the container on port ```5432```. The database username is ```postgres```, password is ```postgres```, and the database is ```db```.

Example psql command: ```psql -H db -D db -U postgres -W```

## Database information
There is only one database in the db container; also named ```db```. Each container has one schema within db: cqlStorage maintains the ```cqlstorage``` schema, and jobManagementSystem maintains the ```jms``` schema.
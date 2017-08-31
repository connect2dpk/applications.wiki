**Dump Database**

Export Database: 

`mongodump --db <DB-NAME> -o C:\Projects\test\test`

Import Database: 

`mongorestore --db <DB-NAME> --drop <JSON-File-Path>`

Import Data from CSV: 

`mongoimport -d proc_mi -c suppliers --type csv --file C:/PROJECTS/User_table-1.csv --headerline`
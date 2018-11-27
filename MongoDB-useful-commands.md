**Dump Database**

Export Database: 

`mongodump --db <DB-NAME> -o C:\Projects\test\test`

Import Database: 

`mongorestore --db <DB-NAME> --drop <JSON-File-Path>`

Import Data from CSV: 

`mongoimport -d proc_mi -c suppliers --type csv --file C:/PROJECTS/User_table-1.csv --headerline`

**import a .bson file:**

`mongorestore -d db_name -c collection_name /path/file.bson`

**Incase only for a single collection.Try this:**

`mongorestore --drop -d db_name -c collection_name /path/file.bson`

**For restoring the complete folder exported by mongodump:**

`mongorestore -d db_name /path/`

**MongoDB update Document**
db.getCollection('collectionName').find({"supplier_id":/sdr/}).snapshot().forEach(
    function (elem) {
        db.getCollection('collectionName').update(
            {
                _id: elem._id
            },
            {
                $set: {
                    supplier_id: 'ai_sdr_' + elem.supplier_id.substring(8)
                }
            }
        );
    }
);
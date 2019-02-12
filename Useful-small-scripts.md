Bulk update aggregation pipeline (in this case, to update users whose displayName contains the string `_duplicate`

```
var bulk = db.users.initializeOrderedBulkOp(); 
var count = 0;
db.users.aggregate([
    {$match: {displayName: /_duplicate/}},
    { "$project": {
        "newDisplayname": '$username', 
    }}
]).forEach(function(doc) { 
  printjson(doc)
    bulk.find({'_id': doc._id}).updateOne({
        "$set": {
            "displayName": doc.newDisplayname,
            "slug": doc.newDisplayname,
        }
    }); 
    count++; 
    if(count % 200 === 0) { 
        // update per 200 operations and re-init
        bulk.execute();     
        bulk = db.users.initializeOrderedBulkOp(); 
    } 
})
// Clean up queues
if(count > 0) bulk.execute();
```

Based on https://stackoverflow.com/questions/33744093/update-document-using-the-result-of-concatenated-fields/33745359#33745359

Display schema mongo

```
function printSchema(obj) { for (var key in obj) { print(key); } }
printSchema(db.posts.find({_id: 'bzu88GRy2jjxCQDC9'})[0])
```

*Object for making post queries readable*

```
{"legacyData.article": 0, htmlBody: 0, body: 0, content: 0}
```
## Retrieve data from MongoDB

* List all DOIs

```javascript
db.getCollection('scopus-documents').find(
    {}, { 'coredata.prism:doi': 1 }
).map(function(item) { return item.coredata["prism:doi"]; })
```
* List all Author IDS
```javascript
db.getCollection('scopus-authors').find(
    {}, { 'coredata.dc:identifier': 1 }
).map(function(item) { return item.coredata["dc:identifier"]; })
```

* Document-author pair of open access articles
```javascript 
db.getCollection('scopus-documents').aggregate([
  { $unwind: "$authors.author" },
  { $match: { "coredata.openaccess": "1" } },
  { $match: { "authors.author.@auid": {
      $in: db.getCollection('scopus-authors').find({}, {_id: 1}).map(function(item) { return item._id; })
  }}},
  { $project: { _id: 0, id: '$_id', author: '$authors.author.@auid' } }
])

* List documents by an author: 
```javascript
db.getCollection('scopus-documents').find({"authors.author": { $elemMatch: { "@auid": "57192251805" } } })
```

*  Get count of documents with finding-info
```javascript
db.getCollection("scopus-documents").find(
	{},
	{ "item.xocs:meta.xocs:funding-list.@has-funding-info" : 1 }
).count()
```

* Count number of open access articles in a year 
```javascript
db.getCollection('scopus-documents').aggregate([
  { $match: { "coredata.openaccess": "1" } },
  { $match: { 
      "coredata.prism:coverDate": { $gte: "2017-01-01", $lt: "2018-01-01" }
  }}, 
  { $count: "total" }, 
])
```

## Convert data in MongoDB

* Convert coverDate from string to date, and create indexes. 
```javascript
db.getCollection("scopus-documents").aggregate([
  	{ "$addFields": {
  	    "sis.pubdate": {
  	        "$dateFromString": {
  	            "dateString": "$coredata.prism:coverDate"
  	        }
  	    }
  	}},
  	{ "$out": "collection" } 	          
])
db.getCollection("collection").renameCollection("scopus-documents", true)

db.getCollection("scopus-documents").createIndex({"sis.pubdate":1} )
db.getCollection("scopus-documents").createIndex({"sis.pubdate":-1} )
```
* Remove a field in all documents
```javascript
db.getCollection("scopus-documents").update({}, {$unset: {"sis": 1}}, {multi: true})
```

* 




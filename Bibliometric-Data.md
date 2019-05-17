Here're the notes for how bibliometric data are collected and processed. 

## ETL

Data are retrieved from different sources and loaded into a MongoDB database. 

The reason of choosing MongoDB is to keep the unstructured data format and avoid discarding any data. For example, all Scopus data in Json are dumped into MongoDB as is. Some data are transformed into Json from CSV files exported from relational databases (data warehouses). For example, the Faculty Force (FF) faculty data were transformed and combined into a Json format. 

### Authors data

#### Authors data in Faculty Force

Authors data were downloaded from FF, LDAP and Scopus. In FF, there are over 5k faculty data in the table (`rpt.CensusFaculty`) with information such as hiring date, position, department and school. However, only appromixately half of faculty JHED IDs are mapped to one or more scopus IDs. There's also a mapping table (`Scopus.AuthorMap`) that maps Scopus IDs to JHED IDs. About 50% of the JHED IDs in the `Scopus.AuthorMap` table don't appear in `rpt.CensusFaculty`. 

In the end, the authors data are stored in two MongoDB collections: `sisbib.jhu-authors` and `sisbib.scopus-authors`. `sisbib.jhu-authors` contains data from FF. The other collection contains data downloaded directly from the scopus `author` api using Scopus IDs.

TODO: 
* Search for scopus IDs for the authors in `rpt.CensusFaculty` whose JHED is not mapped to any scopus ID. 
* Use LDAP, download the information of the JHED IDs that don't exist in the `rpt.CensusFaculty` table. 


### Articles data

#### Articles data in Faculty Force

In the FF database, the articles data are stored in the Scopus.Articles and Scopus.ArticleAbstractXmls tables. The Scopus.Articles table contains data that were extracted from the XML and the Scopus.ArticleAbstractXmls table is supposed to contain the original data downloaded from Scopus. However, based on observation in May 2019, that table only have the authors data of the articles. The articles coredata are stripped out. 

This query could be used to extract all the article IDs by a year: 

```sql
SELECT ScopusId FROM Scopus.Articles 
WHERE PubDate >= '2006-01-01 00:00:00' 
AND PubDate < '2007-01-01 00:00:00';
```

TODO: 
* Write a MongoDB query to find all publications by JHU authors while they're employed by JHU. 

### Serials data
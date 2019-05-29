## Our Data Model
While we tried to stick to the WikiData Data Model when importing our data, we decided to use our own simplified model, mainly because the data we have is incomplete and incompatible with the model of WikiData, and to ease the access and visualisation of the data.

### Properties

**Property Data Types**
- `string`: accepts a raw string as a value
- `item`: accepts a URI for an item in the WikiBase instance
- `multiple_items`: accepts multiple URIs for items in the WikiBase instance.

Here is a list with our chosen properties and the corresponding data types that each property accepts:

//TODO: update when we have defined all different data types

|name|data type|
|---|---|
|instance of|multiple_items|
|author|multiple_items|
|editor|multiple_items|
|keyword|multiple_items|
|publisher|item|
|place of publication|item|
|publication type|item|
|journal|item|
|conference|item|
|series|item|
|publication date|string|
|DOI|string|
|issue|string|
|volume|string|
|pages|string|
|title|string|
|reference URL|string|

### Base types
There are 3 base types in our model, all of our items inherit from these directly or indirectly:
- **Work**\
describes an item in our data
- **Publication Type**\
describes the type of the work
- **Creator**\
a base class for Authors and Editors.

The following diagram describes the properties on each Work instance:

![Work](https://github.com/code-openness/Data/blob/master/docs/images/Work.png)


The following diagram describes our type hierarchy:

![Types](https://github.com/code-openness/Data/blob/master/docs/images/PublicationTypes.png)

Our Creator diagram is fairly simple:

![Creators](https://github.com/code-openness/Data/blob/master/docs/images/Creators.png)


We also have the following base types:
- Publisher
- Place of Publication
- Journal
- Conference
- Series

### SPARQL query examples
**Note**: since we are describing the data and the model that we have, and not the data in the WikiBase instance, we are going to use the following idioms:
- `P<instance of>`: means the id of the instance of property in the local WikiBase instance.
- `Q<creator: Linneweber, V.>`: means the id of the item corresponding to the creator with the name: Linneweber, V.


```sparql
#get all authors
SELECT ?author, ?authorLabel WHERE {
  ?author P<instance of> Q<base: Author>.
}
```

```sparql
#get all works by the author: Linneweber, V.
SELECT ?work, ?workLabel WHERE {
  ?work P<author> Q<creator: Linneweber, V.>.
}
```


```sparql
#get all authors who are also editors
SELECT ?creatorLabel WHERE {
  ?creator P<instance of> Q<base: Author>.
  ?creator P<instance of> Q<base: Editor>.
}
```

```sparql
#get all works done in Berlin
SELECT ?workLabel WHERE {
  ?work P<place of publication> Q<place: Berlin>
}
```


```sparql
#get all works that contain the keyword: air pollution
SELECT ?workLabel WHERE {
  ?work P<keyword> Q<keyword: air pollution>
}
```

```sparql
#get all lectures in Potsdam by M.Stock 
SELECT ?workLabel WHERE { 
 ?work P<place of publication> Q<place: Potsdam> 
 ?work P<instance of> Q<base: lecture> 
 ?work P<author> Q<creator: Stock, M.> 
}
```
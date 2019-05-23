Here are some examples on how Scholia accesses information from Wikidata. Some important links are: 
* [How does Wikidata work?](https://www.wikidata.org/wiki/Wikidata:Introduction)
* [Wikidata Items](https://www.wikidata.org/wiki/Help:Items)
* [Wikidata Properties](https://www.wikidata.org/wiki/Help:Properties)
* [Wikidata Statements](https://www.wikidata.org/wiki/Help:Statements)

Links to all Wikidata Proprties:
* [Special List of Properties](https://www.wikidata.org/wiki/Special:ListProperties)
* [List of All Properties](https://www.wikidata.org/wiki/Wikidata:Database_reports/List_of_properties/all)

SPARQL Tutorial:
* [Wikidata SPARQL Introduction](https://www.wikidata.org/wiki/Wikidata:SPARQL_tutorial)

In general Wikidata contains many items, each item contains properties and each property contains statements, which are values. 

Example 1: Venues
Let's once again take a look at the Scholia page for Jens Nielsen: https://tools.wmflabs.org/scholia/author/Q16733372. Here we see that he has the Wikidata item id: Q16733372. 

One possibility is to show the venue statistics for his works, as seen [here](https://w.wiki/4G2). As you can see, it shows a weighted account of venues, for example "Biotechnology and Bioengineering" or "Applied Microbiology".
If we follow Jens' Id to the [Wikidata page](https://www.wikidata.org/wiki/Q16733372) we see that he has information under properties, such as: 
* instance of (value is human)
* image (value is the image) 
* sex or gender (value is male) 

However, we can't find information about his works, thus no information about venues. To get those we have to do a SPRQL query. The code for it is:

`#defaultView:BubbleChart
SELECT ?count ?venue (SAMPLE(?venue_label_) AS ?venue_label) 
WITH {
  SELECT (COUNT(?work) as ?count) ?venue WHERE {
    ?work wdt:P50 wd:Q16733372 .
    ?work wdt:P1433 ?venue .
  }
  GROUP BY ?venue
} AS %counts
WHERE {
  INCLUDE %counts
  ?venue rdfs:label ?long_venue_label FILTER(LANG(?long_venue_label) = 'en')
  OPTIONAL { ?venue wdt:P1813 ?short_name . }
  BIND(COALESCE(?short_name, ?long_venue_label) AS ?venue_label_)
}
GROUP BY ?venue ?count
ORDER BY DESC(?count) `

Here we see that it actually looks at items of the property "work". In the list of these, it searches for: "work has author Jens Nielsen" or "all work items with property P50(Author) equal to Q16733372(Jens Nielsen's Wikidata ID)". 

The second step is to then take one of these works and check for the statement wdt:P1433, which means "published in". 

As such, the found value in that statement is then saved as a venue and can later be counted. For example: "Biotechnology and Bioengineering" occurred 69 times in Prof. Nielsen's works. 

Example 2: Topics
looks at authors property/statement wdt:P101 (Arbeitsgebiet), "Themenkreis, auf dem eine Person oder Institution ihre Haupttätigkeit (Property:P106) entfaltet". As well as, the property wdt:P921 (Schlagwort), "zentrales Thema des Werks", in terms of the authors list of works. 

Example 3: Themes
looks at work items for given author and searches for the statement/property wdt:P921, which means Schlagwort. Meaning: "das zentrale Thema des Werks". 



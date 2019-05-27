#get all lectures in Potsdam by M.Stock
SELECT ?workLabel WHERE {
  ?work P<place of publication> Q<place: Potsdam>
  ?work P<instance of> Q<base: lecture>
  ?work P<author> Q<creator: Stock, M.>
}
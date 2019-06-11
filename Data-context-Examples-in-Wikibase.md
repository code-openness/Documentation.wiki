Get all publication type(data types) of instance of work 

select ?itemLabel where{

  ?item wdt:P1 wd:Q2

  service wikibase:label{

   bd:serviceParam wikibase:language "[AUTO_LANGUAGE]"

  }
}

Get all instance of work with publication type book

select ?item where{

  ?item wdt:P7 wd:Q12
}


Article in Book - Q16615 - Modeling the possible impact of climate

Conference Paper - Q16027 - Impact of climate

Lecture - Q16028 - Quantifizierung des Einflusses

Report - Q16070 - Ermittlung von Hochwasser

Electronic Publication - Q16048 - Topography-based

Book - Q20945 - climate change global risk

Newspaper Publication - Q23048 - warum das Grüne paradox

Edited Book - Q16226 - Earth system Analysis

Thesis - Q17308 - Eine Methode zur Validierung

Data Publication - Q23686 - The primap

Software Publication - Q23662 - Titel

Diploma - Q18327 - Modelltheoretische Untersuchungen

Conference Proceedings - Q17767 - Global environmental change

Habilitation - Q22021 - Water and vegetarian


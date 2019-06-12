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


1373 - Article in Book - Q16615 - Modeling the possible impact of climate

489 - Conference Paper - Q16027 - Impact of climate

469 - Lecture - Q16028 - Quantifizierung des Einflusses

377 - Report - Q16070 - Ermittlung von Hochwasser

352 - Electronic Publication - Q16048 - Topography-based

129 - Book - Q20945 - climate change global risk

110 - Newspaper Publication - Q23048 - warum das Grüne paradox

101 - Edited Book - Q16226 - Earth system Analysis

12 - Thesis - Q17308 - Eine Methode zur Validierung

22 - Data Publication - Q23686 - The primap

12 - Software Publication - Q23662 - Titel

4 - Diploma - Q18327 - Modelltheoretische Untersuchungen

3 - Conference Proceedings - Q17767 - Global environmental change

1 - Habilitation - Q22021 - Water and vegetarian

